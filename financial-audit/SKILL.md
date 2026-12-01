---
name: financial-audit
description: "面向 FA 内部融资前财务复核，适用于三表勾稽、财务脱水、收入质量、应收回款及资金预警；按行业与阶段出具 Excel 指标、年内全年预测、重大预警及适用的科目关系 SVG；含制造业－科技成长期精简指标。"
---

# 财务审计

以已取得报表和业务证据复核列报、盈利质量与资金风险。主展示只报有数据支持的重大事项；不把资料缺失、轻微触线或猜测升级为预警。

## 按阶段执行

1. **初读并确认。** 先看三表期间、主体和业务线索，按[原表归档与取数](references/source-mapping.md)用脚本输出简表和关键格，不反复读入全表。再按[制作前确认](references/revenue-basis.md#制作前确认)合并一轮问题，复用用户已确认信息，只问会改变判断的事实。有存货余额时，在这轮确认是否参照交易性金融资产折算存货用于现金支撑测算；若可以，再确认适用范围和折算倍数。确认前可归档、复算和准备取数，不编排正式交付；用户沉默不等于确认。
2. **勾稽、收入检查与脱水。** 按[三表勾稽](references/warnings.md#三表及数据勾稽)核对报表，再按[收入判断](references/revenue-basis.md#基准卡与三项判断)检查毛利率同类可比性、收入确认和总额／净额，按[脱水规则](references/dewatering.md)建立调整桥。先处理主体、期间和收入，再处理成本、利润、资产和现金。只计入可证实、可计量的调整；「评估指标」仍按原报输入，已证实的调整进入底稿及适用预警。融资主张和早期里程碑有数据时按相关章节验证。
3. **定级。** 按[预警规则](references/warnings.md#正式报告门槛)核对异常事实、严重性和实质影响，考虑反向证据；同源合并，等级与证据状态分开。现金风险按 [D09](references/dewatering.md#d09-可用现金债务与资金消耗)核对视同现金和到期付款，净资产风险按 [W12](references/warnings.md#w12-资不抵债)判断。无重大异常不凑事项。
4. **交付与验收。** 默认交付 Excel 和适用 SVG；先读[交付与验收](references/deliverables.md)，制作对应页时再读[指标与组合图](references/metrics-and-charts.md)、[主题与排版](references/theme-and-source-sheets.md)。在最终文件上分别验收取数、公式、图表和视觉。用户明确指定其他格式时遵照执行。

## 规则归属

- 原表保留原坐标，由脚本批量归档，不重编；取数、单位和证据定位只按[原表归档与取数](references/source-mapping.md)。所有分析页、图及预警数字统一引用「来源与计算」。
- 先选指标模板：制造业且处于科技成长期，用[制造业－科技成长期指标](references/manufacturing-tech-growth.md)取代通用清单；其他项目沿用[通用指标](references/metrics-and-charts.md#通用指标块)。所有模板共用[当期年度测算](references/metrics-and-charts.md#当期年度测算口径)与组合图规则。行业模板的经营现金支撑月与 D09 的偿付压力测算分开，不混用分母；正式预警只用实际证据。
- 工作表顺序、展示边界、风险卡片、SVG 和交付放行只按[交付与验收](references/deliverables.md)。规则寻源或遇到口径冲突时再读[来源与取舍](references/sources.md)。
