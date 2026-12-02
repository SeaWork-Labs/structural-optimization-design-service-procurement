# 查询脚本使用说明

## 运行前提

- 运行环境提供 Python 3；脚本仅使用标准库，不会自动安装依赖。
- 通过平台安全凭据机制配置 `BBIAO_API_KEY`。可选配置 `BBIAO_SERVER_URL`；默认服务地址为 `https://gate.gov-bid.com`。脚本不会自动注册或读取对话密钥。
- 默认查询入口：

```text
python scripts/query_bid.py query
```

默认按 Asia/Shanghai 近30个自然日检索全国第1页，每页10条；默认类别为采购意向、招标和中标信息，关键词聚焦结构优化、结构加固、改造及既有建筑结构设计，并以“设计”为包含词。词语组合是技能的召回策略，不是服务端官方分类。

## 条件与模式

可设置 `--area`、`--keyword`、`--include`、`--exclude`、`--company`、`--classes`、`--start-date`、`--end-date`、`--page`、`--page-size`。起止日期必须同时提供。已核实的 Agent 列表接口每页上限为20条，首页默认10条。用户明确要求续页时沿用原查询日期及条件，并以有效 `hasNext` 和返回页码为依据。

近6个月有界分析示例：

```text
python scripts/query_bid.py analysis --area 江苏
```

分析默认近6个日历月，单批最多5页；仅为有限样本，不能据此宣称总体完整。

只生成请求计划，不联网且不读取密钥：

```text
python scripts/query_bid.py query --dry-run
```

真实密钥不得放在命令行参数、普通对话、日志或完整请求 URL 中。

## 输出与失败处理

脚本输出JSON。`query_executed=false` 或 `requests_attempted=0` 表示没有业务请求；`dry-run`仅输出计划。只有HTTP状态、已知业务成功状态、响应结构和分页字段均验证后才处理为查询结果。成功空列表与失败响应区分处理。

鉴权、权限、额度及参数错误直接停止；只读网络临时失败最多补试1次。遇到字段/结构变化交由维护方复核契约，不猜新接口。部分成功时说明已返回数据及未完成页面。

## 接口依据

接口路径、认证、字段、分页和记录口径见同目录 `bbiao-api-contract-v1.112.md`。该契约依据本地标注为 v1.112 的接口材料，不证明接口实时可用、账号有权、额度充足或平台已安装。本次未执行真实业务查询。
