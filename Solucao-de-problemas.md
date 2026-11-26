# Solução de problemas

Quando não consegue falar com o Docker, o doknyu mostra uma tela com a causa e o comando para
resolver (com botão **Copiar**) e tenta de novo a cada 3 segundos.

## "O Docker não está instalado"

Instale seguindo o [guia oficial](https://docs.docker.com/engine/install/) e volte para a janela.

## "O serviço do Docker está parado"

```sh
sudo systemctl start docker
# para iniciar junto com o sistema:
sudo systemctl enable --now docker
```

## "Permissão necessária para usar o Docker"

```sh
sudo usermod -aG docker $USER
```

Saia da sessão e entre de novo (ou reinicie). Para conferir: `docker ps` sem `sudo` deve funcionar.

## Docker rootless ou socket em outro lugar

Defina `DOCKER_HOST` antes de abrir o app:

```sh
DOCKER_HOST=unix://$XDG_RUNTIME_DIR/docker.sock doknyu
```

Só endereços `unix://` são aceitos.

## Flatpak: "O Doknyu não enxerga o socket do Docker"

O sandbox precisa de acesso ao socket. Docker padrão:

```sh
flatpak override --user --filesystem=/run/docker.sock io.github.rafaelprofmgz.Doknyu
```

Docker rootless:

```sh
flatpak override --user --filesystem=xdg-run/docker.sock io.github.rafaelprofmgz.Doknyu
```

Se o socket estiver em outro lugar: `flatpak override --user --env=DOCKER_HOST=unix:///caminho/docker.sock io.github.rafaelprofmgz.Doknyu`.

## A aba Terminal não abre

- O container precisa estar **rodando**.
- A imagem precisa ter um shell (`sh`); imagens *distroless* ou `scratch` não têm.

## O AppImage não abre

- Instale o FUSE 2: `sudo apt install libfuse2` (Ubuntu 22.04) ou `libfuse2t64` (24.04).
- Ou extraia e rode sem FUSE: `./doknyu-x86_64.AppImage --appimage-extract-and-run`.

## Janela preta, sem desenho ou travando

O doknyu desenha com a GPU (wgpu: Vulkan/GL). Atualize o driver de vídeo. Em máquinas virtuais
sem aceleração, force o renderizador por software:

```sh
ICED_BACKEND=tiny-skia doknyu
```

## Coletar logs para um bug report

```sh
RUST_LOG=doknyu=debug doknyu 2> doknyu.log
doknyu --version
```

Anexe o `doknyu.log` (revise antes: pode conter nomes de containers) e a versão ao
[abrir uma issue](https://github.com/RafaelProfMgz/doknyu/issues/new/choose).
