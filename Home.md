Some handy information after system installation

## Ubuntu on Windows 10 Linux Subsystem

https://docs.microsoft.com/en-us/windows/wsl/about

On PowerShell
```
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
```

Add node repo

```
$ curl -sL https://deb.nodesource.com/setup_11.x | sudo bash -  
```
Install packages
```
$ apt upgrade
$ apt install nodejs emacs guile-2.2 git ksh 
