# Contribuindo e releases

Guia completo: [CONTRIBUTING.md](https://github.com/RafaelProfMgz/doknyu/blob/develop/CONTRIBUTING.md).

## Fluxo de branches

```
feat/* · fix/* · docs/* · ci/*  ──PR──▶  develop  ──PR──▶  main  ──tag v*──▶  release
```

- Crie a branch a partir da **`develop`** e abra o PR **para a `develop`**.
- A `main` é produção e **só aceita PR vindo da `develop`** (o check "PR para main vem da develop"
  barra qualquer outra origem). Sem push direto nem force-push.
- Depois de cada promoção para a `main`, o workflow `back-merge.yml` abre e mergeia sozinho o PR
  `main` → `develop`.

## Commits e PRs

Formato `<tipo>(<escopo opcional>): <assunto>`, em inglês, imperativo, minúsculo, sem ponto
final. Tipos: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `build`, `ci`, `chore`.

O título do PR segue o mesmo formato e a label (`enhancement`, `bug`, `documentation`,
`translation`…) define a seção nas notas da release.

## O que roda no CI

| Evento | Workflows |
|---|---|
| PR para `develop` | CI leve (`fmt`, `clippy`, `test`, `msrv`) + conferência do `cargo-sources.json` |
| PR `develop` → `main` | CI leve + Flatpak + build do `.deb`/AppImage + origem do PR |
| tag `v*` | Release (publica) + Flatpak, depois "Pins da release" |

## Como sai uma release (mantenedor)

1. Da `develop`, crie `chore/release-X.Y.Z`, rode `scripts/bump-version.sh X.Y.Z` e abra o PR
   `chore(release): bump version to X.Y.Z` para a `develop`.
2. Promova: PR `develop` → `main`.
3. Na `main`: `git tag vX.Y.Z && git push origin vX.Y.Z`. O workflow **Release** gera o `.deb`,
   o AppImage e o `SHA256SUMS` e publica a release.
4. O workflow **Pins da release** fixa Flatpak, AUR, Nix e Homebrew na tag nova e abre um PR para
   a `develop`; revise e mergeie.
5. Publicação nos canais (AUR, Flathub, COPR, nixpkgs) é manual:
   [`packaging/README.md`](https://github.com/RafaelProfMgz/doknyu/blob/develop/packaging/README.md).

**Merge na `main` não gera release**: só a tag `v*` gera. Versões seguem [semver](https://semver.org):
tela ou recurso novo sobe o número do meio (`0.2.0` → `0.3.0`), correção sobe o último
(`0.3.0` → `0.3.1`).

## Traduções

Os textos ficam em `locales/en.yml` e `locales/pt-BR.yml`, com as mesmas chaves nos dois. Um
teste falha se faltar uma chave ou se houver texto fixo no código. Melhorias de tradução são bem-vindas
(label `translation`).
