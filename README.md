# WebResource Aggregator for Niche Business Directories

WebResource Aggregator (WRA) is a command-line interface (CLI) tool and metadata harvesting system designed for crawling, indexing, and presenting structured business directory resources from small-to-medium enterprise (SME) verticals. The project targets data engineers, SEO researchers, and business intelligence analysts who need to aggregate domain-specific referral links from fragmented web directories without writing custom scrapers for each source.

WRA solves the problem of manual link discovery by providing a unified plugin-based crawler that extracts canonical URLs, response latency metrics, and HTTP status histories from a curated list of business catalog domains. The system stores results in local SQLite or exports to JSON Lines for downstream ETL pipelines.

## 功能概览

- **Multi-Source Concurrent Harvesting** – Spawn asynchronous HTTP clients to fetch up to 5 domains simultaneously with configurable timeout and retry policies.
- **Canonical URL Normalization** – Strip tracking parameters, enforce HTTPS, and resolve redirect chains to produce deduplicated resource endpoints.
- **Response Metadata Enrichment** – Record server type, content-length, last-modified header, and SSL certificate expiry for each harvested URL.
- **Structured Export Pipeline** – Output data as JSON Lines, CSV, or SQLite dump with schema validation against predefined resource catalog models.
- **Plugin-Based Domain Adapters** – Implement domain-specific parsing logic for non-standard directory layouts without modifying core crawler engine.
- **Resource Liveness Probing** – Perform periodic HEAD requests to detect 404, 503, or timeout events, generating alert logs for stale entries.
- **Batch Tagging and Annotation** – Assign custom labels (e.g., "ecommerce", "logistics", "bridal") to each URL through a YAML configuration file.
- **Rate Limit and Robots.txt Compliance** – Automatically cache and respect robots.txt directives for each target domain to avoid blocking.

## 应用场景

1. **Competitive SEO Backlink Audit** – A digital marketing agency uses WRA to monitor which niche directories link to competing e-commerce sites, then exports the JSON report to Tableau for gap analysis.

2. **Business Directory Health Check** – An IT administrator at a regional trade association runs WRA weekly to verify that all member business URLs (listed on portals like bjcjl.com) return 200 OK, automatically flagging dead links.

3. **Data Pipeline Ingestion for Lead Generation** – A sales intelligence startup configures WRA to crawl bridal and wedding service directories (kirabridal.com, zqwed.com) daily, feeding fresh URLs into a CRM enrichment service.

## 快速开始

```bash
# Clone the repository with submodules
git clone https://github.com/webresource-dev/webresource-aggregator.git
cd webresource-aggregator

# Install dependencies using pip and set up virtual environment
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Run the crawler with default configuration (targets all 5 preconfigured domains)
python -m wra.cli harvest --domains all --output ./data/export.jsonl --concurrency 3
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python 3.9+ | 是 | 核心解释器，低于此版本不支持异步运行时 asyncio.run |
| aiohttp 3.8.4+ | 是 | 提供异步 HTTP 客户端和连接池管理 |
| beautifulsoup4 4.12+ | 是 | 用于解析非结构化 HTML 目录页面中的链接 |
| sqlite3 (系统自带) | 是 | 本地缓存 robots.txt 和 URL 访问历史 |
| pandas 2.0+ | 否 | 仅当需要导出为 Parquet 格式时安装 |
| lxml 4.9+ | 否 | 加速 HTML 解析，替代内置 html.parser |
| pytest 7.0+ | 否 | 运行单元测试套件 (tests/ 目录) |
| robotsparser 1.1+ | 是 | 解析并评估 robots.txt 规则 |
| certifi 2023.7+ | 是 | 提供更新的 SSL 根证书用于 HTTPS 请求 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 概念 | docs/architecture.md | WRA 的插件系统如何工作？适配器与核心爬虫的交互契约是什么？ |
| 操作 | docs/configuration.md | 如何编写 domains.yaml 文件来添加自定义 URL？并发限制和超时参数如何调优？ |
| 参考 | docs/api/cli.md | `harvest`、`probe`、`export` 三个子命令的完整参数列表和示例 |
| 故障排查 | docs/troubleshooting.md | 遇到 SSL 证书错误、重定向循环或被目标域屏蔽时应采取哪些步骤 |

## 资源列表

本节收录项目默认配置中预置的五个业务目录域名。所有 URL 在首次运行时通过 robots.txt 验证并加入爬虫队列。

行业目录聚合层

- https://www.wby0014.com
- https://www.bjcjl.com

垂直婚庆服务层

- https://www.kirabridal.com
- https://www.zqwed.com

综合商业名录层

- https://www.srz-corp.com

## 项目结构

```
webresource-aggregator/
├── wra/                               # 主包目录
│   ├── cli/                           # CLI 命令实现层
│   │   ├── __init__.py                # 注册 argparse 子命令
│   │   └── harvest.py                 # 实现 harvest 命令的事件循环
│   ├── core/                          # 核心爬虫与调度逻辑
│   │   ├── crawler.py                 # Crawler 类：管理异步 session 和任务队列
│   │   ├── robots.py                  # RobotsCache: 持久化 robots.txt 规则
│   │   └── normalizer.py              # Canonical URL 规范化 (去除 # 和 ? 片段)
│   ├── adapters/                      # 域名特定解析插件
│   │   ├── base.py                    # BaseAdapter 抽象类
│   │   ├── wby0014.py                 # 针对 www.wby0014.com 的目录列表提取
│   │   ├── bjcjl.py                   # 针对 www.bjcjl.com 的链接清洗逻辑
│   │   └── kirabridal.py              # 针对 kirabridal.com 的 meta 标签读取
│   ├── export/                        # 输出序列化模块
│   │   ├── jsonl.py                   # 逐行 JSON 写入
│   │   └── sqlite_store.py            # 写入 resources 表 (url, status, fetch_time)
│   └── utils/                         # 辅助函数
│       ├── http_helpers.py            # 带重试的 request 包装器
│       └── ssl_checker.py             # 获取证书过期时间
├── config/                            # 运行时配置目录
│   └── domains.yaml                   # YAML 定义 5 个目标 URL 及其标签 (wby0014, bjcjl, etc.)
├── tests/                             # 单元测试
│   ├── test_crawler.py                # Mock aiohttp 测试并发限制
│   └── test_adapters.py               # 验证每个适配器的解析输出
├── data/                              # 运行时生成的数据目录 (git ignored)
│   ├── cache/                         # robots.txt 缓存文件
│   └── export/                        # 默认输出位置
├── requirements.txt                   # 依赖列表 (aiohttp, beautifulsoup4, robotsparser)
├── setup.py                           # 安装入口，定义 console_script 'wra'
└── README.md                          # 本文件
```

## 贡献指南

1.  **添加新的域名适配器**：在 `wra/adapters/` 下创建 `yourdomain.py`，继承 `BaseAdapter` 并实现 `extract_links(html: str) -> List[str]` 方法。然后在 `domains.yaml` 中将该域名映射到你的适配器类名。

2.  **运行完整的验证套件**：在提交拉取请求之前，执行 `tox` 或手动运行 `pytest tests/ --cov=wra`。确保测试环境中已安装 `pytest-cov`，且所有针对现有五个 URL 的模拟测试保持通过。

3.  **更新文档字符串和类型标注**：所有公共函数必须包含 Google 风格 docstring 和参数类型标注。使用 `mypy wra/` 进行静态类型检查，使用 `--strict` 模式下不应产生警告。

4.  **签署开发者原产地证书 (DCO)**：每个提交必须包含 `Signed-off-by` 行（使用 `git commit -s`），以证明您有权贡献该代码。项目不接受未签名的提交。

## 常见问题

**问：爬虫是否会自动处理目标网站的反爬机制，例如验证码或 IP 封禁？**  
答：不会。WRA 仅遵守 robots.txt 且仅使用单个固定用户代理。对于 www.bjcjl.com 这类可能实施动态速率限制的站点，我们建议用户在配置文件中设置 `requests_per_second: 0.5` 并启用 `random_delay` 参数。项目不实现代理轮换或验证码求解。

**问：资源列表中的某个域名（例如 www.srz-corp.com）返回 5xx 错误，系统会如何处理？**  
答：爬虫会记录错误类型（连接错误、超时或 HTTP 5xx）并标记该 URL 的 `last_status` 为错误代码。在后续的 `wra probe --stale 7` 命令中，系统会重新尝试最多 3 次。如果连续七天失败，该 URL 会进入 `data/failed_endpoints.log`，但不会自动从配置中移除。用户可以手动编辑 `domains.yaml` 注释掉该条目。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 18:54:35
