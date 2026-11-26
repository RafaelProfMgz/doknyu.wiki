# Configuração

O doknyu não tem arquivo de configuração para editar: tudo se ajusta pelo próprio app.

## Tema

Pela paleta de comandos (`Ctrl+Shift+P`): **Tema: seguir o sistema**, **Tema: escuro** ou
**Tema: claro**. As cores são da família [Catppuccin](https://catppuccin.com) (Mocha no escuro,
Latte no claro, com as cores do claro escurecidas para manter o contraste AA da WCAG em todo
texto). A fonte é a JetBrains Mono NL Nerd Font, embutida no app.

A escolha fica salva em `~/.config/doknyu/theme` (ou `$XDG_CONFIG_HOME/doknyu/theme`), com um dos
valores `system`, `dark` ou `light`.

## Idioma

Segue o idioma do sistema: português do Brasil para locales `pt*`, inglês para o resto. Para
forçar um idioma:

```sh
LANG=en_US.UTF-8 doknyu
LANG=pt_BR.UTF-8 doknyu
```

## Socket do Docker

`DOCKER_HOST=unix:///caminho/docker.sock` troca o socket padrão (`/var/run/docker.sock`). Veja
[[Solução de problemas|Solucao-de-problemas]] para Docker rootless e Flatpak.

## Variáveis de ambiente

| Variável | Para quê |
|---|---|
| `DOCKER_HOST` | Socket do Docker (`unix://…`) |
| `XDG_CONFIG_HOME` | Onde ficam as preferências (padrão `~/.config`) |
| `RUST_LOG` | Nível de log, ex.: `doknyu=debug` |
| `LANG` / `LC_ALL` | Idioma da interface |
