# FinRobot

面向金融场景的多智能体（AI Agent）开源平台，支持金融数据抓取、分析推理、报告生成与可视化展示。

本仓库包含两条主线：

- `finrobot`：Agent 框架与研究实验（Notebook/策略实验）
- `finrobot_equity`：可落地的股票研报系统（CLI + Web）

---

## 1. 项目概览

FinRobot 将 LLM、金融数据源、任务编排与工具调用结合，目标是构建可执行的金融智能体系统。  
你可以用它完成：

- 公司基本面分析与多维指标处理
- 自动生成股票研究报告（HTML/PDF）
- 通过 Web 界面提交任务并查看结果
- 在 Notebook 中快速验证 Agent 工作流

---

## 2. 目录结构

```text
FinRobot-master/
├── finrobot/                     # 核心 Agent 库（agents/data_source/functional）
├── finrobot_equity/              # Equity 研报模块（analysis engine + FastAPI web）
├── tutorials_beginner/           # 入门示例 notebook
├── tutorials_advanced/           # 进阶示例 notebook
├── experiments/                  # 实验脚本（投资组合、多因子等）
├── configs/                      # 配置样例
├── deploy.sh                     # 一键部署脚本（启动/停止 web）
├── run_web_app.py                # Web 启动入口
├── requirements.txt              # 核心依赖
├── requirements-equity.txt       # Equity 模块依赖
├── OAI_CONFIG_LIST               # LLM 配置文件（本地）
├── config_api_keys               # 金融 API 配置文件（本地）
└── README.md
```

---

## 3. 架构设计

### 3.1 `finrobot` 核心框架

- `agents/`：智能体定义与工作流编排
- `data_source/`：金融数据接入（如 FMP、Finnhub、SEC、yfinance 等）
- `functional/`：功能模块（分析、图表、文本、量化）
- `toolkits.py` / `utils.py`：工具与公共方法

适合二次开发、学术实验、策略原型验证。

### 3.2 `finrobot_equity` 研报系统

包含两层：

- `core/`：分析引擎（拉取数据 -> 计算处理 -> LLM 生成文本 -> 报告渲染）
- `web_app/`：FastAPI Web 层（任务入口、模板渲染、数据库、管理接口）

核心流水线：

1. `generate_financial_analysis.py` 生成中间分析文件（CSV/JSON/TXT）
2. `create_equity_report.py` 生成最终 HTML 报告
3. 可选 `generate_pdf_report.py` 生成 PDF

---

## 4. 环境要求

- Python 3.10（推荐）
- Linux / macOS / WSL（Windows 建议 WSL）
- 建议使用虚拟环境（conda 或 venv）

---

## 5. 快速开始（推荐：Equity Web）

### 5.1 创建并激活虚拟环境

```bash
python3 -m venv venv
source venv/bin/activate
```

或：

```bash
conda create -n finrobot python=3.10 -y
conda activate finrobot
```

### 5.2 安装依赖

```bash
pip install -U pip
pip install -r requirements-equity.txt
```

如需开发 `finrobot` 核心包：

```bash
pip install -e .
```

### 5.3 配置 API Key

```bash
cp finrobot_equity/core/config/config.ini.example finrobot_equity/core/config/config.ini
```

编辑 `finrobot_equity/core/config/config.ini`：

```ini
[API_KEYS]
fmp_api_key = YOUR_FMP_API_KEY
openai_api_key = YOUR_OPENAI_API_KEY
adanos_api_key = YOUR_ADANOS_API_KEY  ; 可选
```

### 5.4 启动 Web

```bash
chmod +x deploy.sh
./deploy.sh start
```

访问：`http://127.0.0.1:8001`

### 5.5 中英文语言切换

Web 界面支持中英文切换，点击右上角的 **EN/中** 按钮即可切换语言。语言偏好会自动保存。

---

## 6. 配置国内大模型 API（如阿里云通义）

默认支持 OpenAI API，可通过修改配置文件使用国内大模型：

编辑 `finrobot_equity/core/config/config.ini`：

```ini
[API_KEYS]
fmp_api_key = YOUR_FMP_API_KEY
openai_api_key = YOUR_国内API_KEY
openai_base_url = https://dashscope.aliyuncs.com/compatible-mode/v1
openai_model = qwen-plus
```

常用国内模型配置：
- **阿里云通义**：base_url: `https://dashscope.aliyuncs.com/compatible-mode/v1`，model: `qwen-plus`
- **SiliconFlow**：base_url: `https://api.siliconflow.cn/v1`，model: `deepseek-ai/DeepSeek-V2`
- **DeepSeek**：base_url: `https://api.deepseek.com/v1`，model: `deepseek-chat`

常用命令：

```bash
./deploy.sh status
./deploy.sh stop
./deploy.sh restart
./deploy.sh install
```

---

## 6. 命令行生成研报（CLI）

### Step 1: 生成财务分析数据

```bash
python finrobot_equity/core/src/generate_financial_analysis.py \
  --company-ticker NVDA \
  --company-name "NVIDIA Corporation" \
  --config-file finrobot_equity/core/config/config.ini \
  --peer-tickers AMD INTC \
  --generate-text-sections
```

### Step 2: 生成报告

```bash
python finrobot_equity/core/src/create_equity_report.py \
  --company-ticker NVDA \
  --company-name "NVIDIA Corporation" \
  --analysis-csv output/NVDA/analysis/financial_metrics_and_forecasts.csv \
  --ratios-csv output/NVDA/analysis/ratios_raw_data.csv \
  --config-file finrobot_equity/core/config/config.ini
```

---

## 7. 核心 Agent/Notebook 使用

1. 安装核心依赖：`pip install -e .`
2. 配置：
  - `OAI_CONFIG_LIST`（OpenAI 模型配置）
  - `config_api_keys`（数据源 Key）
3. 打开教程目录：
  - `tutorials_beginner/`
  - `tutorials_advanced/`

---

## 8. 常见问题

### 8.1 启动失败或端口占用

- 查看状态：`./deploy.sh status`
- 停止旧进程：`./deploy.sh stop`
- 换端口启动：`WEB_PORT=8002 ./deploy.sh start`

### 8.2 API 报错

- 检查 `config.ini` 是否存在且键名正确
- 确认 OpenAI/FMP Key 可用、配额与权限正常

### 8.3 依赖冲突

- 删除旧虚拟环境后重建
- 先升级 pip：`pip install -U pip`
- 再执行 `pip install -r requirements-equity.txt`

---

## 9. 适用场景

- 自动化股票研究报告
- 金融多智能体流程验证
- 教学/研究中的金融 LLM Agent 实验
- 从 Notebook 原型迁移到 Web 服务

---

## 10. 免责声明

本项目仅用于研究与学习，不构成任何投资建议。  
金融市场有风险，请在专业人士指导下进行决策。

---

## 11. License

Apache-2.0。详见 `LICENSE`。