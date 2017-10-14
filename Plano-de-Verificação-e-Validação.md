# Plano de gerenciamento de verificação e validação

## Histórico de versões

|Data|Versão|Descrição|Responsavel|
|:--:|:----:|:--------|:----------|
|10/10/2017|0.1.0|Iniciando documento|[Victor Arnaud](https://github.com/VictorArnaud)|
|13/10/2017|0.1.0|inserindo ambiente|[Victor Arnaud](https://github.com/VictorArnaud)|

## Sumário

1. <a href="#introducao">Introdução.</a>
1. <a href="#verificacao">Verificação.</a>
1. <a href="#validacao">Validação.</a>
1. <a href="#estaticas">Técnicas Estáticas.</a>
1. <a href="#dinamicas">Técnicas Dinâmicas.</a>
1. <a href="#processo">Processo de desenvolvimento real</a>
1. <a href="#referencial">Referências</a>

<a name="introducao"></a>
## 1. Introdução

Falar sobre o que é o plano de VeV e seus objetivos.

Definir ambos os conceitos Verificação e Validação.

<a name="verificacao"></a>
## 2. Verificação

Referencial teorico sobre verificação.

### 2.1 Verificação no contexto MPS.Br

Verificação no contexto do MPS.Br

### 2.2 Processo de verificação

Processo de verificação

<a name="validacao"></a>
## 3. Validação

Referencial teorico sobre validação

### 3.1 Validação no contexto do MPS.Br

Validação no contexto do MPS.Br

### 3.2 Processo de validação

Processo de verificação

<a name="estaticas"></a>
## 4. Técnicas estáticas

Contexto sobre as técnicas estáticas existentes

### 4.1 Técnicas aplicadas.

Referencial sobre o Pair Review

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

Ambos os testes serão automatizados utilizando as ferramentas descritas na [sessão 4.2](#automatizado)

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
|Pytest|||
|Codacy|||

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

<a name="processo"></a>
## 6. Processo de desenvolvimento real com VeV

FOTO DA MODELAGEM DO PROCESSO.

<a name="referencial"></a>
## 7. Referências