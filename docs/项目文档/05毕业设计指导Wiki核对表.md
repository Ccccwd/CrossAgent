# 2023 级毕业设计指导 Wiki 核对表

2026-12-22 核读[公开 Wiki](https://github.com/apoxo2014/graduation-design-guide/wiki)全部 37 份 Markdown，Wiki 提交 `1e2a0ff`。另核对[主仓库](https://github.com/apoxo2014/graduation-design-guide)的 34 份 Markdown，目录树 `d37ecbd`。29 份内容完全一致，4 份仅模板路径不同，另有 README 导航。模板实际位于[模板目录](https://github.com/apoxo2014/graduation-design-guide/tree/main/模板)。写作总索引提及的讲解转写稿不在这两份公开清单内。

本页记录公开指导及其对当前工作的影响。2026-12-22 用户已确认采用 Wiki 开题要求、仓库结构和 HTML 演示形式。各项提交仍以本届学校正式通知、模板及导师明确意见为准。未据此变更既有需求或发布权限。

2026-12-25 核对 Wiki 提交 `d8e9c23` 中更新的[开题报告要求](https://github.com/apoxo2014/graduation-design-guide/wiki/开题报告)及新增的[开题报告 Markdown 模板](https://github.com/apoxo2014/graduation-design-guide/wiki/开题报告Markdown模板)。本次仅更新开题相关条目。

## B-5 与当前项目

课题全称为**基于大模型智能体的跨境电商多语言客服助手设计与实现**，共 25 字，与现有题目一致。题目页列为工学、中文毕业论文、企事业单位委托、单人，研究方向为智能问答和自然语言处理。未指定技术栈，也未单独标明参考文献采用的算法类或开发类口径。

- 基础功能包括商品与店铺知识库、意图识别、自动回复、多语言对话和客服对话界面。
- 题目允许扩展多轮上下文、低置信度转人工、热点统计、质量评估。单商家跨时区接待、异步回传、知识更新、反馈与记忆的取舍仍看[项目需求](01需求与业务流程.md)。不因题目页列为扩展就删减既有方案。

## 先核对开题材料

1. 2026-12-07 前的师生确认及诚信承诺书签署状态未从本地核实。开题答辩窗口为 2026-12-26 至 2027-01-02，须参加并完成任务书和开题报告，具体时间和形式按组内通知。时间表未把可运行系统列为开题提交物。
2. [开题过程稿](../陈伟栋-02-开题报告.md)按新版模板分为背景和意义、国内外研究现状、研究内容与关键问题、研究方案、时间安排、论文提纲、参考文献七部分。保留五项文件头，纯文本 Markdown 无封面，不嵌 Word 图。正文至少 3000 字，写作指导建议 4500–6000 字。学校四栏仅在归档转换时使用。
3. 研究背景与意义分写，研究内容按将来时表述，关键问题列 2–3 个。研究方案保留技术路线、环境、架构及测试，图 1、图 2 用相对链接指向独立 SVG。第五部分按日期列进度，第六部分列论文提纲，按用户确认保留五章、二级标题。归档时，第一、二部分合入学校第一栏，第三部分入第二栏，第四、五部分入第三栏，第七部分入第四栏。第六部分提纲按现有 Word 稿暂作附录，提交位置以导师要求为准。
4. 任务书、开题按项目现用纯开发类口径均至少 15 篇，外文至少 5，近三年至少 3。算法类为 20、8、5。正文页统一规定 15、5、3。写作页提到的阅读 10 篇以上另计。现有[文献笔记](04文献调研记录.md)不能代替学生本人阅读和核验，实际引用按材料逐份计算。
5. 文献调研还需核对同类产品的功能、性能、成本和用户体验，以及系统架构、前后端和关键技术。已有论文按论点取舍，未发现可靠的成本或性能数据时保留未知，不写推测数字。

## 仓库与提交口径

- 指南要求源代码在 `code/`，正式过程稿在 `docs/`，图片等在 `assets/`，根 README 记录题目、学生、老师和材料状态。六份稿件按姓名、编号和文档名命名，依次为 01 任务书、02 开题报告、03 文献综述、04 论文正文、05 开题答辩讲稿、06 论文答辩讲稿。文件开头用 YAML 标题目、学生、完整学号、文档类型和指导老师，正文允许按章拆分。
- 指南规定文档和演示提交用 `docs:` 前缀，区分新增、自主更新、按指导修订。代码按改动性质用 `feat:`、`fix:`、`refactor:` 等。过程稿用 Markdown，归档时前四份转 Word，删除模板说明性红字。
- 仓库规范指定两套 HTML 演示，分别以 `slides/proposal-defense/index.html` 和 `slides/thesis-defense/index.html` 为入口，提到从 main 根目录部署 GitHub Pages。写作页称 PPT，建议沿用其内容和讲述方法，载体按仓库规范准备。发布前核实含学号资料是否会对外可见。
- 已建立六份过程稿、源码和资源目录及两套 HTML 入口。2026-12-26 用户确认提交范围按当前 [.gitignore](../../.gitignore) 执行。学校模板、附件和 Word 稿可随过程稿提交。当前仅根目录的 AGENTS.md 受该文件名规则限制。未启用 Pages。
- [代码仓库规范](https://github.com/apoxo2014/graduation-design-guide/wiki/代码仓库规范)列出独立的 03 文献综述并要求归档转换。[时间安排](https://github.com/apoxo2014/graduation-design-guide/wiki/2023级-各环节时间安排)要求 1 月 19 日自查时完成正文内文献综述。[绪论写作](https://github.com/apoxo2014/graduation-design-guide/wiki/绪论写作)要求从综述提炼现状分析。已核本地正文模板的示例目录，未见明确指定独立综述章。保留一份过程稿，按阶段提炼使用，另行上传要求待通知。
- 《总结与参考文献》建议按年份倒排，《论文》和《开题报告写作》要求按首次引用顺序。建议先按首次引用顺序制作，定稿对照学校模板并请导师确认。资料库现有讨论编号不直接用于正文。
- 实现章节要求真实截图和有业务含义的数据。本项目建议在授权或脱敏条件下使用系统实际运行截图，避免公开顾客原始记录。未核实数据要求前保留现有隐私约定。

## 后续时间表

| 时间（2027 年） | 学生侧关注事项 |
| --- | --- |
| 1 月 19 日 | 导师自查。准备修订后的开题、任务书及正文中的文献综述 |
| 3 月 4 日 | 学院抽查 5%–8%，被抽查者提交阶段系统并做 5 分钟汇报 |
| 4 月 6–13 日 | 系统验收，必须参加。时间表列总评为导师 40%、系统验收 30%、答辩 30% |
| 4 月 20 日前 | 初稿上传并联系导师修改 |
| 5 月 1 日 24 时前 | 导师确认终版并完成上传，进入查重、AIGC 检测及盲审等流程 |
| 5 月 14 日 8 时前、17 日 | 盲审未通过者参加院内终审，17 日确定答辩名单 |
| 5 月 18–21 日 | 正式答辩，按意见在一周内修改上传终稿 |
| 5 月 28 日前 | 学院确定优秀论文推荐名单 |

## 逐页索引

题目页链接指向主仓库内内容完全一致的文件，便于打开带空格的题名。其余链接指向 Wiki。其他 14 个题目仅作范围对照。

| 页面 | 核读要点 |
| --- | --- |
| [Home](https://github.com/apoxo2014/graduation-design-guide/wiki/Home) | 学院毕业设计公开指导入口，不含个人指导记录 |
| [_Sidebar](https://github.com/apoxo2014/graduation-design-guide/wiki/_Sidebar) | 通用规范、模板和年级材料的导航 |
| [2023级-各环节时间安排](https://github.com/apoxo2014/graduation-design-guide/wiki/2023%E7%BA%A7-%E5%90%84%E7%8E%AF%E8%8A%82%E6%97%B6%E9%97%B4%E5%AE%89%E6%8E%92) | 2023 级时间表和评分构成，节点见上文 |
| [2023级-题目库](https://github.com/apoxo2014/graduation-design-guide/wiki/2023%E7%BA%A7-%E9%A2%98%E7%9B%AE%E5%BA%93) | A 批 8 题、B 批 7 题。B-5 属于 B 批 |
| [2023级-B-5 多语言客服助手](https://github.com/apoxo2014/graduation-design-guide/blob/main/%E9%A2%98%E7%9B%AE%E5%BA%93/B-5%20%E5%A4%9A%E8%AF%AD%E8%A8%80%E5%AE%A2%E6%9C%8D%E5%8A%A9%E6%89%8B.md) | 本项目。题目、研究方向、功能边界见上文 |
| [代码仓库规范](https://github.com/apoxo2014/graduation-design-guide/wiki/%E4%BB%A3%E7%A0%81%E4%BB%93%E5%BA%93%E8%A7%84%E8%8C%83) | 统一管理代码、过程稿和演示。命名、版本控制与公开风险见上文 |
| [任务书](https://github.com/apoxo2014/graduation-design-guide/wiki/%E4%BB%BB%E5%8A%A1%E4%B9%A6) | 任务说明、任务要求、参考文献、起止日期和进度。时间按实际填写 |
| [开题报告](https://github.com/apoxo2014/graduation-design-guide/wiki/%E5%BC%80%E9%A2%98%E6%8A%A5%E5%91%8A) | 开题最低字数和模板栏目，须与写作指导合看 |
| [开题报告 Markdown 模板](https://github.com/apoxo2014/graduation-design-guide/wiki/开题报告Markdown模板) | 开题过程稿七部分及文件头，归档时再转换为学校 Word 模板 |
| [开题报告写作](https://github.com/apoxo2014/graduation-design-guide/wiki/%E5%BC%80%E9%A2%98%E6%8A%A5%E5%91%8A%E5%86%99%E4%BD%9C) | 研究现状、关键问题、技术路线、架构图、精确进度、测试及论文提纲 |
| [文献综述写作](https://github.com/apoxo2014/graduation-design-guide/wiki/%E6%96%87%E7%8C%AE%E7%BB%BC%E8%BF%B0%E5%86%99%E4%BD%9C) | 系统开发类同时比较产品与技术。按类别归纳，再给出自己的判断。单段综述摘要交代范围、发现和见解，参考文献须实际引用 |
| [AI工具使用规范](https://github.com/apoxo2014/graduation-design-guide/wiki/AI%E5%B7%A5%E5%85%B7%E4%BD%BF%E7%94%A8%E8%A7%84%E8%8C%83) | 披露实际工具名、用途、使用部位和生成建议。本人核实、校验并重写。不得直接复制大段生成文字或将 AI 列为作者、合作者。签字上传，承诺正文不得删改 |
| [模板下载](https://github.com/apoxo2014/graduation-design-guide/wiki/%E6%A8%A1%E6%9D%BF%E4%B8%8B%E8%BD%BD) | 公开仓库含任务书、开题、AI 责任书、正文模板。本次未核对二进制模板版本 |
| [论文写作指导](https://github.com/apoxo2014/graduation-design-guide/wiki/%E8%AE%BA%E6%96%87%E5%86%99%E4%BD%9C%E6%8C%87%E5%AF%BC) | 写作指导总索引，引用的讲解转写稿未在公开目录找到 |
| [论文](https://github.com/apoxo2014/graduation-design-guide/wiki/%E8%AE%BA%E6%96%87) | 正文至少 1 万字。中英文摘要与关键词、图目录、表目录、目录、正文、总结展望、参考文献、致谢。图题在下、表题在上，按章编号。版式详查原页 |
| [摘要与关键字](https://github.com/apoxo2014/graduation-design-guide/wiki/%E6%91%98%E8%A6%81%E4%B8%8E%E5%85%B3%E9%94%AE%E5%AD%97) | 正文摘要单段，说明动机、工作、方法、效果，重点是工作和方法。约 5 个规范关键词，兼顾业务与技术 |
| [绪论写作](https://github.com/apoxo2014/graduation-design-guide/wiki/%E7%BB%AA%E8%AE%BA%E5%86%99%E4%BD%9C) | 第 1 章约两页，以小标题和论证段展开背景、现状，再列研发内容和章节安排。背景与现状合计至少一页 |
| [需求分析写作](https://github.com/apoxo2014/graduation-design-guide/wiki/%E9%9C%80%E6%B1%82%E5%88%86%E6%9E%90%E5%86%99%E4%BD%9C) | 第 2 章覆盖业务、用户和系统需求。用户需求开头放功能模块图，用例与用户故事一一对应。系统需求画线框图并说明交互跳转、控件约束。前端补充用户分析 |
| [总体设计写作](https://github.com/apoxo2014/graduation-design-guide/wiki/%E6%80%BB%E4%BD%93%E8%AE%BE%E8%AE%A1%E5%86%99%E4%BD%9C) | 第 3 章画终端、服务器、网络和外部 API，建议 Visio 导出 PNG。逻辑分层不写框架名。接口汇总后列参数与 JSON 示例。UI 分要素，实体关系用文字或类图，逻辑表逐列说明 |
| [开发实现与测试](https://github.com/apoxo2014/graduation-design-guide/wiki/%E5%BC%80%E5%8F%91%E5%AE%9E%E7%8E%B0%E4%B8%8E%E6%B5%8B%E8%AF%95) | 第 4 章呈现技术与目录、核心功能实机截图、前端页面结构及脚本、后端流程或伪代码。列接口测试、功能用例、覆盖情况及代表性结果 |
| [总结与参考文献](https://github.com/apoxo2014/graduation-design-guide/wiki/%E6%80%BB%E7%BB%93%E4%B8%8E%E5%8F%82%E8%80%83%E6%96%87%E7%8C%AE) | 总结成果并如实写局限及展望。参考文献排序与正文页冲突，见上文 |
| [答辩PPT](https://github.com/apoxo2014/graduation-design-guide/wiki/%E7%AD%94%E8%BE%A9PPT) | 答辩建议 7–8 分钟，图示配口述。多项内容先汇总再举例，具体场次服从组内安排 |
| [装订与提交](https://github.com/apoxo2014/graduation-design-guide/wiki/%E8%A3%85%E8%AE%A2%E4%B8%8E%E6%8F%90%E4%BA%A4) | 答辩稿与附件分开，综述和开题分别简装。答辩前提交可供评分的版本，答辩后按意见修改 |
| [合作项目](https://github.com/apoxo2014/graduation-design-guide/wiki/%E5%90%88%E4%BD%9C%E9%A1%B9%E7%9B%AE) | 仅多人协作时说明分工、接口和个人工作量。B-5 为单人课题 |
| [2023级-A-1 亚马逊竞品评论智能分析插件](https://github.com/apoxo2014/graduation-design-guide/blob/main/%E9%A2%98%E7%9B%AE%E5%BA%93/A-1%20%E4%BA%9A%E9%A9%AC%E9%80%8A%E7%AB%9E%E5%93%81%E8%AF%84%E8%AE%BA%E6%99%BA%E8%83%BD%E5%88%86%E6%9E%90%E6%8F%92%E4%BB%B6.md) | 亚马逊评论情感和主题分析，浏览器插件要求仅属该题 |
| [2023级-A-2 对话式商品搜索与对比推荐系统](https://github.com/apoxo2014/graduation-design-guide/blob/main/%E9%A2%98%E7%9B%AE%E5%BA%93/A-2%20%E5%AF%B9%E8%AF%9D%E5%BC%8F%E5%95%86%E5%93%81%E6%90%9C%E7%B4%A2%E4%B8%8E%E5%AF%B9%E6%AF%94%E6%8E%A8%E8%8D%90%E7%B3%BB%E7%BB%9F.md) | 跨平台商品检索、属性对比与推荐，可借鉴属性建模 |
| [2023级-A-3 浏览器插件商务数据采集与分析系统](https://github.com/apoxo2014/graduation-design-guide/blob/main/%E9%A2%98%E7%9B%AE%E5%BA%93/A-3%20%E6%B5%8F%E8%A7%88%E5%99%A8%E6%8F%92%E4%BB%B6%E5%95%86%E5%8A%A1%E6%95%B0%E6%8D%AE%E9%87%87%E9%9B%86%E4%B8%8E%E5%88%86%E6%9E%90%E7%B3%BB%E7%BB%9F.md) | 浏览器采集模板、分页与导出，不要求客服采集外部数据 |
| [2023级-A-4 内容管理与大模型的科研项目成果管理系统](https://github.com/apoxo2014/graduation-design-guide/blob/main/%E9%A2%98%E7%9B%AE%E5%BA%93/A-4%20%E5%86%85%E5%AE%B9%E7%AE%A1%E7%90%86%E4%B8%8E%E5%A4%A7%E6%A8%A1%E5%9E%8B%E7%9A%84%E7%A7%91%E7%A0%94%E9%A1%B9%E7%9B%AE%E6%88%90%E6%9E%9C%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F.md) | 科研成果抽取与审核，人工确认思路可参考 |
| [2023级-A-5 开源工作流引擎的科研项目过程管理系统](https://github.com/apoxo2014/graduation-design-guide/blob/main/%E9%A2%98%E7%9B%AE%E5%BA%93/A-5%20%E5%BC%80%E6%BA%90%E5%B7%A5%E4%BD%9C%E6%B5%81%E5%BC%95%E6%93%8E%E7%9A%84%E7%A7%91%E7%A0%94%E9%A1%B9%E7%9B%AE%E8%BF%87%E7%A8%8B%E7%AE%A1%E7%90%86%E7%B3%BB%E7%BB%9F.md) | 科研项目流程定制，未要求 B-5 另接流程引擎 |
| [2023级-A-6 制造业数字化智能基座](https://github.com/apoxo2014/graduation-design-guide/blob/main/%E9%A2%98%E7%9B%AE%E5%BA%93/A-6%20%E5%88%B6%E9%80%A0%E4%B8%9A%E6%95%B0%E5%AD%97%E5%8C%96%E6%99%BA%E8%83%BD%E5%9F%BA%E5%BA%A7.md) | 制造业多数据源查询与建模，独立课题 |
| [2023级-A-7 党建工作数字化平台](https://github.com/apoxo2014/graduation-design-guide/blob/main/%E9%A2%98%E7%9B%AE%E5%BA%93/A-7%20%E5%85%9A%E5%BB%BA%E5%B7%A5%E4%BD%9C%E6%95%B0%E5%AD%97%E5%8C%96%E5%B9%B3%E5%8F%B0.md) | 党建任务与知识问答，独立课题 |
| [2023级-A-8 AI智能财报分析平台](https://github.com/apoxo2014/graduation-design-guide/blob/main/%E9%A2%98%E7%9B%AE%E5%BA%93/A-8%20AI%E6%99%BA%E8%83%BD%E8%B4%A2%E6%8A%A5%E5%88%86%E6%9E%90%E5%B9%B3%E5%8F%B0.md) | 财报指标抽取、风险识别与报告，独立课题 |
| [2023级-B-1 商品上架资料自动生成系统](https://github.com/apoxo2014/graduation-design-guide/blob/main/%E9%A2%98%E7%9B%AE%E5%BA%93/B-1%20%E5%95%86%E5%93%81%E4%B8%8A%E6%9E%B6%E8%B5%84%E6%96%99%E8%87%AA%E5%8A%A8%E7%94%9F%E6%88%90%E7%B3%BB%E7%BB%9F.md) | 商品上架文案与检查，独立课题 |
| [2023级-B-2 成本核价与利润测算工具](https://github.com/apoxo2014/graduation-design-guide/blob/main/%E9%A2%98%E7%9B%AE%E5%BA%93/B-2%20%E6%88%90%E6%9C%AC%E6%A0%B8%E4%BB%B7%E4%B8%8E%E5%88%A9%E6%B6%A6%E6%B5%8B%E7%AE%97%E5%B7%A5%E5%85%B7.md) | 成本核价与利润测算，独立课题 |
| [2023级-B-3 Listing多语言生成与本地化工具](https://github.com/apoxo2014/graduation-design-guide/blob/main/%E9%A2%98%E7%9B%AE%E5%BA%93/B-3%20Listing%E5%A4%9A%E8%AF%AD%E8%A8%80%E7%94%9F%E6%88%90%E4%B8%8E%E6%9C%AC%E5%9C%B0%E5%8C%96%E5%B7%A5%E5%85%B7.md) | 多语种商品文案本地化，术语一致性可借鉴 |
| [2023级-B-4 关键词选品与机会判断系统](https://github.com/apoxo2014/graduation-design-guide/blob/main/%E9%A2%98%E7%9B%AE%E5%BA%93/B-4%20%E5%85%B3%E9%94%AE%E8%AF%8D%E9%80%89%E5%93%81%E4%B8%8E%E6%9C%BA%E4%BC%9A%E5%88%A4%E6%96%AD%E7%B3%BB%E7%BB%9F.md) | 关键词选品和市场机会评分，独立课题 |
| [2023级-B-6 竞品监控与变化预警系统](https://github.com/apoxo2014/graduation-design-guide/blob/main/%E9%A2%98%E7%9B%AE%E5%BA%93/B-6%20%E7%AB%9E%E5%93%81%E7%9B%91%E6%8E%A7%E4%B8%8E%E5%8F%98%E5%8C%96%E9%A2%84%E8%AD%A6%E7%B3%BB%E7%BB%9F.md) | 竞品变化监测与预警，独立课题 |
| [2023级-B-7 图搜选品与货源匹配工具](https://github.com/apoxo2014/graduation-design-guide/blob/main/%E9%A2%98%E7%9B%AE%E5%BA%93/B-7%20%E5%9B%BE%E6%90%9C%E9%80%89%E5%93%81%E4%B8%8E%E8%B4%A7%E6%BA%90%E5%8C%B9%E9%85%8D%E5%B7%A5%E5%85%B7.md) | 图片检索货源，非本项目必做内容 |
