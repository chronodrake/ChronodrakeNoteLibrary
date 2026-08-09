---
cssclasses:
  - dragon-home
---

<div class="jrpg-title">
<span class="jrpg-kicker">DRAGON ARCHIVE · KNOWLEDGE QUEST</span>

<h1>笔记大厅</h1>

<span class="jrpg-subtitle">存在与状态记忆</span>
</div>

> [!dragon]+ 今日指令
> - [[Calendar/Daily|打开今日日志]]
> - [[任务队列|进入任务队列]]
> - [[力扣每日刷题|开始今日力扣任务]]
> - [[历史现场|恢复历史现场]]

## ◆ COMMAND DECK · 按钮

> [!quest] 点击按钮进入对应的行动；首次加载若显示“button not found”，打开一次 [[x/buttons]] 后重新打开主页。

> [!command]+ ⚔ COMMAND DECK · 选择指令
> `button-daily`
>
> `button-weekly`
>
> `button-monthly`
>
> `button-fleeting`
>
> `button-leetcode`
>
> `button-queue`
>
> `button-memory`
>
> `button-map`

## ◆ CREATE PARTY · 新建

> [!command]+ ✦ CREATE PARTY · 召唤新记录
> `button-create-project`
>
> `button-create-area`
>
> `button-create-atomic`
>
> `button-create-fleeting`

### 手工入口

- 🐉 行动：[[Efforts/Projects|Projects]] · [[Efforts/Areas|Areas]]
- 📜 日志：[[Calendar/Daily|Daily]] · [[Calendar/Weekly|Weekly]] · [[Calendar/Monthly|Monthly]]
- 🔮 知识：[[Atlas/Notes|Notes]] · [[Atlas/Maps|Maps]] · [[Atlas/Maps/知识总图|知识总图]]
- 📚 资料：[[Atlas/Sources/Books|Books]] · [[Atlas/Sources/Clippings|Clippings]] · [[Atlas/Sources/Courses|Courses]]
- ⚔ 训练：[[力扣每日刷题]] · [[算法错题本]]
- 💾 记忆：[[任务队列]] · [[历史现场]] · [[迁移/迁移索引]]

## ◆ DAILY LOOP

1. 先打开 [[Calendar/Daily|今日日志]]，写下今天的主线任务。
2. 临时念头先放进 [[任务队列]]，不要立即切换。
3. 学到一个可复用观点，建立一条 [[Atlas/Notes/Atomic|原子笔记]]。
4. 做题遇到错误，记录到 [[算法错题本]]。
5. 停止工作前保存 [[历史现场]]，留下下一条指令。

> [!arcane] 新手建议
> 不要先改插件、主题和文件夹。先完成一次“记录 → 链接 → 行动 → 复盘”的循环。

## ◆ STATUS BOARD

```dataview
TABLE status AS 状态, rank AS 优先级, file.mtime AS 最近更新
FROM "Efforts/Projects"
WHERE status != "done"
SORT rank DESC, file.mtime DESC
LIMIT 12
```

## ◆ RECENT MEMORY

```dataview
TABLE date AS 日期, file.folder AS 区域
FROM "Calendar/Daily"
SORT file.name DESC
LIMIT 7
```

<div class="jrpg-footer">✦ YOUR QUEST LOG IS LOCAL · YOUR KNOWLEDGE IS YOURS ✦</div>
