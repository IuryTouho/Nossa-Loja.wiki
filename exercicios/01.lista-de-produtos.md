# Exercício 01 - [Lista de produtos](https://angular.io/start#create-the-product-list)

## A. Até passo 3

1. Baixar o projeto inicial [neste link](https://gitlab.com/key-estudos/angular/nossa-loja/-/archive/master/nossa-loja-master.zip) e descompactá-lo no **diretório base** de estudos (definido no primeiro passo da preparação do ambiente)
1. Abra o projeto no VS Code
1. Abra o terminal do VS Code (atalho: `CTRL + j`) e execute a instalação dos pacotes com o comando: `npm install`, espere até que termine
1. Siga os passos do exercício [desta página](https://angular.io/start#create-the-product-list) até o passo 3
1. O resultado deve ficar igual ao [resultado](https://angular.io/generated/images/guide/start/template-syntax-product-names.png) da doc
1. Entenda a doc sobre componentes [neste link](https://angular.io/guide/architecture-components), ir apenas até seção **data binding** pare antes de **pipes**, depois voltaremos a ver sobre pipes e directives
1. Entenda, pesquisando na internet, os conceitos:
    - Das tags:
        - `<h2>`, `<h3>`: São tags para formatação de texto, onde **h** é de Header (Título) e o número é o nível do título, partindo do 1 que é o título principal (maior)
        - `<div>`: Tag para criar divisões genéricas na página, sejam divisões lógicas ou estruturais
    - Instruções JS
        - variável: Espaço armazeado em memória que pode ter seu valor alterado
        - `let`: Instrução para criar uma variável que pode sofrer reatribuição valor
        - `const`: Instrução para criar uma variável que **não** pode sofrer reatribuição de valor direto na variável criada, as propriedades de um objeto pode sofrer reatribuição

## B. Passo 4 ao 7

- Prática
    1. Continue o exercício anterior, do passo 3 ao 7.
    1. Abra o arquivo **src/styles.(scss|css)** e veja a definição de estilos globais
- Conceito (Traga uma definição simples de cada item para documentarmos durante a revisão)
  - Diretivas
    - ngIf: Diretiva que a partir de uma condição definida exibe ou não o tag em que está contida
    - ngFor: Diretiva para repetição da tag em que está contida, dada uma lista (array)
  - Interpolação: Avalia expressões dentro de uma string entre `{{}}` ex.: 

    ```js
    {{ 1 + 1 }} // 2
    ```

  - Property binding: Ligação entre um atributo de uma tag do template e algum valor do arquivo TS, ligação que flui do TS para o template, ex.: [title]="product.name"
  - Event Binding: Ligação entre um evento do template e um método do arquivo TS, ligaçao que flui do template para o TS, ex.: (click)="share()"
