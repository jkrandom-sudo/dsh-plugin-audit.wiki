# 静态审计：plugin_audit 工具

安装后，会话中会出现 `plugin_audit` 工具。指向任意插件的**源码目录**（不是带 `node_modules` 的安装产物），返回一张权限画像卡。

## 调用方式

会话里直接说：

```
用 plugin_audit 审计 ~/some-third-party-plugin 这个插件
```

或让模型直接调用：

```json
{ "path": "/absolute/path/to/plugin", "format": "markdown" }
```

| 参数 | 说明 |
|---|---|
| `path`（必填） | 插件源码目录（相对路径会被解析为绝对路径） |
| `format` | `markdown`（默认，权限卡）或 `json`（结构化报告全文，适合程序化处理） |

工具返回 `{ markdown, risk, filesScanned, findingsCount, writesPerformed }`；`format: 'json'` 时 `markdown` 字段是完整 `AuditReport` 的 JSON 串。

## 风险分级

| 等级 | 含义 |
|---|---|
| `INFO` | 未发现敏感能力 |
| `NOTICE` | 存在提升的能力（fs 写、子进程、网络、patch 等），扫一眼列表 |
| `REVIEW` | 触及凭证路径/敏感环境变量/动态执行/补丁覆写，装之前建议人工审查 |

整体风险 = 所有发现中的最高等级。报告末尾始终注明：*静态启发式审计，是供人审查的证据，不是裁决。*

## 能力覆盖面

- **文件系统**：`fs`/`node:fs`/`fs/promises` 的读写方法（含 `rm`/`mkdir`/`cp`/`symlink` 等异步变体）——按**绑定名**匹配调用点：命名导入别名（`readFileSync as rfs`）、namespace 导入、require 解构（`{ execSync: run }`）都能追到；`import type` 行被整行跳过；
- **子进程**：`child_process` 的 `exec`/`execFile`/`spawn`/`fork` 及同步变体；
- **网络**：`http`/`https`/`http2`（限定名调用，`map.get(` 不会误报）、`net`/`tls`/`dgram`、全局 `fetch`/`WebSocket`、常见 HTTP 库（axios/got/undici/node-fetch/ws/ky/ssh2 等）的 import / export-from / 动态 import；URL 字面量逐个提取主机（剥离 userinfo、IPv6 括号、尾部点，小写化）；
- **环境变量**：`process.env.X` 与 `process.env['X']`；名字疑似凭证（`TOKEN|KEY|SECRET|PASSW|CREDENTIAL|AUTH|COOKIE|SESSION`）的额外进入 `sensitiveEnvVars`——它是 `envVars` 的**子集**；
- **凭证路径**：`.ssh`/`.aws`/`.gnupg`/`.git-credentials`/`.netrc`/`.npmrc`/`id_rsa`/`id_ed25519`/keychain/`.docker/config.json`；
- **动态执行**：`eval`/`new Function`/`vm` 模块（含 `new Script(...)` 解构用法）；
- **manifest**：`package.json` 的 name/version/依赖声明（dependencies + peerDependencies）、缺失/损坏/无入口的提示；`cordis.patch.yml` 的 insert/override/delete 行计数（只数**顶格行**，嵌套 config 列表不误计），override/delete 触发 REVIEW。

报告里的 Markdown 卡片对所有插值文本做了转义（`|`、反引号、换行），被审计插件的名字或源码内容无法注入表格结构。

## 只读契约

扫描器**按契约只读**：唯一的文件系统操作是对目标目录的 stat/open/read。每份报告携带 `writesPerformed: false` 标记，另有一个可选的 invariant 伴随插件（`dsh-plugin-audit/invariant`）在运行时强制该标记——任何 `plugin_audit` 结果丢失标记，宿主让会话立即失败。

> invariant 伴随插件**有意不**接入随包的 `cordis.patch.yml`：官方 profile 不提供 `invariants` 服务，挂起的行会阻断启动。提供该服务的 profile 可自行添加：
> `{ id: dsh-plugin-audit-invariant, name: 'dsh-plugin-audit/invariant' }`

## 扫描上限

- 最多 400 个文件 / 单文件最多读取 256 KB；
- 目录深度最多 12 层；
- 跳过 `node_modules`、`.git`、`lib`、`dist`、`build`、`out`、`coverage`、`.pnpm-store`；
- 不可读的文件/目录跳过并在报告中计数（`skippedUnreadable`），不会导致整个审计失败；
- 触顶时报告标注 `truncated` 并在卡片摘要中追加说明；
- **只发布构建产物的包**（扫到 0 个源文件）强制得到 NOTICE 和一条说明发现，不会给出"干净"假象。
