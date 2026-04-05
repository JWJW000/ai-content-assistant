# AI内容助手 - Chrome守护进程

## 功能

- 🔄 **后台守护进程** - 在后台静默运行，不影响正常工作
- 🤖 **自动发布** - 接收服务器指令，自动控制 Chrome 发布内容
- 📊 **状态监控** - 实时向服务器报告状态

## 下载

点击 **Releases** 下载最新版本：
- **chrome-daemon.exe** - 命令行版本（控制台窗口）
- **chrome-agent.exe** - 一键启动版本（自动打开网页）

## 使用方法

### 方式一：守护进程模式（推荐用于自动发布）

1. 下载并运行 `chrome-daemon.exe`
2. 程序会在后台运行，显示如下界面：
   ```
   ╔═══════════════════════════════════════╗
   ║  AI内容助手 - Chrome守护进程          ║
   ╚═══════════════════════════════════════╝
   ```
3. 保持窗口打开，Agent 会在后台监听服务器指令
4. 当你在 Web 端点击「Agent发布」时，Agent 会自动控制 Chrome 完成发布

### 方式二：手动发布模式

1. 运行 `chrome-agent.exe`
2. 自动打开 Chrome 浏览器
3. 在网页端操作，完成发布

## 自动发布流程

```
Web管理后台 → 点击"Agent发布" → 服务器发送指令 → Chrome Agent 接收 → 自动控制 Chrome 发布
```

## 系统要求

- Windows 10/11
- Google Chrome 浏览器

## 技术说明

- 使用 Chrome DevTools Protocol (CDP) 控制浏览器
- WebSocket 保持与 Chrome 的连接
- HTTP 轮询获取服务器指令
- 支持自动重连

---
Made with ❤️
