xian's'shixiansshi# 诗词学习应用

这是一个前后端分离的诗词学习应用，包含Vue 3前端和Express后端API。

## 项目结构

```
study/
├── server/                 # 后端API服务器
│   ├── src/
│   │   ├── controllers/    # 控制器
│   │   ├── models/         # 数据模型
│   │   ├── routes/         # 路由定义
│   │   ├── middleware/     # 中间件
│   │   └── services/       # 服务层
│   └── package.json
├── vue-project/            # 前端Vue应用
│   ├── src/
│   │   ├── components/     # Vue组件
│   │   ├── services/       # API服务
│   │   ├── config/         # 配置管理
│   │   └── utils/          # 工具函数
│   └── package.json
└── start-dev.bat           # 开发环境启动脚本
```

## 快速开始

### 方法一：使用启动脚本（推荐）
双击运行 `start-dev.bat` 文件，自动启动前后端服务。

### 方法二：手动启动

1. **启动后端服务**
```bash
cd server
npm install
npm run dev
```

2. **启动前端服务**（新开终端）
```bash
cd vue-project
npm install
npm run serve
```

## 访问地址

- 前端应用: http://localhost:8080
- 后端API: http://localhost:3000/api
- 健康检查: http://localhost:3000/api/health

## API接口

### 用户相关
- `POST /api/v1/user/register` - 用户注册
- `POST /api/v1/user/login` - 用户登录
- `GET /api/v1/user/:userId` - 获取用户信息
- `PUT /api/v1/user/:userId` - 更新用户信息

### 诗词相关
- `GET /api/v1/poetry` - 获取诗词列表
- `GET /api/v1/poetry/:id` - 获取诗词详情
- `GET /api/v1/poetry/search` - 搜索诗词

### 收藏功能
- `GET /api/v1/user/:userId/favorites` - 获取收藏列表
- `POST /api/v1/user/:userId/favorites` - 添加收藏
- `DELETE /api/v1/user/:userId/favorites` - 移除收藏

## 技术栈

### 后端
- Node.js + Express
- Socket.io (WebSocket支持)
- JWT认证
- CORS跨域支持
- 安全中间件 (Helmet, Rate Limiting)

### 前端
- Vue 3 + Composition API
- Tailwind CSS (样式框架)
- 响应式API服务
- 错误处理和重试机制

## 环境配置

### 后端环境变量 (.env)
```env
PORT=3000
NODE_ENV=development
API_BASE_PATH=/api
CORS_ORIGIN=http://localhost:8080
JWT_SECRET=your-super-secret-jwt-key
```

### 前端环境变量 (.env)
```env
VUE_APP_API_BASE_URL=http://localhost:3000/api
VUE_APP_API_TIMEOUT=30000
VUE_APP_ENABLE_DEBUG=true
```

## 开发说明

1. **前后端连接**: 前端会自动尝试连接后端API，如果连接失败会使用模拟数据
2. **错误处理**: 应用包含完善的错误处理和用户提示
3. **响应式设计**: 支持移动端和桌面端访问
4. **性能优化**: 包含加载状态、错误重试等优化

## 故障排除

如果遇到连接问题：

1. 检查端口是否被占用
2. 确认后端服务已启动
3. 检查环境变量配置
4. 查看浏览器控制台错误信息

## 下一步计划

- [ ] 数据库集成 (MongoDB/PostgreSQL)
- [ ] 用户认证和授权
- [ ] 诗词数据导入
- [ ] 收藏功能实现
- [ ] 学习进度跟踪