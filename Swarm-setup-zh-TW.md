# 群集設定

<!-- languages:start -->
[[English|Swarm-setup]] · [[Deutsch|Swarm-setup-de]] · [[Español|Swarm-setup-es]] · [[Français|Swarm-setup-fr]] · [[Bahasa Indonesia|Swarm-setup-id]] · [[Italiano|Swarm-setup-it]] · [[Nederlands|Swarm-setup-nl]] · [[Polski|Swarm-setup-pl]] · [[Português|Swarm-setup-pt]] · [[Kaszëbsczi|Swarm-setup-csb]] · [[العربية|Swarm-setup-ar]] · [[اردو|Swarm-setup-ur]] · [[हिन्दी|Swarm-setup-hi]] · [[日本語|Swarm-setup-ja]] · [[한국어|Swarm-setup-ko]] · [[简体中文|Swarm-setup-zh-CN]] · **繁體中文**
<!-- languages:end -->

多台電腦透過一個共用資料夾，一起渲染一張圖片、一段動畫或一個批次。程式不會開啟任何網路連線：分享是透過資料夾完成的。README 中的總覽：
[在多台電腦上渲染](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.zh-TW.md#rendering-on-several-computers-the-swarm)。

## 逐步說明

1. **建立一個每台電腦都能寫入的資料夾**：NAS 上的共用、
   Windows 共用、Samba 或 NFS。
2. **在 Linux 上把它掛載成資料夾**，例如
   `sudo mount -t cifs //192.168.0.10/Public /mnt/share -o username=me,uid=$(id -u),gid=$(id -g)`。只在檔案管理員中開啟的共用（`smb://…`）並不是程式能使用的資料夾。
3. **在每台電腦上安裝相同版本的 mb3d-rs。**版本不同的電腦會被列出，但不會參與。
4. **在每台電腦上：**工具分頁 ▸ **群集**，選擇共用資料夾（每台電腦上的路徑可以不同），為電腦取個名稱，然後勾選
   **共享這台電腦**。
5. 在任何一台電腦上**照常渲染**：計算 3D、大圖渲染、蒙地卡羅、動畫製作器或批次。狀態列會顯示分享情況，例如*與 kitchen-pc 共享：渲染工作分攤給這 2 台電腦*。

## 在命令列上

在每台幫忙的電腦上執行 `mb3d swarm worker /mnt/share/mb3d-swarm --name kitchen-pc`，然後執行 `mb3d big.m3p --tiles 4x3 --swarm /mnt/share/mb3d-swarm`（或搭配 `--swarm` 的 `animate`、`batch`、`montecarlo`）。`mb3d swarm list FOLDER`
會顯示有誰加入，以及各項工作進行到哪裡。

## 如果無法運作

- **其他電腦一直閒置：**以 Samba 提供該資料夾、自己也使用它的那台電腦，會讓其他電腦保留舊的檔案清單。請在
  `/etc/samba/smb.conf` 的 `[global]` 中設定 `smb3 directory leases = no`，在該共用中設定
  `oplocks = no`、`level2 oplocks = no`，重新啟動 Samba
  （`sudo systemctl restart smb`），並在其他電腦上重新掛載該共用。
- **電腦有列出但不接任何工作：**確認它執行的是相同版本。
- **速度慢：**分塊以完整的影像緩衝區傳遞（非常大的圖片可達數百 MB）；快速的共用會有幫助。
