# Swarm setup

<!-- languages:start -->
**English** · [[Deutsch|Swarm-setup-de]] · [[Español|Swarm-setup-es]] · [[Français|Swarm-setup-fr]] · [[Bahasa Indonesia|Swarm-setup-id]] · [[Italiano|Swarm-setup-it]] · [[Nederlands|Swarm-setup-nl]] · [[Polski|Swarm-setup-pl]] · [[Português|Swarm-setup-pt]] · [[Kaszëbsczi|Swarm-setup-csb]] · [[العربية|Swarm-setup-ar]] · [[اردو|Swarm-setup-ur]] · [[हिन्दी|Swarm-setup-hi]] · [[日本語|Swarm-setup-ja]] · [[한국어|Swarm-setup-ko]] · [[简体中文|Swarm-setup-zh-CN]] · [[繁體中文|Swarm-setup-zh-TW]]
<!-- languages:end -->

Several computers render one picture, animation or batch together through a
shared folder. The program opens no network connection: the folder does the
sharing. Overview in the README:
[Rendering on several computers](https://github.com/thr32423/mb3d-rs#rendering-on-several-computers-the-swarm).

## Step by step

1. **Make a folder every computer can write to**: a share on a NAS, a
   Windows share, Samba or NFS.
2. **On Linux, mount it as a folder**, for example
   `sudo mount -t cifs //192.168.0.10/Public /mnt/share -o username=me,uid=$(id -u),gid=$(id -g)`.
   A share opened only in the file manager (`smb://…`) is not a folder the
   program can use.
3. **Install the same version of mb3d-rs on every computer.** A computer with
   another version is listed but takes no part.
4. **On each computer:** Tools tab ▸ **Swarm**, choose the shared folder (its
   path may differ per computer), give the computer a name and tick
   **Share this computer**.
5. **Render as usual** on any of them: Calculate 3D, Big render, Monte Carlo,
   the Animation maker or a batch. The status line shows the sharing, for
   example *Sharing with kitchen-pc: renders are split between the 2 computers*.

## On the command line

`mb3d swarm worker /mnt/share/mb3d-swarm --name kitchen-pc` on each helper,
then `mb3d big.m3p --tiles 4x3 --swarm /mnt/share/mb3d-swarm` (or
`animate`, `batch`, `montecarlo` with `--swarm`). `mb3d swarm list FOLDER`
shows who is in and how far the jobs are.

## If it does not work

- **Other computers stay idle:** the computer serving the folder with Samba
  and using it itself lets the others keep an old listing. In
  `/etc/samba/smb.conf` set `smb3 directory leases = no` in `[global]` and
  `oplocks = no`, `level2 oplocks = no` in the share, restart Samba
  (`sudo systemctl restart smb`) and mount the share again on the others.
- **A computer is listed but takes nothing:** check that it runs the same
  version.
- **Slow:** tiles travel as full image buffers (hundreds of MB for very big
  pictures); a fast share helps.
