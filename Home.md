# Estruturas de dados
Esta wiki tem como objetivo auxiliar qualquer pessoa que esteja estudando estrutura de dados. Escreverei os aspectos teóricos das estruturas e deixarei códigos (escritos em linguagem C) no repositório.

## Tópicos
1. O que são estruturas de dados?
2. Ponteiros
3. Array e structs
4. Listas Encadeadas
5. Pilhas e Filas
6. Árvores Binárias
7. Grafos

## 1. O que são estruturas de dados?

Uma estrutura de dados é uma coleção de dados organizados de uma maneira específica, ela é utilizada para abstrair entidades do mundo real, principalmente entidades que possuem um **conjunto de elementos**, os quais relacionam-se entre si de alguma forma. As estruturas de dados são simples mecanismos criados e implementados por programadores para modelar a solução de um problema no programa.
A pergunta a se fazer é: "Como construir um recurso no código fonte que me permita representar uma coleção de objetos que possuem algo em comum?". Cito aqui alguns exemplos de entidades que poderiam ser representadas no código fonte através de uma estrutura particular e sugiro ao leitor que tente imaginar, com o conhecimento atual, como seria possível representar estas entidades no código fonte:

* Uma lista de telefones
* Uma rede social
* Um sistema de posicionamento global (nome estranho?)
* Uma máquina de estados finitos
* Um sistema de diretórios
* Um buffer de mensagens

Neste documento, pretendo demonstrar como realizar a criação, a inserção e remoção de elementos e a leitura de estruturas de dados.

## 2. Ponteiros
Antes de falar sobre ponteiros, gostaria de fornecer uma visão geral da memória de um computador, no caso, especialmente a memória RAM. A memória RAM se encarrega de armazenar os programas em execução em um sistema e pode ser interpretada como um imenso array de bytes. 
Qualquer segmento de memória possui **três** propriedades:

* Um **endereço** para identificar aquele segmento dentro de toda a memória.
* Um **conteúdo** que é de fato o conjunto de bytes armazenados por ele.
* Um **tamanho** que define a quantidade de bytes ocupada por aquele segmento.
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
  /* *(ptr + i) => o conteúdo do i-ésimo elemento do array 
(os parênteses são necessários devido à precedência dos operadores) */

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

### Ponteiros constantes
A palavra chava **const** que a linguagem C oferece nos permite especificar que uma variável armazena um valor constante (uma **variável constante**?! Tá de zoas?), isto é, uma vez atribuído um valor à ela **durante sua declaração**, ela nunca mais possuirá outro valor além daquele ao longo de toda a execução do programa. Uma tentativa de alterar o valor de uma constante é um erro de compilação.
Exemplo:
```C
const int x = 3; 
// a variável x armazenará o valor 3 durante toda a execução do programa

const int y;
y = 10; 
// erro de compilação, tentativa de alterar o valor de uma constante
```

Isto também pode ser aplicado à ponteiros:
```C
int * const ptr = malloc(sizeof(int)); 
/* a variável ptr é um ponteiro constante, isto é, referenciará o endereço
de memória retornado por malloc() até o término do programa */
// ptr = &x => qualquer tentativa desta natureza gerará um erro de compilação
```
Também é possível especificar que um ponteiro referencie uma constante. Neste exemplo, o ponteiro pode referenciar quaisquer variáveis ao longo da execução do programa, porém nunca poderá alterar o valor da variável referenciada por ele (mesmo que esta não seja constante, como no exemplo):
```C
int x = 3;
const int * ptr = &x;
// ptr = &y => se y fosse um inteiro, isto seria inteiro
/* *ptr = 10 => qualquer tentativa desta natureza geraria 
um erro de compilação */
```

Por fim, é possível que um ponteiro seja constante e referencie uma constante:
```C
int x = 3;
const int * const ptr = &x;
```
No último exemplo, a variável 'ptr' jamais referenciará outra variável e jamais alterará o valor de 'x'.

Qual a vantagem de aplicar a palavra **const** à ponteiros? A vantagem é que este mecanismo nos permite amenizar funções de efeito-colateral (que altera as variáveis enviadas como argumento, como a função _swap()_). Ao aplicar a palavra **const** à ponteiros, nós restringimos seus privilégios:
* __int *x__: pode referenciar qualquer variável ao longo da execução do programa e alterá-las conforme seu desejo.
* __const int *x__: pode referenciar qualquer variável ao longo da execução do programa, porém é proibido de alterar seus valores.
* __int * const x__: referencia **apenas** a variável cujo endereço foi atribuído durante sua inicialização e é permitido alterar seu valor.
* __const int * const x__: referencia **apenas** a variável cujo endereço foi atribuído durante sua inicialização e **não** é permitido alterar seu valor.

Uma das vantagens da utilização deste mecanismo é a garantia do **princípio do menor privilégio**. Qualquer recurso (seja função ou variável) ao longo de um programa deve possuir **apenas os privilégios necessários para que seu propósito seja cumprido**. Está é uma boa prática empregada à implementação de programas. Pense comigo, faria sentido alguém fazer algo do tipo:
```C
double pi = 3.14;
```
Com certeza não! A declaração de 'pi' define uma **variável**, seu valor pode ser modificado acidentalmente ao longo do programa e o depuramento deste código gerará uma imensa dor de cabeça, já que o programador considerará que 'pi' é uma constante e jamais duvidará disso. A palavra chave **const deve** ser aplicada em casos como este.
```C
const double pi = 3.14;
```

Vamos a outro exemplo, imagine que desejamos implementar uma função que se propõe a imprimir os elementos de um array:
```C
void display_array(int array[], int size) {
  int i;
  for(i = 0; i < size; i++) {
    printf("%d\n", array[i]);
  }
}
```
Entenda o propósito da função: exibir os elementos de um array. Agora reflita e questione, ao longo da execução desta função, para que seu objetivo seja atingido: 
O tamanho do array deve ser alterado em algum momento?
O parâmetro 'array[]' (que aliás, é convertido para int* array pelo compilador), armazenará o endereço de outro array além do enviado como argumento?
O parâmetro 'array[]' alterará o valor dos elementos do array enviado como argumento?

A resposta para todas estas perguntas é **não**. Se esta função realiza **somente** a leitura de um array, qual o sentido de conceder aos seus parâmetros os privilégios de: alterar os elementos do array, referenciar outra variável ao longo de sua execução, permitir que o valor de uma constante (o tamanho do array, 'size') seja alterado? Aplique a palavra **const** com os devidos cuidados para garantir (em tempo de compilação) que as variáveis tenham o comportamento que você deseja e não possuam mais privilégios do que necessitam para cumprir seu propósito. Um parâmetro que realiza **apenas a leitura** do argumento deve ser mantido constante para garantir que seu valor não seja alterado e a leitura, por sua vez, seja comprometida.
Entenda que mesmo que os argumentos enviados **não** sejam constantes, definir os parâmetros como constantes em determinados casos garante que sua função esteja agindo da maneira certa, tudo isso em tempo de compilação.
Volto a frisar: o uso da palavra **const** não é necessário para que seu programa seja executado corretamente, porém, garante em tempo de compilação que nenhuma discrepância esteja ocorrendo de acordo com o desenho e proposta do seu programa. (Você não deseja em nenhum momento que ocorra algo do tipo size = 132 ao longo da sua função de leitura do array).
Os exemplos citados aqui são extremamente simples e portanto, talvez você não veja sentido no emprego da palavra **const**, porém, em programas grandes com funções mais complexas, seu uso é essencial e adquirir a prática de aplicá-la nos momentos certos é sempre bem vinda.

```C
// Aplicação da palavra-chave const à variáveis read-only
void display_array(const int * const array, const int size) {
  int i;
  for(i = 0; i < size; i++) {
    printf("%d\n", array[i]);
  }
}
```

### Ponteiros Genéricos
A linguagem C admite ponteiros genéricos. Um ponteiro genérico é um ponteiro do tipo __void *__, uma variável deste tipo pode receber **qualquer** tipo de ponteiro e pode ser atribuída à **qualquer** ponteiro. Um ponteiro genérico é quase um coringa e arrisco dizer que é um dos recursos mais poderosos da linguagem C. Os ponteiros genéricos possuem uma restrição: o operador de dereferência **não** pode ser aplicado à eles. Por que? Simples, ao dereferenciar um ponteiro, o compilador necessita saber o tipo de dado o qual o ponteiro referencia, para saber a quantidade de bytes na memória que serão acessados (diferentes tipos de dado ocupam diferentes espaços na memória). Como um ponteiro genérico pode referenciar **qualquer** tipo de dado, o compilador não pode saber quantos bytes serão acessados. Para que isso seja possível, é **obrigatório** a aplicação do operador cast¹ adequado ao ponteiro genérico, para que a variável referenciada possa ser acessada indiretamente através do ponteiro.

¹ O operador cast especifica ao compilador como um segmento de bytes deve ser interpretado (o tipo de dado associado àquele segmento de memória, mesmo que o tipo de dado em questão não seja de fato o mesmo da variável associada àquela região).
```C
#include <stdio.h>

int main(void) {
  int x = 3;
  float y = 2.5f;
  int *int_ptr = &x;
  float *float_ptr = &y;
	
  printf("x's adress = %p | x's value = %d\n", int_ptr, x);
  printf("y's adress = %p | y's value = %f\n\n", float_ptr, y);

  void* generic_ptr; // válido
  generic_ptr = int_ptr; 
  /* válido => recebe o valor armazenado por int_ptr e 
passa a referenciar a variável x (atua como um ponteiro para inteiro) */

  *(int *) generic_ptr; // dereferência correta (operador cast aplicado 
corretamente) => retorna o valor de x
	
  printf("generic_ptr = %p\n", (int *) generic_ptr);
  printf("generic_ptr dereferenced = %d\n", *(int *) generic_ptr);

  generic_ptr = float_ptr;
  /* válido => recebe o valor armazenado por float_ptr e 
passa a referenciar a variável y (atua como um ponteiro para float) */

  *(float *) generic_ptr; // dereferência correta (operador cast aplicado
corretamente) => retorna o valor de y

  printf("generic_ptr = %p\n", (float *) generic_ptr);
  printf("generic_ptr dereferenced = %f\n", *(float *) generic_ptr);

  generic_ptr = &int_ptr; 
  /* recebe o endereço do ponteiro int_ptr e passa a referenciá-lo
 (atua como um ponteiro para ponteiro para inteiros */

  *(int **) generic_ptr; // dereferência correta (operador cast aplicado
corretamente) => retorna o endereço de x;
	
  printf("generic_ptr = %p\n", (int **) generic_ptr); // endereço de int_ptr
  printf("generic_ptr dereferenced = %p\n", *(int **) generic_ptr); // endereço de x
  printf("pointer referenced by generic_ptr dereferenced = %d\n", **(int **) generic_ptr); // valor de x
	
  return 0;
}
```

Lembre-se, o operador cast é **obrigatório** caso o ponteiro genérico seja dereferenciado, uma instrução desta natureza
```C
int *int_ptr = &x;
void* generic_ptr = int_ptr;
*generic_ptr; // Erro de compilação
```
resultará em um erro de compilação! O compilador não pode determinar a quantidade de bytes que deve ser lida já que o ponteiro genérico pode referenciar qualquer tipo de dado! O mesmo vale para aritmética de ponteiros, não faz sentido somar _n_ bytes à um ponteiro genérico já que o compilador se baseia no tipo de dado referenciado pelo ponteiro para calcular o deslocamento na memória. Quaisquer operações ordinárias que forem realizadas sobre ponteiros genéricos devem ser acompanhadas do operador cast. Ponteiros genéricos são utilizados intensamente nas bibliotecas que constituem a interface fornecida pelo linux.

### Ponteiros para função
Quando um programa é aberto, o sistema operacional o carrega na memória e inicia um processo referente ao programa em execução. Este processo é a região de memória que contêm todas as informações associadas ao programa que foi aberto, é nesta região que todas as variáveis do programa são alocadas, suas instruções são armazenadas, seu identificador, etc. Repare que eu comentei que suas **instruções são armazenadas** nessa região, esta informação será valiosa nesta seção. Um processo Unix é divido basicamente em quatro segmentos de memória, sendo que os explicarei rapidamente:

* Stack: esta região é responsável por armazenar informações referentes à todas as rotinas (funções ou métodos) ativas do processo, ou seja, as rotinas que ainda não concluíram sua execução. Dentre as informações armazenadas na stack, estão: variáveis locais da função, delimitadores de escopo (delimitam a região alocada para aquela rotina específica), endereço de retorno (define o ponto do programa para qual a função deve retornar o controle). Ela é uma estrutura que segue o princípio _last in first out_, a primeira rotina do programa a ser alocada na stack é a função _main()_, quaisquer funções chamadas posteriormente serão alocadas acima dela. Quando a main chama outra função, sua execução é suspensa para dar a vez a função chamada, cada uma destas funções possui seu próprio escopo e suas próprias variáveis locais. O endereço de retorno armazenado na pilha garante que o programa retome a execução no ponto em que a main foi suspensa após o término da função chamada. Este mecanismo é executado ao longo de todo o programa, até que a _main()_ por sua vez encerre sua execução.

* Heap: esta região é destina à alocações dinâmicas de memória e são visíveis à todas as rotinas de um programa. Quaisquer segmentos de memória alocados nesta região devem ser referenciados por ponteiros, já que não é possível declarar uma variável explícitamente nela. A função _malloc()_ aloca um segmento de memória nesta região e retorna seu endereço.

* Área de texto: esta região é o objeto de estudo desta seção. Ela é responsável por armazenar todas as instruções das rotinas que formam o programa. O processador busca as instruções que devem ser executadas sequencialmente nesta região.

* Área de constantes: esta região é destinada à alocação de variáveis globais e algumas informações utilizadas internamente durante a execução do programa.

Portanto, das quatro regiões de memória de um processo (que é um programa em execução), sabemos que três destas possuem endereços que podem ser referenciados por ponteiros, certo? Veja os exemplos:

Um ponteiro referencia uma variável armazenada na **área de constantes**
```C
int global_variable = 5;

int main(void) {
  int *ptr = &global_variable;
  return 0;
}
``` 

Um ponteiro referencia uma variável local (da função main) armazenada na **stack**
```C
int main(void) {
  int local_variable = 5;
  int *ptr = &local_variable;
  return 0;
}
```
Um ponteiro referencia um segmento de memória alocado dinâmicamente na **heap**
```C
int main(void) {
  int *ptr = malloc(sizeof(int));
  return 0;
}
```
Agora reflita: se é possível referenciar três das quatro regiões, não seria possível referenciar a quarta, a área de texto do processo? Como foi explicado, a área de texto é responsável por armazenar o conjunto de instruções referentes à cada rotina do programa. Ou seja, ao permitir que essa região de memória seja referenciada, nós permitimos que algum tipo de variável referencie as **rotinas** do programa. Seria isso possível?
A resposta é: **sim**. É possível declarar ponteiros que referenciem as funções armazenadas na área de texto. O que de fato ocorre é que qualquer função é compilada para um conjunto de instruções de baixo nível, e ao ser carregada na memória (na área de texto), ela é associada à um endereço de memória, como qualquer variável está (lembre-se do primeiro tópico desta wiki, qualquer segmento de memória está associado à um endereço, tamanho e conteúdo). No nível de código fonte, é possível se referir à este endereço através do identificador da função (não confunda com a chamada à função). Exemplo:

```C
int extremely_useful_function(int param) {
  return param;
}

int main(void) {
  extremely_useful_function; /* => esta expressão se refere ao endereço 
de memória na área de texto em que esta função será armazenada */
  return 0;
}
```

O C permite que funções sejam referenciadas por **ponteiros para função**. Como você deve ter imaginado, um ponteiro que referencia uma função pode chamá-la indiretamente.

```C
int another_useful_function(int condition) {
  if(condition)
    return 1;
  else
    return 0;
}

int main(void) {
  int (*ptr_to_function)(int); /* declaração de um ponteiro para 
uma função que possui um parâmetro e retorno do tipo int */
  ptr_to_function = another_useful_function;
  // => atribui o endereço da função ao ponteiro
  
  ptr_to_function; // => endereço na área de texto da função referenciada
  (*ptr_to_function)(1); // => chamada à função referenciada
  return 0;
}
```

Cá entre nós, a linguagem C fornece um poder de manipulação sobre a máquina ao programador incomparável em relação à outras linguagens de alto nível. Eis alguns exemplos encontrados comumente em programas mais sofisticados escritos em C:

```C
void* (*thread_function)(void *);
/* ponteiro para uma função que possui um
parâmetro e retorno do tipo ponteiro genérico */

void (*ptr_function_array[10])(int, float); 
/* array de 10 ponteiros para funções que possuam dois parâmetros
 do tipo int e float, respectivamente, e não possuam retorno */

void (*signal(int sig, void (*func)(int)))(int);
```

## Arrays e Structs
A linguagem C fornece duas estruturas de dados prontas aos programados: os **arrays** e os **structs**. Falarei rapidamente sobre elas ao longo desta seção.

### Arrays
Os arrays são estruturas de dados homogêneas, desenhados para armazenar elementos que possuem o mesmo tipo de dado. Os elementos de um array são armazenados em um segmento contínuo na memória. Seus elementos são indexados e acessados através de seu índice, a sintaxe é simples:

```C
// Aloca um segmento contínuo de memória para alocar 50 variáveis do tipo int
int array[50];
```

Um array pode ser inicializado durante sua declaração:

```C
int main(void) {
  // declaração de um array estático de 5 elementos
  int array[] = {13, 5, 7, 9, 3};
  array[0]; // acessa o primeiro elemento do array => 13
  array[1]; // acessa o segundo elemento do array => 5
  array[2]; // acessa o terceito elemento do array => 7
  // a expressão array[i] acessa o (i + 1)-ésimo elemento do array
  return 0;
}
```

O identificador de um array se refere ao endereço do seu primeiro elemento. É possível aplicar o operador de dereferência sobre arrays para acessar seus elementos:

```C
int main(void) {
  // declaração de um array estático de 5 elementos
  int array[] = {13, 5, 7, 9, 3};
  *(array); // acessa o primeiro elemento do array => 13
  *(array + 1); // acessa o segundo elemento do array => 5
  *(array + 2); // acessa o terceito elemento do array => 7
  // a expressão *(array + i) acessa o (i + 1)-ésimo elemento do array
  return 0;
}

Ponteiros podem referenciar os elementos de um array e acessá-los utilizando ambas notações descritas até aqui:

```C
int main(void) {
  int array[50];
  int *ptr_array = array;
  // *(ptr + i) ou ptr[i] fornece o (i + 1)-ésimo elemento do array
  return 0;
}
```

Repare bem no que vou dizer agora: um array **NÃO** é um ponteiro. Não confunda suas similaridades, eles são tipos de dados diferentes. Eles apresentam diversas simetrias no acesso à elementos de memória, porém são entidades diferentes. Lembre-se disso. 

O endereço de um array, por padrão, é o mesmo endereço do seu primeiro elemento, portanto o seguinte trecho de código
```C
int array[] = {1, 2, 3};
if(array == &array)
  printf("True");
```
exibiria a mensagem "True" no terminal. Ambos retornam exatamente o mesmo valor, porém, possuem **significados** diferentes. O identificador do array se refere ao endereço do seu primeiro elemento, no caso, um inteiro. O endereço do array se refere ao endereço do **array**, que por padrão é o mesmo endereço do seu primeiro elemento. A diferença é sutil, porém a nível semântico ela existe e caso seja ignorada erros de lógica podem ser produzidos.

### Structs
A outra estrutura de dados implementada pela linguagem C é a **struct**. Em C, um **struct** é uma estrutura que simula um **novo tipo de dado** e abstrai uma coleção de variáveis de **quaisquer tipos** em uma única entidade fechada. As variáveis contidas no interior do struct são chamadas de membros ou campos do struct e todas são acessadas por um único identificador. Structs são utilizados para representar entidades do mundo real. Antes da origem da orientação à objetos, os structs eram o principal mecanismo para a modelagem de sistemas de software. A sintaxe para definir um struct é muito simples:

```C
struct new_struct {
  int first_field;
  float second_field;
  char third_field;
  .
  .
  .
};
```

O struct permite construir uma ligação lógica entre variáveis relacionadas e é uma ótima ferramenta para construir modelos que representem o mundo real no interior de um programa. Um exemplo prático disto é o de um estudante. Antes de conhecer o struct, um programador provavelmente implementaria um conjunto de variáveis soltas que representaria um estudante (seu nome, sua matrícula, sua idade, etc...). Estas variáveis seriam operadas separadamente e estariam interligadas apenas na cabeça do desenvolvedor. O uso de structs permite o projeto de programas sem se pensar no nome do estudante, na matrícula do estudante, na idade do estudante... Mas no **tipo** estudante. Esta abstração de informações fornece uma melhor compreensão do problema e maior facilidade na escrita de programas (nos permite pensar de forma humana e nos distanciar da máquina), no entanto, aumenta a complexidade dos programas. Veja os seguintes exemplos, a implementação de um estudante sem e como struct, respectivamente:

Sem struct:
```C
int main(void) {
  const char* student_name;
  const char* registration;
  int age;
  .
  .
  .
  // código que opera sobre as variáveis que representam um estudante
  return 0;
}
```
```C
// definição do struct
struct Student {
  const char* student_name;
  const char* registration;
  int age;
};

int main(void) {
  struct Student new_student;
  .
  .
  .
  // operações realizadas sobre a variável new_student do tipo Student
  return 0;
}

Percebe a diferença entre os códigos? Os structs nos permitem a escrita de programas compreensíveis e de acordo com a forma que enxergamos o mundo. O conceito de structs está intimamente relacionado à Tipos Abstratos de Dados¹ e seu uso fundamentou a criação da orientação à objetos (mas essa discussão fica pra outra wiki).

¹ Um Tipo Abstrato de Dado é um modelo matemático que define um conjunto de dados que contempla o tipo de dado em questão e o conjunto de operações que podem ser realizadas sobre esses dados. É um dos objetos de estudo da ciência da computação.

Os campos de um struct podem ser acessados através da seguinte sintaxe (ainda usando o tipo Student):
```C
  new_student.age; // acessa o campo age da variável new_student
```

#### Ponteiros para Structs
Ponteiros podem referenciar structs. A sintaxe da declaração de um ponteiro para uma struct específica é exatamente igual à de uma declaração ordinária.

```C
  struct Student* ptr_student;
  ptr_student = &new_student;
  ptr_student; // endereço de memória da struct new_student
  (*ptr_student).age; /* aplicação do operador de dereferência 
sobre o ponteiro fornece o struct que ele aponta /*
```

A linguagem C fornece um operador para facilitar o acesso aos campos de um struct referenciados por um ponteiro.

```C
  (*ptr_student).age; // acessa o campo age do struct referenciado
  ptr->age; // semanticamente equivalente à expressão anterior
```

## 3. Listas Encadeadas




