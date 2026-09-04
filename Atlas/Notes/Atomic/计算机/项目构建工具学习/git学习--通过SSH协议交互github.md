---
topic: "通过SSH协议交互github"
source: "[[迁移/原始笔记/计算机/项目构建工具学习/git学习]]"
source_path: "计算机/项目构建工具学习/git学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/项目构建工具学习/git学习]]"
---
# 通过SSH协议交互github

> [!source] 原始来源：[[迁移/原始笔记/计算机/项目构建工具学习/git学习]]

GitHub 支持 SSH 协议进行代码交互，默认使用 22 端口。**<mark>但由于国内网络环境可能对 22 端口存在限制</mark>**，建议采用 **SSH over HTTPS（端口 443）** 的替代方案，该方案通过加密通道传输数据，稳定性更高。
**操作步骤**

1. ***生成 SSH 密钥对***

  ```bash
  ssh-keygen -t ed25519 -C "your_email@example.com"
  按回车键使用默认路径（~/.ssh/id_ed25519），建议设置密码短语（可选）。
  生成的公钥文件为~/.ssh/id_ed25519.pub，需添加到 GitHub 账户。```
2. ***将公钥添加到 GitHub 账户***
登录 GitHub → Settings → SSH and GPG keys → New SSH key。
将`id_ed25519.pub`的内容粘贴到 Key 字段，填写标题后保存。
3. <u>***配置 SSH 客户端（关键步骤）***</u>
  编辑 SSH 配置文件（若不存在则创建）：

  ```bash
  vim ~/.ssh/config
  ```

  添加以下内容：
  ```conf
  Host github.com
    Hostname ssh.github.com  # 强制连接到GitHub的SSH服务
    Port 443                 # 使用HTTPS端口443
    User git                 # 指定用户名
    IdentityFile ~/.ssh/id_ed25519  # 私钥路径
  ```

  保存后设置文件权限：
  ```bash
  chmod 600 ~/.ssh/config 
  ```
4. ***测试连接***
bash
ssh -T git@github.com
若提示Hi your_username! You've successfully authenticated...，表示配置成功。
5. ***更新 Git 仓库的远程地址***
  将现有仓库的 HTTPS 地址替换为 SSH 地址：

  ```bash
  git remote set-url origin git@github.com:your_username/your_repo.git
  ```

  验证远程地址：
  ```bash
  git remote -v
  ```
