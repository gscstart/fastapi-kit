# 进阶模式目录

每个模式附通用代码片段，开发时照此实现。示例业务用 `Product` / `Order` / `Category` / `Config`，替换为自己的业务名即可。

---

## 模式 1：分页查询

分页四件套：`PageParams`(Depends 注入) → `repo.search_page` → `PageResult` → `ResponseSchema` 包裹。

### 1.1 依赖参数类（已在 `core/deps.py`，无需自建）

```python
# src/core/deps.py
class PageParams:
    """通用分页参数，通过 Depends 注入到接口中"""
    def __init__(
        self,
        page: int = Query(1, ge=1, description="页码，从1开始"),
        page_size: int = Query(10, ge=1, le=100, description="每页条数"),
        keyword: str | None = Query(None, description="搜索关键词"),
    ):
        self.page = page
        self.page_size = page_size
        self.keyword = keyword

    @property
    def offset(self) -> int:
        return (self.page - 1) * self.page_size
```

### 1.2 分页结果包装（已在 `core/base_schema.py`）

```python
class PageResult(BaseModel, Generic[T]):
    items: list[T] = []
    total: int = 0
    page: int = 1
    page_size: int = 20
```

### 1.3 Repository 声明搜索字段 + search_page

```python
class ProductRepository(BaseRepository[Product]):
    SEARCH_FIELDS = ["name"]   # 可模糊搜索的字段名

    async def search_page(self, offset, limit, keyword):
        return await self.get_page(
            offset=offset, limit=limit,
            keyword=keyword, search_fields=self.SEARCH_FIELDS,
        )
```

`get_page` 在父类 `BaseRepository` 已实现：对 `SEARCH_FIELDS` 做 OR `like` 模糊匹配，返回 `(items, total)` 元组，按 `id desc` 排序。

### 1.4 Service 返回 PageResult

```python
async def list_products(self, params: PageParams) -> PageResult[ProductRead]:
    items, total = await self.repo.search_page(
        offset=params.offset, limit=params.page_size, keyword=params.keyword,
    )
    return PageResult(
        items=[self._to_read(p) for p in items],
        total=total, page=params.page, page_size=params.page_size,
    )
```

### 1.5 API 注入 PageParams

```python
@router.get("", response_model=ResponseSchema[PageResult[ProductRead]], summary="商品列表")
async def list_products(
    params: PageParams = Depends(),
    svc: ProductService = Depends(get_product_service),
):
    return ResponseSchema(data=await svc.list_products(params))
```

### 1.6 带额外筛选条件

需要额外按某字段筛选时，API 加 `Query` 参数，service 内分支处理：

```python
@router.get("", ...)
async def list_products(
    params: PageParams = Depends(),
    category_id: int | None = Query(None, description="按分类筛选"),
    svc: ProductService = Depends(get_product_service),
):
    return ResponseSchema(data=await svc.list_products(params, category_id))
```

---

## 模式 2：鉴权保护接口

### 2.1 保护任意接口：注入 `get_current_user`

```python
from src.core.deps import get_current_user
from src.modules.user.model import User

@router.get("/me", response_model=ResponseSchema[UserRead], summary="获取当前登录用户")
async def get_me(current_user: User = Depends(get_current_user)):
    return ResponseSchema(data=UserRead.model_validate(current_user))
```

`get_current_user` 自动从请求头 `Authorization: Bearer <token>` 提取 JWT，解析出 user_id 并查库返回 `User`；token 无效/用户不存在/被禁用时抛 `BizException(code=401)`。

### 2.2 需要当前用户身份的写接口

把 `current_user` 作为额外参数注入，传给 service 记录 `created_by`：

```python
@router.post("", ...)
async def create_order(
    data: OrderCreate,
    current_user: User = Depends(get_current_user),
    svc: OrderService = Depends(get_order_service),
):
    result = await svc.create_order(data, current_user=current_user.username)
    return ResponseSchema(data=result)
```

### 2.3 JWT 签发（登录时）

```python
from src.utils.jwt_utils import encode_jwt

# 登录成功后签发 token，sub 存 user_id
token = encode_jwt({"sub": str(user.id)})
# 返回给前端：{"access_token": token, "token_type": "bearer"}
```

`encode_jwt` 默认 30 分钟过期（可由 `JWT_EXPIRE_MINUTES` 配置）。`oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/api/v1/auth/login")` 已配好，前端走标准 Bearer 流程。

### 2.4 密码哈希

```python
from src.utils.password_utils import hash_password, verify_password

hashed = hash_password(plain)           # 注册时存库
ok = verify_password(plain, hashed)     # 登录时校验
```

用 bcrypt，不要明文存密码。

---

## 模式 3：SSE 流式对话

适用于大模型逐步输出、思考过程展示。`StreamingResponse` + `data: {json}\n\n` 事件流。

### 3.1 事件协议

| 事件字段 | 含义 | 时机 |
|---------|------|------|
| `conversation_id` | 会话 ID | 流开始第一个事件 |
| `delta` | 正式内容增量 | 每个内容 chunk |
| `reasoning` | 思考过程增量（DeepSeek R1 等） | 模型输出 reasoning_content 时 |
| `done` | 流结束 | `{"done": true}` |
| `error` | 出错 | `{"error": "..."}` |
| `event: close` | 关闭信号 | 最后 `event: close\ndata: close\n\n` |

### 3.2 请求 Schema

```python
class ChatRequest(BaseModel):
    bot_id: int                          # 模型/机器人 ID
    message: str                         # 当前用户消息
    conversation_id: str | None = None   # 为空则新建会话
    stream: bool = True
```

### 3.3 API 端点（双生成器，按 api_type 分流）

```python
import json
from fastapi import APIRouter, Depends
from fastapi.responses import StreamingResponse

@router.post("/chat", summary="对话（流式）")
async def chat(
    request: ChatRequest,
    svc: ChatService = Depends(get_chat_service),
):
    # 1. 取模型名、异步客户端、API 类型
    model_name, client, api_type = await svc.get_client_for_chat(request.bot_id)

    # 2. 会话管理：新建或续上
    conversation_id, _ = svc.get_or_create_conversation(request.conversation_id)
    svc.add_user_message(conversation_id, request.message)

    # 3. 上下文压缩（达到阈值时触发）
    if svc.should_compress(conversation_id):
        await svc.summarize_messages(conversation_id, client, model_name)

    messages = svc.get_messages(conversation_id)

    # 4. 非流式回退
    if not request.stream:
        if api_type == "responses":
            response = await client.responses.create(model=model_name, input=messages)
            content = response.output_text
        else:
            response = await client.chat.completions.create(model=model_name, messages=messages)
            content = response.choices[0].message.content
        svc.add_assistant_message(conversation_id, content)
        return ResponseSchema(data={"conversation_id": conversation_id, "content": content})

    # 5. 流式：按 api_type 选生成器
    if api_type == "responses":
        return StreamingResponse(generate_stream_responses(), media_type="text/event-stream")
    return StreamingResponse(generate_stream_chat(), media_type="text/event-stream")
```

### 3.4 Chat Completions 流式生成器（支持 reasoning）

```python
async def generate_stream_chat():
    content_data = ""
    try:
        stream = await client.chat.completions.create(
            model=model_name, messages=messages, stream=True,
        )
        yield f"data: {json.dumps({'conversation_id': conversation_id})}\n\n"

        async for chunk in stream:
            delta = chunk.choices[0].delta

            # 思考过程（部分模型如 DeepSeek R1 有 reasoning_content）
            if hasattr(delta, 'reasoning_content') and delta.reasoning_content:
                yield f"data: {json.dumps({'reasoning': delta.reasoning_content})}\n\n"

            # 正式内容
            if delta.content:
                content_data += delta.content
                yield f"data: {json.dumps({'delta': delta.content})}\n\n"

            if chunk.choices[0].finish_reason == "stop":
                yield f"data: {json.dumps({'done': True})}\n\n"
                break

        yield "event: close\ndata: close\n\n"
        svc.add_assistant_message(conversation_id, content_data)   # 落库完整回复

    except Exception as e:
        yield f"data: {json.dumps({'error': str(e)})}\n\n"
```

### 3.5 Responses API 流式生成器

```python
async def generate_stream_responses():
    content_data = ""
    try:
        stream = await client.responses.create(
            model=model_name, input=messages, stream=True,
        )
        yield f"data: {json.dumps({'conversation_id': conversation_id})}\n\n"

        async for event in stream:
            if event.type == "response.output_text.delta":
                content_data += event.delta or ""
                yield f"data: {json.dumps({'delta': event.delta})}\n\n"
            elif event.type == "response.completed":
                yield f"data: {json.dumps({'done': True})}\n\n"
                break
        yield "event: close\ndata: close\n\n"
        svc.add_assistant_message(conversation_id, content_data)

    except Exception as e:
        yield f"data: {json.dumps({'error': str(e)})}\n\n"
```

### 3.6 api_type 配置

供应商/模型表里加 `api_type` 字段（`chat` / `responses`），决定用哪套 SDK 方法：

- `chat` → `client.chat.completions.create(...)`（OpenAI 兼容，国内供应商多走这个）
- `responses` → `client.responses.create(...)`（OpenAI 新版 Responses API）

`get_client_for_chat` 返回三元组 `(model_name, client, api_type)`。

### 3.7 会话与上下文压缩

service 内用模块级 dict 存会话（内存态，重启丢失；持久化可迁 Redis）：

```python
_conversations: dict[str, list[dict[str, str]]] = {}
COMPRESS_THRESHOLD = 20   # 每 N 轮压缩一次
KEEP_RECENT = 4           # 保留最近几条

# 压缩：把旧消息让模型总结成摘要，拼接最近几条
async def summarize_messages(self, conversation_id, client, model_name):
    messages = _conversations[conversation_id]
    old, recent = messages[:-KEEP_RECENT], messages[-KEEP_RECENT:]
    summary = await _summarize(client, model_name, old)
    _conversations[conversation_id] = [{"role": "user", "content": f"[对话历史摘要] {summary}"}, *recent]
```

> 注意：生成器是定义在端点函数内的嵌套 async 函数，能闭包捕获 `client/messages/conversation_id/svc`。不要把它拆到 service 里（service 不应感知 SSE 协议）。

---

## 模式 4：后台异步任务

适用于上传后耗时处理（解析、向量化、批处理）。用 FastAPI `BackgroundTasks` 触发，任务函数独立成 `tasks.py` 文件。

### 4.1 任务文件 tasks.py

```python
# src/modules/<name>/tasks.py
import logging
from sqlalchemy.ext.asyncio import AsyncSession
from src.infra.database import AsyncSessionLocal      # 注意：直接用工厂，不走 get_db
from src.modules.<name>.model import FileRecord

logger = logging.getLogger(__name__)


async def process_file(file_id: int) -> None:
    """异步文件处理：下载 → 解析 → 写库。
    由 BackgroundTasks 调用，无请求上下文，需自管 session 和事务。
    """
    async with AsyncSessionLocal() as db:
        try:
            await _do_process(db, file_id)
        except Exception as e:
            logger.error(f"文件处理失败 file_id={file_id}: {e}", exc_info=True)
            await _mark_failed(db, file_id, str(e))


async def _do_process(db: AsyncSession, file_id: int) -> None:
    # ... 下载、解析、写库
    await db.commit()   # 后台任务必须手动 commit（没有 get_db 兜底）


async def _mark_failed(db: AsyncSession, file_id: int, error: str) -> None:
    try:
        rec = await db.get(FileRecord, file_id)
        if rec:
            rec.status = "failed"
            rec.error_message = error[:500]
            await db.commit()
    except Exception as e:
        logger.error(f"标记失败状态时出错: {e}")
```

### 4.2 API 注入 BackgroundTasks

```python
from fastapi import BackgroundTasks

@router.post("/{parent_id}/files", ...)
async def upload_file(
    parent_id: int,
    background_tasks: BackgroundTasks,        # FastAPI 自动注入
    file: UploadFile = File(...),
    svc: FileService = Depends(get_file_service),
):
    content = await file.read()
    result = await svc.upload_file(
        parent_id=parent_id, file_name=file.filename, file_type=...,
        file_bytes=content, background_tasks=background_tasks,
    )
    return ResponseSchema(data=result)
```

### 4.3 Service 触发任务

```python
async def upload_file(self, ..., background_tasks: BackgroundTasks = None):
    # ... 上传 MinIO、写库拿到 rec.id
    if background_tasks:
        from src.modules.<name>.tasks import process_file   # 延迟导入避免循环
        background_tasks.add_task(process_file, rec.id)
    return FileRead.model_validate(rec)
```

### 关键点

- 任务函数在**无请求上下文**的后台执行，**不能用 `Depends(get_db)`**，直接用 `AsyncSessionLocal()` 自管 session，且必须**手动 commit**
- `tasks.py` 与 `service.py` 分离，service 只负责触发（`add_task`），不负责执行细节
- 失败要标记状态（`status="failed"` + `error_message`），便于前端展示和重试
- 重试 = 再调一次 `background_tasks.add_task(process_file, rec.id)`

---

## 模式 5：文件上传 + MinIO

### 5.1 上传

```python
from fastapi import UploadFile, File
from src.infra.minio_client import upload_file, delete_file as minio_delete
import uuid

@router.post("/{parent_id}/files", ...)
async def upload_file(
    parent_id: int,
    file: UploadFile = File(...),
    svc: FileService = Depends(get_file_service),
):
    file_name = file.filename or "unknown"
    file_type = file_name.rsplit(".", 1)[-1] if "." in file_name else "unknown"
    content = await file.read()        # 读全量字节
    result = await svc.upload_file(parent_id, file_name, file_type, content)
    return ResponseSchema(data=result)
```

### 5.2 Service 上传到 MinIO + 写库

```python
async def upload_file(self, parent_id, file_name, file_type, file_bytes, ...):
    parent = await self.parent_repo.get_by_id(parent_id)
    if not parent:
        raise BizException(code=42001, message="上级资源不存在")

    # 校验类型
    allowed = {"pdf", "docx", "md", "txt", "html", "csv", "png", "jpg"}
    if file_type.lower() not in allowed:
        raise BizException(code=42010, message=f"不支持的文件类型: {file_type}")

    # object_name 约定：{业务前缀}/{业务id}/{uuid}_{原名}
    object_name = f"files/{parent_id}/{uuid.uuid4().hex}_{file_name}"
    upload_file(object_name, file_bytes)                  # 上传 MinIO
    file_size = f"{len(file_bytes) / (1024 * 1024):.2f} MB"

    rec = FileRecord(
        parent_id=parent_id, file_name=file_name,
        file_type=file_type.lower(), file_size=file_size,
        minio_path=object_name, status="pending",
    )
    rec = await self.file_repo.create(rec)

    parent.file_count += 1                                # 维护统计计数
    await self.parent_repo.update(parent)
    return FileRead.model_validate(rec)
```

### 5.3 删除（MinIO + DB 级联）

```python
async def delete_file(self, parent_id, file_id):
    rec = await self.file_repo.get_by_parent_and_id(parent_id, file_id)
    if not rec:
        raise BizException(code=42002, message="文件不存在")

    if rec.minio_path:
        minio_delete(rec.minio_path)                      # 先删 MinIO 文件

    parent = await self.parent_repo.get_by_id(parent_id)
    parent.file_count = max(0, parent.file_count - 1)     # 维护计数
    await self.parent_repo.update(parent)

    await self.file_repo.delete(rec)                      # 再删 DB
```

### 关键点

- `infra/minio_client.py` 提供 `upload_file / download_file / delete_file / ensure_bucket_exists`，bucket 在 `main.py` lifespan 启动时 `ensure_bucket_exists()` 确保存在
- `object_name` 加 `uuid` 前缀防重名，保留原文件名便于展示
- 删除顺序：**先删存储，再删 DB**，并维护父表的统计计数
- 文件大小用字符串存（`"1.23 MB"`），灵活展示

---

## 模式 6：版本管理（主表 + 版本表）

适用于配置类资源需要发布/回滚/历史记录。主表存当前态，版本表存每次发布快照。

### 6.1 两张表 + 1:N 关联

```python
class Config(BaseModel):
    __tablename__ = "configs"
    # ... 业务字段
    version: Mapped[str] = mapped_column(String(50), default="v0.1", comment="当前版本号")
    config: Mapped[dict | None] = mapped_column(JSON, nullable=True, comment="配置内容")

    versions: Mapped[list["ConfigVersion"]] = relationship(
        "ConfigVersion", back_populates="config",
        order_by="ConfigVersion.id.desc()",         # 版本按时间倒序
        cascade="all, delete-orphan",              # 主表删除级联清版本
    )


class ConfigVersion(BaseModel):
    __tablename__ = "config_versions"
    config_id: Mapped[int] = mapped_column(
        BigInteger, ForeignKey("configs.id", ondelete="CASCADE"), comment="所属 Config ID")
    version: Mapped[str] = mapped_column(String(50), comment="版本号")
    config: Mapped[dict | None] = mapped_column(JSON, nullable=True, comment="该版本配置快照")
    changelog: Mapped[str | None] = mapped_column(String(500), nullable=True, comment="变更说明")
    is_current: Mapped[bool] = mapped_column(Boolean, default=False, comment="是否当前版本")
    published_by: Mapped[str | None] = mapped_column(String(100), nullable=True, comment="发布者")
    published_at: Mapped[datetime | None] = mapped_column(DateTime, nullable=True, comment="发布时间")

    config: Mapped["Config"] = relationship("Config", back_populates="versions")
```

### 6.2 Repository 加 clear_current

```python
class ConfigVersionRepository(BaseRepository[ConfigVersion]):
    async def clear_current(self, config_id: int) -> None:
        """把某 Config 的所有版本 is_current 置 False"""
        stmt = select(ConfigVersion).where(
            ConfigVersion.config_id == config_id, ConfigVersion.is_current == True
        )
        result = await self.db.execute(stmt)
        for v in result.scalars().all():
            v.is_current = False
        await self.db.flush()

    async def get_versions_by_config(self, config_id: int) -> list[ConfigVersion]:
        stmt = select(ConfigVersion).where(ConfigVersion.config_id == config_id).order_by(ConfigVersion.id.desc())
        result = await self.db.execute(stmt)
        return result.scalars().all()
```

### 6.3 Service：发布 + 回滚

```python
async def publish(self, config_id, data: PublishRequest, current_user=None):
    cfg = await self.repo.get_by_id(config_id)
    if not cfg:
        raise BizException(code=43001, message="配置不存在")

    new_version = self._next_version(cfg.version)          # v0.1 → v0.2
    await self.version_repo.clear_current(config_id)       # 旧版本取消 current

    version = ConfigVersion(
        config_id=config_id, version=new_version,
        config=cfg.config,                 # 快照当前配置
        changelog=data.changelog, is_current=True,
        published_by=current_user, published_at=datetime.now(),
    )
    await self.version_repo.create(version)

    cfg.version = new_version
    await self.repo.update(cfg)
    return self._to_read(cfg)


async def rollback(self, config_id, data: RollbackRequest):
    cfg = await self.repo.get_by_id(config_id)
    if not cfg:
        raise BizException(code=43001, message="配置不存在")
    target = await self.version_repo.get_by_id(data.version_id)
    if not target or target.config_id != config_id:
        raise BizException(code=43004, message="版本不存在")

    cfg.config = target.config             # 用目标版本快照覆盖当前配置
    cfg.version = target.version

    await self.version_repo.clear_current(config_id)
    target.is_current = True
    await self.version_repo.update(target)
    await self.repo.update(cfg)
    return self._to_read(cfg)

@staticmethod
def _next_version(current: str) -> str:
    """v0.1 → v0.2，解析失败回退 v1.0"""
    try:
        prefix, parts = current[0], current[1:].split(".")
        major, minor = int(parts[0]), int(parts[1])
        return f"{prefix}{major}.{minor + 1}"
    except (IndexError, ValueError):
        return "v1.0"
```

### 关键点

- 主表存 `version`（当前版本号）+ `config`（当前配置）；版本表存每次发布快照
- `is_current` 唯一标记当前版本，发布/回滚前先 `clear_current`
- 主表删除时 `cascade="all, delete-orphan"` + `ondelete="CASCADE"` 双保险清版本
- 发布 = 写新版本快照 + 更新主表 version；回滚 = 用旧快照覆盖主表 config

---

## 模式 7：计算/关联字段（_to_read 模式）

当 Read DTO 含**跨表字段**或**格式转换**时，`model_validate` 搞不定，service 写私有 `_to_read()`。

### 场景

- Read 含关联表字段（如 `category_name` 来自 `product.category.name`）
- DB 存逗号分隔字符串，DTO 要 list（如 `tags`）
- DB 用 `Numeric`，DTO 要 `float`
- DB 用 `JSON`，DTO 要 `dict`

### 实现

```python
class ProductService:
    def _to_read(self, product: Product) -> ProductRead:
        return ProductRead(
            id=product.id,
            name=product.name,
            category_name=product.category.name if product.category else "",  # 关联字段
            tags=product.tags.split(",") if product.tags else [],             # 串→list
            price=float(product.price),    # Numeric→float
            attrs=product.attrs,           # JSON→dict
            # ... 其余字段
        )
```

### 何时用 model_validate vs _to_read

- DTO 字段与 ORM **一一对应、类型一致** → `XxxRead.model_validate(orm_obj)`
- DTO 有**计算字段 / 跨表字段 / 类型转换** → 写 `_to_read()`，所有 CRUD 统一调它

---

## 模式 8：多表关联

### 8.1 外键 + ondelete

```python
category_id: Mapped[int | None] = mapped_column(
    BigInteger, ForeignKey("categories.id", ondelete="SET NULL"),
    comment="所属分类ID", nullable=True,
)
```

- `CASCADE`：主表删，子表跟着删（强依赖，如订单→订单明细）
- `SET NULL`：主表删，子表外键置空（弱依赖，如分类删了，商品 category_id 置空，需 `nullable=True`）

### 8.2 relationship 双向 + cascade

```python
# 父表
class Category(BaseModel):
    products: Mapped[list["Product"]] = relationship(
        "Product", back_populates="category",
        cascade="all, delete-orphan",     # ORM 层级联删
    )

# 子表
class Product(BaseModel):
    category: Mapped["Category"] = relationship(
        "Category", back_populates="products"
    )
    items: Mapped[list["OrderItem"]] = relationship(
        "OrderItem", back_populates="product", cascade="all, delete-orphan",
    )
```

### 8.3 lazy 加载策略

| 值 | 行为 | 适用 |
|----|------|------|
| `selectin` | 查主表时一条额外 SQL 批量加载关联 | **默认推荐**，避免 N+1 |
| `noload` | 不加载 | 默认不查，按需 `selectinload` |
| `select`（默认） | 访问时懒加载，N+1 风险 | 关联少时可用 |

```python
# model.py 里声明
category: Mapped["Category"] = relationship("Category", lazy="selectin")
```

### 8.4 按需预加载（查询时指定）

关联默认 `noload`，特定查询需要时用 `selectinload`：

```python
from sqlalchemy.orm import selectinload

stmt = (
    select(Order)
    .options(selectinload(Order.user))     # 这次查询要带上 user
    .where(Order.user_id == user_id)
)
```

### 关键点

- 级联删两道保险：DB 层 `ondelete="CASCADE"` + ORM 层 `cascade="all, delete-orphan"`
- `back_populates` 双向配对，父子表用同一字符串
- 默认用 `lazy="selectin"` 防 N+1；关联数据大、不常用时用 `noload` + 按需 `selectinload`
- 循环导入：relationship 引用别模块的 Model 时，在 model.py **底部** import

---

## 模式 9：MQTT 消费（海量设备数据上报）

适用于 IoT 场景：海量设备通过 MQTT 上报数据，服务端常驻消费、做业务处理。
基于 **aiomqtt**（paho-mqtt 的 asyncio 适配层，事实标准）。

> **选型说明**：aiomqtt 底层仍是 paho-mqtt 线程 + 队列桥接，非纯协程实现；但 API 优雅（`async with Client` + `async for messages`）、生态成熟、久经考验。海量上报场景瓶颈在 broker/DB/业务处理，不在客户端库，不必纠结"纯协程"。依赖：`pip install aiomqtt`。

### 架构：Queue + worker 池（生产必备背压）

```
broker ──消息──> [消费者协程] ──put──> asyncio.Queue(maxsize=N) ──get──> [M 个 worker 协程]
                                                                            │
                                                                            └─> 自管 DB session 处理业务
```

- **消费者协程**：只负责 `async for msg in client.messages` + `queue.put(msg)`，绝不碰业务、绝不阻塞
- **worker 池**：固定 M 个协程取队列处理，M 按 CPU/IO 权衡（默认 10）
- **背压**：`Queue(maxsize=N)`，broker 推太快时 `put` 自然阻塞，形成天然背压，防止协程无限堆积爆内存

> ⚠️ **不要**用 `asyncio.create_task(process(msg))` 无脑起协程——海量场景下无并发上限、无背压，必炸。

### 文件布局

MQTT 是基础设施，放 `infra/`（和 redis/minio 平级），不进 `modules/`（modules 只放业务五件套）：

```
src/
├── infra/
│   ├── mqtt_client.py        # 连接管理（类似 minio_client）
│   └── mqtt_consumer.py      # 消费编排：队列 + worker 池 + 自动重连
├── modules/device/           # 业务模块（device 举例）
│   └── handlers.py           # 各 topic 的业务处理函数
└── main.py                   # lifespan 启动/停止消费者
```

### config.py 加 MQTT 配置

```python
# src/core/config.py 的 Settings 类里加
MQTT_HOST: str = "127.0.0.1"
MQTT_PORT: int = 1883
MQTT_CLIENT_ID: str = "myapp-consumer"
MQTT_USERNAME: str | None = None
MQTT_PASSWORD: str | None = None
MQTT_QOS: int = 1
MQTT_KEEPALIVE: int = 60
```

`.env.example` 同步加这几项。

### infra/mqtt_client.py —— 连接管理

```python
from aiomqtt import Client
from src.core.config import get_settings

settings = get_settings()


def get_mqtt_client() -> Client:
    """构造 MQTT 客户端（未连接）。用 async with 使用。"""
    return Client(
        hostname=settings.MQTT_HOST,
        port=settings.MQTT_PORT,
        identifier=settings.MQTT_CLIENT_ID,
        username=settings.MQTT_USERNAME,
        password=settings.MQTT_PASSWORD,
        keepalive=settings.MQTT_KEEPALIVE,
    )
```

### infra/mqtt_consumer.py —— 消费编排（队列 + worker + 重连）

```python
import asyncio
import logging
from aiomqtt import Client, MqttError
from src.core.config import get_settings
from src.infra.database import AsyncSessionLocal

logger = logging.getLogger(__name__)

# 并发参数
QUEUE_MAXSIZE = 1000      # 背压上限：超过则 put 阻塞
WORKER_COUNT = 10         # worker 协程数
RECONNECT_INTERVAL = 5    # 断线重连间隔（秒）

# 订阅配置：topic -> QoS（可多 topic）
SUBSCRIPTIONS = {
    "device/+/hardware_info": 1,
    "device/+/alarm": 1,
}


async def run_mqtt_consumer():
    """MQTT 消费者主入口：lifespan 启动时 create_task 调用。
    含自动重连：broker 断开后按间隔重试，永不退出（除非被 cancel）。
    """
    while True:
        try:
            await _consume_once()
        except MqttError as e:
            logger.warning(f"MQTT 连接断开: {e}，{RECONNECT_INTERVAL}s 后重连")
        except asyncio.CancelledError:
            logger.info("MQTT 消费者收到停止信号，退出")
            raise                      # 必须 re-raise，配合 lifespan 优雅关闭
        except Exception as e:
            logger.exception(f"MQTT 消费异常: {e}")
        await asyncio.sleep(RECONNECT_INTERVAL)


async def _consume_once():
    """一次完整的连接-订阅-消费周期。断线则抛 MqttError 由上层重连。"""
    settings = get_settings()
    queue: asyncio.Queue = asyncio.Queue(maxsize=QUEUE_MAXSIZE)

    async with Client(
        hostname=settings.MQTT_HOST,
        port=settings.MQTT_PORT,
        identifier=settings.MQTT_CLIENT_ID,
        username=settings.MQTT_USERNAME,
        password=settings.MQTT_PASSWORD,
        keepalive=settings.MQTT_KEEPALIVE,
    ) as client:
        # 订阅
        for topic, qos in SUBSCRIPTIONS.items():
            await client.subscribe(topic, qos=qos)
        logger.info(f"MQTT 已订阅: {list(SUBSCRIPTIONS.keys())}")

        # 启动 worker 池
        workers = [asyncio.create_task(_worker(queue, i)) for i in range(WORKER_COUNT)]

        try:
            # 消费者只负责收消息塞队列，不碰业务
            async for message in client.messages:
                await queue.put(message)        # 队列满时阻塞，形成背压
        finally:
            # 连接断开/退出前，停掉 worker
            for w in workers:
                w.cancel()
            await asyncio.gather(*workers, return_exceptions=True)


async def _worker(queue: asyncio.Queue, worker_id: int):
    """worker 协程：从队列取消息，自管 DB session 处理业务。
    单条失败不影响其他；被 cancel 时优雅退出。
    """
    # 延迟导入避免循环依赖
    from src.modules.device.handlers import dispatch
    while True:
        message = await queue.get()
        try:
            async with AsyncSessionLocal() as db:     # 无请求上下文，自管 session
                try:
                    await dispatch(db, message)
                    await db.commit()
                except Exception:
                    await db.rollback()
                    raise
        except asyncio.CancelledError:
            queue.task_done()
            raise
        except Exception as e:
            logger.exception(f"[worker-{worker_id}] 处理失败 topic={message.topic}: {e}")
        finally:
            queue.task_done()
```

### modules/device/handlers.py —— 业务处理

```python
from aiomqtt import Message
from sqlalchemy.ext.asyncio import AsyncSession
from src.modules.device.model import DeviceReading   # 你的业务表


async def dispatch(db: AsyncSession, message: Message):
    """按 topic 分发到对应 handler"""
    topic = str(message.topic)
    payload = message.payload

    if topic.endswith("/hardware_info"):
        await handle_hardware_info(db, payload)
    elif topic.endswith("/alarm"):
        await handle_alarm(db, payload)
    # else: 未知 topic，忽略或记日志


async def handle_hardware_info(db: AsyncSession, payload):
    """处理硬件信息上报：解析 -> 写库"""
    import json
    data = json.loads(payload.decode())
    reading = DeviceReading(
        device_id=data["device_id"],
        cpu=data.get("cpu"),
        mem=data.get("mem"),
        temp=data.get("temp"),
    )
    db.add(reading)
    # 不在此 commit，由 worker 统一 commit（保证事务边界清晰）


async def handle_alarm(db: AsyncSession, payload):
    """处理告警"""
    # ... 业务逻辑
    pass
```

### main.py —— lifespan 启动/停止

```python
import asyncio
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    # ... 已有的 setup_logger / ensure_bucket_exists 等

    # 启动 MQTT 消费者（后台常驻协程）
    from src.infra.mqtt_consumer import run_mqtt_consumer
    mqtt_task = asyncio.create_task(run_mqtt_consumer())

    yield

    # 优雅停止：cancel + 等待 worker 处理完手头消息
    mqtt_task.cancel()
    try:
        await asyncio.wait_for(mqtt_task, timeout=5)
    except asyncio.TimeoutError:
        logger.warning("MQTT 消费者 5s 内未停止，强制结束")
    except asyncio.CancelledError:
        pass

    await engine.dispose()
```

### 关键点

1. **基础设施归位**：MQTT 连接/编排放 `infra/`，业务 handler 放业务模块；`modules/` 只放有 CRUD 五件套的业务实体
2. **背压是生产刚需**：`Queue(maxsize)` + 固定 worker 池，绝不用无限制的 `create_task`
3. **自管 DB session**：worker 无请求上下文，用 `AsyncSessionLocal()` 自管 + 手动 commit/rollback（同模式 4 后台任务）
4. **自动重连**：`run_mqtt_consumer` 外层 while + `MqttError` 捕获，broker 断开按间隔重试，永不退出
5. **优雅关闭**：`CancelledError` 必须 re-raise；lifespan cancel + `wait_for(timeout=5)` 让 worker 处理完手头消息
6. **错误隔离**：worker 内单条消息 try/except，失败记日志不扩散，不影响其他消息
7. **多 topic 路由**：`SUBSCRIPTIONS` dict 配置 topic→qos，handler 用 `dispatch` 按 topic 后缀分发
8. **按需引入**：MQTT 不进 scaffold 默认 infra（默认只 database/redis/minio），需要时照本模式加 `infra/mqtt_client.py` + `infra/mqtt_consumer.py` + 业务 handler + lifespan 注册
