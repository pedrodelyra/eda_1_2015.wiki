# Estruturas de dados
Esta wiki tem como objetivo auxiliar qualquer pessoa que esteja estudando estrutura de dados. Escreverei os aspectos teóricos das estruturas e deixarei códigos (escritos em linguagem C) no repositório.

## Tópicos
1. O que são estruturas de dados
2. Introdução à processos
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

## 2. Introdução à processos
Apesar de não ser estritamente necessário esse tópico para o entendimento em alto nível de estruturas de dados, **sugiro** ao leitor que me dê uma chance de mostrar que a compreensão do funcionamento de um programa em execução o ajudará a entender alguns aspectos importantes das estruturas de dados. O leitor com menos paciência pode pular este tópico sem maiores problemas.

### 2.1 O que é um computador?
Um computador consiste, basicamente, em um sistema interconectado de processadores, memória e dispositivos de entrada e saída. 
* O processador é responsável por buscar, decodificar e executar as instruções dos programas em execução. O conjunto de instruções que o processador é capaz de identificar e executar define a arquitetura particular daquela máquina (intel x86, pentium 4, i7, amd64, etc...).
* A memória do computador é dividida em uma estrutura hierárquica, formada (basicamente) pelo disco rígido, pela memória RAM e pelos registradores. O disco rígido é a memória utilizada para armazenamento permanente de dados (é onde seus programas, imagens, áudios são armazenados), a memória RAM é responsável por armazenar os dados referentes aos programas em execução na máquina e os registradores são memória de alta velocidade utilizadas internamente pela CPU.
* Os dispositivos de entrada e saída são responsáveis por viabilizar a interação entre o usuário e a máquina.

### 2.2 O que é um sistema operacional?
O sistema operacional é o software responsável por gerenciar os recursos do computador (gerenciar a memória, os processos correntes, os dispositivos de entrada e saída) e realizar a interface entre hardware e software. Quando você dá um comando (dois cliques, por exemplo) para executar um programa, você está solicitando ao sistema operacional que um programa (o código executável armazenado no disco rígido) seja executado.
O S.O. por sua vez inicia um processo na memória referente ao programa em execução. Portanto, um processo pode ser entendido como um programa em execução, iniciado e gerenciado pelo sistema operacional.

### 2.3 O que é um processo?
Como foi dito, um processo pode ser entendido como um programa em execução que foi carregado na memória pelo sistema operacional, onde este por sua vez realiza o gerenciamento do processo. Agora, vamos tentar entender a disposição de um processo na memória:

Um processo é dividido em quatro regiões de memória, a stack, a heap, a área de constantes e a área de texto (aqui, focarei na stack e na heap particularmente).

![Segmentos de memória de um processo](http://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/images/Chapter3/3_01_Process_Memory.jpg)

#### 2.3.1 Stack
A stack é a região da memória de um processo que armazena a pilha de variáveis locais das rotinas ativas no processo em um determinado instante. É nesta região que os parâmetros (que são variáveis locais) e as variáveis locais de uma função são armazenados. Apenas uma rotina se encontra em execução em um dado instante de tempo, a rotina no topo da pilha. Existem registradores que armazenam a base e o topo da pilha de variáveis locais da rotina em execução e são eles a existência do escopo das variáveis, estes registradores agem como "ponteiros" e neles estão contidos os endereços da base e o topo da pilha de variáveis locais da rotina atual. 
Vamos supor que o seguinte código esteja sendo executado (no caso, o código binário correspondente):

```C
#include <stdio.h>

int function(int first_parameter, int second_parameter) {
    int local_variable;
    local_variable = first_parameter + second_parameter;
    return local_variable;
}

int main(void) {
    int first_variable = 3;
    int second_variable = 4;
    int result = function(first_variable, second_variable);
    return 0;
}
```

Em primeiro lugar, a main iniciará sua execução, ou seja, a variável 'first_variable' será alocada na stack e o valor 3 será atribuído à ela.
A variável 'second_variable' passará pelo mesmo procedimento.
Neste ponto, estamos na pilha de variáveis locais da main e os registradores delimitam o escopo da main. Quando a função 'function' é chamada, a execução da main é suspensa e os registradores são atualizados para delimitar um novo escopo, o escopo da função 'function'. Agora, a função 'function' possui sua própria pilha de variáveis locais, seus parâmetros são alocados e recebem os valores das variáveis enviadas como argumento (first_variable e second_variable). A função declara uma nova variável local, realiza a soma dos parâmetros e atribui o resultado à variável 'local_variable'.
A função 'function' retorna o valor armazenado na variável 'local_variable': os registradores voltam a armazenar os endereços de memória que delimitam o escopo da main e o resultado do retorno é empilhado no topo do escopo da main, o controle de execução é retornado à main e o resultado retornado é atribuído à variável 'result'. A main encerra sua execução após retornar 0.
Preste atenção no processo de chamadas de funções e no conceito de variáveis locais, isso será muito importante para entender alguns conceitos fundamentais da matéria. Após ter entendido o funcionamento da stack e da pilha de chamadas, o entendimento do próximo tópico se tornará extremamente fácil.

* Recursividade
A recursividade é um mecanismo onde uma rotina chama à si mesma no interior do seu código. Mas como isso funciona na prática? To be continued...

