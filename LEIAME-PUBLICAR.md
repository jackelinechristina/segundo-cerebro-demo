# Como publicar a demonstração no GitHub

Repositório: `jackelinechristina/segundo-cerebro-demo`

Página esperada depois de publicar: https://jackelinechristina.github.io/segundo-cerebro-demo/

## Antes

Baixe `segundo-cerebro-demo-github.zip` para a pasta Downloads do Parrot.

Confira que o GitHub CLI está logado na sua conta:

```bash
gh auth status
```

Tem que aparecer a conta `jackelinechristina` ativa. Se não aparecer, pare e resolva o login antes de continuar.

## Publicar em um bloco só

Cole só este bloco no terminal e aperte Enter:

```bash
cd ~/Downloads && unzip -o segundo-cerebro-demo-github.zip && cd segundo-cerebro-demo && git init -b main && git add . && git commit -m "Segundo Cérebro: demonstração de portfólio" && gh repo create jackelinechristina/segundo-cerebro-demo --public --source=. --remote=origin --push && gh api -X POST repos/jackelinechristina/segundo-cerebro-demo/pages -f 'source[branch]=main' -f 'source[path]=/' && echo "Publicado. Página: https://jackelinechristina.github.io/segundo-cerebro-demo/"
```

Esse bloco faz, nesta ordem:

1. Extrai o zip em Downloads.
2. Entra na pasta `segundo-cerebro-demo`.
3. Inicia o Git na branch `main`.
4. Adiciona os arquivos e faz o primeiro commit.
5. Cria o repositório público `jackelinechristina/segundo-cerebro-demo` e envia o código.
6. Liga o GitHub Pages a partir da branch `main`, pasta raiz.
7. Mostra o endereço da página.

Se o repositório já existir, o bloco para na criação. Nesse caso, não apague nada sem conferir antes.

## Se o Pages não ligar pelo terminal

Faça na mão, é rápido:

1. Abra https://github.com/jackelinechristina/segundo-cerebro-demo
2. Clique em **Settings**.
3. No menu da esquerda, clique em **Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Em **Branch**, escolha `main` e a pasta `/ (root)`.
6. Clique em **Save**.

## Conferir se abriu

A primeira publicação pode demorar alguns minutos. Depois abra:

https://jackelinechristina.github.io/segundo-cerebro-demo/

Tem que abrir a apresentação do Segundo Cérebro, com o botão **Ver demonstração** e o aviso de dados fictícios.

Pelo terminal, dá para conferir assim:

```bash
curl -I https://jackelinechristina.github.io/segundo-cerebro-demo/
```

Resposta `200` quer dizer que a página está no ar. Resposta `404` logo depois de publicar geralmente é só espera: aguarde alguns minutos e tente de novo.

## O que está sendo publicado

- `index.html`: a demonstração, com dados fictícios.
- `README.md`: explicação do projeto.
- `.gitignore`: arquivos que nunca devem ir para o GitHub.
- `LEIAME-PUBLICAR.md`: este passo a passo.

Não tem dado real, não tem login de verdade, não tem senha e não tem chave nenhuma neste pacote.
