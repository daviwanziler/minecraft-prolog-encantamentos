# RELATÓRIO TÉCNICO — ANÁLISE DO ARQUIVO `fatos.pl`

**Projeto:** Sistema Inteligente de Encantamentos do Minecraft  
**Linguagem:** Prolog  
**Arquivo analisado:** `src/fatos.pl`

Integrantes
Davi Wanziller, RA: 12726125215
Gustavo Mendes de Faria - 12726144833
Vitor Leite de Almeida - 1272618434
Kaique silva alexandrino dos santos - 12726127589
Lucas dos Santos Oliveira - 12726129758
Juan Moreira de Magalhães Carvalho - 127261247005

## 1. Introdução

Este relatório apresenta uma análise do arquivo `fatos.pl`, desenvolvido como parte do projeto Sistema Inteligente de Encantamentos do Minecraft. O projeto utiliza a linguagem Prolog para representar conhecimentos sobre os encantamentos presentes no jogo, permitindo armazenar informações e estabelecer relações entre encantamentos, níveis, equipamentos e incompatibilidades.

O arquivo `fatos.pl` desempenha a função de base de conhecimento do sistema, armazenando os dados que serão utilizados posteriormente pelas regras lógicas do programa.

## 2. Objetivo do arquivo

O principal objetivo do arquivo `fatos.pl` é organizar e armazenar informações sobre os encantamentos do Minecraft, possibilitando que o sistema consulte esses dados e utilize essas informações em verificações e inferências.

Entre as informações cadastradas estão:

- Nome dos encantamentos;
- Níveis máximos de cada encantamento;
- Encantamentos disponíveis em livros encantados;
- Equipamentos compatíveis com cada encantamento;
- Relações de incompatibilidade entre encantamentos.

## 3. Organização da base de conhecimento

O arquivo está organizado em três seções principais.

### 3.1. Encantamentos e níveis máximos

A primeira seção utiliza os predicados `encantamento/2` e `livro_encantado/2`.

O predicado `encantamento/2` registra o nome de cada encantamento e seu respectivo nível máximo.

Exemplo:

```prolog
encantamento(afiacao, 5).
encantamento(saque, 3).
encantamento(repulsao, 2).
```

Esses registros permitem identificar os níveis máximos definidos para os encantamentos cadastrados.

Já o predicado `livro_encantado/2` registra os encantamentos disponíveis na categoria de livros encantados, também acompanhados de seus níveis máximos.

Exemplo:

```prolog
livro_encantado(afiacao, 5).
livro_encantado(soco, 2).
livro_encantado(eficiencia, 5).
```

Essa organização permite que o sistema mantenha informações sobre os encantamentos e os respectivos níveis associados aos livros.

### 3.2. Compatibilidade com equipamentos

A segunda seção utiliza o predicado `aplica_em/2`, responsável por estabelecer relações entre encantamentos e equipamentos.

Sua estrutura é:

```prolog
aplica_em(Encantamento, Equipamento).
```

Exemplos encontrados no código:

```prolog
aplica_em(afiacao, espada).
aplica_em(eficiencia, picareta).
aplica_em(soco, arco).
aplica_em(lealdade, tridente).
```

Esses fatos indicam quais encantamentos podem ser utilizados nos equipamentos correspondentes.

O arquivo também apresenta uma categoria específica para livros encantados, relacionando os encantamentos cadastrados ao termo `livro_encantado`.

### 3.3. Encantamentos incompatíveis

A terceira seção utiliza o predicado `incompativel/2`, que registra pares de encantamentos que não podem ser combinados.

Sua estrutura é:

```prolog
incompativel(Encantamento1, Encantamento2).
```

Exemplos:

```prolog
incompativel(afiacao, julgamento).
incompativel(fortuna, toque_suave).
incompativel(infinidade, remendo).
incompativel(lealdade, impulso_aquatico).
```

Esses registros representam conflitos entre encantamentos e fornecem informações para que as regras do sistema possam verificar combinações.

A seção também organiza as incompatibilidades por meio de comentários que identificam os equipamentos ou categorias correspondentes.

## 4. Funcionamento dos fatos no Prolog

No Prolog, os fatos representam informações declaradas como verdadeiras dentro da base de conhecimento.

Por exemplo:

```prolog
?- encantamento(afiacao, 5).
```

A consulta retorna `true` porque existe um registro correspondente no arquivo.

Outro exemplo:

```prolog
?- aplica_em(eficiencia, picareta).
```

Essa consulta também retorna `true`, pois existe um fato que estabelece essa relação.

Por outro lado:

```prolog
?- aplica_em(soco, espada).
```

A consulta retorna `false`, pois essa relação não está cadastrada na base de conhecimento.

Dessa forma, o sistema utiliza os fatos armazenados para responder às consultas realizadas.

## 5. Organização e estrutura do código

O arquivo apresenta comentários iniciados pelo símbolo `%`, utilizados para identificar seções e separar os registros por equipamentos.

Os comentários facilitam a leitura e a manutenção do código, permitindo que os desenvolvedores identifiquem mais facilmente os grupos de informações.

Também é possível observar que alguns registros do predicado `encantamento/2` aparecem repetidos em diferentes seções de equipamentos. Isso acontece porque a organização do arquivo separa os dados por categorias, embora o predicado não receba o equipamento como argumento.

## 6. Análise técnica e observações

Durante a análise do arquivo, foram identificados alguns aspectos importantes:

- A base de conhecimento está dividida em seções que facilitam a organização das informações.
- Os predicados utilizam relações de dois argumentos para representar os dados.
- Alguns encantamentos aparecem repetidamente em `encantamento/2`, pois são registrados em diferentes categorias de equipamentos.
- O predicado `incompativel/2` registra somente os dois encantamentos envolvidos, sem receber diretamente o equipamento como argumento.
- As categorias dos registros de incompatibilidade são identificadas por comentários.
- As respostas às consultas dependem das informações efetivamente cadastradas na base de conhecimento.

Um ponto importante para a análise é que os comentários não interferem no funcionamento lógico do Prolog. Assim, a identificação dos equipamentos nos comentários serve para organização e leitura, enquanto as relações utilizadas pelo sistema são determinadas pelos próprios predicados.

## 7. Importância do arquivo para o projeto

O arquivo `fatos.pl` é essencial para o funcionamento do Sistema Inteligente de Encantamentos, pois fornece as informações necessárias para as verificações realizadas pelo programa.

Sem essa base de conhecimento, as regras lógicas não teriam os registros necessários para consultar os níveis máximos, verificar a compatibilidade entre encantamentos e equipamentos ou identificar incompatibilidades.

Portanto, o arquivo representa a estrutura de dados lógica sobre a qual o restante do sistema é desenvolvido.

## 8. Conclusão

A análise do arquivo `fatos.pl` permitiu compreender como as informações sobre os encantamentos do Minecraft são representadas e organizadas utilizando a linguagem Prolog.

Foi possível identificar três grupos principais de informações: os encantamentos e seus níveis máximos, a compatibilidade com equipamentos e as incompatibilidades entre encantamentos.

Conclui-se que o arquivo exerce uma função fundamental no projeto, pois atua como base de conhecimento para as consultas e verificações realizadas pelo sistema. Sua organização por predicados e comentários facilita a compreensão dos dados e permite sua utilização pelas regras lógicas implementadas em outro arquivo do projeto. 

# RELATÓRIO TÉCNICO — ANÁLISE DO ARQUIVO `regras.pl`

**Projeto:** Sistema Inteligente de Encantamentos do Minecraft  
**Linguagem:** Prolog  
**Arquivo analisado:** `src/regras.pl`

## 1. Introdução

Este relatório apresenta uma análise do arquivo `regras.pl`, desenvolvido como parte do projeto Sistema Inteligente de Encantamentos do Minecraft.

O arquivo é responsável por implementar as regras lógicas utilizadas pelo sistema para consultar informações da base de conhecimento, verificar a compatibilidade dos encantamentos com equipamentos, identificar incompatibilidades e validar combinações de encantamentos.

Diferentemente do arquivo `fatos.pl`, que armazena as informações, o `regras.pl` utiliza essas informações para realizar verificações e estabelecer resultados por meio da programação lógica.

## 2. Objetivo do arquivo

O principal objetivo do arquivo `regras.pl` é permitir que o sistema utilize os fatos cadastrados para realizar verificações lógicas.

Entre suas principais funções estão:

- Carregar a base de fatos;
- Verificar a compatibilidade entre encantamentos e equipamentos;
- Identificar encantamentos incompatíveis;
- Verificar listas de encantamentos;
- Identificar conflitos entre combinações;
- Validar combinações de encantamentos;
- Impedir a utilização de encantamentos repetidos em uma mesma lista.

## 3. Organização e funcionamento das regras

O arquivo está organizado em oito seções principais.

### 3.1. Carregamento da base de fatos

O código utiliza a seguinte instrução:

```prolog
:- consult('fatos.pl').
```

Essa instrução permite carregar o arquivo `fatos.pl`, disponibilizando os fatos cadastrados para serem utilizados pelas regras do sistema.

Dessa forma, os dois arquivos trabalham em conjunto: um armazena as informações e o outro utiliza essas informações para realizar verificações.

### 3.2. Compatibilidade com equipamentos

Essa seção utiliza o predicado `pode_usar/2`.

```prolog
pode_usar(Encantamento, Equipamento) :-
    aplica_em(Encantamento, Equipamento).
```

A regra verifica se determinado encantamento pode ser utilizado em um equipamento.

Ela consulta o predicado `aplica_em/2`, que está cadastrado no arquivo `fatos.pl`.

Por exemplo, quando o sistema verifica se Afiação pode ser utilizada em uma espada, ele procura essa relação na base de conhecimento.

### 3.3. Incompatibilidade entre encantamentos

Essa seção utiliza o predicado `nao_combinam/2`.

```prolog
nao_combinam(E1, E2) :-
    incompativel(E1, E2).

nao_combinam(E1, E2) :-
    incompativel(E2, E1).
```

A regra identifica se dois encantamentos são incompatíveis.

Um detalhe importante é que ela verifica a relação nos dois sentidos. Isso significa que, mesmo que a incompatibilidade esteja cadastrada em uma ordem específica, o sistema também consegue reconhecê-la quando os argumentos são invertidos.

### 3.4. Verificação de listas de encantamentos

Essa seção utiliza o predicado `todos_podem_usar/2`.

```prolog
todos_podem_usar([], _).

todos_podem_usar([Encantamento | Restantes], Equipamento) :-
    pode_usar(Encantamento, Equipamento),
    todos_podem_usar(Restantes, Equipamento).
```

Essa regra verifica se todos os encantamentos de uma lista podem ser utilizados em determinado equipamento.

O funcionamento ocorre por meio de uma verificação recursiva: o sistema analisa o primeiro encantamento da lista e depois continua verificando os elementos restantes.

O primeiro caso representa a condição de parada da recursão, quando a lista está vazia.

### 3.5. Verificação de conflitos

Essa seção utiliza os predicados `lista_sem_conflitos/1` e `verificar_conflitos/2`.

```prolog
lista_sem_conflitos([]).

lista_sem_conflitos([_]).

lista_sem_conflitos([E1 | Restantes]) :-
    verificar_conflitos(E1, Restantes),
    lista_sem_conflitos(Restantes).
```

O objetivo é verificar se os encantamentos presentes em uma lista não possuem conflitos entre si.

O predicado `verificar_conflitos/2` realiza a comparação entre um encantamento e os demais elementos da lista.

```prolog
verificar_conflitos(_, []).

verificar_conflitos(E1, [E2 | Restantes]) :-
    \+ nao_combinam(E1, E2),
    verificar_conflitos(E1, Restantes).
```

O operador `\+` representa uma negação por falha no Prolog. Nesse contexto, a regra exige que não seja encontrada uma relação de incompatibilidade entre os encantamentos comparados.

### 3.6. Validação de combinações

Essa é uma das seções centrais do arquivo.

O predicado utilizado é `combinacao_valida/2`.

```prolog
combinacao_valida(Encantamentos, Equipamento) :-
    lista_nao_vazia(Encantamentos),
    sem_repeticoes(Encantamentos),
    todos_podem_usar(Encantamentos, Equipamento),
    lista_sem_conflitos(Encantamentos).
```

Essa regra reúne diferentes verificações para determinar se uma combinação de encantamentos é válida.

Para que a combinação seja aprovada, ela precisa atender a quatro condições:

1. A lista de encantamentos não pode estar vazia.
2. Não pode possuir encantamentos repetidos.
3. Todos os encantamentos precisam ser compatíveis com o equipamento informado.
4. Não pode existir incompatibilidade entre os encantamentos da lista.

Portanto, essa regra utiliza os outros predicados do arquivo para realizar uma validação conjunta.

### 3.7. Validação de listas

O predicado `lista_nao_vazia/1` verifica se uma lista possui pelo menos um elemento.

```prolog
lista_nao_vazia([_]).

lista_nao_vazia([_ | Restantes]) :-
    lista_nao_vazia(Restantes).
```

A regra utiliza recursão para percorrer a lista até encontrar seu último elemento.

Uma lista com pelo menos um elemento é considerada válida, enquanto uma lista vazia não satisfaz o predicado.

### 3.8. Verificação de encantamentos repetidos

O predicado `sem_repeticoes/1` verifica se existem elementos duplicados em uma lista.

```prolog
sem_repeticoes([]).

sem_repeticoes([E | Restantes]) :-
    \+ member(E, Restantes),
    sem_repeticoes(Restantes).
```

O predicado `member/2` é utilizado para verificar se um elemento aparece em uma lista.

Com o operador `\+`, o sistema verifica se o encantamento atual não aparece novamente nos elementos restantes.

Assim, a regra impede que uma mesma identificação de encantamento seja utilizada mais de uma vez na combinação.

## 4. Conceitos de programação lógica utilizados

Durante a análise do arquivo, foram identificados alguns conceitos importantes da linguagem Prolog:

- **Predicados:** representam relações e verificações realizadas pelo sistema.
- **Recursividade:** permite percorrer listas e verificar seus elementos.
- **Unificação:** permite relacionar os argumentos das consultas com os fatos e regras cadastrados.
- **Negação por falha (`\+`):** verifica se determinada relação não pode ser comprovada.
- **Listas:** permitem agrupar diferentes encantamentos para realizar verificações conjuntas.
- **Consulta de fatos:** permite utilizar as informações armazenadas em `fatos.pl`.

## 5. Análise técnica e observações

A análise do arquivo permitiu identificar alguns aspectos importantes:

- As regras estão organizadas por funções, facilitando a compreensão do código.
- A utilização de recursividade permite verificar listas de diferentes tamanhos.
- A regra `nao_combinam/2` considera as duas ordens possíveis de uma incompatibilidade.
- O predicado `combinacao_valida/2` centraliza as principais verificações necessárias para validar uma combinação.
- O código utiliza o predicado `member/2` para identificar elementos repetidos.

Também é importante observar que a validação de combinações não verifica diretamente se os níveis informados para cada encantamento estão dentro dos níveis máximos cadastrados em `fatos.pl`. O código atual concentra sua validação na compatibilidade, na ausência de repetições e na inexistência de conflitos.

Além disso, a regra depende dos fatos cadastrados na base de conhecimento. Portanto, informações ausentes ou incorretas em `fatos.pl` podem afetar os resultados das verificações.

## 6. Importância do arquivo para o projeto

O arquivo `regras.pl` é fundamental para o funcionamento do sistema, pois transforma as informações cadastradas em verificações lógicas.

Por meio de suas regras, o programa consegue analisar listas de encantamentos, verificar compatibilidades com equipamentos e identificar combinações que apresentam conflitos.

A integração com o arquivo `fatos.pl` permite que o sistema utilize uma base de conhecimento organizada para responder às consultas realizadas.

## 7. Conclusão

A análise do arquivo `regras.pl` permitiu compreender como a linguagem Prolog é utilizada para desenvolver verificações lógicas dentro do projeto.

Foi possível identificar a aplicação de conceitos como predicados, recursividade, listas, unificação e negação por falha.

Conclui-se que o arquivo desempenha uma função essencial no Sistema Inteligente de Encantamentos do Minecraft, pois utiliza os fatos cadastrados para verificar a compatibilidade dos encantamentos, identificar incompatibilidades e validar combinações de acordo com as condições estabelecidas no código.
