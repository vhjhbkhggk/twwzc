# MeizhiLink Hub

MeizhiLink Hub 是一个面向技术内容聚合与外部资源导航的开源项目，旨在为开发者、技术研究人员以及内容运营团队提供一套高效、可定制的外链资源管理与展示方案。项目定位为轻量级技术资源汇总站，通过结构化的数据组织与简洁的页面渲染逻辑，帮助用户快速建立自己的技术导航门户，解决信息分散、链接失效、维护成本高等常见问题。适用于个人知识库搭建、团队技术文档索引、以及垂直领域资源收录等场景。

## 功能概览

- **多级分类导航体系**：支持无限层级的分类目录，用户可根据技术领域、使用频率或业务场景灵活组织外链资源。

- **链接状态自动检测**：内置链接可达性检查模块，定期对收录的 URL 进行可用性验证，自动标记异常链接并生成报告。

- **全文本模糊搜索**：基于倒排索引实现的高效搜索功能，支持对链接标题、描述、标签及分类路径进行快速检索。

- **访问统计与热度排序**：记录每个外链的点击次数与最近访问时间，支持按热度、新增时间、字母序等多种排序策略。

- **响应式模板引擎**：提供三套预设的前端展示模板（默认、极简、卡片），同时支持自定义 HTML 模板注入，适配桌面与移动端。

- **数据导入导出**：支持 JSON、YAML、CSV 三种格式的批量导入导出，便于与其他工具链（如浏览器书签、Notion 数据库）进行数据同步。

- **标签系统与关联推荐**：每个链接可绑定多个标签，系统基于标签共现关系自动生成相关资源推荐列表。

- **用户权限分级**：内置管理员、编辑者、访客三级权限体系，支持多用户协同维护资源列表，操作日志完整可追溯。

## 应用场景

**技术团队内部文档中心**：研发团队可使用 MeizhiLink Hub 搭建内部技术文档导航页，集中存放 API 参考文档、设计规范、CI/CD 流水线地址、代码仓库链接等，减少新成员上手时的信息查找时间。

**个人开发者的知识素材库**：独立开发者或技术博主可将日常积累的博客文章、开源项目、在线工具、学习视频链接按主题分类存放，配合全文搜索功能快速检索过往收藏的资源。

**高校实验室或研究组资源站**：科研人员可借助本系统整理领域内的顶会网址、数据集下载页、开源代码库、预印本服务器等外链，并开放给课题组内部或公开访问。

**技术社区的内容聚合页**：技术论坛或问答社区运营方可使用本系统作为外部优质内容的补充入口，例如收录官方文档、知名技术博客、标准化组织官网等，提升社区内容生态的丰富度。

## 快速开始

```bash
# 克隆项目仓库
git clone https://github.com/meizhilink/meizhilink-hub.git

# 进入项目目录
cd meizhilink-hub

# 安装依赖（使用 npm）
npm install

# 或使用 yarn
yarn install

# 启动开发服务器（默认监听端口 3000）
npm run dev

# 生产环境构建
npm run build

# 生产环境启动
npm start
```

访问 `http://localhost:3000` 即可进入系统初始化页面，首次运行将引导创建管理员账户并导入示例数据。

## 安装要求

| 依赖项 | 必需版本 | 说明 |
|--------|----------|------|
| Node.js | >= 18.0.0 | 运行时环境，建议使用 LTS 版本 |
| npm | >= 9.0.0 或 yarn >= 1.22.0 | 包管理器，二者选其一即可 |
| SQLite3 | 内置集成 | 默认使用嵌入式数据库，无需额外安装；生产环境可切换至 PostgreSQL |
| Redis | >= 6.0（可选） | 用于会话缓存与访问计数，不配置则降级为内存存储 |
| Nginx | >= 1.20（生产推荐） | 反向代理与静态资源缓存，非强制但建议用于高并发场景 |
| Git | >= 2.30.0 | 用于版本管理与后续热更新拉取 |
| PM2 | >= 5.0（生产推荐） | 进程守护工具，保持服务持续运行 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 入门指南 | `/docs/getting-started.md` | 如何快速部署并完成初始配置？数据导入导出的具体步骤是什么？ |
| 架构设计 | `/docs/architecture.md` | 系统的整体技术选型与模块划分是怎样的？数据流向如何设计？ |
| 模板开发 | `/docs/template-customization.md` | 如何创建自定义前端模板？模板变量与渲染逻辑的规范是什么？ |
| 运维手册 | `/docs/operations.md` | 如何进行日志查看、数据备份、性能调优与异常恢复？ |
| API 参考 | `/docs/api-reference.md` | 所有后端接口的请求参数、响应格式与鉴权要求详情 |
| 贡献规范 | `/docs/contributing.md` | 代码提交规范、分支策略、测试要求与 PR 审核流程 |

## 资源列表

分类：资源导航站点

meizhilianqianzhan.asia

meizhiliansaicheng.asia

meizhiliansheshoubang.asia

meizhiliantuijian.asia

meizhilianzhibo.asia

meizhilianzhugongbang.asia

## 项目结构

```
meizhilink-hub/
├── src/                           # 核心源代码目录
│   ├── server/                    # 服务端逻辑（Express 应用）
│   │   ├── controllers/           # 路由控制器，处理请求与响应
│   │   ├── models/                # 数据模型层（SQLite / PostgreSQL 适配）
│   │   ├── services/              # 业务服务层（链接检测、统计、搜索等）
│   │   └── middleware/            # 中间件（鉴权、日志、跨域、速率限制）
│   ├── client/                    # 前端静态资源
│   │   ├── templates/             # 内置模板文件（默认/极简/卡片）
│   │   ├── assets/                # CSS、JavaScript、图片等静态文件
│   │   └── components/            # 可复用的前端组件（导航栏、搜索框、列表项）
│   └── shared/                    # 前后端共享代码（常量、类型定义、工具函数）
├── config/                        # 配置文件目录
│   ├── default.yaml               # 默认配置（端口、数据库、缓存策略）
│   ├── production.yaml            # 生产环境覆盖配置
│   └── development.yaml           # 开发环境覆盖配置
├── data/                          # 数据存储目录
│   ├── database.sqlite            # SQLite 数据库文件（默认）
│   └── backups/                   # 定时备份生成的存档文件
├── scripts/                       # 辅助脚本
│   ├── init-db.js                 # 初始化数据库表结构与默认分类
│   ├── check-links.js             # 手动触发全量链接检测
│   └── migrate-v2.js              # 版本升级迁移脚本
├── logs/                          # 日志文件目录（按日期切割）
│   ├── access.log                 # HTTP 访问日志
│   └── error.log                  # 错误与异常日志
├── tests/                         # 单元测试与集成测试
│   ├── unit/                      # 服务层与模型层的单元测试
│   └── integration/               # API 接口端到端测试
├── docs/                          # 完整项目文档（见上方文档导航）
├── .env.example                   # 环境变量示例文件
├── docker-compose.yml             # Docker Compose 编排文件（含 Redis 与 PostgreSQL）
├── Dockerfile                     # 生产环境 Docker 镜像构建文件
├── package.json                   # npm 项目清单与依赖声明
├── README.md                      # 本文件
└── LICENSE                        # MIT 许可证文本
```

## 贡献指南

1. **议题与讨论**：在提交任何代码之前，请先在 GitHub Issues 中查找或新建一个议题，描述您希望修复的问题或新增的功能，等待维护者确认方向可行性。

2. **分支策略**：请从 `main` 分支创建您的个人特性分支，命名格式为 `feature/简短描述` 或 `fix/问题编号`。禁止直接向 `main` 分支提交。

3. **代码规范**：JavaScript/TypeScript 代码需遵循 ESLint 配置（项目根目录提供 `.eslintrc.js`），提交前请运行 `npm run lint` 确保无风格错误。所有新功能需附带对应的单元测试。

4. **提交信息格式**：使用约定式提交规范，格式为 `<type>(<scope>): <subject>`，其中 type 包括 feat、fix、docs、style、refactor、perf、test、chore 等。示例：`feat(search): add fuzzy matching for link titles`。

5. **Pull Request 流程**：PR 描述中需关联对应的 Issue 编号，并通过所有 CI 检查（包括构建、测试、代码覆盖率）。至少一名维护者 Approve 后方可合并。合并后请及时清理已失效的特性分支。

## 常见问题

**Q：系统启动后提示数据库连接失败，如何排查？**

A：首先检查 `config/development.yaml` 或环境变量中的数据库路径是否正确。若使用 SQLite，请确认 `data/` 目录存在且具有写入权限。若使用 PostgreSQL，请检查连接字符串、用户名、密码及网络连通性。日志文件中会记录具体的错误堆栈，可定位到具体原因。常见原因是端口占用或路径权限不足。

**Q：如何批量导入现有的浏览器书签或第三方数据？**

A：系统支持 JSON、YAML 和 CSV 格式的导入。您可以从浏览器导出书签为 HTML 文件，然后使用第三方工具或项目 `scripts/` 目录下提供的转换脚本将 HTML 转换为标准 JSON 格式。具体转换模板请参考 `docs/data-import.md` 中的字段映射说明。导入命令为 `npm run import -- --file=./path/to/data.json --format=json`。

**Q：生产环境下如何确保链接状态检测不影响主服务性能？**

A：链接检测模块默认设计为异步后台任务，通过 Redis 队列或系统任务调度器（如 cron）触发，不阻塞主请求线程。建议在生产环境中将检测频率设置为每日凌晨低峰期执行，并配置超时时间（默认 5 秒）和重试机制（最多 3 次）。您也可以在 `config/production.yaml` 中调整 `linkChecker.concurrency` 参数控制并发检测数量，避免对目标服务器造成压力。

## 许可证

MIT License

Copyright (c) 2026 MeizhiLink Hub Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

> 外链数量: 6 | 生成时间: 2026-06-25 01:31:18
