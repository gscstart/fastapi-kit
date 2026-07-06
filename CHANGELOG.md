# Changelog

本项目的所有重要变更都记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [0.1.0] - 2026-07-06

### 新增

- 首版发布，Claude Code Plugin `fastapi-kit`
- **fastapi-scaffold** Skill：从零脚手架 FastAPI 分层项目（10 个 Task）
  - core 基础层：config / base_model / base_repository（含 get_page 分页）/ base_schema（含 PageResult）/ deps（鉴权+分页）/ exceptions / logger
  - infra 基础设施：database / redis_cache / minio_client
  - utils 工具：jwt_utils / password_utils（bcrypt）
  - middlewares：HTTP 请求日志中间件
  - main.py：create_app 工厂 + CORS + lifespan + MinIO bucket 初始化
  - Alembic 异步迁移配置 + Docker Compose（MySQL 8.4 + Redis + MinIO）
- **fastapi-module** Skill：在已有项目内加模块/功能
  - 完整五件套模板（model/schema/repository/service/api，以 product 为例）
  - 8 个进阶模式：分页 / 鉴权 / SSE 流式对话 / 后台异步任务 / MinIO 上传 / 版本管理 / 计算字段 / 多表关联
  - 命名规范表 + 错误码段分配规则（每模块占 4x0xx 段、按 10 递增）
- plugin manifest（plugin.json）+ marketplace 清单（marketplace.json）
- README（中文安装与使用说明）+ MIT LICENSE
