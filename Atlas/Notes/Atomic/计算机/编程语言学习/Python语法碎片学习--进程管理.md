---
topic: "进程管理"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 进程管理

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

<table><thead><tr><th>方法 / 属性</th><th>功能说明</th></tr></thead><tbody><tr><td><code>os.system(command)</code></td><td>执行<strong>系统命令</strong>（如 <code>os.system("ls -l")</code>，返回命令退出码）。</td></tr><tr><td><code>os.popen(command)</code></td><td>执行系统命令并返回<strong>文件对象</strong>（可读取命令输出，如 <code>os.popen("ls").read()</code>）。</td></tr><tr><td><code>os.getpid()</code></td><td>返回当前进程的<strong>PID</strong>（进程 ID）。</td></tr><tr><td><code>os.getppid()</code></td><td>返回父进程的<strong>PID</strong>。</td></tr><tr><td><code>os.kill(pid, signal)</code></td><td>向指定 PID 进程发送信号（如 <code>os.kill(1234, 9)</code> 强制终止进程）。</td></tr></tbody></table>
