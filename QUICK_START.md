# 快速开始指南

## 🚀 第一步：安装依赖

```bash
cd desktop-app
npm install
```

## ⚙️ 第二步：配置环境变量

1. 复制环境变量示例文件：
   ```bash
   copy env.example.txt .env
   ```
   或者在 Windows PowerShell 中：
   ```powershell
   Copy-Item env.example.txt .env
   ```

2. 编辑 `.env` 文件，填入您的 Supabase 配置：
   ```env
   VITE_SUPABASE_URL=https://your-project.supabase.co
   VITE_SUPABASE_ANON_KEY=your-anon-key-here
   ```

## 🏃 第三步：开发模式运行

```bash
npm run dev
```

这将同时启动：
- Vite 开发服务器（http://localhost:5173）
- Electron 桌面应用窗口

## 📦 第四步：打包成可执行文件

### Windows 平台

```bash
npm run build:win
```

打包完成后，在 `release` 目录中会生成：
- **安装程序**：`畅聊军师 Setup 1.0.0.exe`
- **免安装版**：`release/win-unpacked/畅聊军师.exe`

### 直接运行

找到 `release/win-unpacked` 目录，双击 `畅聊军师.exe` 即可运行！

## 🔧 常见问题

### Q: 开发模式启动失败？
A: 确保：
- 端口 5173 未被占用
- Node.js 版本 ≥ 20
- 已正确安装所有依赖

### Q: 无法连接到 Supabase？
A: 检查：
- `.env` 文件是否存在且配置正确
- Supabase 项目是否处于活动状态
- 网络连接是否正常

### Q: 打包失败？
A: 尝试：
- 删除 `node_modules` 和 `package-lock.json`，重新安装依赖
- 确保磁盘空间充足
- 检查是否有编译错误

## 📚 更多信息

详细文档请查看 `README.md`



