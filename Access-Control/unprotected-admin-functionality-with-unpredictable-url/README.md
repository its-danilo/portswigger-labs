# Unprotected admin functionality with unpredictable URL

**Plataforma:** [PortSwigger Web Security Academy](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url)  
**Nível:** Apprentice  
**Tema:** controle de acesso quebrado, painel de administração protegido só por uma URL difícil de adivinhar  
**Ferramentas:** navegador (view-source)  

## O objetivo

O site tem um painel de administração em uma URL que muda a cada instância do lab, algo tipo `/admin-xxxxxx`. A ideia dos criadores é que, se a URL é imprevisível, ninguém chega nela. O objetivo é descobrir essa URL, abrir o painel e deletar o usuário `carlos`.

## Passo a passo

### 1. Ler o HTML da página com o view-source

Nesse lab o painel não aparece no `robots.txt`. Então fui direto para o HTML da página inicial com `Ctrl+U`, que abre o código-fonte do jeito que o servidor mandou. A ideia é procurar algum lugar onde o próprio site deixe escapar o caminho do admin.

Achei logo. Tinha um bloco de JavaScript inline que monta o link do painel de administração na mão.

![Código-fonte com o script que monta o link do admin e revela o caminho](img/01-view-source-admin-dir.png)

O trecho importante era este:

```javascript
var isAdmin = false;
if (isAdmin) {
    var topLinksTag = document.getElementsByClassName("top-links")[0];
    var adminPanelTag = document.createElement('a');
    adminPanelTag.setAttribute('href', '/admin-dgc44t');
    adminPanelTag.innerText = 'Admin panel';
    topLinksTag.append(adminPanelTag);
}
```

Repara no que acontece aqui. O código só mostra o link do painel na tela se `isAdmin` for `true`, e para mim ele é `false`. Mas o caminho `/admin-dgc44t` está escrito dentro do próprio script, que vai para o navegador de qualquer visitante. Esconder o link do menu não esconde o endereço. Ele estava ali no fonte o tempo todo.

### 2. Abrir o painel pela URL e apagar o carlos

Copiei o caminho `/admin-dgc44t` e coloquei na barra do navegador. O painel abriu direto, sem pedir login. Apareceu a lista de usuários com `wiener` e `carlos`.

![Painel de administração aberto com wiener e carlos na lista](img/02-painel-admin-carlos.png)

Cliquei em `Delete` no `carlos`.

### 3. Lab resolvido

Apareceu a mensagem `User deleted successfully!` e o lab mudou para `Solved`.

![Mensagem de usuário deletado e o lab marcado como Solved](img/03-resolvido.png)

## Por que funcionou

É o mesmo erro de fundo do lab do painel sem proteção, só com um disfarce a mais. A única barreira do `/admin-dgc44t` era ser uma URL difícil de adivinhar. Isso não é controle de acesso.

E a URL nem precisava ser adivinhada. O site tentou esconder o link com `if (isAdmin)`, só que essa checagem roda no navegador, do meu lado. Qualquer coisa que o servidor manda para o cliente, o cliente consegue ler, inclusive o JavaScript inteiro. O caminho do admin viajou em texto puro dentro do HTML para todo mundo que abre a página. Esconder o botão não esconde o endereço que o botão apontaria.

Quando eu bati direto no `/admin-dgc44t`, o servidor abriu o painel sem conferir se eu era administrador. Ele confiou que, se eu sabia a URL, era porque eu podia.

## Como corrigir

- Checar a autorização no servidor a cada acesso ao painel. A requisição para `/admin-dgc44t` precisa confirmar que a sessão é de um administrador, não só que a URL foi acertada.
- Não usar URL secreta como se fosse proteção. Caminho imprevisível atrasa um curioso, mas não é controle de acesso.
- Nunca deixar o caminho do admin escrito no HTML ou no JavaScript que vai para o cliente. Decisão de quem vê o quê não pode depender de um `if` que roda no navegador.

## O que eu aprendi

Depois do `robots.txt`, o próximo lugar para olhar em qualquer alvo é o código-fonte da página com `Ctrl+U`. Dá para ler o HTML e todo o JavaScript inline que o servidor mandou, e é comum achar caminho de admin, comentário esquecido, chave de API ou endpoint que não deveria estar ali.

A lição que fica é não confiar em nada que roda no cliente para proteger alguma coisa. Um `if (isAdmin)` no navegador só decide o que desenhar na tela, não quem pode acessar o quê. A decisão de acesso tem que ser do servidor, a cada requisição. Enquanto a defesa for esconder a URL, basta ler o fonte para achar. Isso cai no que o OWASP chama de controle de acesso quebrado (WSTG-ATHZ).
