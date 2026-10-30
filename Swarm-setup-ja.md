# スウォームの設定

<!-- languages:start -->
[[English|Swarm-setup]] · [[Deutsch|Swarm-setup-de]] · [[Español|Swarm-setup-es]] · [[Français|Swarm-setup-fr]] · [[Bahasa Indonesia|Swarm-setup-id]] · [[Italiano|Swarm-setup-it]] · [[Nederlands|Swarm-setup-nl]] · [[Polski|Swarm-setup-pl]] · [[Português|Swarm-setup-pt]] · [[Kaszëbsczi|Swarm-setup-csb]] · [[العربية|Swarm-setup-ar]] · [[اردو|Swarm-setup-ur]] · [[हिन्दी|Swarm-setup-hi]] · **日本語** · [[한국어|Swarm-setup-ko]] · [[简体中文|Swarm-setup-zh-CN]] · [[繁體中文|Swarm-setup-zh-TW]]
<!-- languages:end -->

複数のコンピュータが、共有フォルダを通して 1 枚の画像、アニメーション、バッチ処理を一緒にレンダリングします。プログラムはネットワーク接続を開きません。共有はフォルダが担います。README の概要：
[複数のコンピュータでのレンダリング](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.ja.md#rendering-on-several-computers-the-swarm)。

## 手順

1. **すべてのコンピュータが書き込めるフォルダを用意します**：NAS の共有、
   Windows の共有、Samba、または NFS。
2. **Linux ではフォルダとしてマウントします**。たとえば
   `sudo mount -t cifs //192.168.0.10/Public /mnt/share -o username=me,uid=$(id -u),gid=$(id -g)`。ファイルマネージャーで開いただけの共有（`smb://…`）は、プログラムが使えるフォルダではありません。
3. **すべてのコンピュータに同じバージョンの mb3d-rs をインストールします。**
   別のバージョンのコンピュータは一覧に表示されますが、参加しません。
4. **各コンピュータで：** ツール タブ ▸ **Swarm** を開き、共有フォルダを選び（パスはコンピュータごとに違っていてもかまいません）、コンピュータに名前を付けて
   **このコンピュータを共有** にチェックを入れます。
5. どのコンピュータでも **いつもどおりにレンダリングします**：3D計算、大判レンダー、モンテカルロ、アニメーションメーカー、バッチ処理。ステータス行に共有の状況が表示されます。たとえば *kitchen-pc と共有中: レンダリングは 2 台のコンピュータで分担されます*。

## コマンドラインで

手伝う各コンピュータで `mb3d swarm worker /mnt/share/mb3d-swarm --name kitchen-pc` を実行し、それから `mb3d big.m3p --tiles 4x3 --swarm /mnt/share/mb3d-swarm`（または
`animate`、`batch`、`montecarlo` に `--swarm` を付けて）を実行します。`mb3d swarm list FOLDER`
で、誰が参加していて、ジョブがどこまで進んだかがわかります。

## うまくいかないとき

- **他のコンピュータが何もしない：** Samba でフォルダを公開し、自分でもそのフォルダを使っているコンピュータが、他のコンピュータに古いフォルダ一覧を保持させています。
  `/etc/samba/smb.conf` で `[global]` に `smb3 directory leases = no`、共有に
  `oplocks = no`、`level2 oplocks = no` を設定し、Samba を再起動して（`sudo systemctl restart smb`）、他のコンピュータで共有をマウントし直してください。
- **コンピュータが一覧にあるのに何も受け持たない：** 同じバージョンを実行しているか確認してください。
- **遅い：** タイルは画像バッファのまま丸ごと受け渡されます（とても大きな画像では数百 MB）。速い共有ほど効果があります。
