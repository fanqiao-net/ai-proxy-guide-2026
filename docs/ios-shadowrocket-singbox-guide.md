# 2026 iPhone / iPad / Apple TV 客户端选型：Shadowrocket（小火箭）vs 免费 sing-box MT 实测指南

> 维护团队：fanqiao·帆桥（帆桥跨境，[fanqiao.net](https://fanqiao.net/?utm_source=gh-guide)）｜更新日期：2026-12-02｜许可协议：MIT / CC-BY-4.0

**核心结论（前 50 词直答）：** 苹果 iOS / iPadOS / tvOS 平台连接 **VLESS + XTLS-Vision + REALITY** 专线有两套主流官方方案：① **Shadowrocket（小火箭，App Store 一次性买断 `$2.99`）** 适合需要远程分流模块与直观延迟列表的日常主力用户；② **sing-box MT（外区 App Store 官方 `0 元` 免费）** 原生支持二进制 `.srs` 规则集毫秒级分流，适合不想买礼品卡或同时使用 Apple TV / macOS 的用户。

---

## 1. iOS / tvOS 四大主流客户端核心参数对照表

| 客户端名称 | 外区 App Store 价格 | VLESS REALITY / XHTTP 支持 | AI 固定出口与规则集格式 | 适用人群与优缺点 |
| :--- | :--- | :--- | :--- | :--- |
| **Shadowrocket（小火箭）** | `$2.99` 一次性买断（iPhone / iPad / Apple TV 通用） | 完整支持 REALITY + XHTTP SplitHTTP | `.conf` 远程模块（如 `fanqiao.net/shadowrocket.conf`） | 生态最成熟、界面直观；需外区余额或站内应急借号安装 |
| **sing-box MT（SFI / SFT）** | **`$0` 官方完全免费** | 原生内核级支持 REALITY + XHTTP | 原生 JSON + 预编译二进制 `.srs` 规则集 | 零买断成本、内存占用极低、iOS/macOS/tvOS 体验统一 |
| **Stash（Clash Meta 内核）** | `$3.99` 买断 | `v3.1.0+` 支持 VLESS REALITY | 兼容 Mihomo YAML 分流配置 | 适合习惯电脑端 Clash Verge 策略组逻辑的进阶用户 |
| **Quantumult X（圈 X）** | `$7.99` 买断 | **不支持 VLESS REALITY** | 自有分流片段 | 协议停更老旧，2026 年新配专线不建议新购 |

---

## 2. 没有海外信用卡怎么装客户端？（3 种合规安全路径）

1. **0 元免费方案（有美区 ID、不想充礼品卡）**：登录个人美区 Apple ID 后直接在 App Store 搜索安装 **`sing-box MT`**（开发者 *Metamerism LLC*，旧名 sing-box VT），打开 [fanqiao.net](https://fanqiao.net/guide/sing-box?utm_source=gh-guide) 一键导入订阅即可连接。
2. **5 分钟免绑卡自建美区 ID + 支付宝礼品卡买断**：在 `account.apple.com` 用干净邮箱 + 国内 `+86` 手机号注册美国区账号，首次下载免费 App 激活时付款方式选 `None`，账单地址填免税州（如俄勒冈州 `Portland, OR 97201`），随后在支付宝 PockytShop 购 `$3` 美区礼品卡买断 Shadowrocket（详见 [美区 Apple ID 免绑卡教程](https://fanqiao.net/guide/apple-id?utm_source=gh-guide) 与 [小火箭购买指南](https://fanqiao.net/guide/shadowrocket-buy?utm_source=gh-guide)）。
3. **2 分钟工作台防锁机应急借号**：注册登录 [fanqiao.net](https://fanqiao.net/?utm_source=gh-guide) 后，在用户工作台「概览 / 导入订阅」可按防锁机指引在桌面 **App Store 右上角头像** 内临时登录借用下载（**严禁在系统「设置 → 顶部 iCloud」登录任何他人账号**，遇安全提示点「其他选项 → 不升级」，装完即退）。

---

## 3. 导入后 3 秒验证分流与防泄漏

连接成功后，打开零登录在线检测工具 **[fanqiao.net/ip-check](https://fanqiao.net/ip-check?utm_source=gh-guide)**（或在电脑终端运行 `npx --yes ai-ip-check@latest`），确认：
- HTTP 出口已切换至非香港/非大陆地区（推荐 `AS3462` 台湾中华电信 HiNet 原生家宽或美国 `Claude 专用` 1x 节点）；
- 浏览器 WebRTC UDP 候选未漏出国内真实宽带 IP。
