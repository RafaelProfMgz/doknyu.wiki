# FAQ

**Funciona com Podman?**
Ainda não oficialmente. O Podman expõe uma API compatível; apontar `DOCKER_HOST` para o socket
dele (`unix://$XDG_RUNTIME_DIR/podman/podman.sock`) pode funcionar, mas não é testado.

**Funciona no macOS ou Windows?**
Não. O alvo é Linux (Wayland e X11).

**Gerencia Docker remoto (TCP/SSH)?**
Não: só sockets `unix://`.

**Tem Docker Compose?**
Ainda não há tela de Compose. Os containers criados pelo Compose aparecem normalmente na lista.

**Desinstalar apaga meus containers?**
Não. Desinstalar o doknyu nunca mexe no Docker.

**Onde ficam as preferências?**
Em `~/.config/doknyu/` (ou `$XDG_CONFIG_HOME/doknyu/`). Hoje só o tema.

**Por que o app pede para eu estar no grupo `docker`?**
É como o Docker libera o socket para usuários sem `sudo`. Saiba que esse grupo equivale a root
na máquina; a alternativa mais isolada é o [Docker rootless](https://docs.docker.com/engine/security/rootless/).

**Como sugiro um recurso ou reporto um bug?**
Ideias em [Discussions](https://github.com/RafaelProfMgz/doknyu/discussions); bugs em
[Issues](https://github.com/RafaelProfMgz/doknyu/issues/new/choose).
