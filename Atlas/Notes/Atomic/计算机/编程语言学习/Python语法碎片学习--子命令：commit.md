---
topic: "子命令：commit"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 子命令：commit

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

commit_parser = subparsers.add_parser("commit", help="提交")
commit_parser.add_argument("-m", required=True, help="提交信息")

args = parser.parse_args()
if args.cmd == "add":
    print(f"添加文件：{args.file}")
elif args.cmd == "commit":
    print(f"提交：{args.m}")
```
运行：`python script.py commit -m "init"` → `提交：init`
