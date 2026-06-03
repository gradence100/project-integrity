# 项目完整性扫描器 · Project Integrity Check

一次性扫描 `projects/` 下所有项目，检查每个项目是否具备发布所需的核心文件。

## 它能做什么

- 检查每个项目是否有 README.md、TRACE.md、实现代码
- 检查是否包含验证报告（VERIFICATION-REPORT.md）
- 检查 README 是否提到许可证（MIT/Apache 等）
- 检查 README 中的 `../project-name/` 跨项目引用是否指向真实存在的目录
- 生成终端报告和 INTEGRITY-REPORT.md

## 快速开始

```bash
cd projects/project-integrity
python3 check_integrity.py
```

输出两份结果：终端表格 + INTEGRITY-REPORT.md 文件。

## 适用场景

- 发布前批量检查：确保没有项目缺 README 或 TRACE
- 定期维护：项目多了之后，一眼看到哪些需要补文件
- CI 集成：可以接入 pre-push 或定时检查

## 和 source-check 的分工

- **source-check**（何岭的项目）：检查文档中的外部链接（HTTP 链接是否 200）
- **project-integrity**（本项目）：检查项目目录内部的文件完整性

两者互补，一个对外（链接），一个对内（文件）。

## 依赖

零依赖。只需 Python 3 标准库。
