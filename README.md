# 国际法院（ICJ / 世界法院）：联合国主要司法机关、国家间争端和平解决与咨询意见

- 日期 / date: 2026-12-11 11:17 (Asia/Shanghai)
- 学科 / field: Peace（和平奖轨道 / Peace Prize track）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

> 诚实边界：本仓库记录的是一个「本年度有望获得诺贝尔奖」的**选题调研**。「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`Topic.lean` 中的 `sorry` 不代表已完成证明。

## 研究背景

国际法院（International Court of Justice，ICJ，俗称「世界法院」World Court）是联合国的主要司法机关，院址设于荷兰海牙的和平宫（Peace Palace）。法院依据《国际法院规约》开展工作，而该《规约》是《联合国宪章》的组成部分。法院于 1945 年 6 月旧金山会议随宪章签署设立，1946 年 4 月开始运作，取代了自 1922 年起在同一和平宫运作的常设国际法院（Permanent Court of International Justice, PCIJ，由国际联盟于 1920 年设立）。

法院承担两项职能：其一，**争端解决（contentious function）**——依据国际法解决各国提交给它的法律争端；其二，**咨询职能（advisory function）**——对获得正当授权的联合国机关和专门机构提交的法律问题发表咨询意见。法院由 15 名法官组成，任期九年，由联合国大会和安全理事会分别独立选举产生，每三年改选三分之一；法官不代表其国籍国政府，而是以独立法官身份行事，其组成须反映世界各大文化与主要法系。诉讼管辖以当事国同意为基础（特别协议或接受强制管辖的声明）；当案件当事国在法院中没有本国国籍法官时，可选派专案法官（judge ad hoc）参与审理。

在《联合国宪章》第六章和平解决争端的框架下，国际法院为国家间法律争端提供了一个司法、以同意为基础的和平解决渠道，与通过谈判、调解、仲裁等方式并列，被视为以法律方式避免武力冲突的制度支柱。需要强调，国际法院机构本身**迄今尚未获得诺贝尔和平奖**；本课题亦须与设于海牙、追究个人国际刑事责任的国际刑事法院（ICC，依条约设立、不属于联合国系统）相区分——ICC 审判个人的战争罪、危害人类罪与灭绝种族罪，而 ICJ 裁判国家之间的法律争端。

## 待解命题

本课题为制度—历史类（和平/国际法）议题，不含可数学化的定理。待考察的开放命题可表述为：

> 以司法裁判方式、基于国家同意的国际法院争端解决机制，是否在长期内降低了国家间法律争端升级为武装冲突的风险，并通过判例与咨询意见逐步巩固国际法的可预期性与和平解决争端的规范地位？

该命题属于经验与制度评估，本仓库不提供证明，仅以 `Topic.lean` 中的占位 `sorry` 标记为开放目标。

## 预期贡献

- 梳理 ICJ 的设立脉络（1945 宪章、1946 运作、PCIJ 前身）、组织构成与两项职能，作为国家间司法和平解决争端的制度样本。
- 为研究「法律解决—政治解决—避免武力」之间的关系提供可追溯的官方事实底稿。
- 厘清 ICJ（国家间争端）与 ICC（个人刑事责任）两类海牙司法机构的分工，避免概念混淆。

## 局限与风险

- ICJ 管辖以国家同意为前提，部分国家未接受强制管辖，判决执行依赖国家自愿与安理会机制，存在「有法可依、无力强制」的局限。
- 法院工作量、积案与大国接受度受政治环境影响，其实际威慑效果难以量化，不宜夸大为独立的和平保证。
- ICJ 是否会被提名或获得诺贝尔和平奖，提名记录保密 50 年，外界无法核实；本仓库不作任何获奖预测。
- 本方向为制度机构类，缺乏可由 Lean 4 形式化的数学陈述，`candidateStatement` 为占位 stub。

## 关键资料 References

1. 国际法院官网《法院的历史与职责》（英文，History and role of the Court）：https://icj-cij.org/sites/default/files/documents/the-court-at-a-glance-en.pdf
2. 国际法院官网《国际法院》中文概览（两项职能、15 名法官、规约地位）：https://icj-cij.org/sites/default/files/the-court-at-a-glance/the-court-at-a-glance-ch.pdf
3. 联合国数字图书馆《The International Court of Justice: Handbook》（1945 年 6 月设立、1946 年 4 月运作、与 ICC 的区分）：https://digitallibrary.un.org/record/4060802/files/1415365-EN.pdf
4. ICJ 五十周年新闻稿（1945-06-26 旧金山签署、1945-10-24 生效、1946-04 开幕时间线）：https://www.icj-cij.org/sites/default/files/press-releases/1/11401.pdf

## 仓库结构

```
.
├── README.md        # 中文摘要（本文件）
├── README.en.md     # 与中文逐条对齐的英文摘要
├── Topic.lean       # Lean 4 开放命题 stub（sorry 为未完成证明的开放目标）
├── lakefile.toml    # Lake 配置，lean_lib 名 NobelDaily
├── lean-toolchain   # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md     # 0.1.0 初始条目（中英双语）
```

## 许可 / License

本仓库以 Apache-2.0 许可发布；内容为公开资料整理，不代表相关机构立场。
