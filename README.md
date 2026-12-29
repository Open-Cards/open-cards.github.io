# open-cards.github.io

Publica o [Open Cards](https://github.com/xandfcosta/open-cards) em **https://open-cards.github.io/**.

Aqui não há código do jogo. A cada hora, o fluxo [`publish.yml`](.github/workflows/publish.yml) baixa a `main` do
repositório do jogo, verifica e publica, se houver algo novo. Para publicar na hora:

```sh
gh workflow run publish.yml -R Open-Cards/open-cards.github.io
```

O commit que está no ar aparece em https://open-cards.github.io/commit.txt.

## Por que um repositório separado

O navegador guarda as partidas e o aplicativo instalado por domínio. Um domínio só do Open Cards não os mistura com os
de outros projetos. Por isso, não publique outro site nesta organização: ele ficaria no mesmo domínio.

## Se a publicação automática parar

O GitHub desliga o agendamento de um repositório público depois de 60 dias sem commits nele. Para religar:

```sh
gh workflow enable publish.yml -R Open-Cards/open-cards.github.io
```
