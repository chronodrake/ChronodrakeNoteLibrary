---
topic: "文件/目录操作"
source: "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
source_path: "计算机/编程语言学习/Python语法碎片学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]"
---
# 文件/目录操作

> [!source] 原始来源：[[迁移/原始笔记/计算机/编程语言学习/Python语法碎片学习]]

<table><thead><tr><th>方法 / 属性</th><th>功能说明</th></tr></thead><tbody><tr><td><code>os.listdir(path=".")</code></td><td>返回指定目录下的<strong>所有文件和目录名列表</strong>（默认当前目录）。</td></tr><tr><td><code>os.mkdir(path)</code></td><td>创建<strong>单级目录</strong>（若目录已存在则报错）。</td></tr><tr><td><code>os.makedirs(path)</code></td><td>创建<strong>多级目录</strong>（递归创建，如 <code>os.makedirs("a/b/c")</code>）。</td></tr><tr><td><code>os.remove(path)</code></td><td>删除<strong>文件</strong>（不能删除目录）。</td></tr><tr><td><code>os.rmdir(path)</code></td><td>删除<strong>单级空目录</strong>（目录非空则报错）。</td></tr><tr><td><code>os.removedirs(path)</code></td><td>递归删除<strong>多级空目录</strong>（如 <code>os.removedirs("a/b/c")</code>）。</td></tr><tr><td><code>os.rename(src, dst)</code></td><td>重命名文件 / 目录（<code>src</code>→<code>dst</code>）。</td></tr><tr><td><code>os.replace(src, dst)</code></td><td>强制替换文件 / 目录（若<code>dst</code>存在则覆盖）。</td></tr><tr><td><code>os.getcwd()</code></td><td>返回当前工作目录的绝对路径（如 <code>os.getcwd()</code> → <code>"/home/user"</code>）。</td></tr><tr><td><code>os.chdir(path)</code></td><td>切换当前工作目录到 <code>path</code>（如 <code>os.chdir("/home/user/project")</code>）。</td></tr></tbody></table>
