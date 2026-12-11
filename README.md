# 在 Windows 的 CMD 中启用 OpenSSH Server

在要开启 SSH 的电脑上，以管理员身份打开「命令提示符」。

## 安装服务

如果已安装 OpenSSH Server，直接进行下一步。安装成功后再继续。

```cmd
dism.exe /Online /Add-Capability /CapabilityName:OpenSSH.Server~~~~0.0.1.0
```

## 启动服务并验证

将下面的代码块复制到管理员 CMD。如果最后一行尚未执行，按 Enter。

```cmd
sc.exe config sshd start= auto
sc.exe start sshd
sc.exe query sshd
netstat.exe -ano | findstr /R /C:":22 .*LISTENING"
```

服务状态为 `RUNNING`，并且端口 22 出现 `LISTENING`，表示服务已在本机监听。

## 允许笔记本通过直连网线访问 SSH

这条规则用于笔记本的有线地址为 `192.168.251.1`、主机的有线地址为 `192.168.251.2` 的直连配置。若地址不同，先替换对应的 IP。

在主机的管理员 CMD 中运行下面一行。如果显示 `OK.`，规则已添加。

```cmd
netsh advfirewall firewall add rule name="OpenSSH direct Ethernet" dir=in action=allow protocol=TCP localport=22 localip=192.168.251.2 remoteip=192.168.251.1
```

## 检查 SSH 公钥配置

用准备通过 SSH 登录的 Windows 账户打开 CMD，运行下面两行。第一行检查当前账户是否属于本地管理员组，第二行显示 SSH 服务的公钥文件配置。第一行没有输出时，可以注明「无输出」。

```cmd
whoami /groups | findstr "S-1-5-32-544"
findstr /N /I /C:"AuthorizedKeysFile" /C:"Match Group" "%ProgramData%\ssh\sshd_config"
```

## 登记有线直连专用的 SSH 公钥

此配置给 `yusong` 单独设置公钥文件，并将该公钥限制为从笔记本的有线地址 `192.168.251.1` 登录。以下命令在主机的管理员 CMD 中执行。

### 1. 创建公钥文件并打开配置

```cmd
if not exist "%ProgramData%\ssh\yusong_authorized_keys" echo from="192.168.251.1" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIKRUUv80t0WM6djN7N68NBtwEbNVw/PmhfRlrwthP5gi direct-ethernet-yusong>"%ProgramData%\ssh\yusong_authorized_keys"
icacls "%ProgramData%\ssh\yusong_authorized_keys" /inheritance:r /grant:r "*S-1-5-18:F" "*S-1-5-32-544:F"
copy /-Y "%ProgramData%\ssh\sshd_config" "%ProgramData%\ssh\sshd_config.before-yusong"
notepad "%ProgramData%\ssh\sshd_config"
```

### 2. 添加账户配置

在记事本里找到 `Match Group administrators`，在它的上方插入下列两行，然后保存。

```text
Match User yusong
    AuthorizedKeysFile __PROGRAMDATA__/ssh/yusong_authorized_keys
```

### 3. 校验配置并重启 SSH

回到管理员 CMD，执行下面一行。只有配置校验通过时才会重启服务。

```cmd
"%SystemRoot%\System32\OpenSSH\sshd.exe" -t && net stop sshd && net start sshd
```

## 修复被连在一起的公钥命令

如果 CMD 把创建公钥文件和后续命令粘到了同一行，可在主机的管理员 CMD 中单独运行下面一行。它会重建本指南专用的 `yusong_authorized_keys` 文件，并为其设置权限。公钥文件修复后，SSH 服务会在下一次登录时读取它。

```cmd
>"%ProgramData%\ssh\yusong_authorized_keys" echo from="192.168.251.1" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIKRUUv80t0WM6djN7N68NBtwEbNVw/PmhfRlrwthP5gi direct-ethernet-yusong&& icacls "%ProgramData%\ssh\yusong_authorized_keys" /inheritance:r /grant:r "*S-1-5-18:F" "*S-1-5-32-544:F"
```

[Microsoft Learn 的 OpenSSH 安装说明](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse)
