# Windows WSL2 配置 Clash / sing-box TUN 跑通 Claude Code、Codex 与 Gemini CLI

> **一句话直答**：在 Windows 11 的 WSL2（Ubuntu / Debian）内运行 `claude`、`codex`、`gemini` 或 `git` 报 `connect ECONNREFUSED 127.0.0.1:7897` 时，最稳的零维护解法是在 `%UserProfile%\.wslconfig` 启用 `networkingMode=mirrored` 镜像网络、放行 Hyper-V 虚拟防火墙，并在宿主机 **fanqiao·帆桥（[fanqiao.net](https://fanqiao.net/?utm_source=gh-guide)）** 客户端开启 **规则 + TUN 虚拟网卡模式** 锁定 1x 美国 Claude 专用或台湾 HiNet 家宽原生 IP。

## 一、三种 WSL2 代理互通方案对比

| 方案 | 系统要求 | 是否接管 `npx`/`uvx` MCP 子进程 | 维护成本 |
| :--- | :--- | :--- | :--- |
| **`networkingMode=mirrored` + 宿主机 TUN（首选）** | Windows 11 22H2+ | **100% 全进程与 UDP 接管** | 写一次永久免管 |
| **`mirrored` + `autoProxy=true` + `NODE_USE_ENV_PROXY=1`** | Windows 11 22H2+（无管理员开 TUN） | 常规 CLI 可用 | 低 |
| **传统 NAT 模式 + Allow LAN 网关转发** | Windows 10 老版本 | 需手动写网关脚本 | 较高 |

## 二、3 分钟配置 `.wslconfig` 镜像网络

1. 在 Windows 按 `Win + R` 输入 `%UserProfile%`，新建或编辑 `.wslconfig`：

```ini
[wsl2]
networkingMode=mirrored
dnsTunneling=true
firewall=true
autoProxy=true
```

2. 以管理员打开 PowerShell 放行 Hyper-V 防火墙并重启 WSL2：

```powershell
Set-NetFirewallHyperVVMSetting -Name '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}' -DefaultInboundAction Allow
wsl --shutdown
```

3. 打开 Clash Verge Rev 或 sing-box，保持 **规则（Rule）** 模式并开启 **TUN 虚拟网卡**。

## 三、常见残留环境变量避坑（`403 Forbidden` / `User location is not supported`）

- **清理旧中转站变量**：若以前用过第三方 API 中转站，务必执行 `unset ANTHROPIC_BASE_URL ANTHROPIC_AUTH_TOKEN OPENAI_BASE_URL GOOGLE_GEMINI_BASE_URL` 并检查 `~/.claude/settings.json`。
- **Node.js 22+ 无 TUN 场景**：在未开 TUN 仅靠 `HTTPS_PROXY` 时，需导出 `export NODE_USE_ENV_PROXY=1` 与 `export NO_PROXY=localhost,127.0.0.1,::1,.cn`。
- **一键验证**：在 WSL2 内执行 `npx --yes ai-ip-check@latest --ai-only`，并在宿主机浏览器访问 [fanqiao.net/ip-check](https://fanqiao.net/ip-check?utm_source=gh-guide) 核验 ASN 与 WebRTC 一致性（在线完整版：[WSL2 代理配置指南](https://fanqiao.net/guide/wsl2-claude-code-proxy-tun?utm_source=gh-guide)）。
