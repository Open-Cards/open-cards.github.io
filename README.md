# open-cards.github.io

Publica o [Open Cards](https://github.com/xandfcosta/open-cards) em **https://open-cards.github.io/**.

Aqui não há código do jogo. Quando um commit passa na verificação da `main` de lá, o repositório do jogo grava o código
dele em [`published`](published), e isso dispara o fluxo [`publish.yml`](.github/workflows/publish.yml): ele baixa aquele
commit, confere se é mesmo da `main` e se a verificação passou, gera o site e publica. O histórico de `published` diz o
que foi ao ar e quando.

A gravação usa uma chave de deploy que só alcança este repositório.

Para publicar à mão o último commit da `main`:

```sh
gh workflow run publish.yml -R Open-Cards/open-cards.github.io
```

O commit que está no ar aparece em https://open-cards.github.io/commit.txt.

## Por que um repositório separado

O navegador guarda as partidas e o aplicativo instalado por domínio. Um domínio só do Open Cards não os mistura com os
de outros projetos. Por isso, não publique outro site nesta organização: ele ficaria no mesmo domínio.
