---
up:
  - "[[🏠 Home]]"
date: 2026-08-08
---
# 龙门按钮定义

```button
name 📅 今日日志
type command
action Periodic Notes: Open daily note
color orange
```
^button-daily

```button
name 🗓 周记
type command
action Periodic Notes: Open weekly note
color blue
```
^button-weekly

```button
name 🌙 月记
type command
action Periodic Notes: Open monthly note
color purple
```
^button-monthly

```button
name ✦ 临时笔记
type command
action Unique note creator: Create new unique note
color yellow
```
^button-fleeting

```button
name ⚔ 力扣题单
type link
action obsidian://open?vault=%E6%9E%B8%E6%9D%9E%E5%8A%A0%E6%B0%B4%E7%9A%84%E7%A4%BA%E4%BE%8B%E7%AC%94%E8%AE%B0%E5%BA%93%20v0.2&file=%E5%8A%9B%E6%89%A3%E6%AF%8F%E6%97%A5%E5%88%B7%E9%A2%98
color green
```
^button-leetcode

```button
name 🐉 任务队列
type link
action obsidian://open?vault=%E6%9E%B8%E6%9D%9E%E5%8A%A0%E6%B0%B4%E7%9A%84%E7%A4%BA%E4%BE%8B%E7%AC%94%E8%AE%B0%E5%BA%93%20v0.2&file=%E4%BB%BB%E5%8A%A1%E9%98%9F%E5%88%97
color orange
```
^button-queue

```button
name 💾 历史现场
type link
action obsidian://open?vault=%E6%9E%B8%E6%9D%9E%E5%8A%A0%E6%B0%B4%E7%9A%84%E7%A4%BA%E4%BE%8B%E7%AC%94%E8%AE%B0%E5%BA%93%20v0.2&file=%E5%8E%86%E5%8F%B2%E7%8E%B0%E5%9C%BA
color blue
```
^button-memory

```button
name 🔮 知识总图
type link
action obsidian://open?vault=%E6%9E%B8%E6%9D%9E%E5%8A%A0%E6%B0%B4%E7%9A%84%E7%A4%BA%E4%BE%8B%E7%AC%94%E8%AE%B0%E5%BA%93%20v0.2&file=Atlas%2FMaps%2F%E7%9F%A5%E8%AF%86%E6%80%BB%E5%9B%BE
color purple
```
^button-map

```button
name ⚒ 新建项目
type note(未命名项目, same) template
action TEMPLATE-Project
folder Efforts/Projects
prompt true
color orange
```
^button-create-project

```button
name 🛡 新建长期领域
type note(未命名领域, same) template
action TEMPLATE-Area
folder Efforts/Areas
prompt true
color blue
```
^button-create-area

```button
name ✦ 新建原子笔记
type note(未命名原子笔记, same) template
action TEMPLATE-Notes
folder Atlas/Notes/Atomic
prompt true
color purple
```
^button-create-atomic

```button
name 🪶 捕获临时想法
type note(临时想法, same) template
action TEMPLATE-Fleeting
folder Atlas/Notes/Fleeting
prompt true
color green
```
^button-create-fleeting
