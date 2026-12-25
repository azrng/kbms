---
title: Codex 本地代理配置指南
lang: zh-CN
date: 2026-12-24
publish: true
author: azrng
isOriginal: true
category:
  - ai
tag:
  - Codex
  - 代理
---

# Codex 本地代理配置指南

本文记录一次已验证的 Codex 重连问题排查与代理配置方法，适用于 Windows 上使用 FlClash 等本地 HTTP 代理客户端的场景。

## 本机修改记录

本机发现 FlClashCore 正在监听 `127.0.0.1:7890`，但 Codex 运行环境和用户环境中均未配置代理变量。因此新建了用户级配置文件：

`%USERPROFILE%\.codex\.env`

文件内容如下：

```dotenv
# Local FlClash HTTP proxy used by Codex.
HTTP_PROXY=http://127.0.0.1:7890
HTTPS_PROXY=http://127.0.0.1:7890
NO_PROXY=localhost,127.0.0.1,::1
```

配置项说明：

| 配置项 | 用途 |
| --- | --- |
| `HTTP_PROXY` | 将 HTTP 请求转发到本地 HTTP 代理。 |
| `HTTPS_PROXY` | 将 HTTPS 请求通过代理的 CONNECT 隧道转发；这是 Codex 网络访问的关键项。 |
| `NO_PROXY` | 访问本机地址时不走代理，避免本地服务访问被错误转发。 |

## 在其他电脑上配置

不要直接假定代理端口也是 `7890`。请先启动代理客户端，再执行以下 PowerShell 命令查找常见本地代理端口：

```powershell
Get-NetTCPConnection -State Listen |
  Where-Object {
    $_.LocalAddress -in @('127.0.0.1', '::1') -and
    $_.LocalPort -in 1080, 7890, 7891, 7892, 8080, 10809, 10810, 10811
  } |
  Sort-Object LocalPort |
  Format-Table LocalAddress, LocalPort, OwningProcess -AutoSize
```

确认端口后，将下例中的 `7890` 替换为实际端口，在 `C:\Users\<你的用户名>\.codex\.env` 中写入：

```dotenv
HTTP_PROXY=http://127.0.0.1:7890
HTTPS_PROXY=http://127.0.0.1:7890
NO_PROXY=localhost,127.0.0.1,::1
```

若 `.codex` 目录不存在，可先创建：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex"
```

随后完全退出并重新启动 Codex，使新的环境配置进入新进程。

## 验证代理

将端口替换为实际值后运行：

```powershell
curl.exe --proxy http://127.0.0.1:7890 `
  --connect-timeout 8 --max-time 20 `
  --silent --show-error --output NUL `
  --write-out 'http_status=%{http_code}; proxy_used=%{proxy_used}; exit=%{exitcode}' `
  https://api.openai.com/v1/models
```

成功标准：命令退出码为 `0`，并且 `proxy_used=1`。未登录或未附带 API 凭据时，`http_status=401` 是正常结果，表示代理到 OpenAI 的网络链路已建立。

本机已验证结果：`http_status=401; proxy_used=1; exit=0`。

## 注意事项

- 代理客户端退出、切换配置或改动端口后，需同步更新 `.env` 中的端口。
- 本次没有修改 Windows 系统代理、WinHTTP 代理或 `~/.codex/config.toml`，避免影响其他应用和现有 Codex 提供商配置。
- OpenAI 官方文档将 `config.toml` 作为 Codex 的持久化配置，并将环境变量定位为运行时覆盖、自动化和诊断用途。官方稳定环境变量列表未专门列出 `HTTP_PROXY` / `HTTPS_PROXY`，因此不同启动方式是否自动加载 `.env` 取决于本机的 Codex 启动环境。若重启后仍反复重连，应检查该启动方式是否将 `.env` 注入进程环境，或在用户级环境变量中设置同名变量。

## 桌面端"正在重新连接 / request timed out"排查全记录

### 缘起：一个"WebSocket 失败"的判断

Codex 桌面端弹出"正在重新连接 4/5"+"request timed out"。网络上有流传的方案："Codex 卡在 WebSocket 握手，要在 `config.toml` 加一个 `openai_http` provider、设 `supports_websockets = false` 强制走 HTTPS Streaming。"照做之前，先核对了本机 `~/.codex/config.toml`——结论是**方案无效，方向错了**。本篇记录从证伪 WS 判断、到找到真因、再到修复的完整路径，供下次遇到同样弹窗时按图索骥。

### 第一步：证伪"WS 问题"——本机根本没在用 WebSocket

检查 `config.toml` 发现两处早已禁 WS：

- `[features]` 里有 `responses_websockets = false`（全局开关，比单个 provider 禁得更狠）；
- `[model_providers.custom]` 自己声明了 `supports_websockets = false`。

WS 已经关了还在"重连"，说明弹窗与 WS 无关。**桌面端重连覆盖层的文案和失败原因无关，WS 与 HTTPS 失败都长一样**，`request timed out` 才是真实错误。此时不要再去叠加"强制 HTTPS"的配置，应转向查请求为什么超时。

### 第二步：找到 request timed out 的真因——15721 没人监听

顺着"请求发到哪了"查：

```powershell
Select-String config.toml -Pattern 'model_provider|base_url'
```

发现模型请求的 `base_url = http://127.0.0.1:15721/v1`。探测该端口：

```powershell
netstat -ano | findstr 15721    # 无输出 = 没有任何进程监听
curl.exe -s -m 3 http://127.0.0.1:15721/v1/models
# curl exit 7 = 连接被拒绝
```

根因即：**流量目标是一个本地回环端口，而该端口的服务进程没启动**。请求发出去无人接收，持续超时，于是触发重连覆盖层。

### 第三步：搞清楚 15721 是谁、能不能绕过

看 `auth.json`：`auth_mode = "chatgpt"`、无 API key。这是 **Codex 桌面端注入的本地中间人服务**：

```
模型请求 → 15721（桌面端代理，持你的 ChatGPT 登录态签名）→ chatgpt.com 后端
```

`experimental_bearer_token = "PROXY_MANAGED"` 的含义就是"鉴权钥匙在那个本地服务手里，Codex 自身不带钥匙"。注入条目长这样（顶层 `model_provider` 键甚至可以不存在，运行时注入照样生效）：

```toml
[model_providers.custom]
name = "custom"
base_url = "http://127.0.0.1:15721/v1"
wire_api = "responses"
experimental_bearer_token = "PROXY_MANAGED"
supports_websockets = false
```

**能不能不访问 15721？** 没有单独的"绕过"选项，只能整体换路线（见下文处置方案）。另外注意：7890（Clash/FlClash）与 15721 是两类端口，**不可互换**——

| 端口 | 角色 | 协议 |
| --- | --- | --- |
| `7890` | 出网通道 | HTTP CONNECT 代理，不认识 OpenAI API，把 `base_url` 指向它会得到 400/404 |
| `15721` | OpenAI 兼容 API 服务端 | 直接 POST `/v1/responses` |

Codex 到 7890 有 ESTABLISHED 连接不代表模型请求走它；`NO_PROXY` 含 `127.0.0.1` 时回环地址还会绕过 7890。

### 修复：三条路线

| 路线 | 做法 | 备注 |
| --- | --- | --- |
| 修好注入服务（首选） | 完全退出并重启 Codex 桌面端；公司统装环境检查配套代理程序（如 `local_commandline_proxy`，其更新地址可在环境变量 `SSO_UPDATE_URL` 之类查到）是否随机启动 | 配置零改动 |
| 官方直连 | 备份后删除 `[model_providers.custom]` 整节及 `model_provider` 键；确保 `HTTPS_PROXY`/`HTTP_PROXY` 指向可用代理（直连 `chatgpt.com` 超时 `exit 28` 时代理必须有） | `setx` 只影响新进程，须完全重启桌面端 |
| 第三方中转 | `base_url` 改中转站 `https://xxx/v1` + 真实 `sk-` key | 与 ChatGPT 订阅无关，按量计费 |

走官方直连前，先测直连可行性：

```powershell
# 不走代理直连官方（预期：被墙则 000 / exit 28）
curl.exe -s -m 8 -o NUL -w "%{http_code}`n" --noproxy '*' https://chatgpt.com/backend-api/
# 经本地代理（预期：TLS 通即有 4xx，如 404/401）
curl.exe -s -m 8 -o NUL -w "%{http_code}`n" -x http://127.0.0.1:7890 https://api.openai.com/v1/models
```

401/404 均代表链路已通（缺凭据或路径不存在是预期结果），只有 `000` + 超时才代表链路断。

### 改完还报"正在重新连接"？按序核对可能原因

| 可能原因 | 判据 | 修复 |
| --- | --- | --- |
| 改动未进入进程 | 只新建对话没重启；`setx` 只影响新进程 | 杀进程完全退出 Codex 再启动 |
| 桌面端重新注入 custom provider | 重启后 `config.toml` 里 `15721` 又出现 | 属桌面端强管行为：要么启动其配套代理程序，要么弃用桌面端改用 CLI 版 `codex` |
| 代理程序换端口 | `base_url` 端口与实际监听不符（`lsof -Pan -p <pid> -i -a` 或 `Get-NetTCPConnection -OwningProcess <pid> -State Listen` 比对） | 同步改 `base_url`，或固定代理程序端口 |
| 代理客户端没开/换端口（官方直连路线） | 经代理 curl 失败、7890 无监听 | 启动客户端；端口探测命令见前文"在其他电脑上配置" |
| 旧版 Codex 不认 `responses_websockets` 开关 | 配置有该项仍尝试 WS | 升级 Codex 版本 |
| 真 WS 故障（未禁 WS 的机器） | 日志出现 websocket 握手错误 | 才轮到 `[features] responses_websockets = false` + provider 级 `supports_websockets = false` |

### 教训

- "正在重新连接 + request timed out" ≠ WebSocket 失败；先核对 WS 是否已禁，再查回环端口有没有人监听。
- 桌面端 + ChatGPT 登录态下 `base_url` 指向本地端口是正常设计，不是配置错误；删它等于换路线，需连带配好代理或 key。
- 配置与环境变量改动只对新进程生效，验证前必须完全退出并重开 Codex。

官方参考：[Codex 环境变量说明](https://learn.chatgpt.com/docs/config-file/environment-variables)、[Codex 高级配置说明](https://learn.chatgpt.com/docs/config-file/config-advanced)。
