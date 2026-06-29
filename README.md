# AI 驱动的跨域知识聚合与智能导航系统

AI Knowledge Aggregator and Intelligent Navigation System（简称 AKINS）是一个面向技术研究者、数据科学家及开源贡献者的高密度外链资源整合平台。项目定位为“结构化技术资源的可编程入口”，通过人工精选与自动化校验结合的方式，将分散于全球各顶级域名下的高质量工具、数据集、实时流与学术镜像进行语义化归类。目标用户包括需要快速定位异构数据源的算法工程师、维护多源信息看板的运维团队，以及从事数字人文或网络拓扑分析的学术人员。本项目不提供内容存储，仅作为 URL 元数据的可信索引层，解决技术社区中“资源发现滞后”与“外链失效不可追溯”的核心痛点。

## 功能概览

- **智能外链健康度监控**：对收录的每一条 URL 执行每日可用性探测，自动标记响应码异常或 TLS 证书过期的节点，并在仪表板中高亮预警。

- **多维标签与全文检索**：支持按地理区域、数据类别、更新频率、协议类型等维度过滤外链；内置轻量级倒排索引，允许对 URL 元数据描述进行模糊匹配。

- **自动化元数据抓取**：对每个外链执行无头浏览器快照，提取页面标题、描述、Open Graph 属性及关键 content-type，用于生成动态预览卡片。

- **自定义分类看板**：用户可将任意外链拖拽至个人看板，并添加私有标签或注释；看板支持 JSON 导入导出，便于团队共享导航配置。

- **外链变更历史审计**：记录每一条 URL 的元数据变更轨迹（包括标题修改、状态码变化、响应时间波动），提供按时间轴的差分对比视图。

- **RESTful API 网关**：提供完整的只读 API 接口，支持按标签、正则表达式或更新批次批量获取外链集合，方便下游流水线集成。

- **批量导入与去重合并**：支持通过 CSV 或纯文本列表批量新增外链，系统自动识别重复条目并合并元数据，保留最早收录时间戳。

## 应用场景

- **技术周刊与简报自动化生成**：编辑团队可使用本系统的标签过滤功能，快速提取本周新增的“AI 训练数据集”或“低延迟 API 网关”类外链，配合变更历史审计模块生成带时间戳的简报底稿。

- **多源实时数据看板搭建**：数据工程师可将本系统作为统一的外链字典，通过 RESTful API 定时拉取最新分类列表，动态渲染公司内部的数据源监控大屏，避免硬编码 URL 导致的维护灾难。

- **学术论文参考文献网络分析**：研究人员可利用本项目的批量导入功能，将论文脚注中的大量域名导入系统，通过健康度监控快速甄别已失效的引用链接，从而在提交终稿前进行针对性修正。

- **开源项目 README 外链托管**：开源维护者可将本系统作为“上游资源索引”的中转层，仅需在项目文档中引用本系统的分类看板链接，即可实现外链的统一更新，无需频繁修改 README 中的散落 URL。

## 快速开始

以下步骤适用于 Linux / macOS 环境，Windows 用户建议使用 WSL2 或 Git Bash。

```bash
# 1. 克隆项目仓库至本地
git clone https://github.com/akins-org/akins-core.git
cd akins-core

# 2. 安装 Python 依赖（建议使用虚拟环境）
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt

# 3. 初始化本地 SQLite 元数据库并执行首次外链快照
python manage.py migrate
python manage.py snapshot --batch 22-51

# 4. 启动开发调试服务器
python manage.py runserver --host 0.0.0.0 --port 8080
```

访问 `http://localhost:8080/dashboard` 即可看到本批次收录的外链聚合视图。生产部署请参考 `deploy/nginx.conf` 与 `systemd/akins.service` 模板。

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---------|---------|------|
| Python | 3.10 – 3.12 | 核心运行时，低于 3.10 将无法使用 match-case 语法 |
| SQLite | 3.35.0+ | 内嵌数据库，用于存储元数据及审计日志，生产环境建议迁移至 PostgreSQL |
| Node.js | 18.x LTS | 仅用于前端资产构建（Tailwind + Vue 3），后端运行无需 |
| Redis | 7.0+ | 可选，用于外链健康度探测任务队列及缓存预热 |
| Nginx | 1.24+ | 生产环境反向代理与静态资源压缩推荐 |
| Chromium | 115+ | 用于无头浏览器快照，若缺失将降级为纯 HEAD 请求探测 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|-----------|
| 用户手册 | `/docs/user-guide/` | 如何注册看板、导入外链、设置标签与告警阈值 |
| 运维指南 | `/docs/ops/` | 如何配置健康度探测频率、清理过期快照、迁移数据库 |
| API 参考 | `/docs/api/v1/` | 鉴权方式、分页参数、过滤器语法以及错误码表 |
| 架构设计 | `/docs/architecture/` | 模块解耦策略、插件化抓取器设计、缓存失效模型 |

## 资源列表

### 本批次核心数据源（第 22/51 批）

以下链接均为项目自动快照的目标站点，涵盖体育数据聚合、地理信息查询与赛事预测辅助领域。所有 URL 保持用户提供的原始格式：

scy.asia
scz.asia
soccer365.asia
betscore.asia
fbst.asia
fsc.asia

### 第三方工具与社区镜像（内置示例）

本系统默认预置一批用于测试的健康探测目标，用户可在首次启动后通过管理界面删除或替换。

## 项目结构

```
akins-core/
├── akins/                          # 核心应用包
│   ├── aggregator/                 # 外链聚合与去重引擎
│   │   ├── dedupe.py              # 基于相似度哈希的去重算法
│   │   └── fetcher.py             # 异步 HTTP 抓取器（含重试与退避策略）
│   ├── api/                       # RESTful 接口版本控制
│   │   ├── v1/                    # 当前稳定版路由
│   │   └── v2/                    # 实验性 streaming 端点
│   ├── models/                    # SQLAlchemy 实体与迁移脚本
│   │   ├── url_record.py          # 外链主表定义
│   │   └── audit_log.py           # 变更历史追踪模型
│   ├── probe/                     # 健康度探测调度模块
│   │   ├── checker.py             # 多协议检查器（HTTP/HTTPS/SSH）
│   │   └── scheduler.py           # APScheduler 周期性任务配置
│   └── web/                       # Flask 蓝图与前端路由
│       ├── dashboard/             # 管理员看板界面
│       └── public/                # 只读公开视图（无需鉴权）
├── config/                        # 环境变量与配置文件
│   ├── development.toml
│   ├── production.toml
│   └── test.toml
├── deploy/                        # 容器化与系统服务模板
│   ├── docker-compose.yml         # 含 Redis + PostgreSQL 开发栈
│   ├── nginx.conf                 # 限流与 gzip 预配置
│   └── systemd/                   # akins.service 守护进程文件
├── docs/                          # 完整文档源码（Sphinx 构建）
├── scripts/                       # 运维辅助工具
│   ├── import_csv.py              # 批量导入第三方外链列表
│   └── expire_cleanup.py          # 清理失效快照文件
├── tests/                         # 单元测试与集成测试
│   ├── conftest.py
│   └── test_probe/                # 模拟网络故障的测试用例
├── .env.example                   # 环境变量参照模板
├── Makefile                       # 常用命令快捷方式（lint/test/run）
└── README.md                      # 本文档
```

## 贡献指南

1. 查阅 `docs/architecture/plugin-design.md` 理解抓取器插件接口规范，然后从 `akins/aggregator/fetcher.py` 中派生新的自定义抓取类。

2. 在 `tests/test_probe/` 目录下新增对应的模拟数据文件，确保覆盖率不低于 85%。执行 `make test` 验证本地全部用例通过。

3. 提交 Pull Request 之前，请运行 `make format`（使用 black + isort）和 `make lint`（使用 flake8 + mypy）进行代码风格与类型检查。

4. 若新增外部依赖，需同步更新 `requirements.txt` 与 `pyproject.toml`，并在 `docs/user-guide/installation.md` 中补充安装注意事项。

5. 所有提交信息请遵循 Conventional Commits 规范（`feat:`, `fix:`, `docs:`, `chore:` 等），并关联对应 Issue 编号。

## 常见问题

**问：外链健康度探测是否会误判带有反爬机制的站点？**

答：系统默认采用 HEAD 请求为主、GET + 无头浏览器为辅的三级探测策略。对于返回 429 或 403 的站点，系统会自动降低探测频率并记录“疑似反爬”标记，不会将其直接判定为失效。用户可在管理后台手动调整该站点的探测间隔或白名单策略。

**问：如何迁移至 PostgreSQL 并获得更好的并发性能？**

答：在 `config/production.toml` 中设置 `database_url = "postgresql://user:pass@host/db"`，随后执行 `python manage.py migrate --db-target prod`。系统会在首次启动时自动执行 schema 迁移，现有 SQLite 数据可通过 `python manage.py export --format json` 导出后再导入。

**问：API 的速率限制默认是多少？如何调整？**

答：默认未鉴权的公共端点限制为每分钟 30 次请求，已登录用户为每分钟 120 次。调整值可在 `config/development.toml` 的 `[api.rate_limit]` 段修改，修改后需要重启 `api` 子进程生效。

## 许可证

MIT License

Copyright (c) 2026 AKINS Organization

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

> 外链数量: 6 | 生成时间: 2026-06-29 23:26:00
