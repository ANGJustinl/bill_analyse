# bill_analyse  📊 账单分析工具

一个功能强大的个人账单分析工具，支持支付宝和微信账单的自动读取、合并、分析和可视化报告生成。

## ✨ 功能特性

- 📥 **多平台账单读取**：支持支付宝和微信账单的自动解析
- 🔄 **智能数据合并**：自动标准化和合并不同平台的账单数据
- 📊 **深度数据分析**：按交易分类统计收支情况，支持多维度分析
- 📝 **Markdown报告生成**：自动生成详细的账单分析报告，包含统计图表和明细
- 🎯 **灵活过滤**：自动过滤无效交易记录
- 🔍 **详细记录追踪**：可查看每个分类下的具体交易明细

## 🚀 快速开始

### 环境要求

- Python >= 3.12
- uv (推荐的包管理工具)

### 安装

1. 克隆项目仓库：
```bash
git clone <repository-url>
cd 2025_FinTechathon
```

2. 安装依赖：
```bash
# 使用 uv (推荐)
uv sync

# 或使用 pip
pip install -e .
```

### 使用方法

#### 方式一：作为 Python 模块运行

```bash
python -m bill_analyse.main
```

#### 方式二：直接运行脚本

```bash
python scripts/bill_analyse.py
```

#### 自定义文件路径

修改 [`main.py`](bill_analyse/main.py:396) 中的文件路径：

```python
# 文件路径配置
alipay_path = Path('./scripts/alipay.csv')
wechat_path = Path('./scripts/wechat.csv')
merged_path = Path('./scripts/合并账单.csv')
report_path = Path('./scripts/账单分析报告.md')
```

## 📋 账单格式要求

### 支付宝账单

- 格式：CSV 文件
- 编码：GBK
- 跳过行数：前 24 行（包含账单头部信息）
- 必需列：交易订单号、交易分类、交易对方、对方账号、商品说明、收/支、金额、收/付款方式、交易状态、备注、交易时间

### 微信账单

- 格式：CSV 文件
- 编码：UTF-8
- 跳过行数：前 16 行（包含账单头部信息）
- 列映射：
  - 交易单号 → 交易订单号
  - 交易类型 → 交易分类
  - 商品 → 商品说明
  - 金额(元) → 金额
  - 支付方式 → 收/付款方式
  - 当前状态 → 交易状态

## 🏗️ 项目结构

```
2025_FinTechathon/
├── bill_analyse/           # 核心代码模块
│   └── main.py            # 主程序入口
├── scripts/               # 脚本和数据文件
│   ├── bill_analyse.py    # 独立运行脚本
│   ├── alipay.csv         # 支付宝账单示例
│   ├── wechat.csv         # 微信账单示例
│   ├── 合并账单.csv        # 合并后的账单
│   └── 账单分析报告.md     # 生成的分析报告
├── pyproject.toml         # 项目配置文件
├── uv.lock               # 依赖锁定文件
└── README.md             # 项目说明文档
```

## 🔧 核心模块

### [`BillConfig`](bill_analyse/main.py:23)
账单处理配置类，定义标准列名、平台特定配置和过滤规则。

### [`BillReader`](bill_analyse/main.py:52)
账单读取器，负责读取和标准化支付宝和微信账单数据。

### [`BillProcessor`](bill_analyse/main.py:153)
账单处理器，实现账单合并和数据清洗功能。

### [`BillAnalyzer`](bill_analyse/main.py:201)
账单分析器，提供统计分析和数据查询功能：
- [`get_summary()`](bill_analyse/main.py:222)：获取收支摘要统计
- [`analyze_by_category()`](bill_analyse/main.py:239)：按交易分类统计
- [`get_category_details()`](bill_analyse/main.py:252)：获取特定分类的详细记录

### [`MarkdownReportGenerator`](bill_analyse/main.py:264)
Markdown 报告生成器，自动生成包含以下内容的分析报告：
- 📊 收支摘要总览
- 💸 消费类型分析（带占比）
- 💵 收入类型分析（带占比）
- 📋 完整收支明细表

## 📊 报告示例

生成的报告包含以下部分：

1. **账单摘要**：总支出、总收入、结余、交易笔数
2. **消费类型分析**：各类消费的金额和占比统计
3. **收入类型分析**：各类收入的金额和占比统计
4. **详细交易记录**：每个分类下的具体交易明细
5. **完整收支明细**：按时间排序的所有交易记录

## 🛠️ 依赖项

- `pandas >= 2.3.3`：数据处理和分析
- `loguru >= 0.7.3`：日志记录
- `openpyxl >= 3.1.5`：Excel 文件支持

## 📝 开发说明

### 自定义配置

可以通过修改 [`BillConfig`](bill_analyse/main.py:23) 类来自定义：

```python
config = BillConfig(
    alipay_skiprows=24,           # 支付宝跳过行数
    alipay_encoding='GBK',        # 支付宝文件编码
    wechat_skiprows=16,           # 微信跳过行数
    exclude_income_expense=['不计收支', '/']  # 过滤的收支类型
)
```

### 日志配置

程序使用 loguru 进行日志记录，默认级别为 INFO。可以修改日志配置：

```python
logger.add(
    lambda msg: print(msg, end=""),
    format="...",
    level="DEBUG"  # 修改日志级别
)
```

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

本项目采用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。

## 👨‍💻 作者

ANGJustinl - 2025.11.04

## 📮 联系方式

如有问题或建议，请通过以下方式联系：
- 提交 GitHub Issue
- 发送邮件至项目维护者

---

**注意**：使用本工具前，请确保账单文件的隐私安全，建议在本地环境运行，避免上传敏感财务数据到公共平台。
