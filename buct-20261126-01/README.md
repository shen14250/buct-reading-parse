# 双栏 PDF 章节与表格定位 Skill

把双栏排版的科研 PDF 解析成可逐条回溯的结构化结果，聚焦四类内容：章节标题、每段首句、表格行列数、公式编号，并为每条内容标注页码与块号（形如 p07-b012）。读不出的部分显式标 missing，不猜测。

## 处理目标

1. 提得全：章节标题、每段首句、表格行列数、公式编号逐项提取，不缺项。
2. 排得对：双栏按左栏先右栏后、栏内自上而下，通栏与跨栏元素单独成块。
3. 拆得清：章节层级编号保留，表格行列准确，跨页续表写明范围，公式编号与公式体分离。
4. 核得回：每条内容带 p07-b012 页码块号与原文引用，读不出的部分标 missing。

## 目录

```
SKILL.md                  技能本体：目标、工作流、校验、失败模式、预算
templates/result.json     结果模板：sections / paragraphs / tables / formulas / missing / verification
README.md                 本文档
```

## 输入输出

- 输入：/input/case.json（case_id + output_contract）、/input/task.md、真实双栏 PDF。
- 输出：/app/output/result.json，必含 case_id、status、case_status、output_contract 全部字段。

## 定位约定

- 页码块号形如 p07-b012：p07 为两位页码，b012 为三位块号，同一页内按输出顺序递增。
- 跨页续表标注 page_range，段落续接标注起止页。
- 每条答案附原文逐字引用，状态由校验决定，不用乐观判定。

## 限制

- 只做版面与结构提取，不解释科学含义，不强解公式内容。
- 双栏判定为启发式，以坐标与字号证据为准；无法确定处进入 uncertainty。
- 正式案例输入与测评分由平台提供，本仓库不预置任何正式案例答案。