# 股票深度分析增强系统

基于 AKShare 的 A股+港股 深度分析工具，支持微信推送。

## 功能

| 模块 | 说明 | A股 | 港股 |
|------|------|-----|------|
| 财务指标 | PE/PB/ROE/净利率/同比增速 | ✅ | ✅ |
| 技术分析 | MACD/RSI/布林带/均线/趋势 | ✅ | ✅ |
| 资金异动 | 主力/超大单/大单净流入 | ✅ | ❌ |
| 基本面透视 | 营收/利润/业绩/分红 | ✅ | ✅ |
| DCF估值 | 现金流折现+安全边际 | ✅ | ❌ |
| 微信推送 | PushPlus HTML卡片摘要 | ✅ | ✅ |

## 快速开始

### 安装依赖

```bash
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple akshare pandas numpy
```

### 运行

```bash
# 分析单只股票
STOCK_LIST=601899 python3 stock_enhanced.py

# 分析全部9只（默认）
python3 stock_enhanced.py

# 关闭微信推送
PUSHPLUS_TOKEN=0 python3 stock_enhanced.py
```

### 环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `STOCK_LIST` | 601899,000426,002714,000582,688063,688122,09868,01810,01788 | 逗号分隔的股票代码 |
| `PUSHPLUS_TOKEN` | 已配置 | PushPlus 微信推送 Token，设为 0 关闭 |
| `REPORT_DIR` | ./reports | 报告输出目录 |

## 默认股票列表

| 代码 | 名称 | 市场 |
|------|------|------|
| 601899 | 紫金矿业 | A股 |
| 000426 | 兴业银锡 | A股 |
| 002714 | 牧原股份 | A股 |
| 000582 | 北部湾港 | A股 |
| 688063 | 派能科技 | 科创板 |
| 688122 | 西部超导 | 科创板 |
| 09868 | 小鹏集团-W | 港股 |
| 01810 | 小米集团-W | 港股 |
| 01788 | 国泰君安国际 | 港股 |

## 注意事项

- 东方财富接口在非交易时段（盘后/周末）可能不可用
- 建议在交易时间（9:30-15:00）运行，数据最完整
- 脚本内置 3 次重试 + 递增等待机制，应对接口限流

## 致谢

- 数据源：[AKShare](https://github.com/akfamily/akshare)
- 推送服务：[PushPlus](https://www.pushplus.plus/)
- 参考项目：[daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)
