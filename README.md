# Vue项目脚手架

## 项目概述
这是一个基于Vue 3的现代化前端项目脚手架，使用Vue CLI创建，集成了开发、构建、代码检查等完整的工作流。

## 项目结构
```
study/
├── vue-project/          # Vue项目主目录
│   ├── public/           # 静态资源目录
│   ├── src/              # 源代码目录
│   │   ├── components/   # Vue组件目录
│   │   ├── assets/       # 资源文件目录
│   │   ├── App.vue       # 根组件
│   │   └── main.js       # 应用入口文件
│   ├── package.json      # 项目配置和依赖
│   └── vue.config.js     # Vue CLI配置
└── README.md             # 项目说明文档
```

## 功能特性
- ✅ Vue 3 + Composition API
- ✅ Babel转译支持
- ✅ ESLint代码规范检查
- ✅ 热重载开发环境
- ✅ 生产环境构建优化

## 快速开始

### 环境要求
- Node.js 14.0+
- npm 6.0+

### 安装依赖
```bash
cd vue-project
npm install
```

### 启动开发服务器
```bash
npm run serve
```
开发服务器将运行在 http://localhost:8080/

### 构建生产版本
```bash
npm run build
```

### 代码检查
```bash
npm run lint
```

## 项目配置

### Vue CLI配置 (vue.config.js)
项目使用Vue CLI进行构建配置，支持自定义webpack配置。

### Babel配置 (babel.config.js)
使用@babel/preset-env进行ES6+语法转译。

### ESLint配置
遵循Vue官方推荐的代码规范，确保代码质量。

## 开发指南

### 添加新组件
1. 在 `src/components/` 目录下创建新的Vue组件
2. 在需要使用的组件中导入并注册

### 资源管理
- 图片等静态资源放在 `src/assets/` 目录
- 公共静态资源放在 `public/` 目录

### 样式规范
- 使用scoped样式避免样式污染
- 遵循Vue官方样式指南

## 部署说明

### 开发环境
- 使用 `npm run serve` 启动开发服务器
- 支持热重载，修改代码自动刷新

### 生产环境
- 使用 `npm run build` 构建优化版本
- 生成的文件在 `dist/` 目录
- 可部署到任何静态文件服务器

## 故障排除

### 常见问题
1. **端口占用**: 如果8080端口被占用，Vue CLI会自动选择其他端口
2. **依赖安装失败**: 尝试删除node_modules后重新安装
3. **构建失败**: 检查代码语法错误和ESLint警告

### 调试技巧
- 使用Vue DevTools浏览器插件进行调试
- 查看浏览器控制台错误信息
- 检查网络请求状态

## 更新日志

### v1.0.0 (2025-10-14)
- 初始版本发布
- Vue 3项目脚手架创建
- 基础开发环境配置完成

## 技术支持
如有问题，请参考：
- [Vue官方文档](https://vuejs.org/)
- [Vue CLI文档](https://cli.vuejs.org/)
- [项目GitHub仓库]()

---
*最后更新: 2025-10-14*