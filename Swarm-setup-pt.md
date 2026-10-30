# Configuração do enxame

<!-- languages:start -->
[[English|Swarm-setup]] · [[Deutsch|Swarm-setup-de]] · [[Español|Swarm-setup-es]] · [[Français|Swarm-setup-fr]] · [[Bahasa Indonesia|Swarm-setup-id]] · [[Italiano|Swarm-setup-it]] · [[Nederlands|Swarm-setup-nl]] · [[Polski|Swarm-setup-pl]] · **Português** · [[Kaszëbsczi|Swarm-setup-csb]] · [[العربية|Swarm-setup-ar]] · [[اردو|Swarm-setup-ur]] · [[हिन्दी|Swarm-setup-hi]] · [[日本語|Swarm-setup-ja]] · [[한국어|Swarm-setup-ko]] · [[简体中文|Swarm-setup-zh-CN]] · [[繁體中文|Swarm-setup-zh-TW]]
<!-- languages:end -->

Vários computadores renderizam juntos uma imagem, uma animação ou um lote
através de uma pasta compartilhada. O programa não abre nenhuma conexão de
rede: quem faz o compartilhamento é a pasta. Visão geral no README:
[Renderizar em vários computadores](https://github.com/thr32423/mb3d-rs/blob/master/docs/i18n/README.pt.md#rendering-on-several-computers-the-swarm).

## Passo a passo

1. **Crie uma pasta na qual todos os computadores possam gravar**: um
   compartilhamento num NAS, um compartilhamento do Windows, Samba ou NFS.
2. **No Linux, monte-a como pasta**, por exemplo
   `sudo mount -t cifs //192.168.0.10/Public /mnt/share -o username=me,uid=$(id -u),gid=$(id -g)`.
   Um compartilhamento aberto apenas no gerenciador de arquivos (`smb://…`) não é uma pasta que o
   programa possa usar.
3. **Instale a mesma versão do mb3d-rs em todos os computadores.** Um computador com
   outra versão aparece na lista, mas não participa.
4. **Em cada computador:** aba Ferramentas ▸ **Enxame**, escolha a pasta compartilhada (o
   caminho pode ser diferente em cada computador), dê um nome ao computador e marque
   **Compartilhar este computador**.
5. **Renderize como de costume** em qualquer um deles: Calcular 3D, Render grande, Monte Carlo,
   o Criador de animações ou um lote. A linha de status mostra o compartilhamento, por
   exemplo *Compartilhando com kitchen-pc: os renders são divididos entre os 2 computadores*.

## Na linha de comando

`mb3d swarm worker /mnt/share/mb3d-swarm --name kitchen-pc` em cada computador auxiliar,
depois `mb3d big.m3p --tiles 4x3 --swarm /mnt/share/mb3d-swarm` (ou
`animate`, `batch`, `montecarlo` com `--swarm`). `mb3d swarm list FOLDER`
mostra quem está participando e em que ponto estão as tarefas.

## Se não funcionar

- **Os outros computadores ficam ociosos:** o computador que serve a pasta com Samba
  e a usa ele mesmo deixa os outros manterem uma listagem antiga. Em
  `/etc/samba/smb.conf` defina `smb3 directory leases = no` em `[global]` e
  `oplocks = no`, `level2 oplocks = no` no compartilhamento, reinicie o Samba
  (`sudo systemctl restart smb`) e monte o compartilhamento de novo nos outros.
- **Um computador aparece na lista, mas não pega nada:** verifique se ele roda a mesma
  versão.
- **Lento:** os blocos viajam como buffers de imagem completos (centenas de MB para imagens muito
  grandes); um compartilhamento rápido ajuda.
