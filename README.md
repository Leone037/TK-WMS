<h1 align="center">TK-WMS</h1>

<p align="center">
  <strong>轻量级跨境库存与订单管理系统</strong><br>
  订单跟踪 · SKU 库存 · 安全库存预警 · 运营看板
</p>

<p align="center">
  独立全栈开发 · AI 辅助工程化
</p>

<p align="center">
  <a href="https://leone037.github.io/TK-WMS/"><img alt="Live Demo" src="https://img.shields.io/badge/LIVE_DEMO-Open_Showcase-2563EB?style=for-the-badge"></a>
  <a href="https://leone037.github.io/TK-WMS/login.html"><img alt="Login Demo" src="https://img.shields.io/badge/LOGIN-UI_Demo-1D4ED8?style=for-the-badge"></a>
  <a href="https://leone037.github.io/TK-WMS/admin.html"><img alt="Admin Demo" src="https://img.shields.io/badge/ADMIN-UI_Preview-0F172A?style=for-the-badge"></a>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square">
  <img alt="Flask" src="https://img.shields.io/badge/Flask-3.x-000000?style=flat-square">
  <img alt="SQLAlchemy" src="https://img.shields.io/badge/SQLAlchemy-ORM-D71F00?style=flat-square">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-3-003B57?style=flat-square">
  <img alt="Bootstrap" src="https://img.shields.io/badge/Bootstrap-5-7952B3?style=flat-square">
  <img alt="Vue" src="https://img.shields.io/badge/Vue-3-4FC08D?style=flat-square">
</p>

![TK-WMS 数据看板](docs/screenshots/dashboard.png)

> [!IMPORTANT]
> 本公开仓库与在线演示用于作品展示。**完整业务源码、数据库结构和真实业务数据不随公开仓库分发，仅用于本人作品展示或授权评审。** 在线演示为只读版本，页面中全部业务数据均为合成示例。

## 项目简介

> **TK-WMS** 是面向跨境电商业务的轻量级库存与订单管理系统，将分散在多个表格和手工流程中的订单、SKU、库存、补货预警与权限管理集中到一个可查询、可追踪的工作台。

| 项目信息 | 内容 |
| --- | --- |
| 项目定位 | 跨境电商内部运营工具 / 轻量级 WMS |
| 我的角色 | 独立全栈开发，AI 辅助工程化 |
| 核心职责 | 需求拆解、数据建模、业务规则设计、接口联调、测试验收、部署维护 |
| 业务范围 | 订单、SKU 库存、产品变体、安全库存、采购建议、看板、角色权限 |
| 在线演示 | [leone037.github.io/TK-WMS](https://leone037.github.io/TK-WMS/) |

## 解决什么问题

TK-WMS 来自真实业务场景，重点解决表格化管理在订单量增长后的典型问题：

| 业务痛点 | 手工方式的问题 | TK-WMS 的解决方式 |
| --- | --- | --- |
| 订单分散在多个店铺报表 | 汇总慢、列含义不统一、容易重复统计 | 按单号、店铺、SKU 增量导入与合并，统一检索和筛选 |
| 订单与库存割裂 | 发货后依赖人工对表扣库存，容易漏扣或重复 | 订单状态与库存扣减联动，并写入库存流水 |
| 补货判断依赖经验 | 不清楚在途需求与安全库存的真正缺口 | SKU 维度计算待发货量、安全库存与现有库存的差额 |
| 数据难复盘 | 手工表格难以快速汇总和导出 | 运营看板、条件筛选、排序、分页与 Excel 数据交换 |
| 协作权限不清晰 | 共享表格人人可改，风险操作难约束 | 员工、管理员、超级管理员三级权限边界 |
| 新人环境搭建成本高 | Python、Conda、依赖版本容易出错 | Windows 环境初始化脚本与可复现的依赖清单 |

## 在线演示

无需安装即可体验：

| 页面 | 在线入口 | 演示重点 |
| --- | --- | --- |
| 数据看板 | [打开首页](https://leone037.github.io/TK-WMS/) | 订单状态汇总、产品数量、低库存 SKU 预警 |
| 订单管理 | [打开订单页](https://leone037.github.io/TK-WMS/orders.html) | 店铺、状态、日期筛选，排序与分页 |
| 仓储库存 | [打开库存页](https://leone037.github.io/TK-WMS/inventory.html) | 产品组展开 SKU、库存不足标记与采购建议 |
| 登录页面 | [打开登录页](https://leone037.github.io/TK-WMS/login.html) | 登录流程与表单交互演示 |
| 管理后台 | [打开管理后台](https://leone037.github.io/TK-WMS/admin.html) | 用户角色、系统公告、数据维护界面演示 |

> 登录页演示账号：`demo_admin` / `demo2027`。登录校验为前端流程模拟，管理后台所有控件均为只读或禁用状态，不会写入数据。

### 界面截图

以下截图来自上述在线演示，使用合成数据，不包含任何真实业务信息。

| 订单管理 | 仓储库存 |
| :---: | :---: |
| [![订单管理](docs/screenshots/orders.png)](https://leone037.github.io/TK-WMS/orders.html) | [![仓储库存](docs/screenshots/inventory.png)](https://leone037.github.io/TK-WMS/inventory.html) |
| 多条件筛选、排序与分页 | 产品组 → SKU 分层与补货建议 |

| 登录页演示 | 管理后台演示 |
| :---: | :---: |
| [![登录页演示](docs/screenshots/login.png)](https://leone037.github.io/TK-WMS/login.html) | [![管理后台演示](docs/screenshots/admin.png)](https://leone037.github.io/TK-WMS/admin.html) |
| 预填演示账号与登录流程展示 | 用户角色、系统公告与数据维护界面 |

## 核心功能

- **运营数据看板**：汇总累计订单、待发货、已发货、已完成、已取消、产品组数量与低库存 SKU 数量。
- **订单上传与查询**：支持按 `TK001 / TK002 / TK003` 文件名规则识别店铺并导入 CSV；以“订单号 + 店铺 + SKU”为业务键增量新增或更新，返回新增、更新、跳过数量。
- **订单状态跟踪**：统一管理待发货、已发货、已完成、已取消等状态，支持按状态、店铺和日期范围筛选订单。
- **产品分组与 SKU 变体**：按“父级产品 → SKU 规格/色号”组织库存，维护现有库存、安全库存、成本价和采购链接。
- **安全库存预警**：当现有库存低于安全库存时标记预警，并结合待发货数量给出 SKU 级建议采购量。
- **库存联动与库存日志**：订单进入发货/完成状态以及手动调整库存时写入 `stock_logs`；公开演示对写操作进行了只读收敛。
- **角色权限**：员工、管理员、超级管理员三级权限，按接口入口进行角色校验。
- **Excel / CSV 数据交换**：产品与库存数据支持 Excel 导入导出，用户数据支持 Excel 导出与角色导入，订单支持 CSV 批量导入。
- **管理后台**：用户与角色管理、系统公告维护、危险操作区域（清空订单）等能力集中在后台。
- **一键环境配置**：原始 Windows 版本提供环境初始化脚本，自动检查或安装 Miniconda、创建 `tk_env` 并安装依赖。

> 完整业务版提供上述写操作和真实权限控制；公开在线演示只展示脱敏后的只读页面，不包含真实业务数据库和写入入口。

## 技术栈

| 层次 | 技术 | 用途 |
| --- | --- | --- |
| 后端 | Python 3.10+、Flask | Web 应用与 REST API |
| 数据访问 | Flask-SQLAlchemy、SQLAlchemy | ORM、模型定义、多数据库绑定 |
| 数据库 | SQLite | 轻量部署、单机业务数据存储 |
| 认证与表单 | Flask-Login、Flask-WTF、WTForms | 会话登录、登录表单校验与 CSRF 防护 |
| 数据处理 | pandas、openpyxl | CSV / Excel 导入导出 |
| 前端 | Jinja2、Vue 3、Bootstrap 5、Bootstrap Icons | 模板渲染、交互组件与响应式界面 |
| 部署与交付 | Gunicorn、Docker、Render 配置、GitHub Pages | 服务运行、容器化与只读在线演示 |

## 架构与设计

> 以下架构描述的是完整业务版；公开在线演示是脱敏后的只读静态展示版本。

### 系统架构

```mermaid
flowchart LR
    B["浏览器<br/>Jinja2 · Vue 3 · Bootstrap 5"]

    subgraph APP["Flask 应用层"]
        AUTH["认证与权限<br/>Flask-Login"]
        DASH["运营看板"]
        ORDER["订单管理<br/>CSV 导入 · 查询 · 状态"]
        STOCK["库存管理<br/>产品组 · SKU · 预警"]
        ADMIN["后台管理<br/>用户 · 公告"]
        EXCEL["数据交换<br/>Excel 导入导出"]
    end

    B -->|"HTTP / JSON"| AUTH
    AUTH --> DASH
    AUTH --> ORDER
    AUTH --> STOCK
    AUTH --> ADMIN
    AUTH --> EXCEL

    subgraph DB["SQLite 数据层 · SQLAlchemy 多 bind"]
        UDB[("users.db<br/>用户与权限")]
        ODB[("orders.db<br/>订单明细")]
        IDB[("inventory.db<br/>产品 · 库存 · 流水 · 配置")]
    end

    AUTH --> UDB
    DASH --> ODB
    DASH --> IDB
    ORDER --> ODB
    ORDER --> IDB
    STOCK --> ODB
    STOCK --> IDB
    ADMIN --> UDB
    ADMIN --> IDB
    EXCEL --> ODB
    EXCEL --> IDB
```

设计取舍：

- **轻量优先**：SQLite 无需额外数据库服务，降低内部工具的部署和运维成本。
- **数据隔离**：用户、订单、库存拆分为三个数据库文件，通过 Flask-SQLAlchemy `BINDS` 管理，权限数据与业务数据边界清晰。
- **请求-响应模型**：页面使用 Jinja2 首屏渲染，Vue 3 负责看板、筛选、分页和交互状态，接口保持简单 HTTP/JSON。

### 数据模型

```mermaid
erDiagram
    USERS {
        int id PK
        string username UK
        string password_hash
        string role
        datetime last_login
    }
    ORDER_ITEMS {
        int id PK
        string order_id
        string shop
        string sku
        string product_name
        string variant_name
        int quantity
        string status
        datetime created_time
    }
    PRODUCT_GROUPS {
        int id PK
        string name UK
        string chinese_name
        string shops
        float cost_price
        string purchase_link
    }
    PRODUCT_VARIANTS {
        int id PK
        int group_id FK
        string sku UK
        string variant_name
        int current_stock
        int safety_stock
        float cost_price
        string purchase_link
    }
    STOCK_LOGS {
        int id PK
        int variant_id FK
        int change
        string reason
        datetime created_at
    }
    SYSTEM_CONFIG {
        int id PK
        string key UK
        text value
    }

    PRODUCT_GROUPS ||--o{ PRODUCT_VARIANTS : contains
    PRODUCT_VARIANTS ||--o{ STOCK_LOGS : records
    PRODUCT_VARIANTS ||--o{ ORDER_ITEMS : matches_by_sku
```

数据一致性说明：

- `product_groups → product_variants → stock_logs` 使用数据库内主外键关联。
- `order_items` 与 `product_variants` 位于不同数据库文件，没有跨库外键，通过 `sku` 和产品名在应用层做逻辑关联。
- 三库分治换取了部署轻量，也意味着跨库一致性需要应用层保证，这也是后续迁移到 PostgreSQL/MySQL 的主要动因。

### 权限设计

| 能力 | 员工 `employee` | 管理员 `admin` | 超级管理员 |
| --- | :---: | :---: | :---: |
| 查看数据看板、订单、库存和公告 | ✅ | ✅ | ✅ |
| 订单导入、订单状态更新、库存调整 | — | ✅ | ✅ |
| 产品库维护、产品/库存 Excel 导入导出 | — | ✅ | ✅ |
| 用户管理、管理后台、清空订单 | — | — | ✅ |

- 认证：Flask-Login 维护登录会话；密码只保存哈希，不保存明文。
- 授权：通过 `admin_required` 与 `super_admin_required` 装饰器在接口入口校验，未满足角色返回 `403`。
- 演示隔离：公开演示自动进入只读访客；登录页仅模拟交互，管理后台控件全部禁用，避免越权操作和真实数据写入。

### 安全库存与库存联动

SKU 级补货建议的核心口径：

```text
待发货数量 P = sum(order_items.quantity where sku = SKU and status = '待发货')
低库存判定   = current_stock < safety_stock
建议采购量   = max(P + safety_stock - current_stock, 0)
```

订单状态进入已发货/已完成时触发库存扣减，并写入库存流水；导入 CSV 时对已存在订单做增量更新，根据状态变化决定是否扣减库存并记录日志。该闭环让库存数据从“手工对表”变为“订单驱动的可追踪状态”。

## AI 辅助开发说明

这个项目不是“让 AI 写完直接上线”，而是把 AI 放进明确的工程流程：**我负责定义问题、规则和验收标准，AI 负责加速实现、补充候选方案和减少重复劳动。** 开发过程中使用 Codex、Cursor 等 AI 编程工具辅助编码和重构。

| 阶段 | 我负责的关键决策 | AI 的作用 | 验收方式 |
| --- | --- | --- | --- |
| 需求拆解 | 梳理订单、SKU、库存、预警和权限的主流程，明确数据口径与角色边界 | 辅助整理边界场景、补全检查清单 | 对照真实业务流程走查 |
| 数据建模 | 设计三库拆分、核心表字段、业务键与关系 | 生成 SQLAlchemy 模型和导入映射草稿 | 人工检查主键、唯一键、关联字段和查询结果 |
| 编码实现 | 定义状态流转、库存扣减规则、接口和页面交互 | 生成样板代码、Jinja 模板、Vue 交互与错误处理草稿 | 人工审查关键 diff，逐项运行联调 |
| 联调测试 | 构造样例数据、复现问题、验证导入与预警逻辑 | 建议测试用例、异常路径和重构方案 | 对比页面结果、接口响应与数据库记录 |
| 部署维护 | 规划环境、配置、日志、备份和交付方式 | 辅助编写脚本、部署说明与排障步骤 | 在实际运行环境验证启动、访问与数据安全 |

AI 协作原则：

- **业务规则由人定义**：库存扣减、安全库存口径、角色边界不能交给模型猜测。
- **AI 生成代码必须可验证**：每次改动通过页面、接口响应或数据库结果确认，不把“看起来对”当成完成。
- **敏感信息不进公开演示**：公开页面只使用合成数据，真实数据库、密钥和日志不进入公开仓库。
- **工程化提速而非跳过工程**：AI 用于提高交付速度，最终对质量、可维护性和上线结果负责的是我。

## 快速开始

### 在线体验（推荐）

直接访问 [TK-WMS 在线演示](https://leone037.github.io/TK-WMS/)，无需安装，约 30 秒即可浏览主要页面。

### 本地运行（授权评审）

> 完整业务源码和真实数据不在公开仓库分发。以下命令启动的是私有只读演示工程（使用合成数据），面向获得访问授权的评审；公开仓库不包含 Flask 后端源码。

```bash
git clone https://github.com/Leone037/tk-wms-showcase.git
cd tk-wms-showcase

# Windows PowerShell
python -m venv .venv
.venv\Scripts\activate

# macOS / Linux 可使用：
# source .venv/bin/activate

pip install -r requirements.txt
python app.py
```

打开 <http://127.0.0.1:5000>。首次启动会自动创建演示数据库并生成合成示例数据。

也可以使用容器运行：

```bash
docker build -t tk-wms-showcase .
docker run --rm -p 7860:7860 tk-wms-showcase
```

打开 <http://127.0.0.1:7860>。

运行冒烟测试：

```bash
python tests/smoke_test.py
```

原始的 Windows 完整业务版还提供环境初始化脚本 `首次启动点我.py` 和启动脚本 `start.bat`，用于自动检查 Miniconda、创建环境并安装依赖（仅随私有源码提供）。

## 已知局限与迭代计划

### 当前局限

| 方面 | 当前状态 | 影响 / 风险 | 下一步 |
| --- | --- | --- | --- |
| 数据库并发 | SQLite 单机数据库 + 三个本地文件 | 高并发写入能力有限，跨库一致性依赖应用层 | 迁移 PostgreSQL/MySQL，梳理跨库事务与一致性 |
| Schema 管理 | 依赖 `db.create_all()` 初始化模型 | 模型字段变化后旧库不会自动升级 | 引入 Alembic 迁移脚本与版本管理 |
| 订单导入 | 当前实际支持 CSV，部分列按位置读取 | 文件格式或列顺序变化容易导致解析问题 | 增加文件格式统一、表头校验、错误行回执与异步导入 |
| 状态幂等 | 状态流转与库存扣减逻辑分散在接口和导入流程 | 复杂流转下需要防止重复扣减 | 抽出领域服务，增加状态机与幂等/回滚测试 |
| 安全加固 | 完整版以会话登录和角色校验为主 | 需要补充 API CSRF、防重放、限流和审计日志 | 统一安全中间件、细粒度权限与操作审计 |
| 可观测性 | 以应用日志为主，缺少指标和告警 | 线上问题定位和容量评估效率有限 | 增加结构化日志、监控指标、告警与健康检查 |
| 测试与 CI | 已有关键流程冒烟验证，自动化覆盖仍可扩展 | 回归依赖人工检查 | 增加 pytest、接口测试、前端 E2E 与 CI 流水线 |
| 在线演示 | 公开版本为只读静态演示 | 不能在线体验真实写入流程 | 在隔离的演示环境部署私有后端，并配置自动重置的合成数据 |

### 迭代路线

| 优先级 | 方向 | 目标 |
| --- | --- | --- |
| P0 | 数据迁移与可靠性 | Alembic 迁移、订单状态机幂等、导入校验、数据库备份 |
| P1 | 数据层升级 | SQLite → PostgreSQL / MySQL，增加索引与查询优化 |
| P1 | 安全与可观测性 | API 鉴权加强、操作审计、限流、结构化日志、健康检查与监控 |
| P2 | 交付工程化 | Docker 化、CI/CD、自动化测试、预发布演练与回滚方案 |
| P2 | 业务拓展 | 多仓调拨、采购单流程、多店铺 API 对接、智能补货与异常订单识别 |

## 演示边界与工程实践

| 对比项 | 公开在线演示 | 完整私有业务版 |
| --- | --- | --- |
| 数据 | 合成示例数据 | 真实业务数据，不对外公开 |
| 访问方式 | 自动进入只读访客 | Flask-Login 登录 + 角色权限 |
| 写操作 | 不开放账务写入；管理控件禁用 | 订单导入、状态更新、库存调整、后台管理 |
| 登录/后台 | 界面与交互流程演示 | 服务端会话认证与权限校验 |
| 源码 | 仅静态前端展示资源 | Flask 后端、真实模板、数据模型与部署配置 |

为了保证公开演示可以安全地放进简历，公开版本额外做了以下处理：

- 使用合成演示数据，不复制真实订单、库存、账号或日志。
- 移除真实凭据与真实数据库路径，关闭 Flask 调试器。
- 将写接口和管理权限收敛为只读展示，管理页面控件全部禁用。
- 前端静态资源本地化，清理自有页面中的注释和 source map 引用。
- 演示工程提供 Gunicorn 启动方式，容器以非 root 用户运行。
- 公开页面不部署 `app.py`、`models.py`、数据库文件或真实模板。

## 联系与说明

- GitHub：[@Leone037](https://github.com/Leone037)
- 在线演示：[https://leone037.github.io/TK-WMS/](https://leone037.github.io/TK-WMS/)
- 适合岗位方向：FDE / AI 应用工程师 / 全栈开发 / 业务系统落地

本项目为个人作品，公开仓库和在线演示用于作品展示与交流。完整后端源码、数据库结构和真实业务数据不公开，也未授予商业复制或再分发许可；第三方依赖遵循各自许可证。
