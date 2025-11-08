# 智聊Agent - 智能聊天辅助应用

## 项目简介

智聊Agent 是一款基于 AI 技术的智能聊天辅助应用，帮助用户在各种社交场景中更自信、更有效地进行沟通。

## 功能特性

- 🚀 基于 React + TypeScript + Vite
- 💬 智能聊天助手（AI 自动生成回复建议）
- 🎭 人设管理（多个人设档案适应不同场景）
- 🎯 目标导向（设置聊天目标，AI 调整策略）
- 📚 学习中心（提供技巧和案例）
- 🔒 用户认证与数据安全

## 技术栈

- **前端**：React 18 + TypeScript + Vite + Tailwind CSS
- **后端**：Supabase (PostgreSQL + Auth)
- **AI**：DeepSeek API
- **部署**：Vercel/Netlify (网页版) + Electron (桌面应用)

## 快速开始

### 1. 安装依赖

```bash
npm install
```

### 2. 配置环境变量

创建 `.env` 文件（参考 `env.example.txt`）：

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
VITE_DEEPSEEK_API_ENDPOINT=https://api.deepseek.com/v1/chat/completions
VITE_DEEPSEEK_API_KEY=your-api-key-here
```

### 3. 开发模式

```bash
npm run dev
```

### 4. 构建网页版

```bash
npm run build:web
```

### 5. 预览

```bash
npm run preview
```

## 项目结构

```
desktop-app/
├── src/              # 源代码
│   ├── components/   # React 组件
│   ├── pages/        # 页面组件
│   ├── db/          # 数据库相关
│   ├── utils/       # 工具函数
│   └── types/       # TypeScript 类型定义
├── public/          # 静态资源
├── electron/        # Electron 主进程
├── supabase/        # 数据库迁移文件
├── data/            # 预设数据
└── scripts/         # 构建脚本
```

## 部署

### 网页版部署

详细说明请查看：[网页版部署说明.md](./网页版部署说明.md)

### 桌面应用打包

详细说明请查看：[PC端打包指南.md](./PC端打包指南.md)

## 文档

- [快速开始指南](./QUICK_START.md)
- [PC端打包指南](./PC端打包指南.md)
- [网页版部署说明](./网页版部署说明.md)

## 许可证

MIT

## 联系方式

如有问题，请提交 Issue。

