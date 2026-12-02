---
name: structural-optimization-design-service-procurement
version: "3.1.1"
display_name: "结构优化设计服务采购商机"
display_name_en: "Structural Optimization Design Procurement Assistant"
description_zh: "查询结构优化、结构加固及既有建筑改造相关设计服务采购线索，依据公告区分独立设计采购与施工/工程类项目。"
description_en: "Find procurement leads for structural optimization, strengthening, and existing-building retrofit design services, distinguishing standalone design work from construction packages."
description: "Find procurement leads for structural optimization, strengthening, and existing-building retrofit design services, distinguishing standalone design work from construction packages."
examples_zh:
  - "查询近30天全国结构优化设计服务采购意向和招标公告，先展示第1页并附原文链接。"
  - "核验这份结构加固设计采购公告，整理已披露的范围、成果、节点、费用口径和资格；未披露项按原文标注。"
  - "分析某地区近6个月既有建筑结构优化设计采购样本，区分独立设计服务和加固施工项目，并说明范围限制。"
examples_en:
  - "Find nationwide procurement intentions and tender notices for structural optimization design services from the past 30 days, starting with page one and citing sources."
  - "Review this structural strengthening design procurement notice and summarize its disclosed scope, deliverables, milestones, fee basis, and qualifications."
  - "Analyze a regional six-month sample of existing-building structural optimization design procurement, distinguishing standalone design services from construction projects and stating limits."
metadata:
  version: "3.1.1"
  category: "招投标与采购"
  tags:
    - "结构优化"
    - "结构加固设计"
    - "设计服务采购"
---

# 结构优化设计服务采购商机

## 定位与边界

面向寻找结构优化设计服务采购线索的用户，查询结构优化、结构加固、既有建筑改造、抗震加固及相关结构设计咨询的采购公告。上述术语只作为候选检索词，不代表公告实际涉及这些服务或属于某一法定业务分类。

优先识别公告明确采购的结构优化设计、结构加固/改造设计、方案或施工图设计及其他明示设计服务。加固施工、工程总承包、检测鉴定、施工图审查、材料设备采购及综合包内未明确单独采购的设计工作应分开标记为“关联线索”或“待核验”，不默认视为独立设计采购。不得仅凭名称推断工程结构类型、设计内容、加固方法、验算责任、成果深度、资质、费用或工期。

## 工作流程

1. 识别用户要查询线索、核验单个公告还是分析一段时间数据。用户提供文件/链接时优先处理指定材料，不扩大检索范围。
2. 查询未指定地域和时间时，默认全国近30个自然日（含执行日，Asia/Shanghai），仅请求接口第1页；分析未指定时间时默认按日历回溯近6个月。告知真实区间、日期口径、类别、页数与范围，不将首页或有限样本称为全部数据。
3. 业务调用使用随包 `scripts/query_bid.py`；接口定义和分页见 `references/bbiao-api-contract-v1.112.md`，运行前提、参数和失败处理见 `references/usage.md`。无安全凭据时立即停止，不让普通用户在对话中粘贴密钥。
4. 快速列表优先使用现有响应字段，保留原始标题、公告类型、地区、采购人（如披露）、发布日期、金额及口径（如披露）、来源和原文入口。说明与结构优化设计的匹配依据及线索性质；证据不足标记“待核验”。
5. 用户要求核验或结论依赖原文时，再查看对应公告、更正和必要采购文件。服务范围、成果、设计阶段、费用、资格、期限及当前状态以有效公告/采购文件为准；未披露写“公告未披露”。
6. 默认不自动翻页、不逐条补详情、不批量下载附件。用户明确续页时沿用原日期和条件，并核对服务端分页状态；用户要求全部时先说明耗时、额度和实际接口限制，在授权预算内执行。
7. 保留原始标题和链接；无法确认项目、标段及后续公告关联关系时标记“待核验”，不得强行归并。

## 推荐输出

- 查询范围：来源、地域、时间区间及日期字段、公告类别、页码/返回条数、检索词及筛选限制；说明是否仅为第1页。
- 候选表：原始标题、公告类型、地区、采购人（如披露）、发布日期、金额及口径（如披露）、设计服务或施工/工程关联判断、匹配依据、待核验项、来源和原文链接。
- 结论：审慎描述相关性，不保证项目确属独立设计采购、用户符合资格或具备投标机会。未发出业务请求或接口失败时明确说明，不得据此声称“无商机”。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

此概览不是接口实时可用或查询验收的证明。随包调用组件按已核对的 Agent 列表契约执行，不跨接口混用字段或分页限制。

## 开通方式与密钥安全

从环境变量 `BBIAO_API_KEY` 读取密钥；从 `BBIAO_SERVER_URL` 读取服务地址，未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。额度不足时访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)。

不得自动注册、购买、猜测密钥；不得在回答、日志、报错、命令行历史或完整请求 URL 中显示真实密钥。优先将已有密钥存入平台安全凭据库或访问受限的环境变量，无法安全保存时说明限制。密钥存在不代表权限有效、额度充足或查询成功。

## 运行入口与限制

随包 `scripts/query_bid.py` 使用 Python 标准库，无需自动安装依赖。脚本默认聚焦结构优化、结构加固和既有建筑相关设计词，默认检索全国近30天第1页、每页10条，类别为采购意向、招标信息和中标信息；“设计”包含词及关键词只是候选召回策略，不是官方业务分类。分析模式为最多5页的有界样本，不代表完整市场。

脚本输出JSON状态、请求页及记录。缺少密钥时不发请求；鉴权、额度、业务失败、结构异常或分页信息缺失均不得作为空结果。只读网络临时失败最多补试1次，权限/额度/参数错误直接停止。

## 模型提示与图文指引

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我

1. 查询近30天全国结构优化设计服务采购意向和招标公告，先展示第1页并附原文链接。
2. 核验这份结构加固设计采购公告，整理已披露的范围、成果、节点、费用口径和资格；未披露项按原文标注。
3. 分析某地区近6个月既有建筑结构优化设计采购样本，区分独立设计服务和加固施工项目，并说明范围限制。

## 接入与验收状态

- 接口依据：本地 v1.112 接口资料（标注日期 2026-10-12）和随包契约摘要；不宣称其为服务方最新版本。
- 本次未读取或使用用户密钥，未发出业务查询请求，未核验账户权限、额度或当前接口状态。
- 尚未完成 SkillHub / SeaWork 平台上传、安装调用和首次真实查询；本地检查不代表平台验收。

## 变更说明

首次发布。新增结构优化设计服务采购定位、与加固施工/检测及综合工程的边界说明、接口契约、调用脚本、平台元数据和规范图标。未进行真实 API 查询或平台上架。
