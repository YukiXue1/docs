# TronLink CLI

**GitHub**: [https://github.com/TronLink/tronlink-cli](https://github.com/TronLink/tronlink-cli)

通过 TronLink 钱包签名实现 TRON 区块链操作的命令行工具。

所有交易均在本地构建，并通过 TronLink 浏览器扩展进行签名 — 私钥始终不会离开 TronLink。

## <a id="_1"></a>环境要求 {#requirements}

- Node.js >= 20
- 已安装 TronLink 浏览器扩展
- 浏览器处于运行状态（写操作会打开 TronLink 进行签名）

**捆绑运行时（由 `@tronlink/tronlink-cli@1.0.1` 钉版）：**

- `tronweb` `6.2.2` —— 用于 `transactionBuilder`、ABI v2 的 `trigger` 路径、`TronWeb.isAddress()` 与本地广播。TronWeb 6.x 引入了 ethers 驱动的 ABI v2 编码器，是 `trigger` 支持 tuple / 嵌套数组 / 数组 tuple 的前提，更早的 major 版本不支持。**升级此依赖前请重测所有 `trigger` 示例**。
- `tronlink-signer` `0.1.4` —— 本地签名桥接浏览器扩展，与 [tronlink-signer](tronlink-signer.md) 是同一个 SDK。

数据截至 2026-05；来源：各包 `package.json`。

## <a id="_2"></a>安装 {#installation}

```bash
# 通过 npm 安装
npm install -g @tronlink/tronlink-cli

# 本地开发
npm install
npm run build
npm link
```

安装完成后，可在全局使用 `tronlink` 命令。

## <a id="_3"></a>全局选项 {#global-options}

| 选项 | 默认值 | 说明 |
| ---- | ------ | ---- |
| `--local-broadcast` | 关闭 | 由 CLI 本地广播，而不是让签名器广播 |
| `--json` | 关闭 | 以 JSON 格式输出，便于脚本/AI 智能体处理 |
| `--api-key <key>` | - | TronGrid API Key（也可设置 `TRON_API_KEY` 环境变量） |
| `--timeout <ms>` | 300000 | 签名/连接超时时间（毫秒） |
| `--port <n>` | 3386 | TronLink Signer HTTP 服务端口 |

所有选项名称均**不区分大小写**（例如 `--toAddress`、`--TOADDRESS`、`--toaddress` 完全等价）。

## <a id="_4"></a>命令 {#commands}

### <a id="_5"></a>查询（读操作） {#query-read}

读命令支持两种模式：

- **传入 `--address`**：直接通过 TronGrid 查询，无需连接钱包。如未传 `--network`，默认查询主网。
- **不传 `--address`**：通过 TronLink 授权读取当前钱包地址（如未传 `--network`，默认主网）。

```bash
# 查询所有代币余额
tronlink balance --address <address> [--network mainnet]
tronlink balance                                          # 连接钱包

# 查询指定 TRC20 代币余额（自动检测精度）
tronlink balance --address <address> --token <contract> [--decimals 6] [--network mainnet]

# 查询指定 TRC10 代币余额（自动检测精度）
tronlink balance --address <address> --tokenId <id> [--decimals 6] [--network mainnet]

# 查询能量与带宽
tronlink resource --address <address> [--network nile]
tronlink resource                                         # 连接钱包
```

**主网查询代币**：TRX, USDT, USDD, USDC, SUN, JST, BTT, WIN, WTRX
**Nile 查询代币**：TRX, USDT
**Shasta 查询代币**：TRX

### <a id="_6"></a>转账 {#transfer}

```bash
# TRX（金额单位为 TRX，而非 sun）
tronlink transfer --type trx --toAddress <to> --amount <amount> [--network nile]

# TRC10（自动检测精度，或通过 --decimals 指定）
tronlink transfer --type trc10 --tokenId <id> --toAddress <to> --amount <amount> [--decimals 6] [--network nile]

# TRC20（自动检测精度；可选 --fee-limit 单位为 TRX，默认 100）
tronlink transfer --type trc20 --contract <contract> --toAddress <to> --amount <amount> [--decimals 6] [--fee-limit 150] [--network nile]

# TRC721 NFT（可选 --fee-limit 单位为 TRX，默认 100）
tronlink transfer --type trc721 --contract <contract> --toAddress <to> --tokenId <id> [--fee-limit 150] [--network nile]
```

在 Nile 测试网按资产类型选择一条命令。将 `RECIPIENT` 设为收款地址，`TOKEN_CONTRACT` 设为该资产在 Nile 上的合约地址。转移 NFT 时还需设置 `TOKEN_ID`。

```bash
tronlink transfer --type trx --toAddress "${RECIPIENT:?set RECIPIENT}" --amount 1 --network nile
```

```bash
tronlink transfer --type trc20 --contract "${TOKEN_CONTRACT:?set TOKEN_CONTRACT}" --toAddress "${RECIPIENT:?set RECIPIENT}" --amount 1 --network nile
```

```bash
tronlink transfer --type trc721 --contract "${TOKEN_CONTRACT:?set TOKEN_CONTRACT}" --toAddress "${RECIPIENT:?set RECIPIENT}" --tokenId "${TOKEN_ID:?set TOKEN_ID}" --network nile
```

各类型的参数校验：

| 类型 | 必需参数 | 不允许的参数 |
| ---- | -------- | ------------ |
| trx | `--toAddress`, `--amount` | `--tokenId`, `--contract`, `--decimals`, `--fee-limit` |
| trc10 | `--toAddress`, `--amount`, `--tokenId` | `--contract`, `--fee-limit` |
| trc20 | `--toAddress`, `--amount`, `--contract` | `--tokenId` |
| trc721 | `--toAddress`, `--contract`, `--tokenId` | `--amount`, `--decimals` |

### <a id="_7"></a>调用智能合约 {#trigger-smart-contract}

调用任意智能合约方法。`--args` 是一个 JSON 数组，按位置与 `--method` 中的参数类型对应。

```bash
# 写操作（签名 + 广播）
tronlink trigger \
  --contract <address> \
  --method 'transfer(address,uint256)' \
  --args '["TRecipient...","1000000"]' \
  [--call-value <trx>] [--fee-limit <trx>] [--network nile]

# 常量（只读）调用 — 返回 constant_result 的原始 hex
tronlink trigger \
  --contract <address> \
  --method 'balanceOf(address)' \
  --args '["TQuery..."]' \
  --constant [--address <addr>] [--network nile]
```

示例：

```bash
# TRC20 approve
tronlink trigger --contract TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t \
  --method 'approve(address,uint256)' \
  --args '["TSpender...","1000000"]'

# 含 tuple 数组的批量 swap
tronlink trigger --contract TDex... \
  --method 'swap((address,uint256)[],uint256)' \
  --args '[[["T...","100"],["T...","200"]],"999"]' --fee-limit 200

# Payable 调用（携带 --call-value）
tronlink trigger --contract TPay... --method 'deposit()' --args '[]' --call-value 5

# 只读查询
tronlink trigger --contract TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t \
  --method 'balanceOf(address)' --args '["TQuery..."]' --constant --address TQuery...
```

说明：

- `--method` 接收 Solidity 函数签名。参数名为可选并被忽略：`transfer(address to, uint256 amount)` 与 `transfer(address,uint256)` 等价。
- 完整支持结构化类型：tuple、嵌套数组、tuple 数组（如 `swap((address,uint256)[],uint256)`）。编码走 TronWeb 的 ABI v2 路径（底层使用 ethers）。
- `--args` 必须是 JSON 数组，长度与方法的顶层入参数量一致。tuple 用嵌套 JSON 数组（不是对象）表示；`uint256`/`int256` 请用字符串以避免 JS 精度丢失。
- 写操作在签名前会先在链上做一次 pre-flight 模拟（`triggerConstantContract`）。合约 revert、call-value + 手续费余额不足、超出 fee-limit 都会在交易上链前被拦截。
- `--constant` 跳过签名与广播。如果不关心 owner 地址，可传 `--address` 避免唤起钱包授权。返回结果不会自动解码 — 请用任意 Solidity ABI 解码器解析返回的 hex。

### <a id="stake-20"></a>质押（Stake 2.0） {#staking-stake-20}

```bash
# 质押 TRX 以获取能量或带宽
tronlink stake --amount <amount> --resource <energy|bandwidth> [--network nile]

# 解锁已质押的 TRX
tronlink unstake --amount <amount> --resource <energy|bandwidth> [--network nile]

# 提取已解冻的 TRX（在 14 天解锁期之后）
tronlink withdraw [--network nile]
```

### <a id="_8"></a>资源代理 {#resource-delegation}

```bash
# 代理能量或带宽（锁定期单位为天，支持小数如 1.5）
tronlink delegate --toAddress <to> --amount <amount> --resource <energy|bandwidth> [--lock-period <days>] [--network nile]

# 回收已代理的资源
# 支持部分回收：当一部分代理已过锁定期、另一部分仍在锁定中时，可回收至已解锁的总量为止。
# 若申请数量超出已解锁总量，预检查会报告当前已解锁多少，以及下一批将在何时解锁。
tronlink reclaim --fromAddress <from> --amount <amount> --resource <energy|bandwidth> [--network nile]
```

### <a id="_9"></a>投票 {#voting}

```bash
# 为超级代表投票（格式：address:count，支持多个）
tronlink vote --votes <address:count...> [--network nile]

# 领取投票奖励
tronlink reward [--network nile]
```

示例：

```bash
tronlink vote --votes TXxx:5 TYyy:3 TZzz:2
tronlink reward
```

## <a id="_10"></a>交易签名 {#transaction-signing}

写操作（转账、质押、代理、投票等）需要在浏览器中通过 TronLink 进行授权：

1. CLI 在本地构建交易并显示预览
2. 浏览器打开 TronLink Signer 授权页面
3. 用户审核后点击 **批准** 或 **拒绝**
4. 结果返回 CLI

多个命令会复用同一个浏览器窗口 — 每个会话只需要一个浏览器标签页。关闭该标签页即结束当前会话。

支持多个命令并发执行，浏览器 UI 中每个待处理请求会以独立标签呈现，可按任意顺序进行授权。

取消某个命令（Ctrl+C）只会取消该笔交易，其他排队中的交易不受影响。

## <a id="_11"></a>交易预览 {#transaction-preview}

所有写操作在签名前都会显示预览：

```text
Transaction Preview
┌───────────┬────────────────────────────────────────┐
│ Action    │ Transfer TRX                           │
│ Network   │ nile                                   │
│ From      │ TXxx...                                │
│ To        │ TYyy...                                │
│ Amount    │ 100 TRX                                │
│ Broadcast │ Signer                                 │
└───────────┴────────────────────────────────────────┘
Awaiting TronLink approval...
```

## <a id="_12"></a>广播 {#broadcast}

将 `RECIPIENT` 设为 Nile 测试用的收款地址，并选择下列一种方式。

**签名器广播（默认）。** TronLink 签名并广播交易。

```bash
tronlink transfer --type trx --toAddress "${RECIPIENT:?set RECIPIENT}" --amount 1 --network nile
```

**本地广播。** 使用 `--local-broadcast` 时，TronLink 返回已签名的交易，由 CLI 通过 TronWeb 广播。

```bash
tronlink transfer --type trx --toAddress "${RECIPIENT:?set RECIPIENT}" --amount 1 --network nile --local-broadcast
```

每条命令都会构建一笔交易，两条都执行可能转账两次。TRON 节点按交易 ID 识别重复提交。遇到 `DUP_TRANSACTION_ERROR` 或广播结果未知时，先在原网络上查询原交易 ID，再决定是否发起新交易。

## 输入校验 {#input-validation}

所有输入在连接 TronLink 前会进行校验：

- **金额**：仅支持非负数字，不允许科学计数法或多个小数点
- **TRX 金额**：必须 > 0，转换为 sun 后需在安全整数范围内
- **TRC20/TRC10 金额**：小数位数不能超过该代币的精度。如未传入 `--decimals`，会从链上自动检测
- **地址**：必须为有效的 TRON 地址格式（通过 `TronWeb.isAddress()` 校验）
- **合约存在性**：在查询精度前会先在指定网络上验证
- **投票数量**：正整数，且不允许重复的 SR 地址
- **网络**：必须为 `mainnet`、`nile` 或 `shasta`
- **精度**：非负整数（0-77）
- **手续费上限**：以 TRX 为单位的正数（适用于 TRC20/TRC721/trigger）
- **Call value**（仅 trigger）：以 TRX 为单位的非负数；允许 `0`，等同于不传
- **方法签名**（trigger）：必须为 `name(type1,type2,...)`；参数名为可选且会被忽略
- **Args**（trigger）：合法的 JSON 数组，长度需与方法顶层入参数量一致
- **转账类型校验**：缺少必需参数或包含不适用的额外参数将被明确报错拒绝

无效输入会在任何钱包交互发生之前立即被拒绝并提示明确错误。

## <a id="_13"></a>输出格式 {#output-formats}

**表格（默认）**：人类可读的表格输出。

**JSON（`--json`）**：面向脚本和 AI 智能体的机器可读输出。自动化场景请始终带上 `--json`。

写操作成功时返回：

```json
{
  "Status": "Success",
  "TxID": "0abc...",
  "Explorer": "https://tronscan.org/#/transaction/0abc..."
}
```

读操作在同一顶层对象下返回查询数据（余额、资源等）。字段名在同一大版本内保持稳定。

## <a id="_14"></a>退出码 {#exit-codes}

CLI v1.0.1 成功时退出 `0`，任何失败均退出 `1`，没有按失败类别区分的退出码。不要仅根据退出状态区分参数错误、用户拒绝、超时、链上失败或网络失败。

> **重试策略。** 读命令可以重试。写/签名命令失败或结果未知时，不要自动重试；先用原交易 ID 在提交时的网络查询。如果超时、取消或 IPC 断连后没有交易 ID，请核对该网络上的发送方交易记录，再决定是否重新提交。

## <a id="_15"></a>错误 {#errors}

v1.0.1 在 `--json` 模式下将失败信息写入 **stderr**，并以 `1` 退出：

```json
{ "status": "error", "error": "Transaction cancelled by user in TronLink" }
```

`error` 是描述失败原因的字符串，不是对象。本版本没有结构化的 `error.code` 或 `error.retryable` 字段。该文本不是稳定契约——例如在 TronLink 插件弹窗中拒绝时，会原样透传 `Confirmation declined by user`。请将 stderr 与 stdout 上的成功 JSON 分别捕获。

## <a id="_16"></a>安全与副作用 {#safety-side-effects}

| 副作用 | 命令 |
| --- | --- |
| **只读**（Network Read，不签名） | `balance`、`resource`、常量 `trigger`（`--constant`） |
| **远程写**（签名 + 广播） | `transfer`、`stake`、`unstake`、`withdraw`、`delegate`、`reclaim`、`vote`、`reward`、可写 `trigger` |

- **人工确认（HITL）：** 每个写命令都会本地构建交易、展示「交易预览」，并要求在 TronLink 浏览器页面显式审批后才签名。私钥永不离开 TronLink。
- **写操作不自动重试：** 见上方重试策略。
- **默认低风险：** 优先用测试网（`--network nile` / `shasta`）；只有动用真实资金时才用 `--network mainnet`。

## <a id="_17"></a>支持的网络 {#supported-networks}

| 网络 | API 节点 | 区块链浏览器 |
| ---- | -------- | ------------ |
| mainnet | `https://api.trongrid.io` | `https://tronscan.org` |
| nile | `https://nile.trongrid.io` | `https://nile.tronscan.org` |
| shasta | `https://api.shasta.trongrid.io` | `https://shasta.tronscan.org` |

## <a id="_18"></a>工作原理 {#how-it-works}

1. CLI 解析命令并校验所有输入
2. 对于带 `--address` 的读操作：直接通过 TronGrid 查询
3. 对于写操作或不带 `--address` 的读操作：连接 TronLink 浏览器扩展以获取钱包信息
4. 使用本地 TronWeb `transactionBuilder` 构建未签名交易
5. Pre-flight 校验：以下命令（transfer、stake、unstake、delegate、reclaim、vote、trigger）在签名前会执行此步——校验 TRX / 代币 / 已质押 / 已委托余额，模拟合约调用以捕获 revert，估算能量与带宽消耗，校验 SR 地址（vote）、NFT 所有权（TRC721）、委托解锁时间（reclaim）

    v1.0.1 中，`withdraw` 查询付款账户的 `unfrozenV2`，没有到期可提取的 TRX 时在签名前报错。`reward` 调用 `getReward(address)`，金额小于等于零时直接结束（JSON 状态为 `No Rewards`）。任一查询失败都会在签名前终止命令。

6. 将交易发送给 TronLink 进行签名（浏览器授权页面）
7. 广播：默认由签名器广播；使用 `--local-broadcast` 时由 CLI 在本地广播。两种模式下 CLI 都会轮询 `getUnconfirmedTransactionInfo` 直至交易被打包入块（约 3 秒），并将 OUT_OF_ENERGY / REVERT / FAILED 作为错误抛出
8. 输出结果

## <a id="ai"></a>AI / 智能体使用 {#ai-agent-usage}

TronLink CLI 通过 `--json` 输出支持 AI 智能体集成。所有命令都会返回结构化 JSON，便于解析。

### <a id="_19"></a>前置条件 {#prerequisites}

- 已全局安装 `tronlink`（`npm i -g @tronlink/tronlink-cli`）
- 已安装并解锁 TronLink 浏览器扩展
- 浏览器处于运行状态（写操作会打开 TronLink 进行签名）

### <a id="_20"></a>使用规则 {#rules}

1. 始终追加 `--json` 以获取机器可读输出
2. 写操作（转账、质押、投票等）会打开浏览器供用户签名 — 需等待命令返回（默认超时：5 分钟）
3. 带 `--address` 的读操作无需连接钱包，查询更快
4. 通过 `--network` 指定网络；如果省略，所有命令都默认使用主网
5. 取消命令（Ctrl+C）只会取消该笔交易，不会终止签名会话

### <a id="ai_1"></a>AI 命令参考 {#ai-command-reference}

#### <a id="_21"></a>查询（无需签名） {#query-no-signing-needed}

```bash
# 查询所有代币余额
tronlink balance --address <address> --network mainnet --json

# 查询指定 TRC20 代币余额
tronlink balance --address <address> --token <contract> --network mainnet --json

# 查询指定 TRC10 代币余额
tronlink balance --address <address> --tokenId <id> --network mainnet --json

# 查询能量与带宽
tronlink resource --address <address> --network mainnet --json
```

#### <a id="_22"></a>转账（需要签名） {#transfer-requires-signing}

```bash
# TRX
tronlink transfer --type trx --toAddress <to> --amount <amount> --json

# TRC20（自动检测精度）
tronlink transfer --type trc20 --contract <contract> --toAddress <to> --amount <amount> --json

# TRC10（自动检测精度）
tronlink transfer --type trc10 --tokenId <id> --toAddress <to> --amount <amount> --json

# TRC721 NFT
tronlink transfer --type trc721 --contract <contract> --toAddress <to> --tokenId <id> --json
```

#### <a id="_23"></a>调用智能合约 {#trigger-smart-contract_1}

```bash
# 写操作（会唤起 TronLink 进行签名）
tronlink trigger --contract <contract> \
  --method 'transfer(address,uint256)' \
  --args '["<to>","<rawAmount>"]' --json

# 常量（只读）调用 — 返回 hex，可用任意 Solidity 解码器解析
tronlink trigger --contract <contract> \
  --method 'balanceOf(address)' \
  --args '["<address>"]' --constant --address <address> --json
```

#### <a id="_24"></a>质押 {#staking}

```bash
tronlink stake --amount <amount> --resource energy --json
tronlink unstake --amount <amount> --resource energy --json
tronlink withdraw --json
```

#### <a id="_25"></a>资源代理 {#resource-delegation_1}

```bash
tronlink delegate --toAddress <to> --amount <amount> --resource energy --json
tronlink reclaim --fromAddress <from> --amount <amount> --resource energy --json
```

#### <a id="_26"></a>投票 {#voting_1}

```bash
tronlink vote --votes <addr:count...> --json
tronlink reward --json
```

### <a id="_27"></a>常用代币合约 {#common-token-contracts}

| 代币 | 网络 | 合约地址 |
| ---- | ---- | -------- |
| USDT | mainnet | TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t |
| USDD | mainnet | TXDk8mbtRbXeYuMNS83CfKPaYYT8XWv9Hz |
| USDC | mainnet | TEkxiTehnzSmSe2XqrBj4w32RUN966rdz8 |

### <a id="ai_2"></a>示例：AI 转账流程 {#example-ai-transfer-flow}

将 `PAYER` 设为当前选中的 Nile 钱包地址，`RECIPIENT` 设为 Nile 测试收款地址。余额查询成功后才会发起转账。签名前，在浏览器审批页核对付款地址、收款地址、金额和网络。若与 `PAYER`、`RECIPIENT`、10 TRX 或 Nile 不符，请取消并重新核对交易信息。

```bash
(
  payer="${PAYER:?set PAYER}"
  recipient="${RECIPIENT:?set RECIPIENT}"
  tronlink balance --address "$payer" --network nile --json >&2 &&
    tronlink transfer --type trx --toAddress "$recipient" --amount 10 --network nile --json
)
```

余额查询结果写入 stderr。转账成功后，从 stdout 解析转账结果这一份 JSON，再用其中的 `TxID` 和 `Explorer` 核实交易。

### <a id="_28"></a>注意事项 {#notes}

- 所有写命令都会阻塞，直到用户在 TronLink 浏览器弹窗中批准或拒绝
- 如用户拒绝或签名超时（5 分钟），命令会以错误退出
- 取消 CLI 命令（Ctrl+C）只会取消该笔交易 — 其他排队中的交易将继续执行
- 使用 `--timeout <ms>` 可调整签名超时时间
- 金额内部使用基于字符串的运算 — 不存在浮点精度问题

## <a id="_29"></a>版本与许可证 {#version-license}

- **包：** [`@tronlink/tronlink-cli` v1.0.1 (npm)](https://www.npmjs.com/package/@tronlink/tronlink-cli/v/1.0.1)
- **许可证：** MIT —— `SPDX-License-Identifier: MIT`
- **变更记录 / 发布：** [https://github.com/TronLink/tronlink-cli/releases](https://github.com/TronLink/tronlink-cli/releases) —— 截至当前 v1.0.x 尚无 GitHub tag 发布；打 tag 之前请直接看 commit 历史。

### <a id="_30"></a>兼容性与迁移策略 {#compatibility-migration-policy}

CLI 已进入 **v1.0.x**，适用标准 semver——只有 **major** 升级允许破坏脚本依赖的公开面。

- **稳定契约**（minor / patch 不会动）：
    - 子命令名与其必填位置参数 / flag。
    - **退出状态** —— v1.0.1 成功为 `0`，失败为 `1`。
    - **`--json` 输出键** —— v1.0.1 中写操作命令返回 `Status`、`TxID`、`Explorer`（及各命令自身的键），`balance` 等读命令返回各自的数据键；失败时 stderr 使用 `status` / `error`，其中 `error` 为字符串。minor 允许新增可选字段；改名 / 删除属于 major。
- **不稳定契约**（随时可能变化）：
    - 未带 `--json` 的人类可读 stdout 文本。
    - 提示、横幅、颜色码的具体文本。
    - stderr 日志行格式（自动化请用 `--json`）。
- **`--json` 是自动化契约。** 如果脚本调用本 CLI，**必须**传 `--json` 并基于结构化字段分支；纯文本输出供人阅读，minor 之间会漂移。
- **废弃窗口。** 被标 deprecated 的子命令 / flag 至少在 **一个 minor 周期** 内继续可用；移除最早发生在下一个 major。
- **升级后校验。** v1.0.1 使用 `tronlink --help` + 依赖的子命令 `--help`，并抽查一条读命令的 `--json` 输出后再恢复自动化。
