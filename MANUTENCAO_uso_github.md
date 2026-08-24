# Como mexer no site pelo GitHub — guia para o time de comunicação

Esse documento é para quem nunca usou GitHub e vai ajudar a manter o site do Jardins Novo Higienópolis atualizado (trocar um texto, corrigir um horário, atualizar a senha do Wi-Fi, publicar um comunicado etc.).

Não precisa saber programar. O site inteiro é um único arquivo (`index.html`) e a maior parte das mudanças é só achar o texto certo e trocar por outro. Vamos do zero: criar sua conta, até publicar sua primeira alteração no ar.

## Antes de tudo: três palavras que você vai ver sempre

Pensa assim, com analogias do dia a dia:

**Repositório** — é a pasta do projeto guardada na nuvem. O nosso se chama `jnh-comunicacao`. É tipo uma pasta do Google Drive, só que com superpoderes: ela guarda o histórico completo de tudo que já mudou, quem mudou e quando.

**Commit** — é "salvar uma versão" da pasta, com uma etiqueta explicando o que você mudou (tipo "atualizei o telefone da portaria"). Cada commit fica guardado pra sempre no histórico, então dá pra sempre voltar atrás se algo der errado.

**Branch main** — é a versão oficial, a que está no ar agora. Quando você faz um commit direto nela, o site publica sozinho a mudança em cerca de um minuto (isso já está configurado, você não precisa fazer nada extra pra "publicar").

## Passo 1 — Criar sua conta no GitHub

Se você ainda não tem conta, é rápido e gratuito.

Acesse `github.com/signup`. Informe seu e-mail, crie uma senha e escolha um nome de usuário (pode ser algo simples, tipo seu primeiro nome + sobrenome). O GitHub vai pedir para confirmar seu e-mail — abre a caixa de entrada e clica no link de confirmação. Pronto, conta criada.

## Passo 2 — Pedir acesso ao repositório do site

Sua conta sozinha ainda não tem permissão para editar o repositório `jnh-comunicacao` — isso é proposital, é uma trava de segurança do GitHub.

Manda seu nome de usuário do GitHub pra quem administra o repositório (hoje, o Ricardo) e peça para ser adicionado como colaborador. Você vai receber um convite por e-mail — é só abrir e clicar em "Accept invitation". A partir daí você já consegue editar.

## Passo 3 — Entender onde o site mora

Acesse `github.com/ricardoshuree/jnh-comunicacao`. Essa é a página principal do repositório. Repara nos arquivos listados:

`index.html` é o site inteiro — todo o texto, as cores e o comportamento dos botões estão nesse único arquivo. É nele que você vai mexer na maioria das vezes.

`README.md` explica a estrutura técnica do projeto, pra quem quiser se aprofundar.

`vercel.json` é uma configuração de publicação — normalmente você nunca precisa tocar nele.

## Passo 4 — Fazer sua primeira alteração (direto pelo navegador, sem instalar nada)

Essa é a forma mais simples de editar: tudo pelo próprio site do GitHub, sem instalar programa nenhum no computador.

### Abra o arquivo para editar

Na página do repositório, clique em `index.html`. Você vai ver o conteúdo do arquivo. No canto superior direito da área de código, clique no ícone de lápis (editar) — se não aparecer, clique no menu de três pontos e escolha "Edit this file".

### Encontre o trecho que você quer mudar

Com o cursor dentro da área de texto, use `Ctrl+F` (ou `Cmd+F` no Mac) para abrir a busca do navegador e procurar uma palavra do trecho que você quer alterar — por exemplo, procure `3392-6175` para achar o telefone da administração, ou `Jardins2025` para achar a senha do Wi-Fi.

### Edite o texto

Clique bem no meio do trecho que quer trocar, apague o texto antigo e digite o novo. Trate esse editor como um bloco de notas: só troque o texto entre as tags (as palavrinhas entre `< >`) e não mexa nas próprias tags. Se travar ou não tiver certeza de algum trecho mais técnico (dentro de `<style>` ou `<script>`), é melhor pedir ajuda antes de mexer, porque essas partes controlam o visual e o funcionamento do site.

### Confira o resultado

Clique na aba "Preview" (ao lado de "Edit", no topo da área de código) para ver como o texto ficou renderizado, sem código por perto. Se estiver certo, volte para "Edit".

### Salve sua alteração (commit)

Role até o topo da página e clique no botão verde "Commit changes...". Vai abrir uma caixinha pedindo um resumo do que você mudou — escreva algo curto e claro, tipo "Atualiza telefone da administração". Deixe marcada a opção "Commit directly to the main branch" e clique no botão verde "Commit changes".

Pronto — sua alteração está salva e, em cerca de um minuto, o site publicado já reflete a mudança.

## Passo 5 — Conferir se o site atualizou

Abra `cond-jnh.vercel.app` (ou `jnh-poa.vercel.app`) numa aba nova, espere uns 30 segundos a 1 minuto depois do commit e dê um refresh forçado na página (`Ctrl+Shift+R` no Windows, `Cmd+Shift+R` no Mac) para garantir que o navegador não está mostrando uma versão antiga guardada em cache.

Se quiser acompanhar o progresso da publicação em tempo real, o painel do Vercel mostra o status de cada deploy — mas normalmente nem é preciso, é só esperar o minutinho.

## Indo além (opcional): editando pelo computador com o GitHub Desktop

O fluxo pelo navegador cobre o dia a dia. Mas se você for fazer mudanças maiores, ou quiser testar o site no seu computador antes de publicar, vale instalar o GitHub Desktop (`desktop.github.com`) — é um programa com botões, sem linha de comando.

Nele você clona (faz uma cópia local) do repositório, edita o `index.html` com qualquer editor de texto, abre o arquivo direto no navegador para conferir como ficou antes de publicar, e quando estiver satisfeito, escreve um resumo da mudança e clica em "Commit to main" e depois em "Push origin" para enviar pro GitHub. Esse tópico merece uma conversa à parte quando alguém do time quiser seguir por esse caminho.

## Boas práticas

Sempre escreva um resumo claro no commit — quem olhar o histórico depois precisa entender o que mudou só de ler a frase.

Faça uma alteração por vez. Se for mudar três coisas diferentes, prefira três commits pequenos a um só gigante — fica mais fácil desfazer se algo der errado.

Evite mexer em qualquer trecho dentro de `<style>` ou `<script>` sem saber o que está fazendo. É onde vive o visual e o comportamento do site, e um caractere fora do lugar pode quebrar a página inteira.

Se acontecer algum erro ou algo parecer estranho, tira um print da tela e chama quem administra o repositório antes de continuar mexendo. Como tudo fica no histórico, praticamente nada é definitivo — sempre dá pra voltar atrás.

## Onde pedir ajuda

Dúvidas sobre acesso, permissões ou qualquer trava técnica: fala com o Ricardo (administrador do repositório). Esse documento pode e deve crescer — se alguma dúvida não estiver respondida aqui, é sinal de que falta uma seção nova.
