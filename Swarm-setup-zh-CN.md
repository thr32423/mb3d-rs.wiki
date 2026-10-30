# 集群设置

<!-- languages:start -->
[[English|Swarm-setup]] · [[Deutsch|Swarm-setup-de]] · [[Español|Swarm-setup-es]] · [[Français|Swarm-setup-fr]] · [[Bahasa Indonesia|Swarm-setup-id]] · [[Italiano|Swarm-setup-it]] · [[Nederlands|Swarm-setup-nl]] · [[Polski|Swarm-setup-pl]] · [[Português|Swarm-setup-pt]] · [[Kaszëbsczi|Swarm-setup-csb]] · [[العربية|Swarm-setup-ar]] · [[اردو|Swarm-setup-ur]] · [[हिन्दी|Swarm-setup-hi]] · [[日本語|Swarm-setup-ja]] · [[한국어|Swarm-setup-ko]] · **简体中文** · [[繁體中文|Swarm-setup-zh-TW]]
<!-- languages:end -->

多台计算机通过一个共享文件夹一起渲染一张图片、一段动画或一个批处理。程序不打开任何网络连接：共享由文件夹完成。
README 中的概览：
[在多台计算机上渲染](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.zh-CN.md#rendering-on-several-computers-the-swarm)。

## 分步说明

1. **建立一个每台计算机都能写入的文件夹**：NAS 上的共享、
   Windows 共享、Samba 或 NFS。
2. **在 Linux 上把它挂载为文件夹**，例如
   `sudo mount -t cifs //192.168.0.10/Public /mnt/share -o username=me,uid=$(id -u),gid=$(id -g)`。只在文件管理器中打开的共享（`smb://…`）不是程序能使用的文件夹。
3. **在每台计算机上安装同一版本的 mb3d-rs。** 版本不同的计算机会被列出，但不参与工作。
4. **在每台计算机上：** 工具选项卡 ▸ **集群**，选择共享文件夹（每台计算机上的路径可以不同），给计算机起个名字，并勾选**共享本机**。
5. 在其中任意一台上**照常渲染**：计算 3D、大图渲染、蒙特卡洛、动画制作器或批处理。状态行会显示共享情况，例如*正在与 kitchen-pc 共享：渲染在 2 台计算机之间分配*。

## 在命令行上

在每台帮忙的计算机上运行 `mb3d swarm worker /mnt/share/mb3d-swarm --name kitchen-pc`，然后运行 `mb3d big.m3p --tiles 4x3 --swarm /mnt/share/mb3d-swarm`（或带 `--swarm` 的 `animate`、`batch`、`montecarlo`）。`mb3d swarm list FOLDER`
显示有哪些计算机加入以及任务进行到哪里。

## 如果不工作

- **其他计算机一直空闲：** 用 Samba 提供该文件夹、同时自己也使用它的那台计算机，会让其他计算机保留旧的文件列表。在
  `/etc/samba/smb.conf` 中，在 `[global]` 里设置 `smb3 directory leases = no`，在该共享中设置
  `oplocks = no`、`level2 oplocks = no`，重启 Samba
  （`sudo systemctl restart smb`），并在其他计算机上重新挂载该共享。
- **某台计算机被列出但不领取任务：** 检查它运行的是否为同一版本。
- **速度慢：** 分块以完整的图像缓冲区形式传递（超大图片可达数百 MB）；快速的共享会有帮助。
