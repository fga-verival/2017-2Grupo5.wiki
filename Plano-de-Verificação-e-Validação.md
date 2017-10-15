# Plano de Gerenciamento de Verificação e Validação

## Histórico de versões

|Data|Versão|Descrição|Responsavel|
|:--:|:----:|:--------|:----------|
|10/10/2017|0.1.0|Iniciando documento|[Victor Arnaud](https://github.com/VictorArnaud)|
|13/10/2017|0.1.0|inserindo ambiente|[Victor Arnaud](https://github.com/VictorArnaud)|
|13/10/2017|0.2.0|criando plano de testes|[Victor Arnaud](https://github.com/VictorArnaud)|

## Sumário

1. <a href="#introducao">Introdução.</a>
1. <a href="#verificacao">Verificação.</a>
1. <a href="#validacao">Validação.</a>
1. <a href="#estaticas">Técnicas Estáticas.</a>
1. <a href="#dinamicas">Técnicas Dinâmicas.</a>
1. <a href="#referencial">Referências</a>

<a name="introducao"></a>
## 1. Introdução

O plano de Verificação e Validação (VeV) visa definir uma estratégia, infraestrutura necessária e as responsabilidades pelas atividades dentro do contexto de VeV. Tal plano aborda os processos de Verificação e Validação segundo a perspectiva modelo MPS-BR, juntamente com sua modelagem, além de técnicas estáticas de VeV (Inspeção, Peer-Review e Walkthrough) e dinâmicas (Plano de Teste).
O modelo MPS baseia-se nos conceitos de maturidade e capacidade de processo para a avaliação e melhoria da qualidade e produtividade de software e serviços correlatos e também para a melhoria da qualidade e produtividade dos serviços prestados (MPS, 2012). 
Dentro do MPS-BR os processos de verificação e validação estão dentro do nível D de maturidade (largamente definido). No caso da validação, são esperados sete resultados, enquanto que na verificação são apenas seis.

<a name="verificacao"></a>
## 2. Verificação

O processo Verificação trata de como avaliar produtos de trabalho e serviços, garantindo que atendam a seus requisitos, por meio da identificação dos itens a serem verificados, do planejamento da verificação de cada um destes itens e da execução da verificação conforme planejado ao longo do desenvolvimento do produto [SOFTEX, 2011].
O propósito do processo Verificação é confirmar que cada serviço e/ou produto de trabalho do processo ou do projeto atende apropriadamente os requisitos especificados [Pressman, 1995].


### 2.1 Verificação no contexto MPS.Br

O guia MPS.BR atribui, conforme SOFTEX(2011), a verificação ao nível D de maturidade. De acordo com o guia, o propósito da Verificação consiste na confirmação do serviço ou processo de um trabalho do processo ou do projeto em conformidade com os requisitos especificados.
	Os resultados esperados, descritos por SOFTEX(2011) para esse contexto, abrangem a identificação do produto de trabalho a ser verificado, o desenvolvimento e  a implementação de uma estratégia de verificação, identificação de critérios e procedimentos para verificação dos produtos de verificação e definição de um ambiente de verificação, execução de revisões por pares e testes, identificação e registro de defeitos e análise dos resultados e redirecionamento para as partes interessadas. 
	O MPS.BR, segundo SOFTEX(2011), descreve ainda a capacidade dos processos associados ao nível de Verificação, por meio de atributos do processo. Dessa forma, o processo do nível D é executado com geração de resultados bem definidos (AP 1.1), é executado com gerenciado (AP 2.1), possui produtos de trabalhos gerenciados (AP 2.2), é definido (AP 3.1) e está implementado (AP 3.2).
O nível D, Largamente Definido, portanto, indica que a Verificação no contexto do MPS.BR é um processo bem definido, que perpassa uma série de passos e revisões. 

### 2.2 Processo de verificação

O processo de verificação definido pelo MPS.BR, conforme SOFTEX(2011), precisa ser definido, executado sob gerenciamento e com geração de resultados bem definidos, está implementado, e possuir geração de resultados bem definidos.
O processo é detalhado pelo guia, segundo o SOFTEX(2011), em 6 tarefas gerais:

* VER 1: Identificar os produtos de trabalho a serem verificados.
* VER 2: Desenvolver e implementar uma estratégia de verificação, com definição de um cronograma, revisores envolvidos, métodos para verificação e qualquer material a ser utilizado na verificação.
* VER 3: Identificar critérios e procedimentos para verificação dos produtos de trabalho, além da definição do ambiente de verificação.
* VER 4: Executar revisão por pares e testes e atividades de verificação.
* VER 5: Identificar e registrar defeitos.
* VER 6: Analisar os resultados gerados e encaminhar aos envolvidos.


<a name="validacao"></a>
## 3. Validação

O objetivo da validação é validar que um produto de software atenderá a seu objetivo quando colocado no ambiente para o qual foi desenvolvido [Sommerville, 2007].
De forma geral o processo de validação tem seu foco em como avaliar a qualidade de um produto ou componente de produto, assegurando que os objetivos e ou necessidades dos clientes sejam atendidas quando colocado em seu ambiente de produção, ou seja, o objetivo da validação é garantir que o produto correto está sendo desenvolvido [SOFTEX, 2011].


### 3.1 Validação no contexto do MPS.Br

O processo de Validação está incluído no MPS.Br, descrito por SOFTEX(2011), no mesmo nível em que o processo de Verificação, o nível D, Largamente Definido. O propósito do processo de validação confirmar  que  um  produto  ou  componente  do produto atenderá a seu uso pretendido quando colocado no ambiente para o qual foi desenvolvido (SOFTEX, 2011).
	Os atributos de processos são semelhantes ao processo de Verificação, uma vez que todos os processos de um mesmo nível possuem as capacidades definidas por ele. Portanto, o processo é definido, executado sob gerenciamento e com geração de resultados bem definidos, está implementado, e possui geração de resultados bem definidos (SOFTEX, 2011).
	As atividades dentro do processo de validação abrangem a identificação dos produtos a serem avaliados, desenvolvimento e implementação de estratégias de avaliação, identificação de critérios e procedimentos para avaliação de produtos, execução das atividades de validação, identificação e registro de problemas, análise de resultados e encaminhamento aos envolvidos, evidências de que o produto está pronto para uso (SOFTEX, 2011).


### 3.2 Processo de validação

O processo de validação definido pelo MPS.BR, conforme SOFTEX(2011), precisa ser definido, executado sob gerenciamento e com geração de resultados bem definidos, está implementado, e possuir geração de resultados bem definidos.
O processo é detalhado pelo guia, segundo o SOFTEX(2011), em 7 tarefas gerais, como resultados esperados:

* VER 1: Identificar os produtos de trabalho a serem validados.
* VER 2: Desenvolver e implementar uma estratégia de validação, com definição de um cronograma, revisores envolvidos, métodos para verificação e qualquer material a ser utilizado na validação.
* VER 3: Identificar critérios e procedimentos para verificação dos produtos de trabalho, além da definição do ambiente de verificação.
* VER 4: Executar atividades de validação para garantir que o produto esteja pronto para ser disponibilizado em ambiente de uso.
* VER 5: Identificar e registrar problemas.
* VER 6: Analisar os resultados obtidos e encaminhar aos envolvidos.
* VER 7: Obter evidências  de  que  os  produtos  de  software  desenvolvidos  estão prontos para o uso pretendido são fornecidas.

<a name="estaticas"></a>
## 4. Técnicas estáticas

São métodos usados para garantir a qualidade do software que não necessita de uma versão executável do programa. Por este motivo podem ser utilizadas em todas as fases do desenvolvimento do software, pode verificar tanto o produto quanto o processo de software.
As técnicas estáticas são utilizadas para Verificação de software, pois revelam se há correspondência entre o produto final e suas especificações, mas não são úteis para avaliar um software operacionalmente.

### 4.1 Principais métodos de Revisão Técnica 

#### 4.1.1 Inspeção
A inspeção é um processo de revisão formal de software e corresponde a uma das mais  importantes atividades de Garantia de Qualidade de Software, sendo que o principal objetivo é descoberta antecipada de falhas, ou seja, produção de uma saída incorreta em relação à especificação, de modo que elas não se propaguem para o passo seguinte do processo de software.
A inspeção visa encontrar erros lendo, entendendo o que o documento descreve e checando através de um checklist as propriedades de qualidade requeridas. É composta por seis fases, que são: 

1. Planejamento; 
2. Apresentação; 
3. Preparação; 
4. Reunião de Inspeção;
5. Retrabalho e 
6. Acompanhamento

#### 4.1.2 Walkthrough

Nesta técnica a revisão é feita através de uma execução passo a passo de um procedimento ou programa, porém realizada no papel. O objetivo é encontrar erros. Dura em média uma a duas horas.
Envolve equipes pequenas de três a cinco pessoas, onde é feita uma simulação da execução por cada revisor, controlada um testador que durante a reunião disponibiliza um conjunto de casos de teste e monitora os resultados obtidos de cada revisor.

#### 4.1.3 Peer-Review

Veja o tópico 4.2.1 

### 4.2 Técnicas aplicadas.
#### 4.2.1 Peer-Review

É uma técnica formal de inspeção de código realizada em pares de programadores com mesmo nível de conhecimento. O objetivo desta técnica é obter pontos de vista diferentes do desenvolvedor e revisar o material, a fim de encontrar problemas de qualidade. 
Apenas um programa ou algumas funcionalidades são revisados de cada vez. Os resultados obtidos vão para um relatório para a revisão e se forem pertinentes passam para o relatório final oficial. Deve ser analisado o produto não o desenvolvedor.


<a name="dinamicas"></a>
## 5. Técnicas dinâmicas (plano de teste)

### 5.1 Introdução

Testes têm como objetivo verificar dinamicamente o comportamento de um programa, usando um conjunto de casos de teste adequadamente selecionados, em relação ao seu comportamento esperado [IEEE, 2004].

Este documento tem como objetivo dar a base para a criação dos casos de teste, definindo conceitos e estabelecendo ferramentas para a criação e execução dos casos de teste. Entre os conceitos temos: níveis de testes, tipos de testes, os recursos necessários e o ambiente.

### 5.2 Níveis de teste

Definem o momento do ciclo de vida do software em que são realizados testes.

* **Teste de unidade**: 

* **Teste de Integração**: 

* **Teste de Sistema**: 

### 5.3 Tipos de testes

Segue abaixo os tipos de testes a serem aplicados ao projeto.

* **Funcional**: Teste baseado em requisitos funcionais, ou seja, funcionalidades do software.

* **Não funcional**: Teste baseado em requisitos não funcionais, no caso, qualidade de código.

Ambos os testes serão automatizados utilizando as ferramentas descritas na [sessão 5.4.2](#automatizado)

### 5.4 Recursos necessários e Técnicas

Técnica é o processo que vai assegurar perfeito funcionamento de alguns aspectos de software ou de sua unidade.

#### 5.4.1 Técnicas

* **Caixa preta**: 

* **Caixa branca**: 
* **Particionamento de equivalência**: 

* **Análise de valor limite**: 

<a name="automatizado"></a>
#### 5.4.2 Ferramentas

|Ferramenta|Definição|Aplicação|
|----------|---------|---------|
|Pytest|pytest é uma ferramenta de teste de Python com todas as características que ajuda a escrever melhores programas|Testes funcionais unitários|
|Codacy|Ferramenta de revisão de código e monitoramento de qualidade de código |Análise estática|

### 5.5 Ambiente de teste

É uma organização específica de configurações de hardware, software e ambiente associadas necessárias à condução de testes precisos que permitam a avaliação dos Itens de Teste-alvo.

* **Ambiente de desenvolvimento**: 

* **Ambiente de teste**: 

* **Ambiente de homologação**: 

* **Ambiente de produção**: 

|Nível de teste|Volume de dados|Origem dos dados|Ambiente|
|--------------|---------------|----------------|--------|
|Teste Unitário|Volume pequeno|Criação manual|Ambiente de desenvolvimento|
|Teste de Integração|Volume pequeno|Criação manual|Ambiente de desenvolvimento e Ambiente de teste|
|Teste de Sistema|Volume grande|Criação automatica, dados reais|Ambiente de teste|
|Teste de Aceitação|Volume grande|Criação manual, dados reais|Ambiente de homologação|

Os testes deverão ser feitos utilizando máquinas virtuais para simular os ambientes.

### 5.6 Produtos gerados

* **Documento de casos de teste**: são os roteiros de execução dos testes, usado para a criação dos testes no ambiente de teste automatizado.

<a name="referencial"></a>
## 6. Referências