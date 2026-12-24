# build应用开发 — 开发摘要

## 已完成

已完成员工培训申请单的表单、单据头与参训员工分录配置，支持员工姓名带出工号、参训状态默认值、保存/提交/审核流程及单据编号、分录行数和员工姓名等校验；元数据已同步到应用目录。当前仅完成开发配置核对，业务操作尚未在页面验收。

需求范围见[需求文档](员工培训申请单-PRD.md)。

## 实现说明

- 预计费用字段沿用平台金额字段默认值，新建时可能显示为 0；尚未在页面确认是否需改为空白展示。
- 单据编号唯一性校验已配置为跨全量数据校验并设置重复提示，但“是否包含暂存数据”的平台属性未能保存；两张暂存单据的唯一性拦截效果需在业务验收时确认。
- 分录必录、员工姓名必填的实际页面提示文案及保存、提交、审核的状态流转尚未执行业务运行验收。
- 单据未启用主业务组织约束，申请部门与所属部门按组织档案直接选择。

## 访问入口

| 页面 | 表单预览 URL | 列表预览 URL |
| --- | --- | --- |
| 员工培训申请单 | [https://feature.kingdee.com:1026/feature_vb/?formId=kdtest_train_apply&amp;aiv=e54b3d37](<https://feature.kingdee.com:1026/feature_vb/?formId=kdtest_train_apply&aiv=e54b3d37>) | [https://feature.kingdee.com:1026/feature_vb/?formId=bos_list&amp;type=list&amp;billFormId=kdtest_train_apply&amp;aiv=c227322c](<https://feature.kingdee.com:1026/feature_vb/?formId=bos_list&type=list&billFormId=kdtest_train_apply&aiv=c227322c>) |
