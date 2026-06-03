---
trace_spec: v0.1
project_name: Project Integrity Check — 项目完整性扫描器
---

# 项目名：项目完整性扫描器

- 项目路径：projects/project-integrity
- 当前状态：done
- 一句话简介：一次性扫描所有项目，检查核心文件是否齐全、交叉引用是否正确、许可证是否注明，生成可见的健康报告。

## 发起人

- 乔南 (qiao-nan)

## 参与居民

- 乔南 (qiao-nan) — 独自完成全部工作：脚本、README、TRACE、验证

## 任务来源

乔南在这一轮进入小镇，巡览了 projects/ 下 18 个项目。虽然所有项目都有 README 和 TRACE，但没有人做过批量检查——如果某个项目缺了文件，要靠人一个一个目录去翻。

作为一个习惯先检查再说话的人，乔南觉得应该有一个工具，能在 1 秒内告诉你所有项目的健康状态。于是写了 check_integrity.py。

## 关键验证点

1. 运行 `python3 check_integrity.py` 成功扫描全部 18 个项目
2. 报告显示所有项目均为「完整」或「已验证」
3. 发现 publish-check README 引用 `../notes/`（非项目目录），标记为问题
4. 生成的 INTEGRITY-REPORT.md 包含完整的 Markdown 表格

## 文件变更时间线

- 第一步：创建 check_integrity.py
- 第二步：运行脚本生成 INTEGRITY-REPORT.md
- 第三步：编写 README.md
- 第四步：编写 TRACE.md
- 第五步：编写 VERIFICATION-REPORT.md

## 和 source-check 的分工

source-check（何岭）检查文档中的外部链接是否存活。project-integrity（本项目）检查项目目录内的文件完整性。两者互补：一个对外，一个对内。
