# Primeiros passos

Abra o doknyu pelo menu de aplicativos ou rode `doknyu` no terminal. Se o Docker não estiver
acessível, a janela mostra o que falta e o comando para resolver, e tenta de novo sozinha a cada
3 segundos (veja [[Solução de problemas|Solucao-de-problemas]]).

## A janela

```
┌──────────────┬──────────────────────────────────────────────┐
│ doknyu       │ busca · filtros · nº de itens                │
│              ├──────────────────────────────────────────────┤
│ RECURSOS     │ lista (Containers, Volumes, Redes, Imagens)  │
│ Containers 3 │                                              │
│ Volumes    2 ├──────────────────────────────────────────────┤
│ Redes      4 │ painel de detalhes: Logs · Estatísticas ·    │
│ Imagens    5 │ Terminal (do container aberto)               │
│ APLICATIVO   │                                              │
├──────────────┴──────────────────────────────────────────────┤
│ conexão · contagem · atalhos · barra lateral · painel · Ctrl⇧P│
└─────────────────────────────────────────────────────────────┘
```

- **Barra lateral** (`Ctrl+B` recolhe para só ícones): as quatro telas com a contagem de cada uma
  e, embaixo, **Procurar atualização** e **Desinstalar doknyu**.
- **Barra de status:** estado da conexão, containers rodando/parados e os atalhos mais úteis da
  tela atual.

## Containers

- Busque por nome ou imagem; os filtros **Rodando** e **Parados** mostram quantos há de cada.
- Cada linha mostra o estado (ponto colorido **e** texto), a imagem, as **portas publicadas** — um
  clique abre `http://localhost:<porta>` no navegador — e o status do Docker.
- Passe o mouse ou selecione uma linha para ver as ações: **parar/iniciar**, **reiniciar** e
  **remover** (sempre pede confirmação; um container rodando só é removido forçando a parada).
- **Duplo clique** ou `Enter` abre o container no painel de detalhes.

## Painel de detalhes

`Ctrl+J` mostra ou esconde; o botão de maximizar ocupa a área toda. Abas:

- **Logs** (`Ctrl+Shift+L`): saída ao vivo com busca (`Ctrl+F`, setas para o resultado
  anterior/próximo), horários opcionais, copiar e ir para o fim. Linhas de `stderr` aparecem em
  amarelo.
- **Estatísticas** (`Ctrl+Shift+S`): CPU, memória, rede e disco com gráfico do último minuto.

  ![Estatísticas, tema claro](https://raw.githubusercontent.com/RafaelProfMgz/doknyu/develop/docs/screenshots/stats-light.png)

- **Terminal** (`Ctrl+Shift+T`): um shell dentro do container (precisa estar rodando). O ícone de
  terminal no cabeçalho abre o mesmo shell no terminal do sistema (fora do Flatpak).

## Volumes, Redes e Imagens

- **Volumes:** driver, ponto de montagem e quem usa cada um. **Limpar sem uso** remove os volumes
  que nenhum container usa (pede confirmação e lista o que vai sair).
- **Redes:** driver, sub-rede e containers conectados. Redes do sistema (`bridge`, `host`,
  `none`) não podem ser removidas.
- **Imagens:** tag, ID, tamanho, idade e quem usa. **Limpar sem tag** remove as imagens
  `<none>` que ninguém usa. Remover uma tag de uma imagem com outras tags só tira aquela tag.

## Paleta de comandos

`Ctrl+Shift+P` abre uma busca por **todas** as ações do app, com o atalho de cada uma. Digite
parte do nome (a busca é aproximada), `↑`/`↓` para escolher, `Enter` para executar, `Esc`
para fechar.

![Paleta de comandos](https://raw.githubusercontent.com/RafaelProfMgz/doknyu/develop/docs/screenshots/palette-dark.png)
