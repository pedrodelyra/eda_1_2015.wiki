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

Uma estrutura de dados é uma coleção de dados organizados de uma maneira específica, ela é utilizada para abstrair entidades do mundo real, principalmente entidades que possuem **coleções** de elementos, os quais relacionam-se entre si de alguma forma. As estruturas de dados são simples mecanismos criados e implementados por programadores para modelar a solução de um problema no programa.
A pergunta a se fazer é: "Como construir um recurso no código fonte que me permita representar uma coleção de objetos que possuem algo em comum?". Cito aqui alguns exemplos de entidades que poderiam ser representadas no código fonte através de uma estrutura particular e sugiro ao leitor que tente imaginar, com o conhecimento atual, como seria possível representar estas entidades no código fonte:

* Uma lista de telefones
* Uma rede social
* Um sistema de posicionamento global (nome estranho?)
* Uma máquina de estados finita
* Um sistema de diretórios
* Um buffer de mensagens

Neste documento, pretendo demonstrar como realizar a criação, a inserção e remoção de elementos e a leitura de estruturas de dados.

## 2. Ponteiros
Antes de falar sobre ponteiros, gostaria de fornecer uma visão geral da memória de um computador, no caso, especialmente a memória RAM. A memória RAM se encarrega de armazenar os programas em execução em um sistema e pode ser interpretada como um imenso array de bytes. 
Qualquer segmento de memória possui **três** propriedades:

* Um **endereço** para identificar aquele segmento dentro de toda a memória.
* Um **conteúdo** que é de fato o conjunto de bytes armazenados por ele.
* Um **tamanho** que define a quantidade de bytes ocupadas por aquele segmento.
![Memory segment](http://www.learncpp.com/images/CppTutorial/Section2/MemoryAddresses.png)

Uma variável em um programa é basicamente um recurso usado para armazenar dados e se referir à uma localização de memória. Quando declaramos variáveis ao longo do nosso programa, necessitamos especificar seu tipo de dado. Para o compilador, um tipo de dado possui duas funções: definir a quantidade de bytes ocupadas por aquela variável na memória e indicar o significado do valor armazenado por ela. Para nos referirmos ao conteúdo de uma variável, isto é, os bytes contidos naquele segmento de memória (conforme a figura), apenas utilizamos seu nome ao longo do código fonte. Quando desejamos nos referir ao endereço de uma variável na memória, utilizamos o operador '&' fornecido pela linguagem C.
Exemplo:
```C
int var = 3;
int n = var; // nos referimos ao conteúdo da variável var
scanf("%d", &var); // nos referimos ao endereço da variável var
```

Resumindo, as variáveis representam segmentos de memória e possuem três propriedades: um **endereço**, um **conteúdo** e um **tamanho**. O compilador se encarrega de definir o tamanho das variáveis de acordo com seu tipo de dado e podemos nos referir ora ao conteúdo daquele segmento utilizando o identificador da variável e ora ao seu endereço de memória através do uso do operador de endereçamento '&'.

Tendo entendido bem isso, podemos estudar os ponteiros, talvez o recurso mais poderoso e mais controverso da linguagem C.

Os ponteiros são variáveis que armazenam um endereço de memória. A variável localizada no endereço de memória armazenado pelo ponteiro é dita ser referenciada por ele (dizemos também que um ponteiro **referencia** ou **aponta** para uma variável quando armazena seu endereço). Sua declaração é simples, basta utilizar o operador '\*' para especificar que uma variável é um ponteiro para algum tipo de dado.

```C
int *pointer;
```
Qual a necessidade de especificar o tipo de dado que o ponteiro aponta? Como foi dito anteriormente, o compilador determina à quantidade de memória alocada para uma variável baseando-se no seu tipo. Como o ponteiro lida diretamente com endereços de memória, é necessário que ele saiba o tamanho da variável referenciada para que seja possível acessá-la de maneira correta. Entenderemos melhor isso mais pra frente.
Um ponteiro é uma variável como qualquer outra, ocupa um segmento de memória, armazena um conjunto de bytes e possui um endereço. Quando aplicamos o operador '&' sobre um ponteiro, seu endereço na memória é obtido e quando utilizamos seu identificador nos referimos ao valor armazenado por ele (no caso, um endereço da memória). A novidade é que ao aplicarmos o operador '\*' (chamado operador de **dereferência** ou **referência indireta**) sobre um ponteiro, nós nos referimos ao **conteúdo** da variável referenciada pelo ponteiro. 
Exemplo:

```C
int var = 3;
int* pointer = &var;
&pointer; // => O endereço da variável pointer (que por acaso é um ponteiro).
pointer; // => O endereço da variável apontada pelo ponteiro (no caso, var).
*pointer; // => O conteúdo da variável apontada pelo ponteiro (no caso, 3).
```

É possível manipular uma variável indiretamente através do uso de ponteiros que a referenciem, ou seja, armazenem seu endereço de memória. Qualquer operação realizada sobre uma variável diretamente através do uso de seu identificador surtirá os mesmos efeitos que a manipulação indireta através de um ponteiro que a referencie. Ao aplicar-se o operador de dereferência sobre um ponteiro, é como se o ponteiro se transformasse na própria variável a qual ele referencia, um dos motivos que tornam os ponteiros um dos recursos mais poderosos da linguagem C.

```C
int main(void) {
  int num = 10, var = 5;
  int *ptr = &num; 
  // o endereço da variável num é atribuído ao ponteiro ptr
  *ptr = var; 
  /* o valor de var é escrito no conteúdo da variável referenciada 
  pelo ponteiro (num = 5 agora) */
  var = *ptr * 3; 
  /* var recebe o valor do conteúdo da variável referenciada pelo ponteiro
  multiplicada por 3 (var = 30 agora) */
  return 0;
}
```

### Aritmética de Ponteiros
É possível aplicar um conjunto reduzido das operações aritméticas sobre ponteiros, cada uma tendo um significado. Lembre-se, um ponteiro é uma variável como qualquer outra (ou pelo menos quase), ao somarmos valores à ponteiros nós obtemos deslocamentos na memória.
O deslocamento obtido através da aritmética de ponteiros depende do tipo de dado da variável referenciada pelo ponteiro. Quando o ponteiro é incrementado, o resultado obtido é o endereço armazenado pelo ponteiro somado à quantidade de bytes ocupada pela variável referenciada por ele.

Exemplo:

```C
int main(void) {
  int num;
  int* ptrInt = &num;
  /* suponha que o endereço de memória da variável 
  num é 0 (e cada endereço identifica 1 byte na memória) */
  ptr + 1; // resulta no endereço 4 (supondo que um int ocupe 4 bytes)
  ptr + 2; // resulta no endereço 8
  return 0;
}
```
Exemplo de um ponteiro que referencia o primeiro elemento de um array:
```C
int main(void) {
  int array[] = {1, 2, 3, 4, 5};
  int *ptr = array;
  ptr;
  // endereço de memória do primeiro elemento do array
  ptr + 1;
  // endereço de memória do segundo elemento
  // ptr + i => retorna endereço do i-ésimo elemento do array
  *ptr; 
  // conteúdo da variável referenciada pelo array, no caso, 1
  /* *(ptr + i) => o conteúdo do i-ésimo elemento do array (os parênteses são necessários devido à precedência dos operadores) */

  return 0;
}
```

### Alocação dinâmica de memória
Muitas vezes os ponteiros são utilizados em conjunto à funções de alocação dinâmica de memória. Existem funções (fornecidas pela API do C) que solicitam ao sistema operacional a alocação de uma certa quantidade de memória. Citarei aqui apenas a _malloc()_ por ser suficiente para o entendimento do tema.
A função _malloc()_ é muito simples, ela define um parâmetro do tipo _size\_t_ que recebe a quantidade de memória a ser alocada em bytes e retorna o endereço da memória recém alocada. Como a memória alocada é do tipo **void ***, ela pode ser atribuída à qualquer tipo de ponteiro (por ser um endereço genérico).
Quando a memória alocada não for mais utilizada, é necessário que ela seja liberada com a função _free()_.
Exemplo:
```C
int main(void) {
  int* ptr = malloc(sizeof(int));
  free(ptr);
  return 0;
}
```
obs: Em muitos códigos você pode encontrar o operador cast antes da função malloc. Esse cast não é necessário dependendo da implementação do seu compilador (se ele atribui um endereço genérico à qualquer ponteiro). Como utilizo o **gcc**, eu particularmente não uso e nem recomendo (já que os principais compiladores de C suportam essa atribuição).

### Ponteiros como parâmetros
As variáveis declaradas no interior de uma função (inclusive a _main()_) possuem o escopo¹ restrito àquela função, por isso são chamadas de **variáveis locais**. Os parâmetros de uma função são variáveis locais como quaisquer outras e possuem seu escopo delimitado por aquela função. Vejamos o clássico exemplo da função _swap()_, que se propõe a trocar o valor armazenado entre duas variáveis.
Talvez a primeira abordagem de um iniciante seria escrever um código parecido com este:
¹ O escopo de uma variável é o trecho de código em que ela existe na memória.

```C
void swap(int a, int b) {
  int hold = a;
  a = b; // o valor de 'b' é atribuído à 'a'
  b = hold; // o valor original de 'a' é atribuído à 'b'
}

int main(void) {
  int num1 = 3, num2 = 5;
  swap(num1, num2);
  num1; // => mantêm seu valor original: 3
  num2; // => mantêm seu valor original: 5
  return 0;
}
```

O problema neste exemplo é que os parâmetros da função _swap()_ são variáveis locais! O que acontece é o seguinte, as variáveis 'num1' e 'num2' são enviadas como argumento para a função _swap()_, seus valores (3 e 5) são atribuídos aos parâmetros 'a' e 'b' (que lembre-se, são variáveis locais!!!) e posteriormente a função realiza a troca dos valores dos seus **parâmetros**. Quando a função _swap()_ encerra sua execução, sua pilha de variáveis locais é desalocada da memória e o controle de execução é retornado à main (a main volta a ser a função a ser executada). No fim das contas, as variáveis da main ('num1' e 'num2') mantiveram seus valores e serviram apenas de insumo para a execução da função _swap()_!
É possível contornar esta situação declarando ponteiros no lugar de inteiros na lista de parâmetros da _swap()_.

```C
void swap(int* a, int* b) {
  int hold = *a;
  *a = *b; // o valor de 'b' é atribuído à 'a'
  *b = hold; // o valor original de 'a' é atribuído à 'b'
}

int main(void) {
  int num1 = 3, num2 = 5;
  swap(&num1, &num2); // enviando o endereço dos argumentos para a função
  num1; // => possui o valor original de 'num2': 5
  num2; // => possui o valor original de 'num1': 3
  return 0;
}
```
Por que este código resolve o problema? Os parâmetros da função _swap()_ ainda são **variáveis locais**, porém, ao receber o endereço dos argumentos, estes parâmetros passam a referenciar variáveis que sequer são locais à função _swap()_ e podem manipulá-las como quaisquer ponteiros o fariam. O uso de ponteiros como parâmetros nos permite vencer as restrições impostas pelos escopos das funções, ou seja, manipular variáveis que não pertencem ao escopo de uma determinada função. E é exatamente isso que ocorre quando alocamos memória dinamicamente. A função _malloc()_ aloca memória em uma região distinta da região destinada à alocação das funções ativas em um programa. E o uso de ponteiros nos permite manipular aquela memória. Isso torna os ponteiros ferramentas extremamente poderosas e ao mesmo tempo, os torna perigosos caso não sejam usados com o devido cuidado (a ponto de terem sido banidos de outras linguagens, mas isso é outra história...). No próximo tópico explicarei alguns mecanismos fornecidos pela linguagem C que podem amenizar os privilégios (quase infinitos) dos ponteiros.

## Arrays e Structs
A linguagem C fornece duas estruturas de dados prontas aos programados: os **arrays** e os **structs**. Falarei rapidamente sobre elas ao longo desta seção.

### Arrays
Os arrays são estruturas de dados homogêneas, desenhados para armazenar elementos do mesmo tipo de dado. Os elementos de um array são armazenados em um segmento contínuo na memória.




