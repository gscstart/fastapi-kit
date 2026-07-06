---
name: fastapi-module
description: 在已有 FastAPI 分层架构项目内新增业务模块或功能，严格遵循分层架构与代码规范（五件套、PageParams/PageResult 分页、BizException 错误码段、中文 tags/summary、Mapped 风格、_to_read 转换、部分更新）。当用户提到"新建模块"、"加接口"、"加字段"、"分页"、"鉴权"、"SSE"、"流式"、"上传"、"后台任务"、"版本管理"时使用此 Skill。
license: MIT
---

# FastAPI 项目内开发规范

本 Skill 用于**在已有项目内加模块、加功能**，确保产出代码与现有代码风格一致。
若需要从零脚手架一个新项目，使用 `fastapi-scaffold` Skill。

## 适用场景

- 新建一个业务模块（如 `product`、`order`、`workflow`）
- 给已有模块新增接口 / 新增字段
- 实现分页查询、鉴权保护接口
- 实现 SSE 流式对话、后台异步任务、文件上传、版本管理等进阶模式

## 项目结构速览

```
src/
├── core/                  # 基础层（已有，一般不动）
│   ├── config.py          # pydantic-settings 配置
│   ├── base_model.py      # Base + TimestampMixin + BaseModel(id/created_at/updated_at)
│   ├── base_repository.py # 泛型 CRUD + get_page(分页+模糊搜索)
│   ├── base_schema.py     # ResponseSchema[T] + PageResult[T]
│   ├── deps.py            # get_current_user(鉴权) + PageParams(分页)
│   ├── exceptions.py      # BizException + 全局异常处理
│   └── logger.py          # Loguru 配置
├── infra/                 # 基础设施（已有）
│   ├── database.py        # async engine + get_db(yield 自动 commit/rollback)
│   ├── redis_cache.py     # Redis 连接池 + get_redis_client
│   └── minio_client.py    # MinIO 客户端 + upload/download/delete_file
├── utils/                 # 工具（已有）
│   ├── jwt_utils.py       # encode_jwt / verify_jwt / oauth2_scheme
│   └── password_utils.py  # hash_password / verify_password (bcrypt)
├── middlewares/logging.py # HTTP 请求日志中间件
└── modules/               # 业务模块（在这里开发）
    └── {name}/            # 五件套
        ├── model.py
        ├── schema.py
        ├── repository.py
        ├── service.py
        └── api.py
```

> core / infra / utils / middlewares 的完整模板见 `fastapi-scaffold/templates.md`，本 Skill 聚焦 `modules/` 下的开发。

## 新建模块检查清单

按顺序执行（以 `product` 模块为例）：

```
- [ ] 1. 创建 src/modules/product/ 目录 + __init__.py
- [ ] 2. model.py —— 继承 BaseModel，定义 __tablename__、__table_args__、字段、关联
- [ ] 3. schema.py —— XxxCreate / XxxUpdate / XxxRead，Read 带 model_config
- [ ] 4. repository.py —— 继承 BaseRepository[Xxx]，声明 SEARCH_FIELDS，写 search_page + 业务查询
- [ ] 5. service.py —— 组合 Repository，写 _to_read + CRUD + 业务逻辑，BizException 用本模块错误码段
- [ ] 6. api.py —— router(prefix+中文 tags) + get_xxx_service 依赖 + CRUD 接口(中文 summary)
- [ ] 7. main.py 注册路由：app.include_router(product_router, prefix="/api/v1")
- [ ] 8. alembic/env.py 顶部导入 model：import src.modules.product.model  # noqa: F401
- [ ] 9. 生成迁移：alembic revision --autogenerate -m "创建products表"
- [ ] 10. 执行迁移：alembic upgrade head
```

五件套每个文件的完整写法见 [module-template.md](module-template.md)。

## 约定速查

### 命名规范

| 场景 | 规则 | 示例（product 模块） |
|------|------|----------------------|
| 目录名 | 小写单数 | `modules/product/` |
| 表名 | 小写复数 | `__tablename__ = "products"` |
| Model 类 | 大驼峰单数 | `class Product(BaseModel)` |
| 请求 DTO | 大驼峰+Create/Update | `ProductCreate` / `ProductUpdate` |
| 响应 DTO | 大驼峰+Read | `ProductRead` |
| Repository | 大驼峰+Repository | `ProductRepository` |
| Service | 大驼峰+Service | `ProductService` |
| Router prefix | 小写复数 | `prefix="/products"` |
| Router tags | 中文（可按团队习惯改） | `tags=["商品"]` |
| 接口 summary | 中文（可按团队习惯改） | `summary="创建商品"` |
| 函数名 | 小写+下划线 | `create_product`, `list_products` |

### 错误码段分配（重要）

每个模块占一个 `4x0xx` 段，**按 10 递增**。首个业务模块用 400xx，后续模块依次 410xx、420xx...

| 模块序号 | 错误码段 | 已用示例（自分配后填入团队文档） |
|---------|---------|-------------------------------|
| 第 1 个业务模块 | 400xx | 40001 已存在 / 40002 不存在 |
| 第 2 个业务模块 | 410xx | 41001 已存在 / 41002 不存在 |
| 第 3 个业务模块 | 420xx | 42001 / 42002 |
| 第 4 个业务模块 | 430xx | ... |
| ... | 每 10 递增 | |

> 建议在项目根维护一份 `docs/error-codes.md` 登记每个模块占用的段位，避免冲突。

用法：`raise BizException(code=41001, message="商品已存在")`。同一模块内自增尾号（001/002/003...）。鉴权类通用错误用 `code=401`，服务器内部错误用 `code=500`（已被全局异常处理器占用）。

### 关键约定

1. **异步优先**：所有 DB / IO 用 `async/await`，驱动 asyncmy
2. **依赖注入**：`Depends(get_db)` 注入 session，`Depends(get_xxx_service)` 注入 service
3. **事务自动管理**：`get_db` 用 `yield` 自动 commit/rollback，业务代码不手动提交（后台任务例外，见 patterns.md）
4. **统一响应**：所有接口返回 `ResponseSchema[T]`；分页接口返回 `ResponseSchema[PageResult[XxxRead]]`
5. **分页四件套**：`PageParams`(Depends) → `repo.get_page/search_page` → `PageResult` → `ResponseSchema` 包裹
6. **部分更新**：`if data.field is not None: obj.field = data.field` 逐字段赋值，不用 dict 批量更新
7. **计算/关联字段**：Read DTO 含关联表字段或格式转换时，service 写私有 `_to_read(orm_obj)` 方法，不用 `model_validate`
8. **Model 风格**：每个表加 `__table_args__ = {"comment": "..."}`，每个字段加 `comment=`
9. **中文文档**：tags、summary、字段 comment、异常 message 用中文（可按团队习惯改为英文）
10. **路由顺序**：静态路径（`/search`、`/me`）必须定义在动态路径 `/{id}` 之前

## 进阶模式

需要以下能力时，参考 [patterns.md](patterns.md)（每个模式附真实代码片段）：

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
| MQTT 消费 | 海量设备数据上报、消息驱动业务 |

## 给已有模块新增接口

```
1. service.py：新增业务方法（含校验则抛 BizException）
2. schema.py：新增请求/响应 DTO（如需要）
3. api.py：新增路由函数，复用已有的 get_xxx_service 依赖
4. 无需改 model.py / repository.py（除非涉及新字段或新查询）
5. 涉及新字段：改 model → alembic revision → upgrade → 同步 schema
```
