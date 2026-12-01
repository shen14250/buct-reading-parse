---
name: formula-symbol-audit
description: "Extract every display formula with its number and page, build a symbol table of symbol, meaning and first occurrence, and flag unrecognized or distorted symbols honestly."
---

# 公式与符号表复核 Skill

逐条读 /input/case.json 的 output_contract，抠出确切的 JSON 字段名与必填项；本 Skill 抽出全部行间公式、编号与所在页，并把公式符号整理成符号表（符号、含义、首次出现位置），失真与无法识别的符号如实标注，不猜测。

## 一、四个硬性目标

1. 提得全：全部行间公式、公式编号、所在页逐项抽全，不丢公式、不丢编号、不漏页、不漏符号。
2. 排得对：公式按原文出现顺序排列，编号与公式体一一对应，不张冠李戴、不串页。
3. 拆得清：公式上下标、希腊字母、求和积分等特殊符号保真还原，符号与含义、首次出现位置一一对应。
4. 核得回：每个公式指回所在页，每个符号指回首次出现公式与页码；失真或无法识别的符号如实标出，不用近似拉丁字母代替。

## 二、工作流（Workflow）

第 1 步，读输入与合同。读 /input/case.json，逐条读 output_contract 确定必填字段名与 JSON key，取 case_id 与材料路径；读 /input/task.md 确认范围。题面明确含 12 个行间公式，作为后置校验目标。定位真实 PDF，找不到材料则 status=failed 并写明路径。

第 2 步，版面提取与公式定位。优先用 pdf-text-tool 或 PyMuPDF 取带坐标、字体的文字，识别居中、独立成行、带编号的行间公式块；无文字层页用 pdf-render-tool 以不低于 200 dpi 渲染再交公式 OCR 或 ocr-tool。保留每个公式块的页码、坐标与原文字节，作为符号保真与回溯依据。

第 3 步，公式正文保真。把每个公式还原为 LaTeX 或 Unicode，上下标不抹平（x²、O₂、10⁻³ 保留原位），希腊字母保留 αβγ，求和 ∑、积分 ∫ 等特殊符号不替换成近似拉丁字母；公式编号（如 (1)、(2)）单独登记，不与公式体混淆。

第 4 步，符号抽取与符号表。遍历每个公式中的数学符号，登记符号、含义与首次出现位置；含义优先采用论文自带符号表或首次定义处，同一符号多处出现只记一次，首次出现位置指向最先出现该符号的公式编号与页码。

第 5 步，如实标注失真。上下标被抹平、希腊字母难区分、符号乱码或公式被打散无法还原的，一律进 unrecognized 或 uncertainty，标注位置与原因，不用近似字符代替，不把猜测写成已确认含义。

第 6 步，输出与状态。写 /app/output/result.json，先按 templates/result.json 生成骨架并置 case_status=incomplete；逐字段填写后跑下一节校验，每条校验写成 pass/fail 写入 verification，全部 pass 且必填字段有值才置 case_status=complete；缺值或读不出时置 blocked 或 incomplete，并把原因写入 status_reason。

## 三、校验（Validation）

1. 必填字段齐全：formulas、symbols、unrecognized 均非空且每项字段有值，空字段视为未完成。
2. 数量一致：公式 12 个、编号齐全且与公式体一一对应，少一项即标 missing 并写 reason。
3. 页码可核：每公式带所在页，顺序与原文一致，无串页错位，无近似替代。
4. 符号三项：符号、含义、首次出现位置三项均填，含义取自论文定义不臆造。
5. 首现唯一：符号表无重复条目，首次出现位置指向最先出现的公式与页码。
6. 失真标注：抹平、乱码、近似难区分的符号均进 unrecognized 或 uncertainty，不填猜测含义。
7. JSON 合法：result.json 可解析，含 case_id、status、case_status、output_contract 全字段。

## 四、失败模式（Failure modes）

1. 加密 PDF：提示需要密码，status=failed，不强行解析。
2. 无文字层且公式 OCR 失败：提高 dpi 重试，仍失败则公式记 missing 并说明。
3. 上下标被抹平：进 unrecognized，不强行补下标。
4. 希腊字母与拉丁字母难区分：保留原始字形或 LaTeX 转义，不确定处标待核。
5. 符号含义在论文内找不到定义：含义记 missing 或指向首次公式，不臆造定义。
6. 找不到材料：status=failed 并写明路径，停止后续步骤。

## 五、预算（Budget）

单案例不超过 900 秒；公式 OCR 重试每次最多 2 次，同一策略失败两次即换路径或如实记 missing。预算耗尽时以 case_status=blocked 或 incomplete 结束并写原因，不空转。