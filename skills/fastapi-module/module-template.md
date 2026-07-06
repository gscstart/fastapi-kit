# 业务模块完整模板

以新增 `product` 模块为例。占位符：`{name}`=product，`{Name}`=Product，`{names}`=products。
错误码段：假定本模块为第 2 个业务模块，用 `410xx`（首个模块 user 已用 400xx；按 SKILL.md 错误码规则自选）。

## 1. model.py —— ORM 实体

```python
from sqlalchemy import String, Text, Integer, Numeric, Boolean, BigInteger, ForeignKey, JSON
from sqlalchemy.orm import Mapped, mapped_column, relationship
from src.core.base_model import BaseModel


class Product(BaseModel):
    """商品表"""
    __tablename__ = "products"
    __table_args__ = {"comment": "商品表"}

    name: Mapped[str] = mapped_column(String(200), comment="商品名称")
    description: Mapped[str | None] = mapped_column(
        Text, nullable=True, comment="描述"
    )
    status: Mapped[str] = mapped_column(
        String(50), default="on_sale", comment="状态: on_sale/off_sale/out_of_stock"
    )

    # ===== 外键关联 =====
    # ondelete="SET NULL" 主表删除时置空；"CASCADE" 主表删除时一起删
    category_id: Mapped[int | None] = mapped_column(
        BigInteger,
        ForeignKey("categories.id", ondelete="SET NULL"),
        nullable=True,
        comment="所属分类ID",
    )

    # ===== 价格（用 Numeric，避免浮点精度问题） =====
    price: Mapped[float] = mapped_column(
        Numeric(10, 2), default=0, comment="价格"
    )

    # ===== JSON 列（存扩展属性） =====
    attrs: Mapped[dict | None] = mapped_column(
        JSON, nullable=True, comment="扩展属性"
    )

    # ===== 关联关系 =====
    # lazy="selectin" 查询时自动加载（一条额外 SQL），避免 N+1
    # cascade="all, delete-orphan" 主表删除时级联删子表
    # back_populates 双向关联，需在子表 model 中配同名
    category: Mapped["Category"] = relationship(
        "Category", lazy="selectin"
    )
    items: Mapped[list["OrderItem"]] = relationship(
        "OrderItem", back_populates="product",
        cascade="all, delete-orphan",
    )


# 避免循环导入：若 relationship 引用了别的模块的 Model，
# 在文件底部导入，而非顶部
# from src.modules.order.model import OrderItem
```

### Model 约定

- 每个表必加 `__table_args__ = {"comment": "中文表名"}`
- 每个字段必加 `comment=`
- 类型选择：短文本 `String(n)`、长文本 `Text`、整数 `Integer`、大整数主键/外键 `BigInteger`、金额 `Numeric(10,2)`、布尔 `Boolean`、JSON 配置 `JSON`、时间 `DateTime`
- 可空字段：`Mapped[str | None]` + `nullable=True`
- 外键：`ForeignKey("xxx.id", ondelete="CASCADE"|"SET NULL")`
- 关联：`relationship("Xxx", back_populates="yyy", lazy="selectin", cascade="all, delete-orphan")`
- 默认值用 `default=...`（Python 端），非 `server_default`

## 2. schema.py —— DTO 请求/响应

```python
from pydantic import BaseModel


class ProductCreate(BaseModel):
    """创建请求 —— 只含客户端传入字段"""
    name: str
    description: str | None = None
    category_id: int | None = None
    price: float = 0
    attrs: dict | None = None


class ProductUpdate(BaseModel):
    """更新请求 —— 所有字段可选（部分更新）"""
    name: str | None = None
    description: str | None = None
    status: str | None = None
    category_id: int | None = None
    price: float | None = None
    attrs: dict | None = None


class ProductRead(BaseModel):
    """响应 —— 只暴露允许客户端看到的字段"""
    id: int
    name: str
    description: str | None
    status: str
    category_id: int | None
    category_name: str = ""        # 来自关联表，需 _to_read 转换
    price: float
    attrs: dict | None

    model_config = {"from_attributes": True}
```

### Schema 约定

- 三个 DTO：`XxxCreate`（必填）、`XxxUpdate`（全可选，用于 PUT 部分更新）、`XxxRead`（响应）
- `XxxRead` 必加 `model_config = {"from_attributes": True}`（支持从 ORM 对象构造）
- 若 Read 含**关联表字段**或**格式转换**（如逗号串↔list、Numeric↔float、relationship 取名），不要用 `model_validate`，改用 service 的 `_to_read()`（见 service.py）
- Update 的每个字段都写成 `field: T | None = None`，配合 service 逐字段判断

## 3. repository.py —— 数据访问层

```python
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
from src.core.base_repository import BaseRepository
from src.modules.product.model import Product


class ProductRepository(BaseRepository[Product]):
    """搜索字段：按 name 搜索"""
    SEARCH_FIELDS = ["name"]

    def __init__(self, db: AsyncSession):
        super().__init__(Product, db)

    async def get_by_name(self, name: str) -> Product | None:
        """按名称查找（创建时去重用）"""
        stmt = select(Product).where(Product.name == name)
        result = await self.db.execute(stmt)
        return result.scalar_one_or_none()

    async def get_by_category(self, category_id: int) -> list[Product]:
        """按分类查询列表"""
        stmt = select(Product).where(Product.category_id == category_id)
        result = await self.db.execute(stmt)
        return result.scalars().all()

    async def search_page(
        self, offset: int, limit: int, keyword: str | None
    ) -> tuple[list[Product], int]:
        """分页 + 搜索（薄包装，复用父类 get_page）"""
        return await self.get_page(
            offset=offset,
            limit=limit,
            keyword=keyword,
            search_fields=self.SEARCH_FIELDS,
        )
```

### Repository 约定

- 继承 `BaseRepository[Xxx]`，父类已提供 `get_by_id / get_all / create / update / delete / get_page`
- 声明 `SEARCH_FIELDS` 类属性，列出可模糊搜索的字段名
- `search_page` 是固定写法的薄包装，service 统一调它
- 只补充**业务特有查询**（如 `get_by_name` 去重、`get_by_xxx` 筛选）
- 单条查询用 `result.scalar_one_or_none()`，列表用 `result.scalars().all()`

## 4. service.py —— 业务逻辑层

```python
from sqlalchemy.ext.asyncio import AsyncSession
from src.core.exceptions import BizException
from src.core.base_schema import PageResult
from src.core.deps import PageParams
from src.modules.product.model import Product
from src.modules.product.repository import ProductRepository
from src.modules.product.schema import ProductCreate, ProductUpdate, ProductRead


class ProductService:
    def __init__(self, db: AsyncSession):
        self.repo = ProductRepository(db)
        # 跨模块查询时注入对应 repo，不直接 import 别模块的 service
        # self.category_repo = CategoryRepository(db)

    def _to_read(self, product: Product) -> ProductRead:
        """ORM → Read，处理关联字段和格式转换。
        简单 DTO 可直接 ProductRead.model_validate(product)；
        有计算字段时用本方法。
        """
        return ProductRead(
            id=product.id,
            name=product.name,
            description=product.description,
            status=product.status,
            category_id=product.category_id,
            category_name=product.category.name if product.category else "",  # 关联字段
            price=float(product.price),    # Numeric→float
            attrs=product.attrs,
        )

    async def create_product(self, data: ProductCreate) -> ProductRead:
        # 1. 业务校验（去重）
        existing = await self.repo.get_by_name(data.name)
        if existing:
            raise BizException(code=41001, message=f"商品 '{data.name}' 已存在")

        # 2. 构造 ORM 对象
        product = Product(
            name=data.name,
            description=data.description,
            category_id=data.category_id,
            price=data.price,
            attrs=data.attrs,
            status="on_sale",
        )
        # 3. 持久化
        product = await self.repo.create(product)
        return self._to_read(product)

    async def get_product(self, product_id: int) -> ProductRead:
        product = await self.repo.get_by_id(product_id)
        if not product:
            raise BizException(code=41002, message="商品不存在")
        return self._to_read(product)

    async def list_products(self, params: PageParams) -> PageResult[ProductRead]:
        """分页查询"""
        items, total = await self.repo.search_page(
            offset=params.offset,
            limit=params.page_size,
            keyword=params.keyword,
        )
        return PageResult(
            items=[self._to_read(p) for p in items],
            total=total,
            page=params.page,
            page_size=params.page_size,
        )

    async def update_product(self, product_id: int, data: ProductUpdate) -> ProductRead:
        product = await self.repo.get_by_id(product_id)
        if not product:
            raise BizException(code=41002, message="商品不存在")

        # 部分更新：逐字段判断，只更新非 None 的字段
        if data.name is not None:
            product.name = data.name
        if data.description is not None:
            product.description = data.description
        if data.status is not None:
            product.status = data.status
        if data.category_id is not None:
            product.category_id = data.category_id
        if data.price is not None:
            product.price = data.price
        if data.attrs is not None:
            product.attrs = data.attrs

        product = await self.repo.update(product)
        return self._to_read(product)

    async def delete_product(self, product_id: int) -> None:
        product = await self.repo.get_by_id(product_id)
        if not product:
            raise BizException(code=41002, message="商品不存在")
        await self.repo.delete(product)
```

### Service 约定

- `__init__` 注入自己的 repo；跨模块查询注入**别的模块的 Repository**（不注入 Service，避免事务/依赖耦合）
- 返回值统一是 **Read DTO**（不是 ORM 对象），create/get/list/update 都返回 `XxxRead` / `PageResult[XxxRead]`
- 校验失败抛 `BizException(code=本模块错误码段, message="中文")`
- 部分更新用 `if data.x is not None: obj.x = data.x` 逐字段，**不**用 `model_dump(exclude_unset=True)` 批量赋值
- `list_xxx(params: PageParams) -> PageResult[XxxRead]` 是分页标准签名
- 不手动 commit/rollback —— `get_db` 的 yield 已自动处理

## 5. api.py —— 接口路由

```python
from fastapi import APIRouter, Depends
from sqlalchemy.ext.asyncio import AsyncSession
from src.infra.database import get_db
from src.core.base_schema import ResponseSchema, PageResult
from src.core.deps import PageParams
from src.modules.product.schema import ProductCreate, ProductUpdate, ProductRead
from src.modules.product.service import ProductService

router = APIRouter(prefix="/products", tags=["商品"])


# 依赖注入：每次请求创建一个 Service 实例
def get_product_service(db: AsyncSession = Depends(get_db)) -> ProductService:
    return ProductService(db)


@router.post("", response_model=ResponseSchema[ProductRead], summary="创建商品")
async def create_product(
    data: ProductCreate,
    svc: ProductService = Depends(get_product_service),
):
    result = await svc.create_product(data)
    return ResponseSchema(data=result)


@router.get("", response_model=ResponseSchema[PageResult[ProductRead]], summary="商品列表")
async def list_products(
    params: PageParams = Depends(),
    svc: ProductService = Depends(get_product_service),
):
    page_result = await svc.list_products(params)
    return ResponseSchema(data=page_result)


@router.get("/{product_id}", response_model=ResponseSchema[ProductRead], summary="商品详情")
async def get_product(
    product_id: int,
    svc: ProductService = Depends(get_product_service),
):
    result = await svc.get_product(product_id)
    return ResponseSchema(data=result)


@router.put("/{product_id}", response_model=ResponseSchema[ProductRead], summary="更新商品")
async def update_product(
    product_id: int,
    data: ProductUpdate,
    svc: ProductService = Depends(get_product_service),
):
    result = await svc.update_product(product_id, data)
    return ResponseSchema(data=result)


@router.delete("/{product_id}", response_model=ResponseSchema, summary="删除商品")
async def delete_product(
    product_id: int,
    svc: ProductService = Depends(get_product_service),
):
    await svc.delete_product(product_id)
    return ResponseSchema(message="删除成功")
```

### API 约定

- `router = APIRouter(prefix="/{names}", tags=["中文标签"])`
- 每个接口加 `summary="中文..."`，`response_model=ResponseSchema[...]`
- 列表接口：`response_model=ResponseSchema[PageResult[XxxRead]]`，参数 `params: PageParams = Depends()`
- 删除接口：`response_model=ResponseSchema`（不带泛型），返回 `ResponseSchema(message="删除成功")`
- 路由顺序：**静态路径在前**（如 `/search`、`/me`），动态路径 `/{id}` 在后，否则 FastAPI 会把 "search" 当 id 解析
- 路径用空串 `""` 或斜杠 `"/"` 均可，项目内保持一致（推荐 `""`）

## 注册新模块

### main.py 注册路由

```python
from src.modules.product.api import router as product_router

# 在 create_app() 的 include_router 区块加：
app.include_router(product_router, prefix="/api/v1")
```

### alembic/env.py 导入 model

```python
# 在 Base 导入之后，与其他 model import 并列：
import src.modules.product.model  # noqa: F401
```

### 生成并执行迁移

```bash
alembic revision --autogenerate -m "创建products表"
# 检查生成的 versions/*.py 里的 CREATE TABLE 是否正确
alembic upgrade head
```
