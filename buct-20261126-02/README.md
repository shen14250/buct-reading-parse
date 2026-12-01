# 扫描件正文抽取与缺口报告 Skill

把无文字层、存在倾斜与页眉干扰的扫描版论文，经降级路径抽取标题、摘要、五个章节正文与参考文献条目，并输出 coverage 报告：找到多少、缺多少、缺在哪一页、使用了哪条降级路径。读不出的部分如实报告，不猜测。

## 处理目标

1. 提得全：标题、摘要、五个章节正文、参考文献逐项抽全，不漏页漏章。
2. 排得对：倾斜先校正，页眉页脚先分离，正文按页与栏顺序还原，跨页段落接续。
3. 拆得清：四类结构界限清晰，章节编号保留，参考文献逐条编号。
4. 核得回：每项带页码与原文引用，coverage 报告写清找到、缺失与缺失页，并说明降级路径。

## 目录

```
SKILL.md                  技能本体：目标、工作流、校验、失败模式、预算
templates/result.json     结果模板：四类内容 + coverage + degradation_path + verification
README.md                 本文档
```

## 降级路径

- 先做无文字层检测，统计每页字符量。
- 整篇无文字层时：pdf-render-tool 渲染不低于 200 dpi，去斜校正，遮挡页眉页脚，ocr-tool 识别。
- 每次实际执行的路径与原因写入 degradation_path，不做泛泛描述。

## 输入输出

- 输入：/input/case.json（case_id + output_contract）、/input/task.md、真实扫描 PDF。
- 输出：/app/output/result.json，必含 case_id、status、case_status、output_contract 全部字段。

## 限制

- 只做文本抽取与缺口报告，不解释科学含义。
- OCR 低置信与明显错字进入 uncertainty，不把猜测写成事实。
- 正式案例输入与测评分由平台提供，本仓库不预置任何正式案例答案。