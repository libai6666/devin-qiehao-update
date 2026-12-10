## 更新 (v2.4.6)

- 修复：Local Hands 识别官方新版独立 CLI 安装路径 `%LOCALAPPDATA%\devin\cli\bin\devin.exe`，不再要求手工补兼容硬链接
- 修复：CLI 探测不再把 Devin Desktop 主程序误认为 devin CLI，并补齐旧版 `%LOCALAPPDATA%\devin\bin\devin.exe` 入口

## 更新 (v2.4.5)

- 添加：官网原生桥接支持自动连接 Local Hands（免手动点 Approve）、本机权限模式选择，以及按账号一键完成官方 devin CLI OAuth 登录并在切号后自动复用/补登
- 添加：Local Hands 跨窗口与重载恢复——机器级共享桥接状态、扫描 owner 选举、连接进程 registry、最多 4 个会话并行连接，重载窗口后自动恢复后台监听
- 添加：模型目录改为读取官网服务端 `picker_copy`，支持 Fusion/Ultra/Normal/Lite、SWE-2.1 系列和 Gemini 4 Neon 等当前模型
- 添加：官方 devin CLI 代理配置自动跟随 Windows 系统代理或插件手动代理，关闭 VPN 时可自动直连
- 优化：Local Hands 扫描按最近活跃会话排序，创建较早但正在续接的会话不会再被挤出扫描窗口；面板明确区分「已连接」「监听中」「未监听新请求」
- 优化：`devin connect` 固定使用 Devin Desktop 内置官方 CLI 绝对路径，连接进程跨窗口/重载存活并输出可诊断日志
- 修复：会话详情和一键续接改用 ACP 事件分页，恢复读取其他账号/历史会话对话事件
- 修复：官网模型选择器格式变化导致模型刷新一直失败的问题
- 修复：PAT/网页 token 不能用于 `devin connect` 导致 Local Hands 连接失败的问题，改为官方 CLI session token

## 更新 (v2.3.5)

- 优化：移除已下线的提示词/技能库、云端直发、规则注入安装器、终端会话池和自动知识注入链路，仅保留切号、安全接续与本地 MCP 核心功能

## 更新 (v2.3.3)

- 添加：云端自更新升级为点击「立即更新」一键自动下载并安装 VSIX，带实时进度条、可取消操作与安装后一键重载窗口；严格校验 ZIP 文件头、大小与 SHA-256，校验通过才自动安装
- 优化：云端更新下载与清单检测同时兼容本地直连网络（自动切换 jsDelivr CDN 与国内 GitHub 加速镜像）以及代理网络（`vwdevin.proxy` / `http.proxy` / 环境变量 / Windows 系统代理，自动代理拒连时回退直连）
- 修复：更新清单 `raw.githubusercontent.com/.../refs/heads/main/...` 转换为 jsDelivr 地址时路径拼错导致回退失效的问题

## 更新 (v2.3.2)

- 添加：双模式安全接续桥接（`vwdevin.bridgeMode` 默认未选择），支持「官网原生桥接（免 cloudflared · Local Hands + 本机 MCP）」与「传统隧道桥接（Cloudflare / localhost.run）」二选一，支持互斥切换、一键启停与换号后一键续接
- 添加：Windows 系统代理自动识别与代理隧道支持（代理留空时自动跟随系统代理或本机直连）
- 优化：ACP 配置支持 `windsurf.acp.*` 与 `devin.acp.*` 双命名空间独立合并写入，适配新版 Devin Desktop
- 优化：更新插件图标，隐藏高级 GitHub 折叠卡并合并侧边栏视图消除底栏留白
- 修复：部分网络环境下邮箱直登 `windsurf.com` 偶发 `ETIMEDOUT` 连接超时的问题

## 更新 (v2.2.7)

- 添加：插件云端自更新——推送 `v*` tag 由 GitHub Actions 自动打包正式 vsix 并发布到公开分发仓 [devin-qiehao-update](https://github.com/libai6666/devin-qiehao-update)；IDE 启动/重载窗口后自动检测新版本并提示（仅提示，手动下载），面板顶部新增「检查更新」入口，命令面板可执行 `Devin\windsurf 云端切号: 检查更新`
- 添加：`vwdevin.updateAutoCheck` 配置项，可关闭启动自检

**完整更新日志:** [v2.4.6](https://github.com/libai6666/devin-qiehao/releases/tag/v2.4.6)
