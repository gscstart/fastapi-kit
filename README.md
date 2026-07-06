# fastapi-kit

> FastAPI 分层架构**脚手架 + 模块开发** Skill 套件，供 Claude Code / Agent 工具使用。
> 一键生成完整的 core/infra/utils/middlewares/modules 分层项目，并按规范新增业务模块。

## 这是什么

一个 Claude Code Plugin，内含两个 Skill：

| Skill | 用途 | 触发词 |
|-------|------|--------|
| `fastapi-scaffold` | 从零脚手架一个新 FastAPI 项目（10 个 Task 全流程） | 创建项目 / 初始化脚手架 / 新建 FastAPI 项目 |
| `fastapi-module` | 在已有项目内加模块/加功能/加接口（五件套 + 8 个进阶模式） | 新建模块 / 加接口 / 加字段 / 分页 / 鉴权 / SSE / 流式 / 上传 / 后台任务 / 版本管理 |

装上之后，在 Claude Code 里说"帮我建一个 FastAPI 项目"或"新建一个商品模块"，AI 就会按本套件的规范产出代码。

## 技术栈

FastAPI (async) · SQLAlchemy 2.0 + asyncmy · Alembic · Pydantic v2 · Loguru · Redis · MinIO · JWT + bcrypt · Docker Compose (MySQL 8.4 + Redis + MinIO)

## 安装

### 方式一：通过 Marketplace 安装（推荐）

把本仓库作为 marketplace 添加，再安装 plugin：

```bash
# 在 Claude Code 里执行
/plugin marketplace add https://github.com/gscstart/fastapi-kit
/plugin install fastapi-kit@fastapi-kit
```

安装后两个 Skill 自动可用。

### 方式二：本地路径安装（不发 GitHub 时）

克隆到本地，然后用本地路径添加 marketplace：

```bash
git clone <本仓库> ~/fastapi-kit
```

```
/plugin marketplace add ~/fastapi-kit
/plugin install fastapi-kit@fastapi-kit
```

### 方式三：手动放 skill 目录（最轻量，不装 plugin）

如果只想用单个 Skill，可直接把 `skills/` 下的子目录拷贝到 `~/.claude/skills/`：

```bash
cp -r skills/fastapi-scaffold ~/.claude/skills/
cp -r skills/fastapi-module ~/.claude/skills/
```

## 使用示例

### 1. 从零建项目

```
帮我用 fastapi-scaffold 建一个 FastAPI 项目，叫 my-shop
```

AI 会按 10 个 Task 生成完整分层结构：core / infra / utils / middlewares / modules/user / main.py / alembic / docker-compose。

### 2. 加一个业务模块

```
用 fastapi-module 新建一个 product 模块，含 CRUD 和分页
```

AI 会按五件套生成 `model/schema/repository/service/api`，注册路由，生成 Alembic 迁移。

### 3. 加进阶功能

```
给 product 模块加一个文件上传接口，存到 MinIO
给 config 模块加版本管理和发布/回滚
做一个 SSE 流式对话接口
```

AI 会参照 `patterns.md` 里对应的模式实现。

## 目录结构

```
fastapi-kit/
├── .claude-plugin/
│   ├── plugin.json          # plugin manifest
│   └── marketplace.json     # marketplace 清单
├── skills/
│   ├── fastapi-scaffold/    # 建项目
│   │   ├── SKILL.md
│   │   ├── templates.md     # core/infra/utils/main 模板
│   │   └── module-template.md
│   └── fastapi-module/      # 加模块
│       ├── SKILL.md
│       ├── module-template.md   # 五件套完整模板
│       └── patterns.md          # 8 个进阶模式
├── README.md
├── LICENSE
└── CHANGELOG.md
```

## 核心约定（产出代码的风格）

- **分层架构**：core（基础）/ infra（基础设施）/ utils（工具）/ middlewares / modules（业务五件套）
- **五件套**：model → schema → repository → service → api
- **分页四件套**：`PageParams` → `repo.get_page` → `PageResult` → `ResponseSchema`
- **统一响应**：`ResponseSchema[T]`（code/message/data）
- **错误码段**：每个业务模块占一个 `4x0xx` 段，按 10 递增（首个模块 400xx）
- **异步优先**：全 async/await，asyncmy 驱动
- **事务自动**：`get_db` yield 自动 commit/rollback
- **进阶模式**：SSE 流式、后台任务、MinIO 上传、版本管理、计算字段、多表关联

## 进阶模式一览（fastapi-module/patterns.md）

| 模式 | 何时用 |
|------|--------|
| 分页查询 | 列表接口 |
| 鉴权保护接口 | 需要登录才能访问 |
| SSE 流式对话 | 大模型对话 / 逐步输出 |
| 后台异步任务 | 耗时处理（解析、向量化、批处理） |
| 文件上传 + MinIO | 上传文档 / 图片 / 附件 |
| 版本管理 | 配置类资源需要发布/回滚 |
| 计算/关联字段 | Read 含跨表字段或格式转换 |
| 多表关联 | 主从表 / 外键级联 |

## 自定义

- **中英文**：默认 tags/summary/comment 用中文，可按团队习惯全局替换为英文
- **技术栈删减**：不需要 MinIO / Redis / 鉴权时，删除对应 infra 文件和 main.py 中的注册即可
- **错误码段**：在项目根维护 `docs/error-codes.md` 登记各模块段位，避免冲突

## License

MIT © gsc
