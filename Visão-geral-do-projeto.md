# Sobre o projeto de automação
 ✔️ Neste tópico, descreveremos uma visão geral do projeto de automação, tais como: Objetivo, tecnologias, plugins, etc.
> 👨‍🏫 O projeto de automação dos testes de regressão automatizados do sistema Tax Automation, tem a finalidade de garantir a qualidade do sistema, uma vez que os referidos teste de regressão já fazem parte de um processo de integração continua, e  tambem poderá ser executado a qualquer momento em ambiente de desenvolvimento local, QA etc.
>  
>  Para desenvolvimento desta automação de testes, foram utilizados: Cypress com Java Script, e o pugin cucumber.


<img src="https://user-images.githubusercontent.com/18580710/218479566-df9c1880-ab1d-49ab-a0b8-dde3e7f632a2.png" width="300">

<img src ="https://user-images.githubusercontent.com/18580710/218479880-2a155a2d-5db7-4234-b77c-53015a60f765.png" width="180">

<img src ="https://user-images.githubusercontent.com/18580710/218479963-36aaaa3a-e6f8-4051-87d5-a3a0710c3eec.png"  width="180">

<img src ="https://user-images.githubusercontent.com/18580710/218480019-9140367a-cc6b-4fcd-89b4-dd785bb76b73.png"  width="180">



<img src ="https://user-images.githubusercontent.com/18580710/218480076-120baf2a-c877-4497-ad76-f7c6defadbd6.png"  width="500">


## Cypress
> 👨‍🏫 O Cypress é um framework para automação de testes end-to-end, onde atualmente usa a linguagem JavaScript ou TypeScript,  e roda em vários navegadores como Chrome, Firefox, Edge, entre outros. 
>
> O Cypress permite também a automação de testes para o back-end da aplicação, como também para o front-end, semelhante as automações de testes desenvolvidas com selenium.

## BDD
> 👨‍🏫 BDD é técnica de desenvolvimento ágil que visa integrar regras de negócios com linguagem de programação, focando o comportamento do software. Além disso, pode-se dizer também, que BDD é a evolução do TDD. Isto porque, os testes ainda orientam o desenvolvimento, ou seja, primeiro se escreve o teste e depois o código.


> Vejamos um modelo de testes do BDD em que cada cenário é dividido em 3 blocos: 
>
> **Given:** dado um determinado contexto (tem-se determinada reação);
>
> **When:** quando ocorrer algo;
>
> **Then:** então se espera algo.


> Exemplo na pratica: 
>
> **dada** (given) uma nova promoção
>
> **quando** (when) ela for lançada oficialmente
>
> **então** (then) será enviada uma notificação a um determinado grupo.

> Este formato de palavras reservadas (**given**, **when**, **then**), utilizada nos exemplos acima, é chamda de linguagem Gherkins.

## Gherkins
> 👨‍🏫 Gherkins é uma linguagem que foi criada especialmente para descrições de comportamento, ela tem a capacidade de remover detalhes da lógica de
> programação, e focar no comportamento que uma funcionalidade deve ter.


## Cucumber
> 👨‍🏫 O plugin quiucâmber interpreta o comportamento dos testes escritos na linguagem Gherkins, e gera uma estrutura de código composta por métodos que 
> deverão ser implementados conforme o comportamento esperado.

> Proxima etapa:
>
> Clique em: [Visão-geral-do-projeto](https://github.com/edvdlf/minhawiki/wiki/Visão-geral-do-projeto) para a próxima etapa do tutorial.







