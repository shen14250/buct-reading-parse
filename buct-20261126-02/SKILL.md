---
name: scanned-paper-ocr-coverage
description: "Extract title, abstract, five section bodies and references from a scanned paper by OCR, and output a coverage report of found, missing and missing pages together with the degradation path used."
---

# 扫描件正文抽取与缺口报告 Skill

逐条读 /input/case.json 的 output_contract，抠出确切的 JSON 字段名与必填项；本 Skill 用降级路径抽取扫描件的标题、摘要、五个章节正文与参考文献，并输出 coverage 报告，读不出的部分如实报告，不猜测。

## 一、四个硬性目标

1. 提得全：标题、摘要、五个章节正文、参考文献逐项抽全，先做无文字层检测，再按降级路径补齐，不漏页、不漏章、不漏条目。
2. 排得对：倾斜先校正，页眉页脚先分离，正文按页与栏顺序还原，跨页段落接续，不把页眉混进正文。
3. 拆得清：标题、摘要、章节正文、参考文献四类结构界限清晰，章节编号保留，参考文献逐条编号。
4. 核得回：每项内容带页码，coverage 报告写清找到多少、缺多少、缺在哪一页及降级路径；每条答案附原文引用，读不出的显式标注，不靠猜补齐。

## 二、工作流（Workflow）

第 1 步，读输入与合同。读 /input/case.json，逐条读 output_contract 确定必填字段名与 JSON key，取 case_id 与材料路径；读 /input/task.md 确认范围。题面明确要求五个章节正文，作为后置校验目标。定位真实 PDF，找不到材料则 status=failed 并写明路径。

第 2 步，检测文字层并选降级路径。先用 pdf-text-tool 或 pdftotext 按页取文字并统计字符量，低于阈值即判定无文字层。整篇无文字层则进入降级路径：pdf-render-tool 以不低于 200 dpi 逐页渲染为图像，倾斜页先去斜校正，再遮挡页眉页脚，最后交 ocr-tool 识别。把实际执行的每一步写进 degradation_path，不做泛泛描述。

第 3 步，OCR 后逐页校对。数字、单位、希腊字母、上下标逐页核对，明显错字进 uncertainty，低置信处标记。页眉页脚与正文分离，参考文献区单独划段，避免把页眉噪声当标题或正文。

第 4 步，抽结构化四类内容。标题取首页正文开头大字号标题原文。摘要取摘要标签下至正文第一章节标题之前的连续段落。五个章节正文按章节标题切分，每章保留段落原文并注页码。参考文献逐条编号，作者、标题、出处等字段如实保留，读不出的记 missing。

第 5 步，生成 coverage 报告与证据。逐页逐节核对，统计 expected、found、missing 与 missing_pages，每处缺口给页码与原因，不漏报、不把少量可见字误报为完整抽取。每条已抽取内容附原文引用，引用内容与抽取结果逐字一致。

第 6 步，输出与状态。写 /app/output/result.json，先按 templates/result.json 生成骨架并置 case_status=incomplete；逐字段填写后跑下一节校验，每条校验写成 pass/fail 写入 verification，全部 pass 且必填字段有值才置 case_status=complete；缺值或读不出时置 blocked 或 incomplete，并把原因写入 status_reason。

## 三、校验（Validation）

1. 必填字段齐全：title、abstract、sections、references、coverage、degradation_path 均非空且字段有值，空字段视为未完成。
2. 无文字层检测已执行，降级路径每一步实际记录且可回溯。
3. 章节数量一致：五个章节正文全部抽取或逐项标 missing，少于五个即写 reason。
4. 参考文献逐条编号，作者、标题、出处等字段完整，读不出的字段标 missing 不编造。
5. coverage 自洽：expected = found + missing，found、missing 与 missing_pages 对应同一缺口。
6. 逐字可核：每条内容带页码与原文引用，引用内数字与 coverage 计数一致。
7. JSON 合法：result.json 可解析，含 case_id、status、case_status、output_contract 全字段。

## 四、失败模式（Failure modes）

1. 加密 PDF：提示需要密码，status=failed，不强行解析。
2. 无文字层但渲染失败：换可用 dpi 重试，仍失败则该页记缺失并说明。
3. 倾斜过度致文字粘连：按行切分后重试 OCR，仍无法识别则记 missing。
4. 页眉与正文重叠：优先遮挡页眉带再 OCR，重叠无法分离处进 uncertainty。
5. 扫描质量差缺字：逐页记低置信或 missing，不把猜测写成事实。
6. 找不到材料：status=failed 并写明路径，停止后续步骤。

## 五、预算（Budget）

单案例不超过 900 秒；渲染与 OCR 重试每页最多 2 次，同一策略失败两次即换路径或如实记 missing。预算耗尽时以 case_status=blocked 或 incomplete 结束并写原因，不空转。