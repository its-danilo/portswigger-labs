# URL-based access control can be circumvented

**Plataforma:** [PortSwigger Web Security Academy](https://portswigger.net/web-security/access-control/lab-url-based-access-control-can-be-circumvented)  
**Nível:** Practitioner  
**Tema:** controle de acesso quebrado, com o front-end confiando no header `X-Original-URL`  
**Ferramentas:** Burp Suite (Proxy e Repeater)  

## O objetivo

Logado como o usuário comum `wiener`, chegar no painel de admin, que está bloqueado, e apagar o usuário `carlos`.

## Passo a passo

### 1. O acesso direto ao /admin é barrado

A home tem um link "Admin panel" apontando para `/admin`. Mandei um `GET /admin` no Repeater para ver a resposta crua, sem a tela no meio. Voltou `403 Forbidden` com o corpo `"Access denied"`.

A pergunta que isso me deixou foi: quem está dizendo não? Um 403 limpo e seco assim, antes de qualquer página, tem cara de barreira na frente da aplicação, não da aplicação em si.

![GET /admin responde 403 Access denied](img/01-get-admin-403.png)

### 2. O header X-Original-URL fura o bloqueio

Num setup com um proxy na frente, quem bloqueia o `/admin` costuma ser esse front-end, olhando o caminho na linha de requisição. O back-end atrás dele às vezes aceita um header, o `X-Original-URL`, para saber qual era o caminho original do pedido.

Então troquei o caminho de lugar. Mandei `GET /`, que é inofensivo, e coloquei `X-Original-Url: /admin` no header. Voltou `200 OK` com o HTML do painel de admin.

O front-end olhou a linha de requisição, viu `/`, e não teve motivo para bloquear. O back-end recebeu, respeitou o header e serviu o `/admin`. Os dois leram o mesmo pedido de formas diferentes.

![GET / com X-Original-Url /admin responde 200](img/02-x-original-url-admin-200.png)

### 3. O painel revela a ação de deletar

Abri essa resposta no navegador para ler o painel renderizado. Ali estava a lista de usuários com o link "Delete" do lado de cada um. Esse link aponta para `/admin/delete?username=<nome>`, que é a rota que eu preciso chamar para apagar o `carlos`.

![Painel de admin com a ação Delete](img/03-painel-admin-delete.png)

### 4. Deletar o carlos pelo mesmo truque

A primeira tentativa foi jogar tudo no header: `X-Original-Url: /admin/delete?username=carlos`. Voltou `400` com `"Missing parameter 'username'"`. Esse erro foi a dica. O caminho `/admin/delete` passou, senão eu teria levado o bloqueio, mas o parâmetro sumiu.

O motivo é que o `X-Original-URL` reescreve só o **caminho**, não a **query string**. O back-end lê o `username` da linha de requisição real, e lá não tinha nada. Então deixei o parâmetro na linha real e só o caminho no header:

```
GET /?username=carlos HTTP/2
X-Original-Url: /admin/delete
```

Voltou `302 Found` com `Location: /admin`, o redirect que a aplicação faz depois de apagar. O `carlos` foi deletado.

![Delete do carlos responde 302 para /admin](img/04-delete-carlos-302.png)

### 5. Lab resolvido

![Lab resolvido](img/05-resolvido.png)

## Por que funcionou

A aplicação tem duas camadas que leem o mesmo pedido. O front-end faz o controle de acesso olhando o caminho na linha de requisição. O back-end resolve qual recurso servir respeitando o `X-Original-URL`. Elas discordam sobre qual é o caminho que importa, e só a primeira faz a checagem.

Por isso o acesso direto dá 403 e o truque dá 200. O 403 é o front-end agindo quando vê `/admin` na linha. Quando a linha é só `/`, ele não age, e o back-end entrega o que estava escrito no header. A query continua vindo da linha real, não do header, e foi isso que explicou o 400 do meio do caminho.

## Como corrigir

- Fazer a autorização no back-end, junto de quem decide qual recurso servir, e não só no proxy da frente.
- Não confiar em headers como `X-Original-URL` e `X-Rewrite-URL` vindos do cliente. O front-end deveria descartar ou higienizar esses headers na borda.
- Negar por padrão. Se o caminho real resolvido é `/admin`, a checagem tem que valer, não importa por qual header ele chegou.

## O que eu aprendi

Toda vez que duas camadas interpretam o mesmo pedido de formas diferentes, e só uma delas faz a checagem de acesso, existe uma brecha no meio. Vale também separar na cabeça de onde vem cada coisa de um pedido: o caminho e a query string nem sempre entram pela mesma porta, e o `400` de parâmetro faltando foi justamente isso me mostrando a divisão.
