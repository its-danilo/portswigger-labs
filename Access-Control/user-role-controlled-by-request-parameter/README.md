# User role controlled by request parameter

**Plataforma:** [PortSwigger Web Security Academy](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter)  
**Nível:** Apprentice  
**Tema:** controle de acesso quebrado, o papel de admin decidido por um cookie que está do meu lado  
**Ferramentas:** navegador (DevTools, aba Storage)  

## O objetivo

Entro logado como `wiener`, um usuário comum. Existe um painel de administração, e o objetivo é chegar nele e deletar o `carlos`. A diferença para os labs anteriores é que aqui não tem URL secreta para achar. A pergunta é outra: como o site sabe que eu não sou admin.

## Passo a passo

### 1. Perguntar como o site decide que eu não sou admin

Em vez de caçar a porta do admin, eu quis entender o critério. Toda vez que uma página me trata diferente de um administrador, alguma coisa guarda esse "você não é admin" em algum lugar. Então abri o DevTools na aba Storage para ver que estado o site mantém do meu lado.

Na hora que vi a lista de cookies, a resposta estava escrita com todas as letras. Tinha um cookie chamado `Admin` com valor `false`.

![Cookie Admin com valor false na aba Storage do DevTools](img/01-cookie-admin-false.png)

Um cookie booleano chamado `Admin` é o maior sinal de alerta possível. Cookie fica no navegador, ou seja, do meu lado da conexão. Se o site está perguntando para o meu próprio navegador se eu sou admin, quem responde sou eu. O valor do cookie de sessão eu tarjei, porque ele é o que de fato me identifica. O `Admin` eu deixei à mostra, porque ele é o ponto do lab.

### 2. Virar o booleano

Troquei o valor do cookie `Admin` de `false` para `true` ali mesmo no DevTools. Nada de ferramenta, nada de payload. Só editei um campo que já estava na minha mão.

![Cookie Admin agora com valor true](img/02-cookie-admin-true.png)

### 3. O link do painel apareceu, mas isso ainda é só o navegador

Atualizei a página e surgiu um link novo no menu, "Admin panel", que antes não existia.

![Link Admin panel novo no menu do site](img/03-link-admin-panel.png)

Aqui vale frear um segundo. Esse link aparecer só prova que o JavaScript da página lê o cookie `Admin` para decidir o que desenhar na tela. Isso é cosmético. A pergunta que importa continua de pé: quando eu clicar, o servidor vai conferir de novo quem eu sou, ou vai confiar no mesmo cookie que eu acabei de forjar.

### 4. O servidor confiou no mesmo cookie

Cliquei no link e o painel abriu. Apareceu a lista com `wiener` e `carlos`. Deletei o `carlos` e o lab virou `Solved`.

![Painel de administração com wiener e carlos na lista](img/04-painel-admin-carlos.png)

![Mensagem de usuário deletado e o lab marcado como Solved](img/05-resolvido.png)

Essa é a confirmação que eu queria. O servidor tomou a decisão de acesso olhando o cookie `Admin=true`. Ele confiou num valor que eu controlo.

## Por que funcionou

O servidor decidia quem é admin lendo um cookie que viaja no navegador do usuário. Cookie é dado do cliente. O cliente pode mandar o valor que quiser. Então o site estava, na prática, perguntando para o atacante se o atacante é admin.

O cookie `Admin=false` dava a falsa sensação de que existia um controle. Mas um controle que eu consigo reescrever não controla nada. A decisão de autorização estava no lugar errado, do lado de quem ela deveria barrar.

## Como corrigir

- Decidir o papel do usuário no servidor, a partir da sessão autenticada, nunca a partir de um cookie ou parâmetro que o cliente envia.
- Guardar no servidor quem é admin. O cliente só carrega um identificador de sessão opaco, e o servidor resolve as permissões a partir dele.
- Conferir a permissão no próprio endpoint do painel. Mesmo que um link não apareça na tela, a rota precisa barrar quem não é admin de verdade.

## O que eu aprendi

O atalho de raciocínio desse lab é desconfiar de qualquer decisão de segurança que esteja do lado do cliente. Cookie, campo escondido de formulário, parâmetro de URL, valor no localStorage. Tudo isso o usuário vê e edita. Se o servidor decide algo com base nesses valores, ele está confiando no atacante.

Reparei também na diferença entre o que a tela mostra e o que o servidor permite. O link "Admin panel" aparecer era só o frontend reagindo ao cookie. A prova real foi o servidor abrir o painel. Esconder um botão nunca é controle de acesso, e mostrar um botão nunca é a brecha. A brecha é o servidor aceitar a decisão que veio de fora. Isso cai no que o OWASP chama de controle de acesso quebrado (WSTG-ATHZ).
