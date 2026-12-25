# Yuan-Zhii 局域网 Git 同步说明（OpenSSH 方案）

> 本仓库通过局域网内一台固定主机上的裸仓库同步。
> 所有命令均基于 **Windows + PowerShell** 环境，已在本机实测通过。

## 一、架构一览

| 角色 | 机器 | 地址 / 路径 |
|---|---|---|
| 服务器（中央仓库） | DESKTOP-CEBRG8P | IP `192.168.1.145`，登录用户 `14414` |
| 裸仓库位置 | 服务器 D 盘 | `D:\gitrepos\Yuan-zhii.git` |
| 协议 | SSH（密钥免密） | 端口 22 |

- 服务器上的工作仓库：`D:\Yuan-zhii`
- 远程 origin：`14414@192.168.1.145:D:/gitrepos/Yuan-zhii.git`
- 分支：`main`（已设置追踪 `origin/main`）

> 注意地址必须写成 **`用户@IP:D:/路径`** 这种 scp 风格，不要写 `ssh://.../D:/...` 或 `/D/...`。

## 二、服务器端已完成的配置（无需再操作）

- [x] 安装 OpenSSH 服务器，`sshd` 服务设为开机自启，监听 22 端口，防火墙已放行
- [x] sshd 默认 shell 改为 PowerShell（cmd 会破坏 Git 传送路径的引号）
- [x] 本机专用密钥 `~/.ssh/id_ed25519` 已写入 `C:\ProgramData\ssh\administrators_authorized_keys`（属主 NT AUTHORITY\SYSTEM）
- [x] 裸仓库 `D:\gitrepos\Yuan-zhii.git` 已创建，HEAD 指向 `refs/heads/main`
- [x] `D:\Yuan-zhii` 的 origin 已关联并推送 main

### 服务器端日常命令

```powershell
cd D:\Yuan-zhii
git pull origin main    # 拉取其他机器的改动
git push origin main    # 推送本机改动
```

### 服务器状态自检

```powershell
Get-Service sshd                                   # 应为 Running
Get-NetTCPConnection -LocalPort 22 -State Listen   # 应能看到监听
ssh 14414@127.0.0.1 "echo SSH_OK"                  # 应输出 SSH_OK
```

## 三、新电脑接入（一次性操作）

### 1. 客户端生成密钥

```powershell
ssh-keygen -t ed25519 -N '""' -C "你的电脑名"
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub"
```

复制输出的整行公钥（`ssh-ed25519 AAAA... 你的电脑名`）。

### 2. 在服务器追加公钥

在 **DESKTOP-CEBRG8P** 上用管理员 PowerShell 执行（把公钥粘贴进去）：

```powershell
Add-Content 'C:\ProgramData\ssh\administrators_authorized_keys' 'ssh-ed25519 AAAA... 你的电脑名' -Encoding ASCII
```

> 追加内容不会改变文件的属主和权限，无需再修 ACL。

### 3. 在客户端克隆

```powershell
git clone 14414@192.168.1.145:D:/gitrepos/Yuan-zhii.git
```

首次连接会提示 `Are you sure you want to continue connecting (yes/no)?`，输入 `yes` 回车即可。

### 4. （可选）用主机名代替 IP

局域网内 `DESKTOP-CEBRG8P` 可被解析，地址也能写成：

```
14414@DESKTOP-CEBRG8P:D:/gitrepos/Yuan-zhii.git
```

第一次用主机名连接时，建议先扫一次主机指纹：

```powershell
ssh-keyscan -t ed25519 DESKTOP-CEBRG8P >> "$env:USERPROFILE\.ssh\known_hosts"
```

## 四、每天 / 每台机器的同步流程

**开工先拉、收工再推：**

```powershell
git pull origin main    # ① 拉取别人的最新提交
# ……写代码、提交……
git add .
git commit -m "说明"
git push origin main    # ② 推送自己的提交
```

### 换机 / 多机同步注意事项

1. **同一时间只在一台机器上写**，或者每台机器开工前都先 `git pull`；
2. 忘记先 pull 就 push 被拒绝时：

   ```powershell
   git pull --rebase origin main
   git push origin main
   ```

   若有冲突，按 Git 提示手工解决后 `git add` → `git rebase --continue`；
3. 新机器必须用 `git clone` 起手，不要直接拷 `.git` 目录或工作目录；
4. 想撤销某台电脑的访问权：编辑服务器上的 `C:\ProgramData\ssh\administrators_authorized_keys`，删掉对应那一行公钥即可。

## 五、常见问题排查

| 现象 | 原因 | 处理 |
|---|---|---|
| `fatal: ''/D:/gitrepos/...'' does not appear to be a git repository` | URL 写法不对（cmd 引号问题） | 地址改成 `用户@IP:D:/路径` 这种 scp 风格 |
| `Host key verification failed` | 客户端没信任服务器指纹 | `ssh-keyscan -t ed25519 192.168.1.145 >> "$env:USERPROFILE\.ssh\known_hosts"` |
| `Permission denied (publickey...)` | 公钥没写入 `administrators_authorized_keys`，或文件属主/权限被改坏 | 确认公钥行存在；属主应为 `NT AUTHORITY\SYSTEM`，仅 `Administrators`、`SYSTEM` 有权限 |
| 每次 git 输出 `WARNING: connection is not using a post-quantum key exchange algorithm` | Git 的新版 SSH 客户端与系统旧版 sshd 的版本提示 | 无害，可忽略 |
| 连不上 `192.168.1.145` | 服务器 IP 变了（DHCP 分配） | 改用主机名 `DESKTOP-CEBRG8P`，或去路由器给这台电脑做 DHCP 地址保留 |
| 服务器重启后连不上 | sshd 服务没启动 | 服务器管理员执行 `Start-Service sshd` |

## 六、安全提示

- 私钥（`~/.ssh/id_ed25519`）只留在自己的机器上，不要发给别人；
- 本方案面向可信的局域网环境，不建议把 22 端口直接映射到公网；
- 不再使用的电脑，记得从 `administrators_authorized_keys` 中删掉它的公钥。