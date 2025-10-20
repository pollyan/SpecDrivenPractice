# Spec-Driven Development 培训练习指南

## 练习目标

通过使用 vibedev-specs MCP 工具，学习如何进行规格驱动开发（Spec-Driven Development），完成产品"点赞"功能的设计与实现。

## 练习需求

**用户故事**：
> 作为一个网站用户，我想要能够"点赞"我喜欢的产品，表达我的喜爱，并且更容易以后找到它们。

## 练习步骤

### 第 1 步：配置 vibedev-specs MCP

在 Cursor 中配置 MCP 服务器：

1. 打开 Cursor 设置
2. 找到 "MCP: 打开用户配置" 或 "MCP: Open User Configuration"
3. 添加以下配置：

```json
{
  "mcpServers": {
    "vibedev-specs": {
      "command": "npx",
      "args": ["vibedev-specs-mcp@0.1.4"]
    }
  }
}
```

### 第 2 步：使用 MCP 细化需求

与 vibedev-specs MCP 工具交互，细化需求规格：

**建议的对话流程**：

1. **描述需求背景**
   ```
   我正在开发一个产品列表应用，现有功能包括：
   - 浏览产品列表
   - 查看产品详情
   - 按分类筛选产品
   
   现在需要添加用户点赞产品的功能。
   ```

2. **提供用户故事**
   ```
   用户故事：作为一个网站用户，我想要能够"点赞"我喜欢的产品，
   表达我的喜爱，并且更容易以后找到它们。
   ```

3. **请求规格细化**
   ```
   请帮我细化这个需求的规格说明，包括：
   - 详细的功能需求
   - API 接口设计
   - 数据库设计
   - 测试用例
   ```

### 第 3 步：分析和完善规格

基于 MCP 工具的输出，思考并完善：

#### 数据库设计考虑点

- 需要创建什么表来存储点赞信息？
- 表结构应该包含哪些字段？
- 如何防止重复点赞？
- 如何查询某个用户点赞的所有产品？
- 如何查询某个产品被点赞的次数？

#### API 设计考虑点

- 需要哪些新的 API 端点？
  - 点赞产品
  - 取消点赞
  - 查询产品点赞状态
  - 查询用户点赞的产品列表
  - 查询产品点赞数

- 请求和响应的格式是什么？
- HTTP 方法应该用什么？（POST? DELETE? PUT?）
- 需要哪些参数？
- 错误处理怎么做？

#### 前端设计考虑点

- 点赞按钮应该显示在哪里？
- 如何显示点赞状态（已点赞 vs 未点赞）？
- 点赞数量如何展示？
- 如何实现"查看我点赞的产品"功能？
- 需要什么样的用户反馈？

### 第 4 步：编写测试用例（TDD）

遵循 TDD 原则，先编写测试：

1. **数据库模型测试**
   - 测试点赞记录的创建
   - 测试防止重复点赞
   - 测试取消点赞
   - 测试查询用户点赞列表

2. **API 端点测试**
   - 测试点赞 API
   - 测试取消点赞 API
   - 测试获取点赞状态 API
   - 测试获取点赞列表 API
   - 测试错误场景（如重复点赞、点赞不存在的产品等）

### 第 5 步：实现功能

按照规格说明和测试用例，实现功能：

1. **数据库层**
   - 创建点赞表
   - 实现点赞模型类

2. **API 层**
   - 实现点赞路由
   - 添加请求验证
   - 实现错误处理

3. **前端层**
   - 添加点赞按钮 UI
   - 实现点赞/取消点赞交互
   - 添加点赞数量显示
   - 实现"我的点赞"页面（可选）

### 第 6 步：验证和重构

1. 运行所有测试，确保通过
2. 手动测试功能
3. 代码审查和重构
4. 更新文档

## 现有项目结构

```
ProductList/
├── src/
│   ├── db/
│   │   ├── database.js      # 数据库连接
│   │   └── init.js          # 数据库初始化
│   ├── models/
│   │   └── product.js       # 产品模型
│   ├── routes/
│   │   └── products.js      # 产品路由
│   └── server.js            # Express 服务器
├── public/
│   ├── index.html           # 前端页面
│   ├── styles.css           # 样式
│   └── app.js               # 前端 JS
└── package.json
```

## 现有 API 端点

- `GET /api/products` - 获取所有产品
- `GET /api/products/:id` - 获取单个产品详情
- `GET /api/products/category/:category` - 按分类获取产品
- `GET /api/health` - 健康检查

## 技术要点

### 使用数据库

本项目使用 sql.js（SQLite），关键代码示例：

```javascript
import { getDatabase, saveDatabase } from '../db/database.js';

// 查询数据
const db = await getDatabase();
const result = db.exec('SELECT * FROM table WHERE id = ?', [id]);

// 插入数据
db.run('INSERT INTO table (field) VALUES (?)', [value]);
saveDatabase(); // 重要：修改后要保存
```

### 创建新的数据表

在 `src/db/init.js` 中添加表创建语句：

```javascript
db.run(`
  CREATE TABLE IF NOT EXISTS your_table (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    field1 TEXT NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
  )
`);
```

### 编写测试

使用 Node.js 内置测试框架：

```javascript
import { test, describe } from 'node:test';
import assert from 'node:assert';

describe('Feature', () => {
  test('should do something', async () => {
    // 测试代码
    assert.strictEqual(result, expected);
  });
});
```

## 评估标准

1. **规格完整性**（30%）
   - 需求分析是否全面？
   - API 设计是否合理？
   - 数据库设计是否恰当？

2. **测试驱动**（30%）
   - 是否先写测试再实现？
   - 测试覆盖是否充分？
   - 测试是否都能通过？

3. **代码质量**（20%）
   - 代码是否清晰易读？
   - 是否遵循现有架构？
   - 错误处理是否完善？

4. **功能完整性**（20%）
   - 功能是否完整实现？
   - 用户体验是否良好？
   - 是否有明显的bug？

## 进阶挑战（可选）

1. **用户认证**：添加简单的用户登录功能
2. **实时更新**：使用 WebSocket 实时同步点赞数
3. **推荐系统**：基于点赞数据推荐相似产品
4. **数据分析**：展示点赞趋势图表

## 注意事项

⚠️ **重要原则**：

1. **不要使用模拟数据**：所有功能必须使用真实的数据库数据
2. **遵循 TDD**：先写测试，再实现功能
3. **保持架构一致**：按照现有的项目结构组织代码
4. **完整实现**：不要用临时方案或简化版

## 获取帮助

如果遇到问题：

1. 查看现有代码了解实现模式
2. 运行 `npm test` 查看测试结果
3. 查看浏览器开发者工具的网络和控制台
4. 与 vibedev-specs MCP 工具交互获得建议

祝练习顺利！🚀

