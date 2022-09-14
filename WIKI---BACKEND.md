Saudações caros colegas,

esta é a wiki das API's do _**swop.it**_.

Nesta wiki, descreverei o funcionamento das API's do sistema.
(a wiki está em PT-BR por motivos de agilidade e comunicação, perdão @arthur).


###  Introdução

## O que é um sistema _backend_?

Sinceramente, não sei o que a bibliografia ou o Google definem como backend.
Mas, o que vocês terão a sua disposição como backend é:

"Um sistema que, ao receber um conjunto de parâmetros em determinado URL (e protocolo), retornam algum valor específico."

Pense no backend como uma função: Você passa o X, e receberá Y.
Mais precisamente, vocês (do frontend) passarão um conjuntos de informações para uma URL, e receberão a devida resposta.

Na prática, é o backend que conversa com o BD para gerir as informações de nosso sistema. O frontend jamais têm acesso do BD diretamente.
Além disso, notem que é papel do frontend gerar interfaces que recolhem as informações necessárias. E, também, é o front que deve fazer a consistência desses dados.

(leia-se o backend só obedece: se vocês passarem o `"user_id" :"sou lindo"`, o back jamais reclamará. Ele apenas faz o serviço de salvar isso corretamente, se possível.)

## Como funciona o backend?

O propósito dessa WIKI é evitar que vocês façam essa pergunta. O ideal é que, apenas lendo essa wiki, vocês saberão como receber as informações que precisam para gerar o front. Além disso, só custa mais tempo tentar entender o back. Confiem que funciona, rsrs.

## Exemplo de uso do backend:

# Login.

Dev 1: Oi pessoal, sou o Dev 1 e estou fazendo a tela de login. Eu fiz uma tela que recebe e trata o nome, email e senha do usuário.
Com estas informações, agora devo fazer o cadastro de fato do cliente no sistema. Como faço?

Etapa 1: Buscar a URL da API que você quer.
Ao final dessa wiki haverá uma lista das API's do sistema, para este exemplo, vou soprar a resposta.

`localhost:5000/api/users/signin`

Dev 1: Bueno, tenho minha URL. Que método HTTP devo usar para fazer sigin?

Etapa 2: Vou listar os métodos de cada API também, mas já deve ser óbvio que SIGNIN deve ser POST.

**POST** `localhost:5000/api/users/signin`

Dev 1: Legal, que informações devo enviar no corpo da API?

Etapa 3: Vou listar para cada API, um exemplo de objeto enviado para ela. Mas, em geral, são as informações que vocês lutaram para colocar em um form bonitinho.

![Screenshot from 2022-09-13 21-46-30](https://user-images.githubusercontent.com/68293535/190034082-99aa212d-6a70-4bba-b639-0cf2d4e9815d.png)

Etapa 4: Se tudo ocorrer bem, retornará do front uma mensagem de sucesso com algumas informações úteis.

![Screenshot from 2022-09-13 21-48-42](https://user-images.githubusercontent.com/68293535/190034299-67bc281f-1826-4d39-b28c-7eb5ce8c2980.png)


## Lista de API (as mais importantes):
(exemplo)
`url da api` **método**
(foto do que deve ser enviado) (foto do que será recebido se tudo der certo)


`localhost:5000/api/users/register` **POST**

![Screenshot from 2022-09-13 21-51-07](https://user-images.githubusercontent.com/68293535/190034493-251ec963-9b0d-4b17-82a8-5a83d52cc9eb.png)
![Screenshot from 2022-09-13 21-51-11](https://user-images.githubusercontent.com/68293535/190034494-d07d7622-c589-46b8-86ac-46ae4725a47a.png)

`localhost:5000/api/users/signin`   **POST**

`localhost:5000/api/items/register` **POST**

![Screenshot from 2022-09-13 21-51-47](https://user-images.githubusercontent.com/68293535/190034549-60792bba-405c-47e7-a22f-66f04a177bbb.png)
![Screenshot from 2022-09-13 21-51-49](https://user-images.githubusercontent.com/68293535/190034551-43f3a00e-9c51-4dc3-9b97-d84eba51e211.png)

`localhost:5000/api/items/id-do-item` **GET**
(essa api não precisa enviar nada).

![Screenshot from 2022-09-13 21-52-15](https://user-images.githubusercontent.com/68293535/190034588-f753a617-78ad-4046-8844-ecb6f9ec9f0f.png)


`localhost:5000/api/offer/id-do-item` **POST**

![Screenshot from 2022-09-13 21-52-59](https://user-images.githubusercontent.com/68293535/190034670-e3f2d1e0-5972-404c-8394-d6354972f5cc.png)
![Screenshot from 2022-09-13 21-53-02](https://user-images.githubusercontent.com/68293535/190034672-9d69a7a5-5e30-41fe-b607-de48c67a07f3.png)


