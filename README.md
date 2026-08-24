# Jardins Novo Higienópolis — Guia do Condomínio

Landing page informativa e estática para o condomínio Jardins Novo Higienópolis: cadastros, regras de convivência, comunicados e contato da administração — tudo em uma página só.

**Site no ar:** https://cond-jnh.vercel.app · https://jnh-poa.vercel.app (os dois domínios apontam para o mesmo deploy de produção).

## Estrutura

```
index.html   página única — HTML, CSS e JS embutidos, sem dependências externas
vercel.json  configuração de deploy (cleanUrls / trailingSlash)
```

Não há `styles.css`, `script.js` nem pasta `assets/`: todo o CSS vive dentro de `<style>` e todo o JS dentro de `<script>`, no próprio `index.html`. Não são usadas imagens externas — os únicos gráficos são SVGs inline e o favicon é um data URI. Isso mantém o site 100% autocontido, sem build step e sem chamadas de rede além da própria página.

## Publicar / atualizar no Vercel

O projeto Vercel (`jnh`, no time `f-one`) já está conectado a este repositório: **qualquer push para a branch `main` gera um novo deploy de produção automaticamente**. Não é necessário rodar nada manualmente no dia a dia — basta commitar e dar push.

Para configurar esse mesmo projeto do zero (caso precise recriar), veja as duas opções abaixo.

### Opção A — via CLI

```bash
npm i -g vercel
vercel            # primeiro deploy (ambiente de preview)
vercel --prod     # publica em produção
```

Framework Preset: **Other** (não há build command nem output directory — a raiz já é o site).

### Opção B — via painel do Vercel

Acesse vercel.com/new e importe este repositório do GitHub. Escolha o Framework Preset **Other** e clique em Deploy. Depois, em Project → Settings → Domains, adicione o(s) domínio(s) desejado(s). Nomes de subdomínio `algo.vercel.app` são globais — se o nome exato já estiver em uso por outra conta, o Vercel sugere um sufixo aleatório (ex.: `jnh-sandy.vercel.app`); nesse caso, tente outra variação do nome (foi assim que chegamos a `cond-jnh` e `jnh-poa`).

## Sobre o conteúdo

O texto foi extraído do guia oficial (material fornecido pela administração) e reorganizado em 15 tópicos: os cards `s1` a `s13` reúnem as regras e cadastros na seção "Guia do condomínio", e os itens `s14` (administração) e `s15` (senha do Wi-Fi, exibida publicamente) ficam na faixa de contato. A seção "Comunicados" fica preparada para receber avisos da administração e links de documentos quando existirem; por enquanto mostra um estado vazio.

## Editar conteúdo depois

Cada tópico é um bloco `<article class="card" id="sN" data-title="...">` (ou `<div class="util-card">` para os itens 14 e 15) dentro de `index.html`. Basta editar o texto diretamente ali — o índice do menu (desktop e mobile) é gerado automaticamente a partir desses blocos pelo `<script>` no fim do arquivo, então não é preciso atualizá-lo à mão.

Para editar o visual, os tokens de cor e tipografia estão centralizados no bloco `:root{...}` dentro da tag `<style>`, no topo do arquivo.
