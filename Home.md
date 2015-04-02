# Estruturas de dados
Esta wiki tem como objetivo auxiliar qualquer pessoa que esteja estudando estrutura de dados. Escreverei os aspectos teóricos das estruturas e deixarei códigos (escritos em linguagem C) no repositório.

## Tópicos
1. O que são estruturas de dados
2. Ponteiros
3. Array e structs
4. Listas Encadeadas
5. Pilhas e Filas
6. Árvores Binárias
7. Grafos

## 1. O que são estruturas de dados?

Uma estrutura de dados é um modo particular de organização de dados, ela é utilizada para abstrair entidades do mundo real, principalmente entidades que possuem **coleções** de elementos, os quais relacionam-se entre si de alguma forma. As estruturas de dados são simples mecanismos criados e implementados por programadores para modelar a solução de um problema no programa.
A pergunta a se fazer é: "Como construir um recurso no código fonte que me permita representar uma coleção de objetos que possuem algo em comum?". Cito aqui alguns exemplos de entidades que poderiam ser representadas no código fonte através de uma estrutura particular e sugiro ao leitor que tente imaginar, com o conhecimento atual, como seria possível representar estas entidades no código fonte:

* Uma lista de telefones
* Uma rede social
* Um sistema de posicionamento global (nome estranho?)
* Uma máquina de estados finita
* Um sistema de diretórios
* Um buffer de mensagens

## 2. Ponteiros
Antes de falar sobre ponteiros, gostaria de fornecer uma visão geral da memória de um computador, no caso, especialmente a memória RAM. A memória RAM se encarrega de armazenar os programas em execução em um sistema e pode ser interpretada como um imenso array de bytes. 
Qualquer segmento de memória possui **três** propriedades:

* Um **endereço** para identificar aquele segmento dentro de toda a memória.
* Um conteúdo que é de fato o conjunto de bytes armazenados por ele.
* Um tamanho que define a quantidade de bytes ocupadas por aquele segmento.
![Memory segment](http://www.learncpp.com/images/CppTutorial/Section2/MemoryAddresses.png)

Uma variável em um programa é basicamente um recurso usado para armazenar dados e se referir à uma localização de memória. Quando declaramos variáveis ao longo do nosso programa, necessitamos especificar seu tipo de dado. Para o compilador, um tipo de dado possui duas funções: definir a quantidade de bytes ocupadas por aquela variável na memória e indicar o significado do valor armazenado por ela. Para nos referirmos ao conteúdo de uma variável, isto é, os bytes contidos naquele segmento de memória (conforme a figura), apenas utilizamos seu nome ao longo do código fonte. Quando desejamos nos referir ao endereço de uma variável na memória, utilizamos o operador '&' fornecido pela linguagem C.
Exemplo:
```C
int var = 3;
int n = var; // nos referimos ao conteúdo da variável var
scanf("%d", &var); // nos referimos ao endereço da variável var
```

Resumindo, as variáveis representam segmentos de memória e possuem três propriedades: um **endereço**, um **conteúdo** e um tamanho. O compilador se encarrega de definir o tamanho das variáveis de acordo com seu tipo de dado e podemos nos referir ora ao conteúdo daquele segmento utilizando o identificador da variável e ora ao seu endereço de memória através do uso do operador de endereçamento '&'.



