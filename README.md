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

[Microsoft Learn 的 OpenSSH 安装说明](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse)
