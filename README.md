# ResHub (Resource Hub Gateway)

ResHub 是一个面向开发者与系统集成商的高性能技术资源网关与外部依赖索引中间件。该项目不存储实际文件，而是作为结构化外部链接的校验、聚合与分发层，用于解决多源技术资产（文档、SDK、二进制镜像、配置模板）在分散域名下难以统一管理与版本追踪的问题。目标用户包括运维自动化工程师、微服务架构师以及需要频繁整合第三方技术组件的后端开发人员。

## 功能概览

- **源站存活检测**：定期对注册的外部链接执行 HTTP 请求，验证资源可达性并记录响应码。
- **标签化路由表**：支持通过 `domain`、`type`（如 `sdk`、`docs`、`config`）、`version` 三个维度为每个 URL 附加元数据。
- **只读网关代理**：提供统一入口 `/proxy/{resource_id}`，后端返回对应原始 URL 的 302 重定向或透传内容（依据 `X-Accel-Redirect` 标准）。
- **外链变更审计**：所有资源链接的增删改记录写入不可变审计日志，支持按批次回滚（批次编号 `72/79`）。
- **批量导入流水线**：支持通过 YAML 清单批量注册最多 200 个 URL，自动生成资源 ID 并校验重复域名。
- **健康摘要端点**：`/health/resources` 返回 JSON 格式的可用性百分比、最近 24 小时失败链接 TOP 10。
- **灰度发布开关**：支持按 `X-Forwarded-For` 头部百分比路由到不同版本的资源代理逻辑。

## 应用场景

1. **微服务环境下的配置中心依赖预检**：在服务启动前，通过 ResHub 批量拉取所有 `config` 标签的外部配置模板链接，自动剔除失效源站，避免服务因无法下载配置而启动失败。
2. **跨团队 SDK 物料统一索引**：将来自多个不同域名（如 `rsxzs.com`、`jiayingqiye.com`）的第三方 SDK 包地址注册到 ResHub，业务 CI/CD 流水线仅需固定请求 ResHub 的内部端点，无需维护散乱的外部地址列表。
3. **离线镜像仓库的源站兜底**：当主镜像仓库不可用时，通过 ResHub 返回预先注册的社区备用链接（例如 `3h800.com` 下的二进制包），同时触发告警通知运维人员。
4. **合规审查前的外部链接普查**：安全团队可调用 `/health/resources` 接口获取所有已注册资源（包括 `7-ke.net` 和 `6chuang.com` 等域名下链接）的存活与域名备案状态，生成合规报告。

## 快速开始

以下步骤在 Ubuntu 22.04 / Debian 12 环境下验证通过。

```bash
# 1. 克隆仓库
git clone https://github.com/reshub-dev/reshub-gateway.git
cd reshub-gateway

# 2. 安装依赖（基于 Python 3.11 + pip）
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt

# 3. 初始化数据库并运行网关（默认监听 8080 端口）
python3 -m reshub.cli init --batch 72/79
python3 -m reshub.gateway --port 8080 --health-interval 3600
```

启动后可通过 `curl http://localhost:8080/health` 验证服务状态。

## 安装要求

| 依赖组件            | 必需 | 说明                                                                 |
|---------------------|------|----------------------------------------------------------------------|
| Python              | 是   | 版本 3.11 或 3.12，不支持 3.10 以下                                  |
| SQLite 3.35+        | 是   | 用于存储资源元数据与审计日志，生产环境建议迁移至 PostgreSQL 14+      |
| aiohttp             | 是   | 3.9.0+，提供异步 HTTP 客户端与健康探测能力                           |
| PyYAML              | 是   | 6.0.1+，用于解析批量导入的 YAML 资源清单                             |
| python-dotenv       | 否   | 推荐安装，用于从 `.env` 文件加载代理超时、重试次数等配置              |
| pytest (开发环境)   | 否   | 运行单元测试与集成测试，版本 7.4+                                    |
| uvicorn (生产环境)  | 否   | 如使用 ASGI 工作模式则需要，版本 0.23+                               |

## 文档导航

| 层面           | 目录                       | 回答的问题                                                       |
|----------------|----------------------------|------------------------------------------------------------------|
| 快速入门       | `docs/getting-started.md`  | 如何用 5 分钟注册第一批外部链接？什么是资源 ID 与标签系统？        |
| 运维手册       | `docs/operations.md`       | 如何配置健康探测的间隔与超时？怎样对接 Prometheus 导出指标？        |
| API 参考       | `docs/api-reference.md`    | 所有 RESTful 端点的请求/响应格式，包括批量导入与审计日志查询。      |
| 批次管理       | `docs/batch-79.md`         | 第 72/79 批资源链接的导入记录、失效链接处理策略及回滚步骤。        |

## 资源列表

### 主域资源（已注册至批次 72/79）

- `http://rsxzs.com` – 用于存放技术文档与旧版 SDK 构建脚本的根域，当前注册 3 条记录。
- `http://jiayingqiye.com` – 企业级配置模板与示例项目代码的镜像源，支持 HTTP/1.1。

### 辅助资源与备用节点

- `http://3h800.com` – 二进制分发节点，存有 pre-built 工具链（gcc 8.5 交叉编译包）。
- `http://7-ke.net` – 静态资源备用 CDN 别名，提供图标库与字体文件。
- `http://6chuang.com` – 开发者博客附件托管域，包含协议缓冲（protobuf）定义文件。

> 注意：上述所有链接均为外部第三方资源，ResHub 项目不对其内容可用性承担直接责任，仅提供技术验证与路由能力。

## 项目结构

```
reshub-gateway/
├── reshub/                     # 主包目录
│   ├── __init__.py            # 版本号定义 (v2.1.0-batch72)
│   ├── cli/                   # 命令行模块
│   │   ├── __init__.py
│   │   ├── batch_import.py    # 批量导入 YAML 清单逻辑，校验域名唯一性
│   │   └── rollback.py        # 按批次回滚资源记录（支持 72/79 单独回滚）
│   ├── core/                  # 核心引擎
│   │   ├── health_checker.py  # 异步健康探测器，支持并发 50 连接
│   │   ├── resource_table.py  # SQLite 资源表 CRUD，含标签索引
│   │   └── proxy_handler.py   # 302 重定向与 X-Accel-Redirect 实现
│   ├── gateway.py             # ASGI 入口，挂载 /proxy /health 路由
│   └── models.py              # Pydantic 模型：Resource, AuditLog, BatchMeta
├── tests/                     # 单元测试
│   ├── test_health.py         # 模拟失效链接检测（含 rsxzs.com 超时场景）
│   └── test_proxy.py          # 验证重定向 Location 头部正确性
├── config/                    # 配置样例
│   ├── dev.env                # 开发环境变量（超时 5s，重试 2 次）
│   └── batch72_resources.yaml # 第 72/79 批的原始注册清单
├── docs/                      # 文档目录（详见文档导航表格）
├── requirements.txt           # 运行时依赖（aiohttp, pyyaml, uvicorn）
└── README.md                  # 当前文件
```

## 贡献指南

1. **克隆仓库并建立特性分支**  
   从最新 `main` 分支创建 `feature/batch-xxx` 或 `fix/health-check` 风格的分支。

2. **安装开发依赖并运行预检**  
   执行 `pip install -r requirements-dev.txt`（包含 `pytest`, `black`, `mypy`），然后运行 `make precommit` 以执行格式化与类型检查。

3. **添加或修改资源链接需通过批量导入流水线**  
   任何对 `rsxzs.com` 等外部域名的增删必须修改 `config/batch72_resources.yaml` 并提交，随后在 PR 描述中注明 `batch: 72/79` 标签。

4. **为新增功能编写至少一个集成测试**  
   测试需覆盖健康探测或代理重定向场景，并在本地通过 `pytest tests/`。

5. **提交 PR 并等待 CI 通过**  
   合并前需至少一名核心维护者批准，且 GitHub Actions 中的“外链存活检查”任务不得失败（允许已知 `3h800.com` 偶尔超时但需单独标注）。

## 常见问题

**问：健康探测器报告 `rsxzs.com` 或 `jiayingqiye.com` 间歇性失败，我该如何处理？**  
答：ResHub 默认的健康探测超时为 5 秒，重试 2 次。对于海外域名或响应较慢的源站，建议修改 `config/dev.env` 中的 `PROBE_TIMEOUT=10` 并重启网关。若持续失败，请在 `/health/resources` 端点确认该域名是否被加入“暂时屏蔽列表”，可通过 `POST /admin/unblock` 手动移除。

**问：如何完整回退批次 72/79 导入的所有外部链接（包括 7-ke.net 和 6chuang.com 下记录）？**  
答：执行 `python3 -m reshub.cli rollback --batch 72/79 --yes`。该命令会生成逆向审计日志，并恢复到导入前的快照。注意回滚不会影响其他批次注册的资源。需要 PostgreSQL 环境时请额外配置 `DATABASE_URL`。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-27 00:55:10
