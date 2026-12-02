# Unprotected admin functionality

**Plataforma:** [PortSwigger Web Security Academy](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality)  
**Nível:** Apprentice  
**Tema:** controle de acesso quebrado, painel de administração sem proteção nenhuma  
**Ferramentas:** navegador  

## O objetivo

O site tem um painel de administração escondido. O objetivo é achar esse painel e deletar o usuário `carlos` por lá. Não preciso de senha de admin nem de conta nenhuma, só preciso descobrir a URL certa.

## Passo a passo

### 1. Olhar o robots.txt

Meu primeiro instinto foi abrir o `/robots.txt` na raiz do site. Esse arquivo serve para pedir aos buscadores que não indexem certos caminhos. O problema é que ele é público e muita gente acaba listando ali justo os caminhos sensíveis que queria esconder.

Foi o que aconteceu. O arquivo tinha um `Disallow` apontando para `/administrator-panel`.

![Conteúdo do robots.txt com a linha Disallow apontando para administrator-panel](img/01-robots-txt-disallow.png)

O `Disallow` não tranca nada. Ele só pede para o robô do buscador não visitar. Para mim, que estou digitando a URL na mão, ele vira o contrário de um cadeado. Vira um mapa que diz exatamente onde está a porta que eles queriam esconder.

### 2. Entrar no painel pela URL

Peguei o caminho que estava no robots.txt e coloquei na barra do navegador, `/administrator-panel`. O painel de administração abriu direto, sem pedir login nenhum. Apareceu a lista de usuários com a opção de deletar. Cliquei em `Delete` no `carlos` e o lab mudou para `Solved`.

![Painel de administração aberto e o lab marcado como Solved](img/02-painel-admin-acessado.png)

## Por que funcionou

A proteção do painel era só o fato de a URL ser difícil de adivinhar. Isso não é controle de acesso, é esconder a chave embaixo do tapete. O servidor nunca pergunta quem eu sou quando eu bato no `/administrator-panel`. Ele só confia que, se eu cheguei até ali, é porque eu deveria estar ali.

E a URL nem estava tão escondida assim. O próprio site entregou o caminho no `robots.txt`, um arquivo feito para ser lido por qualquer um. Ou seja, a única barreira já vinha furada de fábrica.

## Como corrigir

- Checar a autorização dentro do próprio painel. Toda requisição para `/administrator-panel` precisa confirmar que a sessão é de um administrador de verdade, não só que a URL foi acertada.
- Não tratar uma URL secreta como se fosse segurança. Caminho difícil de adivinhar atrasa um curioso, não barra um atacante.
- Não listar caminhos sensíveis no `robots.txt`. Se um caminho precisa ficar fora dali, a proteção é o controle de acesso no servidor, não o pedido para o buscador não olhar.

## O que eu aprendi

O `robots.txt` é das primeiras coisas que vale olhar em qualquer alvo. Ele costuma apontar para dentro, não para fora. O que o site pede para o buscador ignorar quase sempre é o que tem de mais interessante.

E a lição maior é sobre o que conta como controle de acesso. Esconder a URL não é proteger. Proteger é o servidor perguntar quem eu sou a cada requisição e decidir se eu posso. Enquanto a única defesa for o segredo do caminho, basta alguém achar o caminho. Isso cai no que o OWASP chama de controle de acesso quebrado (WSTG-ATHZ).
