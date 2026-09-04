---
topic: "PBF仿真并行任务集合：Simulation_PBF"
source: "[[迁移/原始笔记/计算机/CV与图形学/物理仿真/史莱姆模拟]]"
source_path: "计算机/CV与图形学/物理仿真/史莱姆模拟.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/物理仿真/史莱姆模拟]]"
---
# PBF仿真并行任务集合：Simulation_PBF

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/物理仿真/史莱姆模拟]]

静态类，封装PBF算法全流程的Burst并行Job，严格遵循PBD预测-校正框架，所有计算任务均读写分离，天然适配多线程调度。
