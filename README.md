# 登录页面 - shadcn/ui

这是一个使用 Next.js 和 shadcn/ui 构建的现代登录页面。

## 功能特点

- ✨ 使用 shadcn/ui 组件库
- 🎨 Tailwind CSS 样式
- 🌓 支持深色模式
- 📱 响应式设计
- ⚡ Next.js 14 App Router

## 快速开始

1. 安装依赖:
```bash
npm install
```

2. 运行开发服务器:
```bash
npm run dev
```

3. 在浏览器中打开 [http://localhost:3000](http://localhost:3000)

## 技术栈

- **框架**: Next.js 14
- **UI 组件**: shadcn/ui
- **样式**: Tailwind CSS
- **类型**: TypeScript
- **图标**: Lucide React

## 项目结构

```
.
├── app/                # Next.js app 目录
│   ├── globals.css    # 全局样式
│   ├── layout.tsx     # 根布局
│   └── page.tsx       # 首页（登录页）
├── components/        # React 组件
│   ├── ui/           # shadcn/ui 组件
│   └── login-form.tsx # 登录表单组件
└── lib/              # 工具函数
    └── utils.ts      # 通用工具
```

## 组件

### LoginForm

登录表单组件包含:
- 邮箱输入框（带图标）
- 密码输入框（带图标）
- 忘记密码链接
- 登录按钮（带加载状态）
- 注册链接

## 自定义

### 修改主题颜色

编辑 `app/globals.css` 中的 CSS 变量来自定义主题颜色。

### 添加更多 shadcn/ui 组件

访问 [shadcn/ui](https://ui.shadcn.com/) 查看更多可用组件。
