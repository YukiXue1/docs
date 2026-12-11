# tronlink-signer

**GitHub**: https://github.com/TronLink/mcp-tronlink-signer/tree/main/packages/tronlink-signer

Standalone SDK for signing TRON transactions via the TronLink browser wallet. Private keys never leave TronLink — all signing happens in the browser through a local approval page.

## Installation

```bash
npm install tronlink-signer
```

## Quick Start

On Nile, select a funded test account and set the Node.js environment variable `RECIPIENT` to your test recipient’s address. This example requests approval to send 1 test TRX.

```ts
import { TronSigner } from "tronlink-signer";

const recipient = process.env.RECIPIENT;
if (!recipient) throw new Error("Set RECIPIENT to the Nile recipient address");
const signer = new TronSigner();
await signer.start();

try {
  const { address } = await signer.connectWallet("nile");
  const { balance } = await signer.getBalance(address, "nile");
  console.log(address, balance);
  // Signer takes TRX, so this sends 1 TRX.
  const { txId, status } = await signer.sendTrx(recipient, 1, "nile");
  console.log(txId, status);
} finally {
  await signer.stop();
}
```

## API

### `new TronSigner()`

Set environment variables before creating the signer. The v0.1.4 constructor takes no arguments and calls `loadConfig()`.

### `signer.start(): Promise<void>`

Starts the local HTTP server for browser approval.

### `signer.stop(): Promise<void>`

Stops the server and clears all pending requests.

### `signer.getConfig(): AppConfig`

Returns the current configuration.

### `signer.connectWallet(network?, options?): Promise<{ address: string; network: string }>`

Opens the browser to connect TronLink and retrieve the wallet address and current network. If the wallet is already connected (same browser tab still open), auto-completes without user interaction.

### `signer.sendTrx(to, amount, network?, options?): Promise<BroadcastResult>`

Sends TRX to a recipient address. Opens a browser approval page for the user to confirm. Returns `{ txId, status, error? }` where `status` is `"success"`, `"pending"`, or `"failed"` (see [Broadcast Result](#broadcast-result)).

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `to` | `string` | Recipient Tron address (base58) |
| `amount` | `string \| number` | Amount of TRX to send |
| `network` | `TronNetwork` | Optional network override |
| `options` | `SignerOptions` | Optional — pass `{ signal }` to enable cancellation |

### `signer.sendTrc20(contractAddress, to, amount, decimals?, network?, options?): Promise<BroadcastResult>`

Sends TRC20 tokens. Opens a browser approval page. Returns `{ txId, status, error? }` — see [Broadcast Result](#broadcast-result).

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `contractAddress` | `string` | TRC20 token contract address |
| `to` | `string` | Recipient Tron address (base58) |
| `amount` | `string` | Amount in human-readable units (e.g., `"1.5"` for 1.5 USDT). Decimals conversion is automatic. |
| `decimals` | `number` | Optional. Token decimals. Omit to auto-detect via the contract's `decimals()` view (recommended — avoids 10^N magnitude errors on non-6dp tokens like USDD/SUN/JST). |
| `network` | `TronNetwork` | Optional network override |
| `options` | `SignerOptions` | Optional — pass `{ signal }` to enable cancellation |

### `signer.signMessage(message, network?, options?): Promise<{ signature: string }>`

Signs a plain text message.

### `signer.signTypedData(typedData, network?, options?): Promise<{ signature: string }>`

Signs EIP-712 typed data.

```ts
const { signature } = await signer.signTypedData({
  domain: { name: "MyDApp", version: "1", chainId: 728126428 },
  types: {
    Greeting: [{ name: "contents", type: "string" }],
  },
  primaryType: "Greeting",
  message: { contents: "Hello Tron!" },
});
```

### `signer.signTransaction(transaction, network?, broadcast?, options?): Promise<{ signedTransaction; txId?; status?; error? }>`

Signs a raw transaction. When `broadcast` is `true`, the signed transaction is broadcast on-chain via TronLink and the SDK automatically polls for on-chain confirmation — see [Broadcast Result](#broadcast-result) for the possible `status` values.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `transaction` | `Record<string, unknown>` | Raw transaction object to sign |
| `network` | `TronNetwork` | Optional network override |
| `broadcast` | `boolean` | Whether to broadcast after signing (default: `false`) |
| `options` | `SignerOptions` | Optional — cancellation, confirmation control, broadcast callback |

To build an unsigned Nile transfer in Node.js, install `tronlink-signer` and `tronweb@6`. Select the funded Nile payer in TronLink and set `RECIPIENT` to the intended Nile recipient address. Run this setup followed by one calling pattern in the same ES module.

```js
import { TronSigner } from "tronlink-signer";
import { TronWeb } from "tronweb";

const signer = new TronSigner();
const tronWeb = new TronWeb({ fullHost: "https://nile.trongrid.io" });
const recipient = process.env.RECIPIENT;
if (!TronWeb.isAddress(recipient)) throw new Error("Set RECIPIENT to a TRON address");
await signer.start();
const { address } = await signer.connectWallet("nile");
// The builder takes SUN, so this creates a 10 SUN transfer (1 TRX = 1_000_000 SUN).
const tx = await tronWeb.transactionBuilder.sendTrx(recipient, 10, address);
```

Choose one of the following calling patterns.

```js
// Sign only
const { signedTransaction } = await signer.signTransaction(tx, "nile");
```

```js
// Sign, broadcast, and wait for confirmation (default)
const { signedTransaction, txId, status, error } = await signer.signTransaction(tx, "nile", true);
// status === "success" — confirmed on-chain
// status === "pending" — broadcast succeeded but not confirmed within timeout
// status === "failed"  — on-chain execution failed; `error` carries the reason
```

```js
// Broadcast without waiting for confirmation
const result = await signer.signTransaction(tx, "nile", true, { confirm: false });
```

```js
// Get notified as soon as the tx enters the mempool
const result = await signer.signTransaction(tx, "nile", true, {
  onBroadcasted: ({ txId }) => console.log("Broadcast:", txId),
});
```

Wrap connection, construction and the selected call in `try / finally`, and call `await signer.stop()` in `finally` as in Quick Start. If a broadcast outcome is unknown, look up the transaction ID before taking further action.

### Broadcast Result

Broadcasting methods (`sendTrx`, `sendTrc20`, and `signTransaction` with `broadcast: true`) return a `BroadcastResult`:

```ts
interface BroadcastResult {
  txId: string;
  status: "success" | "pending" | "failed";
  error?: string; // set when status === "failed"
}
```

`"failed"` means the transaction reached the chain but execution failed (e.g. `OUT_OF_ENERGY`, Solidity revert). **It is not thrown** — inspect `status` instead. A thrown error does **not** mean the transaction was never broadcast: for example, aborting via `signal` while the SDK waits for confirmation throws `CANCELLED_BY_CALLER` even though the transaction may already be on chain. Reconcile before retrying — see the retry policy under Safety & Side Effects.

### `signer.waitForTransaction(txId, network?, options?): Promise<{ status; error? }>`

Polls the network for transaction confirmation. Returns `{ status: "success" }` when confirmed, `{ status: "pending" }` on timeout, or `{ status: "failed", error }` when the transaction reverted / ran out of energy.

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| `txId` | `string` | Transaction ID to monitor |
| `network` | `TronNetwork` | Optional network override |
| `options` | `WaitForTransactionOptions` | Optional — `timeoutMs` (default: 30000), `signal` |

```ts
const { status, error } = await signer.waitForTransaction(txId, "nile");
if (status === "success") console.log("Confirmed on-chain");
else if (status === "failed") console.warn("Execution failed:", error);
```

> **Note:** When using `signTransaction` with `broadcast: true`, confirmation polling is automatic — you don't need to call `waitForTransaction` separately unless you set `confirm: false`.

### `signer.getBalance(address, network?): Promise<{ balance: string; balanceSun: number }>`

Gets TRX balance for an address. No browser approval needed.

### `signer.onBrowserDisconnect`

Setter for a callback that fires when the approval page is closed or loses connection (heartbeat timeout). Useful for cleanup or re-prompting the user.

```ts
signer.onBrowserDisconnect = () => {
  console.log("Browser approval page was closed");
};
```

### Cancellation & Options

All signing methods accept an optional `SignerOptions`:

| Option | Type | Description |
| ------ | ---- | ----------- |
| `signal` | `AbortSignal` | Cancels the pending request. If already aborted, the browser page is not opened. |
| `confirm` | `boolean` | Wait for on-chain confirmation after broadcast (default: `true`). Only applies when `broadcast: true`. |
| `confirmTimeoutMs` | `number` | Max time (ms) to wait for confirmation (default: `30000`). |
| `onBroadcasted` | `(info) => void` | Fires after the tx enters the mempool (before confirmation). Callback errors are swallowed. |

```ts
const controller = new AbortController();

// Cancel after 30 seconds
setTimeout(() => controller.abort(), 30_000);

try {
  const { txId } = await signer.sendTrx("TXxx...", 1, undefined, {
    signal: controller.signal,
  });
} catch (e) {
  // e.message === "CANCELLED_BY_CALLER"
  // If onBroadcasted already fired, the transaction may be on chain — reconcile before retrying.
}
```

## Safety & Side Effects

| Side effect | Methods |
| --- | --- |
| **Read** (no approval, no state change) | `getBalance`, `waitForTransaction`, `getConfig` |
| **Sign-only** (produces a signature, no on-chain effect) | `signMessage`, `signTypedData`, `signTransaction` with `broadcast: false` |
| **Remote Write** (signs + broadcasts on-chain) | `sendTrx`, `sendTrc20`, `signTransaction` with `broadcast: true` |
| **Connection** (local session) | `connectWallet`, `start`, `stop` |

- **Human-in-the-loop:** `connectWallet` and every signing/Remote Write call require the user to approve on the TronLink approval page — the SDK throws on rejection. Private keys never leave TronLink.
- **Retry policy:**
    - Read and Sign-only calls are safe to retry (idempotent, no chain effect).
    - Remote Write calls must **not** be blindly retried. A thrown error does **not** prove the transaction was never broadcast — for example, aborting via `signal` while the SDK waits for confirmation throws `CANCELLED_BY_CALLER` even though the transaction may already be on chain. A returned `status: "pending"` likewise means the broadcast may have landed. Before any retry, reconcile: use the `txId` from `onBroadcasted` (or the result) with `waitForTransaction(txId)` or an explorer; resending without checking risks a double-spend.
- **Failure ≠ throw:** an on-chain failure (`OUT_OF_ENERGY`, revert) is reported as `status: "failed"` on the `BroadcastResult`, not thrown — branch on `status`, not on try/catch. See [Broadcast Result](#broadcast-result).

## How It Works

1. Your code calls a signing method (e.g., `signMessage`)
2. A local HTTP server starts on port 3386 and a **single browser tab** opens the approval page
3. The approval page discovers the wallet via **TIP-6963** protocol (fallback to `window.tron`)
4. Auto-unlocks wallet and switches network if needed
5. For `connectWallet`, if the wallet is already connected, it auto-completes without user interaction
6. For signing/sending, the user reviews the transaction details and clicks Approve / Reject
7. The approval page parses transaction types (TRX transfer, TRC20, TRC721 NFT, stake, delegate, vote, etc.) into human-readable display
8. TronLink handles signing in the browser
9. The result is returned to your code — the page stays open and polls for the next request

All subsequent operations reuse the same browser tab. Each server session has a unique ID — old browser tabs from previous sessions are automatically invalidated. The page detects server disconnection via heartbeat and shows a session expired message. The local server binds to `127.0.0.1` only. If port 3386 is in use, it auto-increments. Requests timeout after 5 minutes. The server gracefully shuts down on process exit (SIGINT/SIGTERM).

## Networks

All signing methods accept an optional `network` parameter:

| Network | Full Host | Explorer |
| ------- | --------- | -------- |
| `mainnet` (default) | `https://api.trongrid.io` | `https://tronscan.org` |
| `nile` | `https://nile.trongrid.io` | `https://nile.tronscan.org` |
| `shasta` | `https://api.shasta.trongrid.io` | `https://shasta.tronscan.org` |

## Environment Variables

| Variable | Description | Default |
| -------- | ----------- | ------- |
| `TRON_NETWORK` | Default network | `mainnet` |
| `TRON_HTTP_PORT` | Local HTTP server port | `3386` |
| `TRON_API_KEY` | TronGrid API key (optional) | - |

## Types

```ts
type TronNetwork = "mainnet" | "nile" | "shasta";

interface AppConfig {
  network: TronNetwork;
  httpPort: number;
  apiKey?: string;
}

interface NetworkConfig {
  name: string;
  fullHost: string;
  explorerUrl: string;
}

interface SignerOptions {
  signal?: AbortSignal;
  confirm?: boolean;
  confirmTimeoutMs?: number;
  onBroadcasted?: (info: { txId: string; signedTransaction: Record<string, unknown> }) => void;
}

interface WaitForTransactionOptions {
  timeoutMs?: number;
  signal?: AbortSignal;
}

type BroadcastStatus = "success" | "pending" | "failed";

interface BroadcastResult {
  txId: string;
  status: BroadcastStatus;
  error?: string;
}
```

## Exports

```ts
// Class
export { TronSigner } from "./tron-signer.js";

// Config
export { NETWORKS, DEFAULT_HTTP_PORT, REQUEST_TIMEOUT_MS, loadConfig } from "./config.js";

// Types
export type {
  TronNetwork, NetworkConfig, AppConfig,
  PendingRequestType, PendingRequest,
  SendTrxData, SendTrc20Data,
  SignMessageData, SignTypedDataData, SignTransactionData,
  SignerOptions, WaitForTransactionOptions,
  BroadcastStatus, BroadcastResult,
} from "./types.js";
```

## Version & License

- **Package:** [`tronlink-signer` v0.1.4 (npm)](https://www.npmjs.com/package/tronlink-signer/v/0.1.4)
- **License:** MIT — `SPDX-License-Identifier: MIT`
- **Changelog / releases:** [https://github.com/TronLink/mcp-tronlink-signer/releases](https://github.com/TronLink/mcp-tronlink-signer/releases) — shared with `mcp-tronlink-signer`; published releases: **v0.1.1, v0.1.2** (2026-04-15). v0.1.3 / v0.1.4 are npm-only at time of writing — see the [inline changelog in `mcp-tronlink-signer`](mcp-tronlink-signer.md#inline-changelog) for MCP-visible deltas; SDK-level changes follow the same wave.

### Compatibility & migration policy

The SDK and the MCP wrapper share a version line and are released together.

- **Semver.** Pre-1.0: a **minor** bump (0.x → 0.y) may introduce breaking changes; a **patch** (0.1.x → 0.1.y) will not change exported types or function signatures. Post-1.0: standard semver — major-only.
- **Stable contracts** (won't change in a patch):
    - `TronSigner` method names (`connectWallet`, `sendTrx`, `sendTrc20`, `signMessage`, `signTypedData`, `signTransaction`).
    - The `BroadcastResult` shape (`status: 'success' | 'pending' | 'failed'`, `txId`, `error?`).
    - Thrown errors are plain `Error` objects; there is no `error.code` or `error.retryable` (v0.1.4).
    - The HITL (browser approval) requirement — no programmatic bypass will ever be added in a patch.
- **Volatile contracts** (may change at any time):
    - Internal helper exports under `./internal/*`, `./browser-bridge.ts`, etc.
    - Wording of approval-page UI, signing-notice text, and stderr log lines.
    - The exact text of `error.message` (for example `USER_REJECTED`, `Confirmation declined by user`, `CANCELLED_BY_CALLER`, `TIMEOUT: ...`). Match the values you handle and treat any other error as not safe to retry.
- **Type-level breakage.** Because the SDK is TypeScript-first, a minor bump may **add** required properties to an internal options interface without changing the callable function signature — this surfaces as a `tsc` error in your code but not a runtime change. We treat that as **a minor change**, not major; pin TypeScript-strict consumers to a `~0.1` range or read the diff before bumping.
- **Verifying after upgrade.** Re-import the public types and confirm your `BroadcastResult` branching still compiles; in MCP mode, re-call `list_tools` to verify wrapper tool names and `inputSchema`.
