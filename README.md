# OpenHarmony 系统日志智能聚合分析工具

面向 OpenHarmony 与 Hi3861 设备日志的课程实践项目。系统将设备日志转换为结构化记录，通过时间窗口聚合、规则与统计评分识别异常，输出可追溯的根因分析报告，并在网页看板中展示日志、环境曲线、异常分布及告警信息。

公开版本基于 2026 年 11 月 21 日的前后端整合版，包含分析端源码、网页前端、Hi3861 固件应用代码、模拟数据与技术文档。配套技术文档从同一项目上一整合版本补齐。

## 功能

- 从日志文件回放、模拟器或真实串口采集设备日志。
- 解析日志级别、模块、故障码、序号和温湿度光照等字段。
- 按时间窗口聚合，计算异常分数，聚类相近故障窗口。
- 使用规则引擎生成根因报告，支持可选的大模型分析与证据引用校验。
- 在网页展示日志检索、时间线、环境曲线、设备状态、异常窗口和报告。
- 支持控制台、文件、Webhook 与邮件告警，包含去重、冷却和限流策略。
- 提供 Hi3861 固件应用源码及 SDK 集成配置。

## 技术栈

Python 3.10+、Python 标准库 HTTP 服务、HTML、CSS、JavaScript、串口通信、OpenAI 兼容 SDK，以及 Hi3861 / CMSIS-RTOS2 的 C 语言固件应用。

## 快速体验

通过仓库页面的 Code → Download ZIP 下载并解压，在项目根目录打开终端。

默认回放模式使用随仓库提供的模拟日志，Python 标准库即可运行。

```bash
python tools/dashboard_server.py --host 127.0.0.1 --port 8080 --no-auto-analyze
```

浏览器打开 http://127.0.0.1:8080 。

使用实时模拟器体验持续输入的日志。

```bash
python tools/dashboard_server.py --host 127.0.0.1 --port 8080 --live-sim --no-auto-analyze
```

按 Ctrl+C 停止服务。

## 离线分析与报告

以下命令只使用规则引擎分析模拟数据。

```bash
python tools/openharmony_log_sim.py --selftest
python tools/analyze_demo.py --input eval/dataset/d2_v2.log --no-llm --max-reports 3 --out-dir reports
```

报告保存到 `reports/`，看板可展示这些报告。

## 串口与可选大模型功能

使用真实串口或大模型接口前，建议创建虚拟环境并安装依赖。

```bash
python -m venv .venv
python -m pip install -r requirements.txt
```

请使用已激活的虚拟环境，或直接调用 `.venv` 中的 Python。真实设备模式需要 Hi3861 开发板、匹配的固件和实际串口号。

```bash
python tools/dashboard_server.py --live --com COM3 --no-auto-analyze
```

大模型和邮件功能使用 `.env.example` 中列出的环境变量。按需复制为 `.env` 并填写自己的服务凭据。仓库只提供空凭据模板。未配置大模型时使用规则降级模式。

## 目录

| 目录 | 内容 |
| --- | --- |
| agri_logger | 日志解析、窗口聚合、异常分析与告警模块 |
| web | 网页看板、接口契约和离线样例 |
| tools | 看板服务、串口采集、模拟器和离线分析工具 |
| eval/dataset | 模拟日志及评测标注 |
| firmware | Hi3861 固件应用与 SDK 集成配置 |
| docs | 需求、日志格式、接口及实现说明 |
| reports | 由公开模拟日志生成的示例报告 |

## 技术文档

- [接口说明](docs/14-api-interface-spec.md)
- [数据格式](docs/15-data-formats.md)
- [前端开发说明](docs/16-frontend-dev-guide.md)
- [日志规范](docs/02-log-spec.md)
- [Python 分析流程](docs/05-python-pipeline.md)
- [根因分析与大模型调用](docs/06-llm-analysis.md)
- [告警功能](docs/13-alerting.md)
- [固件集成](firmware/README.md)
- [原项目实验说明](docs/project-guide.md)

## 数据来源与运行范围

快速体验与公开报告使用模拟器数据。真实串口数据需要连接自己的开发板重新采集。固件需要在匹配的 HiSpark SDK 与开发工具链中集成编译，具体步骤见固件文档。公开验证覆盖模拟器、离线分析与本地看板，硬件编译和实体板运行需在相应设备环境中验证。

## 项目来源

这是课程协作项目的公开整理版本，保留前后端整合成果及原有源码声明。协作上游为 [bratatata526/Open-Harmony](https://github.com/bratatata526/Open-Harmony)，具体模块与接口可查阅仓库技术文档。
