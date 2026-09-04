---
up:
  - "[[Atlas/Notes]]"
---
# 原子笔记索引

每条原子笔记尽量只表达一个可复用的观点，并保留到原始迁移笔记的来源链接。

```dataview
TABLE topic AS 主题, source AS 来源, file.mtime AS 更新时间
FROM "Atlas/Notes/Atomic"
WHERE file.name != "Atomic"
SORT topic ASC, file.name ASC
```
