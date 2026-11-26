# Desenvolvimento

## Requisitos

- Rust **1.89+** (`rustup` recomendado).
- Ubuntu/Debian: `sudo apt install libxkbcommon-dev libwayland-dev libvulkan-dev pkg-config`.
- Docker, só para rodar de verdade e para os testes de integração.

## Rodar

```sh
cargo run                    # precisa de um daemon Docker rodando
cargo run --features fake    # cliente falso em memória, sem Docker (dados de exemplo)
```

## Checagens (as mesmas do CI)

```sh
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo test -- --ignored      # integração, precisa de Docker
```

Se mudar o `Cargo.lock`, regenere as fontes do Flatpak: `scripts/update-cargo-sources.sh`.

## Organização do código

| Onde | O quê |
|---|---|
| `src/app.rs` | Estado, `Message`, `update` e `view` da aplicação (arquitetura Elm do iced) |
| `src/views/` | Uma tela por arquivo; `detail/` tem as abas do painel (logs, stats, terminal) |
| `src/ui/` | Sistema de design: `tokens.rs` (cores, espaçamentos, tamanhos), `style.rs`, `theme.rs`, `fonts.rs`, `icons.rs` e `components/` |
| `src/docker/` | Único lugar que conhece o bollard; `fake.rs` é o cliente em memória dos testes |
| `src/model.rs` | Tipos que o resto do app enxerga |
| `src/keymap.rs`, `src/actions.rs` | Teclas → ações, e o catálogo de ações da paleta |
| `locales/` | Textos em `en.yml` e `pt-BR.yml` |

Regras que os testes cobram:

- Views nunca usam literais de cor, espaçamento ou tamanho: tudo vem de `ui::tokens`.
- Todo texto visível passa por `t!("chave")`, com a chave nos dois arquivos de `locales/`.
- Toda cor de texto passa no contraste AA (4,5:1) em todos os fundos dos dois temas
  (`ui::tokens::contrast`).
- A lógica de tela é testada pelo `update` com o `FakeClient`, sem Docker.

## Capturas de tela

As imagens de `docs/screenshots/` são geradas pelo próprio app, no build `fake`:

```sh
cargo build --features fake
XDG_CONFIG_HOME=/tmp/doknyu-shot \
DOKNYU_SCREENSHOT=docs/screenshots/stats-dark.png \
DOKNYU_SCREENSHOT_ACTIONS=dark,next,next,stats \
./target/debug/doknyu
```

Ações disponíveis: `volumes`, `networks`, `images`, `next`, `open`, `logs`, `stats`, `terminal`,
`palette`, `sidebar`, `light`, `dark`. Use um `XDG_CONFIG_HOME` temporário para não gravar o tema
nas suas preferências.

## Empacotar localmente

```sh
cargo build --release
cargo install cargo-deb --locked && cargo deb --no-build   # target/debian/*.deb
packaging/appimage/build-appimage.sh                       # target/appimage/*.AppImage
```

Detalhes de cada canal (Flatpak, AUR, COPR, Nix, Homebrew) em
[`packaging/README.md`](https://github.com/RafaelProfMgz/doknyu/blob/develop/packaging/README.md).
