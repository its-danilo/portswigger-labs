# User role can be modified in user profile

**Plataforma:** [PortSwigger Web Security Academy](https://portswigger.net/web-security/access-control/lab-user-role-can-be-modified-in-user-profile)  
**Nível:** Apprentice  
**Tema:** controle de acesso quebrado por mass assignment, o papel vem num campo que o servidor deixa eu escrever  
**Ferramentas:** Burp Suite (Proxy e Repeater)  

## O objetivo

Entro logado como `wiener`, usuário comum. Existe um painel de administração e o objetivo é chegar nele e deletar o `carlos`. A descrição do lab fala de um `roleid`, o número que define o papel do usuário. A pergunta é onde esse `roleid` vive e se eu consigo mudar o meu.

## Passo a passo

### 1. Procurar o roleid onde ele não estava

Meu primeiro palpite foi que o `roleid` chegava para mim em algum lugar visível. Olhei o DevTools inteiro, cookies, storage, e não achei. Depois pensei que viesse na resposta do login e também não estava lá.

O erro foi procurar na entrada. O `roleid` não aparece quando eu chego no site. Ele aparece no único ponto em que o site deixa eu mexer no meu próprio perfil, que é a função de trocar o email na página My account.

### 2. Olhar a resposta do change-email, não só o request

Mandei uma troca de email qualquer e mandei o `POST /my-account/change-email` para o Repeater. O hábito que resolveu o lab foi olhar a **resposta**, não o request. A resposta não era um simples "ok". Ela me devolvia o meu perfil inteiro em JSON, incluindo o `roleid`.

![Resposta do change-email no Repeater mostrando roleid igual a 1](img/01-repeater-resposta-roleid-1.png)

Ali estava o número, `"roleid":1`. Isso muda tudo. Se o servidor me mostra o `roleid` na resposta desse endpoint, é sinal forte de que ele trata o `roleid` como parte do mesmo objeto que eu estou editando. A pergunta vira direta: e se eu mandar o `roleid` junto no request. O valor do cookie de sessão e a apikey eu tarjei, porque identificam a minha conta. O `roleid` deixei à mostra, porque ele é o ponto do lab.

### 3. Mandar o roleid que eu quero

No corpo do request, que só tinha o email, acrescentei o campo `"roleid":2`. O `2` é o papel de administrador. Um detalhe que me travou por um tempo foi a vírgula. Sem a vírgula separando os dois campos, o JSON fica inválido e o servidor responde `500`. Esse `500` até ajudou, porque mostrou que o servidor de fato tenta ler e usar o que eu mando no corpo.

Com o JSON certo, `{"email":"...","roleid":2}`, mandei de novo. A resposta voltou com o papel trocado.

![Resposta do change-email no Repeater mostrando roleid igual a 2](img/02-repeater-resposta-roleid-2.png)

Agora era `"roleid":2`. O servidor aceitou o papel que eu escolhi para mim mesmo.

### 4. Usar o acesso e deletar o carlos

Com a conta já valendo como admin, o link "Admin panel" passou a aparecer e o painel abriu. Apareceu a lista com `wiener` e `carlos`. Deletei o `carlos`.

![Painel de administração com wiener e carlos na lista](img/03-painel-admin-carlos.png)

![Mensagem de usuário deletado e o lab marcado como Solved](img/04-resolvido.png)

## Por que funcionou

O endpoint de trocar email pegava todos os campos do JSON que eu mandava e jogava no objeto do meu perfil, um por um, sem escolher quais podiam ser alterados. Isso tem nome, chama mass assignment. Ele foi feito para eu atualizar o `email`, mas aceitou de quebra o `roleid`, um campo que nunca deveria estar na minha mão.

O sinal que entregou tudo foi a resposta devolver o `roleid`. Quando o mesmo objeto que eu edito é o que carrega a minha permissão, e o servidor confia nos campos que eu mando, basta eu mandar o campo certo. A decisão de qual papel eu tenho acabou dependendo do que eu escrevi no request.

## Como corrigir

- Nunca ligar campos sensíveis como `roleid` direto ao que vem no corpo da requisição. O servidor deve aceitar só uma lista fechada de campos que o usuário pode mudar, no caso só o `email`.
- Guardar e decidir o papel do usuário no servidor, a partir da sessão autenticada, nunca a partir de um valor que o cliente envia.
- Não devolver campos sensíveis na resposta de endpoints de edição de perfil. Se o `roleid` não precisa aparecer ali, ele não deveria vazar na resposta.

## O que eu aprendi

A lição prática é olhar sempre a resposta, não só o request. O request eu já conheço, porque fui eu que montei. A resposta é onde o servidor conta como ele pensa. Foi ela que me mostrou que o `roleid` andava junto do meu perfil.

E o conceito que fica é o mass assignment. Quando um endpoint aceita um objeto e copia todos os campos sem filtrar, ele confia que o cliente só vai mandar os campos de sempre. Mas eu posso mandar qualquer campo que exista no modelo lá dentro, inclusive um que controla permissão. A defesa é o servidor decidir o que o cliente pode escrever, nunca o contrário. Isso cai no que o OWASP chama de controle de acesso quebrado (WSTG-ATHZ) e, na parte de APIs, de mass assignment (WSTG-BUSL).
