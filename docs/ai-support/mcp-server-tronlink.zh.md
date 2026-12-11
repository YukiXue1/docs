# MCP Server TronLink 

## 概述

**GitHub**: [https://github.com/TronLink/mcp-server-tronlink](https://github.com/TronLink/mcp-server-tronlink)

**mcp-server-tronlink** 是一个生产级的 Model Context Protocol (MCP) 服务器，使 AI 代理（Claude、GPT 等）能够通过自然语言与 TRON 区块链交互。基于 `@tronlink/tronlink-mcp-core` 构建，`tools/list` 返回 **55 个工具** —— **52 个核心工具**来自 [`tronlink-mcp-core`](tronlink-mcp-core.md)，**3 个钱包管理工具**由本服务器的 [`src/wallet-tools.ts`](https://github.com/TronLink/mcp-server-tronlink/blob/main/src/wallet-tools.ts) 注册——跨两种互补操作模式。

**核心亮点：**
- 双模架构：**Playwright**（浏览器自动化）+ **Direct API**（链上操作）
- 24 个内置 Flow Recipe，带预检查和依赖解析
- 基于加密 `agent-wallet` 的非托管本地交易签名
- 多签管理，支持实时 WebSocket 监控
- 通过 GasFree 服务集成实现零 Gas TRC20 转账

---

## 架构设计

```mermaid
flowchart TD
  Agent["AI 代理<br/>(Claude Desktop / Claude Code)"]
  Server["TronLink MCP 服务器"]
  PW["Playwright 模式<br/>TronLinkSessionManager<br/>(浏览器自动化 + 扩展 UI 控制)"]
  API["Direct API 模式"]
  OnChain["TronLinkOnChainCapability (14 个工具)"]
  Multi["TronLinkMultiSigCapability (5 个工具)"]
  GasFree["TronLinkGasFreeCapability (3 个工具)"]
  Util["实用能力<br/>Build · StateSnapshot · TRON Crypto"]
  Flow["Flow Recipes<br/>(24 个内置流程配方)"]
  Ext["TronGrid API / 多签服务 / GasFree 服务"]
  Chain["TRON 区块链"]
  Agent -- "MCP 协议 — stdio / JSON-RPC 2.0" --> Server
  Server --> PW
  Server --> API
  Server --> Util
  Server --> Flow
  API --> OnChain
  API --> Multi
  API --> GasFree
  PW --> Ext
  OnChain --> Ext
  Multi --> Ext
  GasFree --> Ext
  Ext --> Chain
```

两种模式可同时运行，工具根据配置自动启用。

---

## 双模运行机制

### 模式一：Playwright（浏览器自动化）

通过 Playwright Chromium 控制 TronLink Chrome 扩展。适用于 **E2E 测试、UI 验证和 DApp 交互**。

**能力：**
- 使用 `--load-extension` 标志启动浏览器加载 TronLink
- 从 Chrome API 自动检测扩展 ID
- 多标签页跟踪，自动角色分类（扩展 / 通知 / DApp / 其他）
- 基于 DOM 的状态提取（TRON 地址、TRX 余额、网络检测）
- Base64 编码的截图捕获
- 自动处理浏览器对话框（alert、confirm、prompt）

**27 个 Playwright 工具包括：** `tl_launch`、`tl_cleanup`、`tl_navigate`、`tl_click`、`tl_type`、`tl_screenshot`、`tl_accessibility_snapshot`、`tl_describe_screen` 等。

> "27" 的算法是 **`52 个核心工具 − 22 个 chain/multisig/gasfree − 3 个模式无关（run_steps、list_flows、set_context） = 27`**。`tl_clipboard`、`tl_keyboard`、`tl_scroll` 等是 Playwright 模式的 UI 工具，计入 27。

### 模式二：Direct API + 钱包管理

直接调用 TronGrid / 多签 / GasFree REST API——无需浏览器。适用于 **账户查询、转账、兑换、质押、多签管理以及运行时钱包热切换**。

**28 个工具** = 22 个模式二 API 工具（来自 core） + 3 个模式无关核心工具 + 3 个钱包管理工具（来自本服务器）。分组：

| 分组 | 工具数 | 来源 | 说明 |
|------|--------|------|------|
| 链上操作 | 14 | core | 转账、质押、兑换、查询、多签设置 |
| 多签管理 | 5 | core | 权限查询、交易提交、WebSocket 监控 |
| GasFree | 3 | core | 零 Gas TRC20 转账 |
| 钱包管理 | 3 | **本服务器**（`src/wallet-tools.ts`） | 列出钱包、自动创建、切换当前钱包 |
| 模式无关 | 3 | core | `tl_run_steps`、`tl_list_flows`、`tl_set_context`——两种模式皆可调用 |

> **为什么这里的分组与架构图不同。** 架构图节点只列了能力类（`OnChainCapability`、`MultiSigCapability`、`GasFreeCapability`），钱包管理在能力接口之外——它由 `src/wallet-tools.ts` 注册，并通过 [`src/index.ts`](https://github.com/TronLink/mcp-server-tronlink/blob/main/src/index.ts) 中的 `onWalletSwap` 回调向运行中的能力实例热切换钱包。

---

## 核心组件

### 1. TronLinkSessionManager

完整的浏览器生命周期管理：

| 方法 | 说明 |
|------|------|
| `launch()` | 使用 TronLink 扩展初始化浏览器 |
| `getExtensionState()` | 从 UI 提取钱包状态 |
| `navigateToUrl()` | 导航到指定 URL |
| `navigateToNotification()` | 打开 TronLink 通知弹窗 |
| `screenshot()` | 捕获当前 UI 状态 |
| `getTrackedPages()` | 列出所有打开的浏览器标签页 |
| `cleanup()` | 优雅地关闭所有资源 |

**页面检测：** 自动检测 15 种 TronLink 界面：`home`、`login`、`settings`、`send`、`receive`、`sign`、`broadcast`、`assets`、`address_book`、`node_management`、`dapp_list`、`create_wallet`、`import_wallet`、`notification`、`unknown`。

### 2. TronLinkOnChainCapability（14 个工具）

TronGrid 的直接 API 封装：

**查询操作：**
- `getAddress()` — 从本地加密的 `agent-wallet` 读取 TRON 地址
- `getAccount()` — 余额、带宽、能量、权限
- `getTokens()` — TRC10 和 TRC20 代币余额
- `getTransaction()` — 按 txID 获取交易详情
- `getHistory()` — 分页查询交易历史
- `getStakingInfo()` — 质押状态（冻结金额、投票、解冻）

**交易操作：**
- `send()` — 转账 TRX、TRC10 或 TRC20 代币
- `stake()` — 冻结/解冻 TRX 获取带宽或能量（Stake 2.0）
- `resource()` — 代理/取消代理带宽或能量
- `swap()` — 通过 SunSwap V2 代币兑换
- `swapV3()` — 通过 SunSwap V3 智能路由代币兑换

**多签操作：**
- `setupMultisig()` — 配置多签权限
- `createMultisigTx()` — 创建未签名的多签交易
- `signMultisigTx()` — 签署多签交易

### 3. TronLinkMultiSigCapability（5 个工具）

TRON 多签服务的 REST + WebSocket API：

- `queryAuth()` — 查询多签权限（所有者/活跃权限、阈值、权重）
- `submitTransaction()` — 提交签名交易（达到阈值时自动广播）
- `queryTransactionList()` — 带过滤条件的交易列表
- `connectWebSocket()` — 实时交易监控
- `disconnectWebSocket()` — 停止监控

**实现细节：** HmacSHA256 签名生成用于 API 认证，基于 UUID 的请求签名，同时支持 Nile 测试网和主网凭证。

### 4. TronLinkGasFreeCapability（3 个工具）

通过 GasFree 服务实现零 Gas TRC20 转账：

- `getAccount()` — 查询资格、支持的代币、每日配额
- `getTransactions()` — 查询免 Gas 交易历史
- `send()` — 零 Gas 费发送 TRC20

### 5. 钱包管理（3 个工具）

通过 `@bankofai/agent-wallet` 进行运行时钱包管理（加密 `local_secure` 存储）：

- `tl_wallet_list` — 列出所有钱包及其 ID、类型、活跃状态和 TRON 地址
- `tl_wallet_create` — 自动生成加密钱包并绑定到当前 MCP 会话
- `tl_wallet_set_active` — 按 ID 切换活跃钱包（热切换到所有能力）

如果启动时没有钱包，服务器会提示两条路径：调用 `tl_wallet_create` 自动生成，或通过 CLI 手动创建后设置 `AGENT_WALLET_PASSWORD`。
自动创建这条路径会生成随机密码，把密码保存到 `~/.agent-wallet/runtime_secrets.json`，创建一个加密的 `main` 钱包，并让当前会话立即可用。

### 6. TRON 密码学工具

纯密码学函数——无外部服务调用：

```text
signTransaction()          raw_data_hex → 65 字节签名（通过 agent-wallet）
base58CheckEncode()        有效载荷 → base58check 编码地址
base58CheckDecode()        TRON 地址 → 21 字节有效载荷
addressToHex()             T 地址 → 0x41... 十六进制
hexToAddress()             0x41... → T 地址
```

使用 `@noble/curves`（secp256k1 ECDSA）和 `@noble/hashes`（Keccak-256、SHA256）。私钥不会暴露——所有签名均通过加密的 `agent-wallet` 完成。

---

## <a id="flow-recipes32"></a>Flow Recipes（24 个内置流程） {#flow-recipes}

预配置的多步骤工作流，带依赖检查和参数模板。

调用 `tl_list_flows` 可查看运行中服务的注册清单。

### <a id="playwright_1"></a>Playwright 流程（4 个） {#playwright-flows}
| 流程 | 说明 |
|------|------|
| `switchNetworkFlow` | 切换到主网/Nile/Shasta |
| `enableTestNetworksFlow` | 启用测试网可见性 |
| `transferTrxFlow` | 通过 UI 进行 TRX 转账 |
| `transferTokenFlow` | 通过 UI 进行代币转账 |

### 链上流程（11 个）
| 流程 | 说明 |
|------|------|
| `chainCheckBalanceFlow` | 查询余额 |
| `chainTransferTrxFlow` | 带预检查的 TRX 转账 |
| `chainTransferTrc20Flow` | 带预检查的 TRC20 转账 |
| `chainStakeFlow` | 质押 TRX |
| `chainUnstakeFlow` | 解除质押 TRX |
| `chainGetStakingFlow` | 查询质押信息 |
| `chainDelegateResourceFlow` | 代理带宽/能量 |
| `chainUndelegateResourceFlow` | 取消代理资源 |
| `chainSetupMultisigFlow` | 设置多签权限 |
| `chainCreateMultisigTxFlow` | 创建未签名的多签交易 |
| `chainSwapV3Flow` | SunSwap V3 代币兑换 |

### 多签流程（6 个）
| 流程 | 说明 |
|------|------|
| `multisigQueryAuthFlow` | 查询权限 |
| `multisigListTransactionsFlow` | 列出待处理交易 |
| `multisigMonitorFlow` | WebSocket 实时监控 |
| `multisigStopMonitorFlow` | 停止监控 |
| `multisigSubmitTxFlow` | 提交签名交易 |
| `multisigCheckFlow` | 完整状态检查 |

### GasFree 流程（3 个）
| 流程 | 说明 |
|------|------|
| `gasfreeCheckAccountFlow` | 查询资格 |
| `gasfreeTransactionHistoryFlow` | 查询历史 |
| `gasfreeSendFlow` | 免 Gas TRC20 转账 |

---

## 配置说明

### 环境变量

**Playwright 模式：**

| 变量 | 说明 |
|------|------|
| `TRONLINK_EXTENSION_PATH` | TronLink 扩展构建目录 |
| `TRONLINK_SOURCE_PATH` | 启用构建能力 |
| `TL_MODE` | `e2e`（测试）或 `prod`（生产） |
| `TL_HEADLESS` | 浏览器无头模式 |
| `TL_SLOW_MO` | Playwright 慢动作延迟（毫秒） |

**TronGrid API：**

| 变量 | 说明 |
|------|------|
| `TL_TRONGRID_URL` | 全节点 API 地址 |
| `TL_TRONGRID_API_KEY` | API 密钥（主网必需）。免费档约 100k 请求/日 + ~5 QPS；付费档提高 QPS、日配额并按用量计费。具体配额与响应 header 会变——请查 [TronGrid Pricing](https://www.trongrid.io/pricing) 与控制台当前值，并在运行时读 `X-Ratelimit-*` header。触发限流返回 HTTP 429（映射到 `TL_CHAIN_QUERY_FAILED`，可重试）。长期跑批的 agent 请在 50% / 80% / 95% 设置消费告警。 |
| `TL_SUNSWAP_ROUTER` | SunSwap V2 Router 地址。建议设置为 SunSwap 官方 [V2 合约地址](https://docs.sun.io/protocols/sunswap-v2/reference/contract/) 中同一网络的 Router。未设置时使用 server 内置默认值，该值可能与官方地址不同。 |
| `TL_SUNSWAP_V3_ROUTER` | SunSwap V3 Router 地址（须实现 `exactInputSingle`）。建议设置为 SunSwap 官方 [V3 合约地址](https://docs.sun.io/protocols/sunswap-v3/reference/contract/) 中同一网络的 Router。未设置时内置默认值在所有网络上都是主网地址，因此在 Nile 上不设置此变量无法执行 V3 兑换。 |
| `TL_WTRX_ADDRESS` | WTRX 合约地址。可选；默认值与该网络 Router 使用的 WTRX 一致，一般无需设置。 |

**钱包（agent-wallet）：**

| 变量 | 说明 |
|------|------|
| `AGENT_WALLET_PASSWORD` | 钱包加密密码（手动创建的钱包需提供；本地自动创建的钱包可复用已保存的随机密码） |
| `AGENT_WALLET_DIR` | 自定义钱包目录 |
| `TL_OWNER_WALLET_ID` | 多签 owner 使用的钱包 ID |
| `TL_COSIGNER_WALLET_ID` | 多签 cosigner 使用的钱包 ID |

**多签服务：**

| 变量 | 说明 |
|------|------|
| `TL_MULTISIG_BASE_URL` | API 基础地址 |
| `TL_MULTISIG_SECRET_ID` | 项目凭证 |
| `TL_MULTISIG_SECRET_KEY` | HmacSHA256 签名密钥 |
| `TL_MULTISIG_CHANNEL` | 渠道/项目名称 |

**GasFree 服务：**

| 变量 | 说明 |
|------|------|
| `TL_GASFREE_BASE_URL` | 服务地址 |
| `TL_GASFREE_API_KEY` | API 密钥 |
| `TL_GASFREE_API_SECRET` | API Secret |

### 集成方式

**1. 项目级 MCP 配置（`.mcp.json`）**

Claude Code 自动检测：
```json
{
  "mcpServers": {
    "tronlink": {
      "command": "node",
      "args": ["dist/index.js"],
      "cwd": ".",
      "env": {
        "TL_TRONGRID_URL": "https://nile.trongrid.io"
      }
    }
  }
}
```

**手动创建（生产推荐）**。新建钱包时运行 `agent-wallet start local_secure --generate --wallet-id main`。对于该钱包或已有钱包，通过凭据管理器将其密码导出到启动 Claude Code（已核对 2.1.141）的环境变量 `AGENT_WALLET_PASSWORD`。在服务的 `env` 对象中添加下列配置，Claude Code 在启动服务时展开变量。 [Claude Code MCP](https://code.claude.com/docs/en/mcp#environment-variable-expansion-in-mcp-json)

```json
{ "AGENT_WALLET_PASSWORD": "${AGENT_WALLET_PASSWORD}" }
```

**自动创建（本地开发）**。省略上述密码配置项。在尚无钱包时调用 `tl_wallet_create`，服务会生成随机密码，明文保存到 `~/.agent-wallet/runtime_secrets.json` 以便重启后复用。将文件权限限制为仅所有者可读写（`chmod 600`），并保护备份。

下面是更完整的 Nile 配置。其中的路由地址是 SunSwap 官方的 Nile Router（[V2](https://docs.sun.io/protocols/sunswap-v2/reference/contract/)、[V3](https://docs.sun.io/protocols/sunswap-v3/reference/contract/)）；请勿把主网路由地址填进 Nile 配置。`tl_chain_swap`（V2）会把报价 API 最优路径中的代币路径交给 V2 路由执行，路径包含非 V2 池子时会失败（例如 Nile 上的 TRX→USDT）。Shasta 的 URL 会使用主网默认值，因此 Shasta 上无法兑换：

```json
{
  "mcpServers": {
    "tronlink": {
      "command": "node",
      "args": ["dist/index.js"],
      "cwd": ".",
      "env": {
        "TRONLINK_EXTENSION_PATH": "/path/to/tronlink-extension/dist",
        "TL_MODE": "prod",
        "TL_HEADLESS": "false",
        "TL_TRONGRID_URL": "https://nile.trongrid.io",
        "TL_SUNSWAP_ROUTER": "TYMjxCXfqLpMWW1QToP6hbcjpion7EE25p",
        "TL_SUNSWAP_V3_ROUTER": "TFkswj6rUfK3cQtFGzungCkNXxD2UCpEVD",
        "TL_MULTISIG_BASE_URL": "https://apinile.walletadapter.org",
        "TL_MULTISIG_SECRET_ID": "TEST",
        "TL_MULTISIG_SECRET_KEY": "TESTTESTTEST",
        "TL_MULTISIG_CHANNEL": "test",
        "TL_GASFREE_BASE_URL": "https://open-test.gasfree.io/nile/",
        "TL_GASFREE_API_KEY": "your_gasfree_api_key",
        "TL_GASFREE_API_SECRET": "your_gasfree_api_secret"
      }
    }
  }
}
```

如果你只需要直接 API 工具，不需要浏览器自动化，也可以保留同样的结构，只去掉 Playwright 相关字段：

```json
{
  "mcpServers": {
    "tronlink": {
      "command": "node",
      "args": ["dist/index.js"],
      "cwd": ".",
      "env": {
        "TL_TRONGRID_URL": "https://nile.trongrid.io",
        "TL_SUNSWAP_ROUTER": "TYMjxCXfqLpMWW1QToP6hbcjpion7EE25p",
        "TL_SUNSWAP_V3_ROUTER": "TFkswj6rUfK3cQtFGzungCkNXxD2UCpEVD",
        "TL_MULTISIG_BASE_URL": "https://apinile.walletadapter.org",
        "TL_MULTISIG_SECRET_ID": "TEST",
        "TL_MULTISIG_SECRET_KEY": "TESTTESTTEST",
        "TL_MULTISIG_CHANNEL": "test",
        "TL_GASFREE_BASE_URL": "https://open-test.gasfree.io/nile/",
        "TL_GASFREE_API_KEY": "your_gasfree_api_key",
        "TL_GASFREE_API_SECRET": "your_gasfree_api_secret"
      }
    }
  }
}
```

**2. Claude Desktop**

编辑 `~/Library/Application Support/Claude/claude_desktop_config.json`。

**3. Claude Code 全局设置**

编辑 `~/.claude/settings.json` 或 `.claude/settings.json`。

**4. 任意 MCP 客户端**

支持 stdio 传输协议——兼容任何符合 MCP 标准的客户端。

---

## 项目结构

```text
mcp-server-tronlink/
├── src/
│   ├── index.ts                    # 服务入口、配置、能力注册
│   ├── wallet.ts                   # 统一钱包入口（agent-wallet、加密钱包、引导创建）
│   ├── wallet-tools.ts             # 钱包管理工具（list / create / set_active）
│   ├── session-manager.ts          # 浏览器生命周期（TronLinkSessionManager）
│   ├── capabilities/
│   │   ├── on-chain.ts             # 14 个链上操作（TronGrid）
│   │   ├── multisig.ts             # 5 个多签操作（REST + WS）
│   │   ├── gasfree.ts              # 3 个免 Gas 转账操作
│   │   ├── build.ts                # 扩展 webpack 构建
│   │   ├── state-snapshot.ts       # UI 状态提取
│   │   └── tron-crypto.ts          # 地址派生、签名、Base58
│   └── flows/
│       ├── index.ts                # 流程注册（24 个配方）
│       ├── switch-network.ts       # 网络切换流程
│       ├── transfer-trx.ts         # 转账流程
│       ├── multisig.ts             # 6 个多签流程
│       ├── onchain.ts              # 11 个链上流程
│       └── gasfree.ts              # 3 个免 Gas 流程
├── dist/                           # 编译输出
├── .mcp.json                       # MCP 配置
├── .env.example                    # 环境变量参考
├── package.json
├── tsconfig.json
└── README.md
```

---

## 依赖项

依赖范围取自 `mcp-server-tronlink@0.1.1` 的 `package.json`。升级钱包、MCP 或密码学库 major 版本时务必重新核对。

| 包名 | 版本 | 用途 |
|------|------|------|
| `@noble/curves` | ^2.0.1 | secp256k1 ECDSA 签名 |
| `@noble/hashes` | ^2.0.1 | Keccak-256、SHA256 |
| `@tronlink/tronlink-mcp-core` | ^0.1.0 | 核心 MCP 服务框架 |
| `playwright` | ^1.49.0 | 浏览器自动化 |
| `@bankofai/agent-wallet` | ^2.3.0 | 加密本地钱包管理（`local_secure`）。允许安装 2.3.0 至 3.0.0 之前的兼容版本。用 `npm ls @bankofai/agent-wallet` 查看实际安装版本。 |
| `ws` | ^8.18.0 | WebSocket（多签监控） |

---

## 工具契约与副作用

**工具结果与错误。** 服务端使用 Core 0.1.0 时，先检查 Core 响应中的 `ok`。失败时，根据 `error.code` 在 [Core 错误码表](tronlink-mcp-core.zh.md#error-codes) 中查找重试条件。错误响应包含 `error.message`，也可能包含 `error.details`。对于结果未知的写操作，先核对交易状态，再决定是否重试。

**输入 schema 与校验。** 对运行中的服务调用 `tools/list`，获取每个工具的 `inputSchema`。MCP Server 0.1.1 分发工具调用时会跳过 Core 的 Zod 校验，客户端应在转发前校验参数，包括批处理中的每一步。

**副作用分级。** 调用前先分类；对结果未知的写操作绝不自动重试。

| 副作用 | 示例 |
| --- | --- |
| **只读**（Network Read） | `tl_chain_get_account`、`tl_chain_get_tx`、`tl_gasfree_get_account`、`tl_wallet_list`、屏幕/状态读取 |
| **远程写**（签名 / 改变远程状态） | `tl_chain_send`、`tl_chain_stake`、`tl_chain_swap` / `tl_chain_swap_v3`（`action=execute`）、`tl_multisig_submit_tx`、转账、资源代理 |

- **预检查。** 部分交易工具会检查余额、资源或模拟结果。宿主应在转发调用前校验参数，并执行写入权限规则。
- **人工确认（HITL）：** 写操作工具使用加密的本地 `agent-wallet` 签名；浏览器模式下由用户在 TronLink UI 审批。生产环境应将每个「远程写」工具视为需要确认。
- **重试：** 只读工具可安全重试；「远程写」工具除非证明幂等，否则不得自动重试。

<a id="selected-tool-schemas-inline-mirror"></a>

### 精选工具 schema（文档侧镜像）

下表摘录了部分工具的输入参数。对实际安装的服务调用 `tools/list`，从各工具的 `inputSchema` 读取参数说明和默认值。以下示例使用 JSON Schema Draft 7。

> 文档 CI 按已发布的 Core 0.1.0 校验下方示例的字段名和必填标记，另有定时任务检查上游 `main` 是否发生变化。实际可用的 schema 以运行中服务的 `tools/list` 响应为准。

#### `tl_chain_send` —— **Remote Write**

```json
{
  "type": "object",
  "required": ["to", "amount"],
  "properties": {
    "to":               { "type": "string", "description": "收款方 TRON 地址（T 开头、34 字符）" },
    "amount":           { "type": "string", "description": "金额（如 TRX 用 \"1.5\"，代币用字符串数量）" },
    "token_type":       { "type": "string", "enum": ["TRX", "TRC10", "TRC20"], "description": "默认: TRX" },
    "token_id":         { "type": "string", "description": "TRC10 token ID（token_type=TRC10 时必填）" },
    "contract_address": { "type": "string", "description": "TRC20 合约地址（token_type=TRC20 时必填）" },
    "memo":             { "type": "string", "description": "可选交易备注" }
  }
}
```

#### `tl_chain_swap_v3` —— **Remote Write**（`action=execute` 时）

Core 0.1.0 的运行时 schema 对单位的说明有误。`amount` 应传输入代币最小单位的整数字符串。例如，输入 TRX 时，`"1000000"` 表示 1000000 sun，即 1 TRX。`fee_tier` 使用百万分率（ppm），500、3000、10000 分别对应 0.05%、0.3%、1%。

在 `@tronlink/mcp-server-tronlink@0.1.1` 中，`estimate` 返回最优路由的报价并回显 `fee_tier`。`execute` 重新获取最优路由报价，并根据该报价的输出金额和 `slippage` 计算交易的最小输出量（`minOut`）。两种报价请求均未传入 `fee_tier`。调用 V3 合约时才使用指定费率，默认值为 `3000`。即使报价刚刚更新，只要实际成交池的输出低于 `minOut`，兑换仍可能回退。

报价请求必须显式传入 `action: "estimate"`。用户确认写入后，才可转发 `action: "execute"`。调用服务前，客户端应拒绝缺少 `action` 或值不在枚举范围内的请求。

`execute` 返回 `success: true` 表示节点已接受广播，`expected_out` 仍是报价金额。用 `tx_id` 在同一网络上调用 `tl_chain_get_tx`，确认交易已入块且合约执行成功后，再报告兑换成功。

```json
{
  "type": "object",
  "required": ["action", "from_token", "to_token", "amount"],
  "properties": {
    "action":           { "type": "string", "enum": ["estimate", "execute"], "description": "estimate = 仅报价（Network Read）；execute = 签名 + 广播（Remote Write）" },
    "from_token":       { "type": "string", "description": "源代币地址，或 'TRX' 表示原生 TRX" },
    "to_token":         { "type": "string", "description": "目标代币地址，或 'TRX'" },
    "amount":           { "type": "string" },
    "fee_tier":         { "type": "number" },
    "slippage":         { "type": "number", "description": "滑点容忍度，单位为百分比（默认 0.5）" },
    "sqrt_price_limit": { "type": "string", "description": "可选 partial-fill 价格上限（进阶）" }
  }
}
```

#### `tl_chain_stake` —— **Remote Write**

```json
{
  "type": "object",
  "required": ["action", "amount_trx"],
  "properties": {
    "action":     { "type": "string", "enum": ["freeze", "unfreeze"], "description": "freeze 锁定 TRX 换资源；unfreeze 开始 14 天解冻倒计时" },
    "amount_trx": { "type": "number", "description": "冻结 / 解冻的 TRX 数量" },
    "resource":   { "type": "string", "enum": ["BANDWIDTH", "ENERGY"], "description": "资源类型（默认 BANDWIDTH）" }
  }
}
```

#### `tl_multisig_submit_tx` —— **Remote Write**

```json
{
  "type": "object",
  "required": ["address", "transaction"],
  "properties": {
    "address":           { "type": "string", "description": "提交此交易的签名方地址" },
    "function_selector": { "type": "string", "description": "如 'transfer(address,uint256)'（可选）" },
    "expire_time":       { "type": "number", "description": "过期时间戳，毫秒（默认: 当前时间 + 24h）" },
    "transaction":       { "type": "object", "description": "已签名交易 { raw_data, signature[] }；contract 条目可携带 Permission_id" }
  }
}
```

完整 `transaction` 结构（raw_data → contract[] → parameter 等）见 [`tronlink-mcp-core` `schemas.ts`](https://github.com/TronLink/tronlink-mcp-core/blob/main/src/mcp-server/schemas.ts)——过长不在此处镜像。

#### `tl_gasfree_send` —— **Remote Write**

```json
{
  "type": "object",
  "required": ["to", "amount", "contract_address"],
  "properties": {
    "to":               { "type": "string", "description": "收款 TRON 地址" },
    "amount":           { "type": "string", "description": "代币数量（代币单位，如 '10.5'）" },
    "contract_address": { "type": "string", "description": "TRC20 代币合约地址" }
  }
}
```

#### `tl_chain_get_account` —— **Network Read**

```json
{
  "type": "object",
  "properties": {
    "address": { "type": "string", "description": "查询的 TRON 地址（默认：当前配置钱包）" }
  }
}
```

#### `tl_evaluate` —— **High-risk / Destructive**（仅 Playwright 模式）

```json
{
  "type": "object",
  "required": ["script"],
  "properties": {
    "script":  { "type": "string", "description": "在受控浏览器页面上下文中执行的 JS 表达式；返回值会被序列化。" },
    "timeout": { "type": "number", "description": "超时毫秒数（默认 30000）" }
  }
}
```

提醒：`tl_evaluate` 在受控 Playwright 浏览器中执行任意 JS。严格不需要时请从 MCP host 白名单中禁用（见下方“安全模型”）。

---

## 安全模型

| 方面 | 实现方式 |
|------|----------|
| 密钥存储 | 由 `@bankofai/agent-wallet` 负责本地加密存储（`local_secure`） |
| 密钥暴露 | 不向 stderr 记录任何密钥信息 |
| 签名方式 | 通过加密的 `agent-wallet` 本地交易签名——不支持明文私钥 |
| 预检查 | 具体检查随工具而异。宿主应在转发调用前校验请求。 |
| Git 安全 | 配置文件在 `.gitignore` 中防止意外提交 |
| 默认网络 | Nile 测试网，安全默认值 |

### 安全边界

| 边界 | 保证 | Agent / 运维方义务 |
|---|---|---|
| **Prompt 注入** | 工具输入按原始值作为调用参数使用，server 不会把工具输入拼接进任何向 LLM 二次提交的 prompt。**但**从链上或第三方 API 拿回来的字符串（账户备注、合约 revert 原因、交易 note 等）**可能含攻击者控制内容**，必须视为不可信。 | 不要让 agent 基于 read 工具返回的 prose 自动路由到 Remote Write。分支必须基于结构化字段（`txId`、`error.code`）。 |
| **出站 host 白名单（SSRF）** | server 只向 3 个配置端点发起 HTTPS——`TL_TRONGRID_URL`（TronGrid；SunSwap 路由合约也通过它的 `triggersmartcontract` 接口调用）、`TL_MULTISIG_BASE_URL`、`TL_GASFREE_BASE_URL`——以及内置的 SunSwap 报价 API（主网 `rot.endjgfsv.link`，Nile `tnrouter.endjgfsv.link`，不可配置）。工具不接收会被原样请求的用户 URL。 | 生产环境把这些 env 钉死到已知 host，并把报价 API host 加入出站白名单；禁止 LLM 输入回填任何 `*_BASE_URL`。 |
| **API key 处理（token passthrough）** | `TL_TRONGRID_API_KEY`、`TL_MULTISIG_SECRET_KEY`、`TL_GASFREE_API_SECRET` 仅在启动时从 env 读取，仅用于出站；**不**会出现在任何工具响应、错误 `details` 或 Knowledge Store 记录中。server 不接受 MCP 客户端传入的 Authorization header 并转发到上游。 | 审计 MCP host 配置对 env 的捕获（部分 host 会落日志）；secret 放进 host 的 secret manager，不要写进会提交 git 的 `.mcp.json`。 |
| **浏览器 JS 执行** | `tl_evaluate` 会在受控 Playwright 浏览器上下文中执行任意 JS。这是 **High-risk / Destructive** 原语——可读 DOM、点击隐藏元素、外泄状态、绕过 UI 上的 HITL。 | 严格不需要时，从 MCP host 的工具白名单中禁用 `tl_evaluate`。绝不要把它暴露给远程/多用户 MCP 部署。 |
| **HITL 绕过** | Direct-API 工具（`tl_chain_send`、`tl_chain_swap_v3` 等）使用本地加密 `agent-wallet` 签名并直接广播，**不**经过 TronLink 浏览器审批。`agent-wallet` 密码是唯一屏障。 | 把 `AGENT_WALLET_PASSWORD` 保管在 agent 不可达处。生产环境涉及资金转移的工具，优先用 `mcp-tronlink-signer`（浏览器审批），而非 Direct-API。 |
| **Confused deputy** | 工具以本地 `agent-wallet` 身份执行，不是调用用户的身份；无逐次调用授权 scope。 | 一个 MCP session = 一个钱包身份，不要把多个终端用户复用到同一 server。 |
| **传输** | 仅 stdio，server 不监听网络端口。 | 包成对外 HTTP 之前必须重新引入认证与限流。 |

#### 兑换安全（`tl_chain_swap` / `tl_chain_swap_v3`）

兑换属于 **远程写**，且对接公开 DEX 路由器，因此暴露在 **价格滑点** 与 **三明治攻击 / MEV** 之下：在报价和执行之间池子价格变动时，实际成交可能比报价更差。

- **显式设置 `slippage`。** 与用户确认滑点百分比。MCP Server 0.1.1 为 `tl_chain_swap_v3` 计算 `minOut` 所用的最优路由报价，可能与实际成交的 V3 池报价不同。
- **执行前获取最新报价。** V3 兑换应核对实际成交池的代币对、输入金额和费率档位对应的报价。无法核实该池报价，或它与最优路由报价的差异超出用户容忍范围时，先暂停兑换。
- **核对 router。** 请将 `TL_SUNSWAP_ROUTER` / `TL_SUNSWAP_V3_ROUTER` 设置为 SunSwap 官方合约地址中对应网络的 Router（见环境变量）；过期或错误的 router 会把资金路由到非预期目标。
- **核对 TRC-20 授权。** MCP Server 0.1.1 执行 V3 兑换时，如果已有额度不足，会先向路由合约提交一笔独立的最大额度授权交易。应将这笔授权一并交给用户确认。后续兑换失败时，已生效的授权仍然存在。遇到兑换失败或结果未知时，检查钱包对该路由合约的当前授权额度。
- **不可自动重试。** swap 失败或结果未知都属于远程写——先在链上确认再决定是否重发（`TL_CHAIN_SWAP_FAILED` 不可重试）。

#### 多签凭证管理（`TL_MULTISIG_SECRET_ID` / `TL_MULTISIG_SECRET_KEY`）

这是多签服务的 HMAC-SHA256 API 凭证（不是链上私钥），但它们授权交易提交——必须按 secret 对待。

- **按环境隔离。** Mainnet 与测试网必须使用不同凭证，按项目 / 渠道（`TL_MULTISIG_CHANNEL`）分别申请。**绝不**在测试或预发 MCP host 中复用 Mainnet 凭证。
- **存储。** 放进 host 的 secret manager / env，不要写进会提交 git 的 `.mcp.json`（参见上面的 token passthrough 边界）。
- **轮换。** 周期性轮换 `TL_MULTISIG_SECRET_KEY`；如果 host 或日志可能记录过，立刻轮换。server 在启动时读取凭证，所以本侧轮换 = **更新 env + 重启 server**；凭证本身的颁发 / 撤销在多签服务控制台完成。
- **撤销。** 一旦怀疑泄漏，先在服务侧吊销该凭证，再轮换到新值后再开始下一次签名会话——曝光的凭证可让攻击者直接向多签队列提交交易。
- **最小权限。** 每条凭证只授予所需的 channel / project；不要在多个无关 agent 间共享同一凭证。

#### 禁用 `tl_evaluate`

如果工作流无需在浏览器中执行 JavaScript，请在 MCP 宿主中禁止调用 `tl_evaluate`。使用 Core 0.1.0 时，也应禁用 `tl_run_steps`，除非宿主会对批处理及嵌套批处理中的每个工具调用执行同样的限制。

在 Claude Code 中，将以下规则加入项目的 `.claude/settings.json` 或用户的 `~/.claude/settings.json`。如果 MCP 服务名与 `tronlink` 不同，请替换为实际名称。[Claude Code 的 MCP 权限说明](https://code.claude.com/docs/en/permissions#mcp)

```json
{
  "permissions": {
    "deny": ["mcp__tronlink__tl_evaluate", "mcp__tronlink__tl_run_steps"]
  }
}
```

自定义 MCP 客户端应过滤交给模型的工具列表，并在转发调用前执行禁止规则。服务端的原始 `tools/list` 响应仍会列出已注册的工具。

重新加载宿主后，确认规则已生效。如果宿主提供模型可见的工具列表，也应检查该列表。Claude Code 可通过 `/permissions` 查看当前规则。测试调用拦截时，请使用注册了同名空操作工具的测试服务，确认宿主在转发前拒绝调用。合约部署工具 `tl_seed_contract` 和 `tl_seed_contracts` 可用相同方式验证。

### 钱包密钥存储

Direct-API 路径使用 `@bankofai/agent-wallet` 管理的本地加密钱包签名。解锁这把钱包有两条路径，请按目的明确选择。

**手动创建（生产推荐）。** 离线创建钱包，将 `AGENT_WALLET_PASSWORD` 放进 MCP host 的 secret manager，再启动 server。此路径从运行环境读取提供的密码。

**自动创建（仅适合本地开发）。** 启动时若无钱包且 agent 调用了 `tl_wallet_create`，server 将：

1. 生成随机密码。
2. **将密码以明文写入 `~/.agent-wallet/runtime_secrets.json`**，以便重启后能复用同一钱包。
3. 在 `~/.agent-wallet/` 创建加密的 `main` 钱包（可用 `AGENT_WALLET_DIR` 覆盖目录）。

| 方面 | 行为 |
|---|---|
| **文件** | `~/.agent-wallet/runtime_secrets.json`（含密码的明文 JSON） |
| **建议权限** | 0.1.1 新建文件时指定权限 `0600`。启动后请核对实际权限。 |
| **Git 隔离** | `~/.agent-wallet/` 默认在任何仓库之外。若把 `AGENT_WALLET_DIR` 指到仓库内部，必须显式加 `.gitignore`。 |
| **Knowledge Store 脱敏边界** | Knowledge Store 自动脱敏 `password`、`mnemonic`、`private_key`、`seed` 等字段；**不**读取或处理 `runtime_secrets.json`。该文件与 Knowledge Store 互相独立。 |
| **日志 / stderr** | 自动生成的密码不会落日志；文件路径可能出现在启动输出中。 |
| **备份** | 仅备份 `~/.agent-wallet/` 而不保护 `runtime_secrets.json`，等于让"加密落盘"形同虚设。两者必须一并加密备份，或仅备份加密钱包并在恢复时手工重置密码。 |

**生产建议。**

- 优先手动创建。`AGENT_WALLET_PASSWORD` 来自 host 的 secret manager（如 vault）。
- 必须用自动创建时（如临时 CI），把 `AGENT_WALLET_DIR` 指到任务结束即销毁的 tmpfs。
- 涉及真实资金的工具，生产环境优先选 `mcp-tronlink-signer`（浏览器审批、不落盘密码），避免 Direct-API。

**配置手动创建和宿主权限。**

1. **server 启动前**离线创建钱包：

    ```bash
    agent-wallet start local_secure --generate --wallet-id main
    # 此处输入的密码请单独保管——它是唯一的副本
    ```

2. 使用 Claude Code 时，通过凭据管理器将密码导出到客户端启动环境，并在服务配置中引用变量：

    ```jsonc
    // .mcp.json — secret 来自 host env，而不是这个文件本身
    {
      "mcpServers": {
        "tronlink": {
          "command": "node",
          "args": ["dist/index.js"],
          "env": { "AGENT_WALLET_PASSWORD": "${AGENT_WALLET_PASSWORD}" }
        }
      }
    }
    ```

3. 按上述禁用 `tl_evaluate` 的方式，在 MCP 宿主中禁止调用 `tl_wallet_create`。在 Claude Code 中，如果服务名是 `tronlink`，将 `mcp__tronlink__tl_wallet_create` 加入 `permissions.deny`。

4. 重新加载宿主后，对 `tl_wallet_create` 执行相同的权限检查。开放写入操作前，用 `tl_wallet_list` 核对手动创建的钱包地址，并确认它是当前活跃钱包。

---

## 典型使用场景

1. **钱包操作** — 列出钱包、自动创建、切换当前钱包
2. **DApp 测试** — 启动浏览器、连接钱包、签署交易、验证状态
3. **链上交易** — 直接 API 兑换、质押、无需浏览器的代币转账
4. **多签工作流** — 设置权限、提交/监控交易
5. **免 Gas 操作** — 无需 TRX 余额即可完成 TRC20 转账
6. **基础设施测试** — 合约部署、固件管理、Mock 服务

---

## 快速开始

```bash
# 1. 构建
npm install && npm run build

# 2. 配置（Nile 测试网示例）
export TL_TRONGRID_URL="https://nile.trongrid.io"

# 3. 如果本地还没有钱包，二选一：
# 自动创建（本地开发）：在 MCP 会话里调用 tl_wallet_create
# 手动创建（生产推荐）：本地执行
# agent-wallet start local_secure --generate --wallet-id main
# 通过凭据管理器设置 Claude Code 启动环境中的 AGENT_WALLET_PASSWORD，并按上述手动创建配置引用该变量

# 4. 配合 Claude Code 使用
# 配置好 .mcp.json 后自然语言使用：
# "查看我的 TRX 余额"
# "给 TAddress... 转 10 个 TRX"
# "在 SunSwap V3 上用 100 TRX 兑换 USDT"
```

## 版本与许可证

- **包：** [`@tronlink/mcp-server-tronlink` v0.1.1 (npm)](https://www.npmjs.com/package/@tronlink/mcp-server-tronlink/v/0.1.1)
- **许可证：** MIT —— `SPDX-License-Identifier: MIT`
- **变更记录 / 发布：** [https://github.com/TronLink/mcp-server-tronlink/releases](https://github.com/TronLink/mcp-server-tronlink/releases) —— 截至当前尚无 GitHub tag 发布；1.0 之前通过 `package.json` 版本号迭代。打 tag 之前请直接看 commit 历史。

### 兼容性与迁移策略

- **语义化版本。** 1.0 之前：**minor** 升级（0.x → 0.y）允许破坏性变更；**patch** 升级（0.1.x → 0.1.y）不变更工具名、输入 schema 或 `error.code` 值。1.0 之后：标准 semver，仅 major 允许破坏。
- **稳定契约**（patch 不会动）：
    - 工具名（`tl_chain_send`、`tl_chain_swap_v3`、`tl_multisig_*`、`tl_gasfree_*`、`tl_evaluate` 等）
    - `error.code` 枚举（SSOT：[TronLink MCP Core 错误码](tronlink-mcp-core.md#error-codes)）
    - 必需环境变量名（`TL_TRONGRID_URL`、`TL_MULTISIG_SECRET_KEY`、`AGENT_WALLET_PASSWORD` 等）
- **不稳定契约**（随时可能变化）：
    - `message` 自然语言文本、日志行格式、stderr 输出
    - 内部 Knowledge Store key（消费者不应解析）
    - 预检查的错误 detail 文本（分支用 `code`，别用 `details.reason`）
- **弃用检查。** [@tronlink/mcp-server-tronlink 0.1.1](https://www.npmjs.com/package/@tronlink/mcp-server-tronlink/v/0.1.1) 的已注册工具没有弃用标记。升级前请查阅目标版本的发布说明，并用 `tools/list` 比对依赖的工具名称和输入字段。
- **升级后校验。** 记录已安装的 Server 和 Core 版本，通过 `tools/list` 核对依赖的工具名和 `inputSchema`，再验证客户端能处理只读工具的 `ok: true` 和 `ok: false` 两种响应。
