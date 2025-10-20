# 快速开始指南

## 环境要求

- Node.js >= 20
- npm

## 安装步骤

### 1. 安装依赖

```bash
npm install
```

### 2. 初始化数据库

```bash
npm run init-db
```

这会创建 SQLite 数据库并插入 5 个示例产品。

### 3. 运行测试

```bash
npm test
```

确保所有测试通过（应该看到 8 个测试全部通过 ✔）。

### 4. 启动服务器

```bash
npm start
```

服务器将在 http://localhost:3000 启动。

### 5. 访问应用

打开浏览器访问：http://localhost:3000

你应该能看到 5 个产品的列表展示。

## 开发模式

使用自动重启功能：

```bash
npm run dev
```

代码修改后服务器会自动重启。

## 验证安装

### 测试 API

```bash
# 健康检查
curl http://localhost:3000/api/health

# 获取所有产品
curl http://localhost:3000/api/products

# 获取单个产品
curl http://localhost:3000/api/products/1

# 按分类获取
curl http://localhost:3000/api/products/category/电子产品
```

### 测试前端

1. 打开 http://localhost:3000
2. 应该看到 5 个产品卡片
3. 点击任意产品会弹出提示（详情页功能待实现）

## 项目命令

| 命令 | 说明 |
|------|------|
| `npm install` | 安装依赖 |
| `npm start` | 启动生产服务器 |
| `npm run dev` | 启动开发服务器（自动重启）|
| `npm test` | 运行测试 |
| `npm run init-db` | 初始化/重置数据库 |

## 常见问题

### Q: 端口 3000 被占用怎么办？

设置环境变量指定其他端口：

```bash
PORT=3001 npm start
```

### Q: 数据库文件在哪里？

在项目根目录的 `products.db` 文件。

### Q: 如何重置数据库？

删除 `products.db` 文件，然后重新运行：

```bash
rm products.db
npm run init-db
```

### Q: 测试失败怎么办？

1. 确保数据库已初始化：`npm run init-db`
2. 查看错误信息定位问题
3. 确保没有其他服务器实例在运行

## 下一步

查看 [TRAINING_GUIDE.md](./TRAINING_GUIDE.md) 开始 Spec-Driven Development 练习！

