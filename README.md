# 诗词赏析全栈应用

一个完整的诗词赏析Web应用，包含现代化的前端界面和功能完善的后端API。

## 🎯 项目特色

- **🎨 现代化UI**: 基于Vue 3的响应式设计
- **🚀 高性能API**: Express.js + 异步处理
- **🔒 安全可靠**: 完整的验证和错误处理
- **📊 实时监控**: 健康检查和系统状态
- **📱 移动友好**: 完全响应式设计

## 📁 项目结构

```
study/
├── vue-project/          # 前端Vue应用
│   ├── src/
│   │   ├── components/   # Vue组件
│   │   ├── services/     # API服务
│   │   ├── config/       # 配置管理
│   │   └── utils/        # 工具函数
│   └── package.json
│
├── server/               # 后端Node.js应用
│   ├── src/
│   │   ├── models/       # 数据模型
│   │   ├── controllers/  # 业务逻辑
│   │   ├── routes/       # API路由
│   │   └── middleware/   # 中间件
│   └── package.json
│
└── README.md
```

## 🛠️ 技术栈

### 前端技术
- **框架**: Vue 3 + Composition API
- **构建工具**: Vite
- **样式**: CSS3 + 响应式设计
- **状态管理**: Pinia (可选)
- **路由**: Vue Router
- **HTTP客户端**: Axios

### 后端技术
- **运行时**: Node.js (ES Modules)
- **框架**: Express.js
- **验证**: Joi
- **安全**: Helmet, CORS, Rate Limiting
- **日志**: Winston
- **监控**: 健康检查端点

## 🚀 快速开始

### 1. 启动后端服务器

```bash
cd server
npm install
npm run dev
```

后端服务将在 http://localhost:3000 启动

### 2. 启动前端应用

```bash
cd vue-project
npm install
npm run serve
```

前端应用将在 http://localhost:8080 启动

### 3. 访问应用

- 前端界面: http://localhost:8080
- 后端API文档: http://localhost:3000/api/health

## 📚 功能特性

### 前端功能
- ✅ 诗词列表展示
- ✅ 诗词搜索和筛选
- ✅ 响应式布局
- ✅ 现代化UI组件
- ✅ 错误边界处理

### 后端功能
- ✅ RESTful API设计
- ✅ 完整的CRUD操作
- ✅ 请求验证和错误处理
- ✅ 安全中间件
- ✅ 性能监控
- ✅ 结构化日志

### API特性
- **诗词管理**: 完整的增删改查操作
- **用户系统**: 注册、登录、收藏管理
- **搜索功能**: 关键词搜索和高级筛选
- **分页支持**: 大数据集的分页处理
- **数据统计**: 热门诗词和推荐算法

## 🔧 开发指南

### 环境要求
- Node.js >= 16.0.0
- npm >= 7.0.0
- 现代浏览器 (Chrome 90+, Firefox 88+, Safari 14+)

### 开发命令

```bash
# 后端开发
cd server
npm run dev        # 开发模式
npm start         # 生产模式
npm test          # 运行测试
npm run lint      # 代码检查

# 前端开发  
cd vue-project
npm run serve     # 开发服务器
npm run build     # 生产构建
npm run preview   # 预览构建
```

### 代码规范
- 使用ESLint进行代码检查
- 遵循JavaScript标准风格
- 使用Prettier进行代码格式化
- 提交前运行测试和lint检查

## 📊 API文档

### 基础信息
- **API根路径**: `http://localhost:3000/api`
- **版本**: v1
- **数据格式**: JSON

### 主要端点

#### 诗词相关
- `GET /api/v1/poetry` - 获取诗词列表
- `GET /api/v1/poetry/:id` - 获取诗词详情  
- `GET /api/v1/poetry/search` - 搜索诗词
- `POST /api/v1/poetry` - 创建诗词
- `PUT /api/v1/poetry/:id` - 更新诗词
- `DELETE /api/v1/poetry/:id` - 删除诗词

#### 用户相关
- `POST /api/v1/user/register` - 用户注册
- `POST /api/v1/user/login` - 用户登录
- `GET /api/v1/user/:userId` - 用户信息
- `PUT /api/v1/user/:userId` - 更新信息

#### 系统监控
- `GET /api/health` - 健康检查
- `GET /api/health/detailed` - 详细状态
- `GET /api/health/readiness` - 就绪检查

## 🛡️ 安全特性

### 后端安全
- ✅ Helmet安全头设置
- ✅ CORS跨域配置
- ✅ 请求速率限制
- ✅ 输入验证和清理
- ✅ 错误信息脱敏
- ✅ SQL注入防护

### 前端安全
- ✅ XSS防护
- ✅ CSRF令牌
- ✅ 内容安全策略
- ✅ HTTPS强制
- ✅ 安全头设置

## 📈 性能优化

### 后端优化
- 响应压缩 (gzip)
- 静态资源缓存
- 数据库查询优化
- 内存使用监控
- 请求/响应日志

### 前端优化
- 代码分割和懒加载
- 图片优化和懒加载
- CSS/JS压缩
- 浏览器缓存策略
- 性能监控

## 🔮 扩展计划

### 短期目标
- [ ] 用户认证系统
- [ ] 诗词收藏功能
- [ ] 评论和评分系统
- [ ] 管理员后台

### 长期目标
- [ ] 数据库集成 (PostgreSQL)
- [ ] 全文搜索 (Elasticsearch)
- [ ] 实时聊天功能
- [ ] 移动端App
- [ ] 数据分析面板

## 🤝 贡献指南

1. Fork本项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建Pull Request

## 📄 许可证

本项目采用MIT许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## 🙏 致谢

感谢所有为这个项目做出贡献的开发者！

---

**开发团队** © 2024 诗词赏析项目组