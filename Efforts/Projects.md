# Projects · 有完成条件的任务

```dataview
TABLE status AS 状态, rank AS 优先级, file.mtime AS 更新时间
FROM "Efforts/Projects"
SORT status ASC, rank DESC
```
