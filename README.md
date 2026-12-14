# DevBox桌面工具箱

> 一个窗口，装下常用的桌面工具。本地优先、免费、无遥测。
> All your daily desktop tools in one window. Local-first, free, no telemetry.

**官网 / Download：** [https://huly-dev.top](https://huly-dev.top)

**Microsoft Store：** [https://apps.microsoft.com/detail/9N9QWDTGD7J0?hl=zh-cn&gl=CN&ocid=pdpshare](https://apps.microsoft.com/detail/9N9QWDTGD7J0?hl=zh-cn&gl=CN&ocid=pdpshare)

---

## 为什么做这个 / Why

电脑上装一堆小软件——取色器一个、截图工具一个、SSH 客户端一个、JSON 格式化开个网站……用到哪个翻半天窗口，还各自常驻后台。

DevBox桌面工具箱把这些琐碎需求收进同一个窗口：常驻托盘，按 <kbd>Alt+\`</kbd> 唤出，用完收回去。28 个工具按需取用，默认本地运行，文件和数据不上传。

Windows 10/11 可用，免费，无会员、无广告、无账号。

---

## 功能 / Features

### 常用工具
- **端口检测** — 监听端口、进程归属、强制结束占用
- **屏幕取色** — 全局吸管、放大镜、HEX / RGB / HSL 一键复制
- **截图** — 全屏 / 框选 / 窗口，自带箭头、文字、马赛克标注
- **本机网络** — 网卡、IP、网关、DNS、公网 IP
- **远程桌面** — 一键打开 mstsc
- **局域网快传** — 扫码手机电脑互传，不过云端
- **休息提醒** — 定时放松、全屏护眼、诗词与简报
- **全局搜索** — 基于 NTFS 索引的全盘秒搜，实时更新
- **文档转换** — Word / Excel / PDF 本地互转

### 开发常用
- **终端 + SFTP** — 本地 PowerShell / SSH 多标签、拖拽传文件
- **数据库** — MySQL / 达梦连接、对象浏览、SQL 查询与导出
- **Redis** — 单机 / 哨兵 / 集群，键浏览编辑、命令台
- **MQTT 控制台** — 订阅 Topic、收发消息、Payload 解码
- **时间戳转换、编码与哈希、JSON 工具、正则测试器**
- **二维码生成、文本比对、文件校验、ASN.1 解析**

### 高级功能（按需开启）
- 股票行情、自建 WebRTC 视频会议、手机浏览器远程控制本机、在线聊天室、AI 设置

### 其他
- 命令面板（<kbd>Ctrl+K</kbd>）、自定义快捷键、反馈入口、多标签工作区、四套主题

---

## AI 协作 / AI-assisted terminal & database

这是最值得说的一部分：AI 不是外挂聊天窗，而是绑在当前操作上下文上。

- **终端 AI**（本地 PowerShell / SSH）：绑定当前会话，用自然语言下指令，AI 在连着的服务器上执行命令并把结果回写终端。可 @ 引用 MCP 和本机 Agent。
- **数据库 AI**（MySQL / 达梦）：知道你连的是哪个库、有多少张表，用中文描述需求，AI 生成 SQL 查询并给出结果。只读连接自动拦下写语句。
- **安全边界**：每次工具调用默认弹窗确认，允许后才执行；开启「完全访问」后按事先授权直接跑。密钥可自带，敏感数据不出本机。

示例：

```text
你：查看磁盘占用最高的 5 个目录
AI：du -h --max-depth=1 / 2>/dev/null | sort -hr | head -5
[在当前会话执行这条命令？  允许 ✓]
AI：已执行，占用最高的是 /var/lib (18G)、/home (6.2G)…
```

---

## 下载 / Download

三个渠道功能一致，区别只在更新方式：

| 渠道 | 说明 | 地址 |
| --- | --- | --- |
| 官网安装包（推荐） | 当前用户模式安装，内置自动更新，更新最快 | [huly-dev.top](https://huly-dev.top/#download) |
| 绿色版 | 单文件 exe，解压即用，不写注册表 | [huly-dev.top](https://huly-dev.top/#download) |
| Microsoft Store | 商店自动更新，适合习惯商店管理的用户 | [打开商店](https://apps.microsoft.com/detail/9N9QWDTGD7J0?hl=zh-cn&gl=CN&ocid=pdpshare) |

若系统提示安全警告，请核对发布者为 Huly 后继续。

---

## 技术栈 / Tech stack

- **桌面端**：Tauri 2 + Vue 3 + Vite 7 + TypeScript，Rust 侧通过 Win32 FFI 实现系统级能力（取色、截图、全局快捷键、窗口管理）
- **终端**：xterm.js 多会话 / 多标签
- **编辑器**：CodeMirror 6（JSON / SQL 等）
- **全局搜索**：基于 NTFS USN 日志建索引，不是每次遍历磁盘
- **会议**：自建 WebRTC + 信令服务，浏览器免安装入会
- **更新**：Tauri 内置更新器（`@tauri-apps/plugin-updater`）
- **隐私**：无账号、无遥测 SDK；配置写在 `%APPDATA%\DevBox`，截图导出到 `Pictures\DevBox`

安装包约 6.5 MB，绿色版单文件约 16 MB。

---

## 反馈 / Feedback

建议和 Bug 欢迎通过 [项目 Issues](../../issues) 或官网反馈入口提交。官网：<https://huly-dev.top>
