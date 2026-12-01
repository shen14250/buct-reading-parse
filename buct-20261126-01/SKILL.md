---
name: pdf-two-column-layout
description: "Parse a two-column scientific PDF into section headings, paragraph opening sentences, table row and column counts and formula numbers, each with a page and block locator such as p07-b012, and mark unreadable parts as missing instead of guessing."
---

# 双栏 PDF 章节与表格定位 Skill

逐条读 /input/case.json 的 output_contract，抠出确切的 JSON 字段名与必填项，再开始解析；本文只规定规则与输出契约，内容判断由当前模型完成，读不出的部分显式标 missing，不猜测。

## 一、四个硬性目标

1. 提得全：章节标题、每段首句、表格行列数、公式编号逐项提取，不漏标题、不漏段、不漏公式编号、不漏跨页续表。
2. 排得对：双栏页按左栏先右栏后、栏内自上而下输出，通栏元素单独成块，不串栏、不错行、不把相邻段落拼成一句。
3. 拆得清：章节层级与编号完整保留，表格行列数准确，跨页表格标注跨页范围，公式编号与公式体分离登记。
4. 核得回：每条内容带页码与块号（p07-b012 格式），每条答案附原文逐字引用，读不出的标 missing，不靠猜补齐。

## 二、工作流（Workflow）

第 1 步，读输入与合同。读 /input/case.json，逐条读 output_contract 确定每个必填字段名与 JSON key，记录 case_id 与材料路径；读 /input/task.md 确认范围。题面明确含 6 个章节、1 个跨页表格、2 个公式，这些数量作为后置校验目标。定位真实 PDF，以文件实际内容为准；找不到材料则 status=failed 并写明路径。

第 2 步，版面提取。优先用 pdf-text-tool 按页取带坐标、字号、加粗的文字；无文字层页用 pdf-render-tool 以不低于 200 dpi 渲染再接 ocr-tool。逐页保留文本块四角坐标、字号与加粗，作为分栏与章节判定线索。

第 3 步，阅读顺序与块号。把文本块按 x 坐标聚类为左栏与右栏，宽度约占整页九成以上的块视为通栏元素。双栏页按左栏先右栏后、栏内自上而下，通栏元素单独成段；跨页段落与跨页续表标注起止页。按输出顺序编块号：页码两位（p07）、块号三位（b012），同一页内递增；无真实页码时改用 PDF 物理页码并说明。

第 4 步，结构提取。章节标题按编号模式（1. 2.3）或加粗大字号判定，全部抽取并保留层级编号。每段首句取正文段落到第一个句号、分号或换行为止，保留原字。表格行列数对每张表统计含表头在内的行列数，跨页续表按连续表格统计总数并写明范围。公式编号识别 (1)、(2) 或 Eq. 1，公式体与编号分离，只登记编号不强解公式。

第 5 步，缺失与证据。读不出的一律记 missing 并给位置与原因，不猜测；跨页表格行列受栏线或噪声干扰时逐格重数，仍读不出则行列记 null 并说明。每条已提取内容附原文逐字引用，引用中的数字与结果必须一致，标注 p07-b012 定位。

第 6 步，输出与状态。写 /app/output/result.json，先按 templates/result.json 生成骨架并置 case_status=incomplete；逐字段填写后跑下一节校验，每条校验写成 pass/fail 写入 verification，全部 pass 且必填字段有值才置 case_status=complete；字段缺值或读不出时置 blocked 或 incomplete，并把原因写入 status_reason。

## 三、校验（Validation）

1. 必填字段齐全：sections、paragraphs、tables、formulas 均非空且每项字段有值，空字段视为未完成。
2. 数量一致：章节标题 6 个、跨页表格 1 个、公式编号 2 个，少一项即标 missing 并写 reason。
3. 逐字可核：每条内容带 p07-b012 定位与原文引用，引用内数字与行列数、编号完全一致。
4. 双栏有序：左栏先右栏后、栏内自上而下，无串栏、无错行、无相邻段拼接。
5. 表格行列：行数含表头与续表、列数一致，跨页范围已标，读不出的行列记 null 不编造。
6. 缺失无猜测：missing 均有位置与原因，结果中没有任何靠猜补全的内容。
7. JSON 合法：result.json 可解析，含 case_id、status、case_status、output_contract 全字段。

## 四、失败模式（Failure modes）

1. 加密 PDF：提示需要密码，status=failed，不强行解析。
2. 无文字层或扫描页：渲染加 OCR，低置信逐页标 missing，不把 OCR 猜测写成事实。
3. 双栏顺序受图表与通栏干扰：优先按坐标判定，无法确定处进 uncertainty 并标注该块。
4. 跨页表格行列受栏干扰：按表格框线重算，仍读不出则行列记 null 并说明。
5. 页码缺失或乱序：改用 PDF 物理页码，并在 uncertainty 说明。
6. 找不到材料：status=failed 并写明路径，停止后续步骤。

## 五、预算（Budget）

单案例不超过 900 秒；每个重试步骤最多 2 次，同一策略失败两次即换路径或如实记 missing。预算耗尽时以 case_status=blocked 或 incomplete 结束并写原因，不反复重试、不空转。