# Instalação

Baixe o arquivo do seu sistema na [última release](https://github.com/RafaelProfMgz/doknyu/releases/latest).
Cada release traz um `SHA256SUMS` para conferir o download:

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

Os binários são compilados no Ubuntu 22.04 (glibc 2.35): rodam nele e em qualquer distribuição
mais nova. Arquitetura: `x86_64`.

## Debian, Ubuntu e derivados (`.deb`)

```sh
sudo apt install ./doknyu_<versão>-1_amd64.deb
```

## Arch Linux e derivados (repositório pacman)

Acrescente ao fim de `/etc/pacman.conf`:

```ini
[doknyu]
SigLevel = Optional TrustAll
Server = https://github.com/RafaelProfMgz/pacman-tap/releases/download/x86_64
```

Depois:

```sh
sudo pacman -Sy doknyu-bin
```

As atualizações chegam com `sudo pacman -Syu`. Os pacotes ainda não são assinados, mas cada um é
o `.deb` da release conferido contra o `SHA256SUMS`.

## Homebrew (Linux)

```sh
brew tap RafaelProfMgz/tap
brew trust --formula rafaelprofmgz/tap/doknyu
brew install doknyu
```

O Homebrew 7 recusa fórmulas de taps de terceiros até você confiar nelas (a linha `brew trust`).
A fórmula compila do código-fonte, então leva alguns minutos.

## Qualquer distribuição (AppImage)

Precisa do FUSE 2 (`libfuse2` no Ubuntu 22.04/24.04).

```sh
chmod +x doknyu-x86_64.AppImage
./doknyu-x86_64.AppImage
```

O AppImage não embute Wayland, X11, Vulkan nem GL: eles vêm do seu sistema, junto com o driver
de vídeo.

## Do código-fonte

```sh
git clone https://github.com/RafaelProfMgz/doknyu
cd doknyu
cargo install --path .
```

Precisa de Rust 1.89+ e, no Ubuntu/Debian, de `libxkbcommon-dev libwayland-dev libvulkan-dev pkg-config`.

## Em preparação

Flathub, AUR, COPR e nixpkgs já têm os arquivos em
[`packaging/`](https://github.com/RafaelProfMgz/doknyu/tree/develop/packaging), mas ainda não
foram publicados.

## Depois de instalar: acesso ao Docker

O doknyu fala com o daemon pelo socket (`/var/run/docker.sock`, ou `DOCKER_HOST` se apontar para
um endereço `unix://`). Seu usuário precisa ter acesso a ele:

```sh
sudo usermod -aG docker $USER
```

Saia da sessão e entre de novo. Atenção: estar no grupo `docker` equivale a ter root na máquina.

## Atualizar

- **Pelo app:** **Procurar atualização** no rodapé da barra lateral.
- `.deb`: instale o arquivo novo por cima. pacman: `sudo pacman -Syu`. Homebrew: `brew upgrade doknyu`.
  AppImage: troque o arquivo.

## Desinstalar

Pelo app: **Desinstalar doknyu**, no rodapé da barra lateral, descobre como ele foi instalado e
remove (ou mostra o comando). Desinstalar **nunca** mexe no Docker: containers, imagens, volumes
e redes ficam como estão.

| Instalado com | Remova com |
|---|---|
| `.deb` | `sudo apt remove doknyu` |
| repositório pacman | `sudo pacman -R doknyu-bin` e apague o bloco `[doknyu]` do `/etc/pacman.conf` |
| Homebrew | `brew uninstall doknyu` |
| AppImage | apague o arquivo (e a entrada em `~/.local/share/applications/`, se tiver integrado) |
| `cargo install --path .` | `cargo uninstall doknyu` |

Para não deixar rastro, apague também as preferências: `rm -rf ~/.config/doknyu`.
