# Índice

## Teste de instalação

* [TC01 - Teste de instalação automatizada](#tc01---teste-de-instalação-automatizada)

## Testes unitários

### Contas

* Model
  * [TC02 - Nome completo do usuário](#tc02---nome-completo-do-usuário)
  * [TC03 - Nome curto do usuário](#tc03---nome-curto-do-usuário)
  * [TC04 - Professor ou Aluno](#tc04---professor-ou-aluno)
* Registrar usuário
  * [TC05 - Cria um novo usuário professor](#tc05---cria-um-novo-usuário-professor)
  * [TC06 - Cria um novo usuário aluno](#tc06---cria-um-novo-usuário-aluno)
  * [TC07 - Email invalido](#tc07---email-invalido)
  * [TC08 - Email já existe](#tc08---email-já-existe)
  * [TC09 - Senha invalida](#tc09---senha-invalida)
* Editar usuário
  * [TC10 - Atualizar usuário com sucesso](#tc10---atualizar-usuário-com-sucesso)
  * [TC11 - Atualizar email com email de usuário já existente](#tc11---atualizar-email-com-email-de-usuário-já-existente)
  * [TC12 - Atualizar email invalido](#tc12---atualizar-email-invalido)
  * [TC13 - Tentar atualizar os dados de outro usuário](#tc13---tentar-atualizar-os-dados-de-outro-usuário)
  * [TC14 - URL invalida](#tc14---url-invalida)
* Visualizar dados
  * [TC15 - Visualizar seu proprio perfil](#tc15---visualizar-seu-proprio-perfil)
  * [TC16 - Visualizar perfil de outro usuário](#tc16---visualizar-perfil-de-outro-usuário)
  * [TC17 - Url invalida](#tc17---url-invalida)
* Deletar usuário
  * [TC18 - Deletar usuário com sucesso](#tc18---deletar-usuário-com-sucesso)
  * [TC19 - Deletar outro usuário](#tc19---deletar-outro-usuário)
  * [TC20 - Url invalida](#tc20---url-invalida)
* Atualizar senha
  * [TC21 - Atualizar a senha com sucesso](#tc21---atualizar-a-senha-com-sucesso)
  * [TC22 - Erro na senha anterior](#tc22---erro-na-senha-anterior)
  * [TC23 - Erro na confirmação da nova senha](#tc23---erro-na-confirmação-da-nova-senha)
  * [TC24 - Tentar atualizar a senha de outro usuario](#tc24---tentar-atualizar-a-senha-de-outro-usuario)
  * [TC25 - URL de edição de senha invalida](#tc25---url-de-edição-de-senha-invalida)
* Login
  * [TC26 - Usuário logado](#tc26---usuário-logado)
  * [TC27 - Usuário não logado](#tc27---usuário-não-logado)

### Turmas

* Criar turma
  * [TC28 - Criar turma](#tc28---criar-turma)
  * [TC29 - Criação inválida de turma sem posse da disciplina](#tc29---criação-inválida-de-turma-sem-posse-da-disciplina)
  * [TC30 - Criação inválida de turma por estudante](#tc30---criação-inválida-de-turma-por-estudante)
  * [TC31 - Criação inválida de turma por usuário não logado](#tc31---criação-inválida-de-turma-por-usuário-não-logado)
  * [TC32 - Criação inválida de turma com título inválido](#tc32---criação-inválida-de-turma-com-título-inválido)
  * [TC33 - Criação inválida de turma com senha inválida](#tc33---criação-inválida-de-turma-com-senha-inválida)
  * [TC34 - Criar turma válida vazia](#tc34---criar-turma-válida-vazia)
  * [TC35 - Criação inválida de turma com limite de alunos igual a zero](#tc35---criação-inválida-de-turma-com-limite-de-alunos-igual-a-zero)
  * [TC36 - Criação inválida de turma com limite de alunos negativo](#tc36---criação-inválida-de-turma-com-limite-de-alunos-negativo)
  * [TC37 - URL inválida para criar turma](#tc37---url-inválida-para-criar-turma)
* Deletar turma
  * [TC38 - Deletar turma](#tc38---deletar-turma)
  * [TC39 - Deleção inválida de turma sem posse da disciplina](#tc39---deleção-inválida-de-turma-sem-posse-da-disciplina)
  * [TC40 - Deleção inválida de turma por estudante](#tc40---deleção-inválida-de-turma-por-estudante)
  * [TC41 - Deleção inválida de turma por usuário não logado](#tc41---deleção-inválida-de-turma-por-usuário-não-logado)
  * [TC42 - Turma não encontrada para deletar](#tc42---turma-não-encontrada-para-deletar)
* Visualizar turma
  * [TC43 - Listar turmas por usuário não logado](#tc43---listar-turmas-por-usuário-não-logado)
  * [TC44 - Listar turmas por estudante logado](#tc44---listar-turmas-por-estudante-logado)
  * [TC45 - Listar turmas com URL inválida](#tc45---listar-turmas-com-url-inválida)
  * [TC46 - Visualizar própria turma](#tc46---visualizar-própria-turma)
  * [TC47 - Visualizar turma por usuário não logado](#tc47---visualizar-turma-por-usuário-não-logado)
  * [TC48 - Visualizar turma por estudante logado](#tc48---visualizar-turma-por-estudante-logado)
  * [TC49 - Visualizar turma de outro professsor](#tc49---visualizar-turma-de-outro-professsor)
  * [TC50 - Visualizar turma com URL inválida](#tc50---visualizar-turma-com-url-inválida)
* Editar turma
  * [TC51 - Editar própria turma](#tc51---editar-própria-turma)
  * [TC52 - Edição inválida de turma por usuário não logado](#tc52---edição-inválida-de-turma-por-usuário-não-logado)
  * [TC53 - Edição inválida de turma por estudante](#tc53---edição-inválida-de-turma-por-estudante)
  * [TC54 - Edição inválida de turma sem posse da turma](#tc54---edição-inválida-de-turma-sem-posse-da-turma)
  * [TC55 - Edição inválida de turma não encontrada](#tc55---edição-inválida-de-turma-não-encontrada)
  * [TC56 - Edição inválida de turma com título inválido](#tc56---edição-inválida-de-turma-com-título-inválido)
  * [TC57 - Edição inválida de turma com limite de estudantes negativo](#tc57---edição-inválida-de-turma-com-limite-de-estudantes-negativo)
  * [TC58 - Edição inválida de turma com limite de estudantes igual a zero](#tc58---edição-inválida-de-turma-com-limite-de-estudantes-igual-a-zero)
  * [TC59 - Editar turma sem estudantes](#tc59---editar-turma-sem-estudantes)

### Core

* Criar notícia
  * [TC60 - Criação válida de notícia por administrador](#tc60---cria%C3%A7%C3%A3o-v%C3%A1lida-de-not%C3%ADcia-por-administrador)
  * [TC61 - Criação inválida de notícia sem título](#tc61---cria%C3%A7%C3%A3o-inv%C3%A1lida-de-not%C3%ADcia-sem-t%C3%ADtulo)
  * [TC62 - Criação inválida de notícia sem descrição](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc62---cria%C3%A7%C3%A3o-inv%C3%A1lida-de-not%C3%ADcia-sem-descri%C3%A7%C3%A3o)
  * [TC63 - Criação de notícia por usuário que não seja administrador](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc63---cria%C3%A7%C3%A3o-de-not%C3%ADcia-por-usu%C3%A1rio-que-n%C3%A3o-seja-administrador)
* Deletar notícia
  * [TC64 - Deleção válida de notícia](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc64---dele%C3%A7%C3%A3o-v%C3%A1lida-de-not%C3%ADcia)
  * [TC65 - Deleção inválida de notícia](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc65---dele%C3%A7%C3%A3o-inv%C3%A1lida-de-not%C3%ADcia)
  * [TC66 - Deleção de notícia não encontrada](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc66---dele%C3%A7%C3%A3o-de-not%C3%ADcia-n%C3%A3o-encontrada)
* Visualizar notícia
  * [TC67 - Visualização de notícias disponíveis](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc67---visualiza%C3%A7%C3%A3o-de-not%C3%ADcias-dispon%C3%ADveis)
  * [TC68 - Visualização dos detalhes de uma notícia disponível](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc68---visualiza%C3%A7%C3%A3o-dos-detalhes-de-uma-not%C3%ADcia-dispon%C3%ADvel)
  * [TC69 - Visualização dos detalhes de uma notícia indisponível](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc69---visualiza%C3%A7%C3%A3o-dos-detalhes-de-uma-not%C3%ADcia-indispon%C3%ADvel)
* Editar notícia
  * [TC70 - Editar notícia por admin](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc70---editar-not%C3%ADcia-por-admin)
  * [TC71 - Editar notícia por não admin](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc71---editar-not%C3%ADcia-por-n%C3%A3o-admin)
  * [TC72 - Editar notícia com título vazio](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc72---editar-not%C3%ADcia-com-t%C3%ADtulo-vazio)
  * [TC73 - Editar notícia com descrição vazia](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc73---editar-not%C3%ADcia-com-descri%C3%A7%C3%A3o-vazia)
  * [TC74 - Encontrar notícia que não existe](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc74---encontrar-not%C3%ADcia-que-n%C3%A3o-existe)

### Disciplinas

* Criar disciplina
  * [TC75 - Criar disciplina](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc75---criar-disciplina)
  * [TC76 - Criação inválida de disciplina por estudante](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc76---cria%C3%A7%C3%A3o-inv%C3%A1lida-de-disciplina-por-estudante)
  * [TC77 - Criação inválida de disciplina por usuário não logado](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc77---cria%C3%A7%C3%A3o-inv%C3%A1lida-de-disciplina-com-usu%C3%A1rio-n%C3%A3o-logado)
  * [TC78 - Criação inválida de disciplina com título inválido](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc78---cria%C3%A7%C3%A3o-inv%C3%A1lida-de-disciplina-com-t%C3%ADtulo-inv%C3%A1lido)
  * [TC79 - Criação inválida de disciplina com descrição inválida](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc79---cria%C3%A7%C3%A3o-inv%C3%A1lida-de-disciplina-com-descri%C3%A7%C3%A3o-inv%C3%A1lida)
  * [TC80 - Criação inválida de disciplina com curso inválido](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc80---cria%C3%A7%C3%A3o-inv%C3%A1lida-de-disciplina-com-curso-inv%C3%A1lido)

* Deletar disciplina
  * [TC81 - Deletar disciplina](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc81---deletar-disciplina)
  * [TC82 - Deleção inválida de disciplina por outro professor](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc82---dele%C3%A7%C3%A3o-inv%C3%A1lida-de-disciplina-por-outro-professor)
  * [TC83 - Deleção inválida de disciplina por estudante](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc83---dele%C3%A7%C3%A3o-inv%C3%A1lida-de-disciplina-por-estudante)
  * [TC84 - Deleção inválida de disciplina inexistente](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc84---dele%C3%A7%C3%A3o-inv%C3%A1lida-de-disciplina-inexistente)

* Visualizar disciplina (TODO)
  * [TC85 - TC92]()

<!--
  * [TC85 - Test found the discipline list not logged.]()
  * [TC86 - Test found the discipline list logged.]()
  * [TC87 - Test found the discipline list by student.]()
  * [TC88 - Test found the own discipline.]()
  * [TC89 - Test found the discipline without be logged.]()
  * [TC90 - Test student found the discipline.]()
  * [TC91 - Test found the specific discipline.]()
  * [TC92 - Test to not found the specific discipline.]()
-->
  
* Editar disciplina
  * [TC93 - Editar própria disciplina](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc93---editar-pr%C3%B3pria-disciplina)
  * [TC94 - Editar disciplina não logado](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc94---editar-disciplina-n%C3%A3o-logado)
  * [TC95 - Editar disciplina por aluno](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc95---editar-disciplina-por-aluno)
  * [TC96 - Editar disciplina com descrição vazia](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc96---editar-disciplina-com-descri%C3%A7%C3%A3o-vazia)
  * [TC97 - Editar disciplina com título vazio](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc97---editar-disciplina-com-t%C3%ADtulo-vazio)
  * [TC98 - Encontrar disciplina que não existe](https://github.com/fga-verival/2017-2Grupo5/wiki/Roteiro-de-teste#tc98---encontrar-disciplina-que-n%C3%A3o-existe)

# Casos de teste

#### TC01 - Teste de instalação automatizada

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>Verificar se o software é instalado de forma automatizada sob as seguintes condições: nova instalação, atualização ou instalação personalizada</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[EN01] Eu como desenvolvedor desejo ter um ambiente de homologação e testes, ambos automatizados.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Portabilidade</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Sistema</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Ferramenta</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Instalação do Docker</li>
        <li>Criação do Dockerfile e docker-compose</li>
        <li>docker-compose com serviços de banco de dados, programa tbl e servidor nginx</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>sudo docker-compose up -d</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Sistema instalado e funcionando na porta 8080.</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

## Contas

### Model

##### TC02 - Nome completo do usuário

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é verificar a utilizada da função get_full_name() que irá imprimir o nome completo do usuário.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US06] Eu como usuário desejo acessar o nome completo do usuário e seu nome curto, além de verificar se ele é professor, aluno ou monitor.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta, Particionamento de equivalência</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td> N/A </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Victor Arnaud</li>
        <li>Pedro</li>
        <li>Maria de Fatima</li>
        <li>José da Silva Pereira</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Victor Arnaud</li>
        <li>Pedro</li>
        <li>Maria de Fatima</li>
        <li>José da Silva Pereira</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC03 - Nome curto do usuário

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é verificar a utilizada da função get_short_name() que irá imprimir o nome curto do usuário (primeiro e último nome).
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US06] Eu como usuário desejo acessar o nome completo do usuário e seu nome curto, além de verificar se ele é professor, aluno ou monitor.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta, Particionamento de equivalência</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td> N/A </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Victor Arnaud</li>
        <li>Pedro</li>
        <li>Maria de Fatima</li>
        <li>José da Silva Pereira</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Victor Arnaud</li>
        <li>Pedro</li>
        <li>Maria Fatima</li>
        <li>José Pereira</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC04 - Professor ou Aluno

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é verificar a utilizada da função is_teacher() que irá verificar se o usuário do sistema é um professor ou aluno.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US06] Eu como usuário desejo acessar o nome completo do usuário e seu nome curto, além de verificar se ele é professor, aluno ou monitor.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta, Particionamento de equivalência</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>usuário, professor, aluno</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td> N/A </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Usuário Victor Arnaud como aluno</li>
        <li>Usuário Pedro como aluno</li>
        <li>Usuário Maria de Fatima como aluna</li>
        <li>Usuário José da Silva Pereira como professor</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>False</li>
        <li>False</li>
        <li>False</li>
        <li>True</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

### Registrar usuário

#### TC05 - Cria um novo usuário professor

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é cadastrar um usuário professor com sucesso.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US01] Eu como usuário desejo me cadastrar no sistema TBL.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da url que faz o cadastro.</li>
        <li>Quantidade de usuário: 5</li>
        <li>Quantidade de professores: 2</li>
        <li>Quantidade de alunos: 3</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Nome: Fulano de tal</li>
        <li>is_teacher: True</li>
        <li>email: fulano@gmail.com</li>
        <li>senha: fulano1234</li>
        <li>confirmação de senha: fulano1234</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 201 CREATE</li>
        <li>Mensagem: Usuário cadastrado com sucesso!</li>
        <li>Quantidade de usuários: 6</li>
        <li>Quantidade de professores: 3</li>
        <li>Quantidade de alunos: 3</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC06 - Cria um novo usuário aluno

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é cadastrar um usuário aluno com sucesso.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US01] Eu como usuário desejo me cadastrar no sistema TBL.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Aluno</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da url que faz o cadastro.</li>
        <li>Quantidade de usuário: 5</li>
        <li>Quantidade de professores: 2</li>
        <li>Quantidade de alunos: 3</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Nome: Fulano de tal</li>
        <li>is_teacher: False</li>
        <li>email: fulano@gmail.com</li>
        <li>username: fulano</li>
        <li>senha: fulano1234</li>
        <li>confirmação de senha: fulano1234</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 201 CREATED</li>
        <li>Mensagem: Usuário cadastrado com sucesso!</li>
        <li>Quantidade de usuários: 6</li>
        <li>Quantidade de professores: 2</li>
        <li>Quantidade de alunos: 4</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC07 - Email invalido

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é tentar cadastrar um usuário aluno com email invalido.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US01] Eu como usuário desejo me cadastrar no sistema TBL.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Aluno</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da url que faz o cadastro.</li>
        <li>Quantidade de usuário: 5</li>
        <li>Quantidade de professores: 2</li>
        <li>Quantidade de alunos: 3</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Nome: Fulano de tal</li>
        <li>is_teacher: False</li>
        <li>email: </li>
        <li>username: fulano</li>
        <li>senha: fulano1234</li>
        <li>confirmação de senha: fulano1234</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 400 BAD REQUEST</li>
        <li>Mensagem: Campo email não pode estar em branco.</li>
        <li>Quantidade de usuários: 5</li>
        <li>Quantidade de professores: 2</li>
        <li>Quantidade de alunos: 3</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC08 - Email já existe

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é tentar cadastrar um usuário aluno com email que já existe no sistema.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US01] Eu como usuário desejo me cadastrar no sistema TBL.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Aluno</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da url que faz o cadastro.</li>
        <li>Email existente no sistema: fulano@gmail.com</li>
        <li>Quantidade de usuário: 5</li>
        <li>Quantidade de professores: 2</li>
        <li>Quantidade de alunos: 3</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Nome: Fulano de tal</li>
        <li>is_teacher: False</li>
        <li>email: fulano@gmail.com</li>
        <li>senha: fulano1234</li>
        <li>confirmação de senha: fulano1234</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 400 BAD REQUEST</li>
        <li>Mensagem: Este email já está cadastrado no sistema.</li>
        <li>Quantidade de usuários: 5</li>
        <li>Quantidade de professores: 2</li>
        <li>Quantidade de alunos: 3</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC09 - Senha invalida

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é tentar cadastrar um usuário aluno com a senha invalida.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US01] Eu como usuário desejo me cadastrar no sistema TBL.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Aluno</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da url que faz o cadastro.</li>
        <li>Quantidade de usuário: 5</li>
        <li>Quantidade de professores: 2</li>
        <li>Quantidade de alunos: 3</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Nome: Fulano de tal</li>
        <li>is_teacher: False</li>
        <li>email: fulano@gmail.com</li>
        <li>senha: fulano1234</li>
        <li>confirmação de senha: fulano1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 400 BAD REQUEST</li>
        <li>Mensagem: A confirmação da senha não bate.</li>
        <li>Quantidade de usuários: 5</li>
        <li>Quantidade de professores: 2</li>
        <li>Quantidade de alunos: 3</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

### Editar usuário

#### TC10 - Atualizar usuário com sucesso

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é conseguir atualizar os dados pessoais do usuário com sucesso.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US02] Eu como usuário desejo editar minhas informações pessoais.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário logado no sistema.</li>
        <li>Usuário dentro da url de edição dos dados.</li>
        <li>Nome do usuário: Fulano de tal.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Nome: Fulano de tal editado</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 200 OK</li>
        <li>Mensagem: Usuário atualizado com sucesso.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC11 - Atualizar email com email de usuário já existente

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é tentar atualizar o email com um email já existente.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US02] Eu como usuário desejo editar minhas informações pessoais.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário logado no sistema.</li>
        <li>Usuário dentro da url de edição dos dados.</li>
        <li>email do usuario: fulano1@gmail.com.</li>
        <li>email de outro usuário: fulano2@gmail.com.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>email: fulano2@gmail.com</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 400 BAD REQUEST</li>
        <li>Mensagem: Esse email já existe no sistema.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC12 - Atualizar email invalido

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é tentar atualizar o email deixando em branco.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US02] Eu como usuário desejo editar minhas informações pessoais.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário logado no sistema.</li>
        <li>Usuário dentro da url de edição dos dados.</li>
        <li>email do usuario: fulano@gmail.com.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>email: </li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 400 BAD REQUEST</li>
        <li>Mensagem: O email não pode ficar em branco.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC13 - Tentar atualizar os dados de outro usuário

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é tentar atualizar os dados de outro usuário.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US02] Eu como usuário desejo editar minhas informações pessoais.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário logado no sistema.</li>
        <li>Usuário dentro da url de edição dos dados.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td> N/A </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 403 FORBIDDEN</li>
        <li>Mensagem: Você não tem autorização para atualizar esses dados.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC14 - URL invalida

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é tentar editar informações em uma URL invalida.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US02] Eu como usuário desejo editar minhas informações pessoais.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário logado no sistema.</li>
        <li>Usuário tenta entrar na url invalida.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td> N/A </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 404 NOT FOUND</li>
        <li>Mensagem: Página não encontrada.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

### Visualizar dados

#### TC15 - Visualizar seu proprio perfil

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é visualizar o próprio perfil.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US04] Eu como usuário desejo visualizar as minhas informações.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário logado no sistema.</li>
        <li>Usuário dentro da url do seu perfil.</li>
        <li>Nome: Fulano de Tal</li>
        <li>email: fulano@gmail.com</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td> N/A </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 200 OK</li>
        <li>Nome: Fulano de Tal</li>
        <li>email: fulano@gmail.com</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC16 - Visualizar perfil de outro usuário

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é visualizar o próprio perfil de outro usuário.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US04] Eu como usuário desejo visualizar as minhas informações.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário logado no sistema.</li>
        <li>Usuário dentro da url do perfil de outro usuário.</li>
        <li>Nome do usuário atual: Fulano de Tal</li>
        <li>email do usuário atual: fulano@gmail.com</li>
        <li>Nome de outro usuário: Outro Fulano</li>
        <li>email de outro usuário: outrofulano@gmail.com</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td> N/A </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 200 OK</li>
        <li>Nome: Outro Fulano</li>
        <li>email: outrofulano@gmail.com</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC17 - Url invalida

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é tentar acessar o perfil com uma url invalida.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US04] Eu como usuário desejo visualizar as minhas informações.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário logado no sistema.</li>
        <li>Usuário tenta acessar url invalida.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td> N/A </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 404 NOT FOUND</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

### Deletar usuário

#### TC18 - Deletar usuário com sucesso

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é deletar um usuário do sistema com sucesso.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US03] Eu como usuário desejo deletar minha conta.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da url que faz a remoção.</li>
        <li>Quantidade de usuário: 5</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td> N/A </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 204 NOT CONTENT</li>
        <li>Mensagem: Usuário deletado com sucesso!</li>
        <li>Quantidade de usuários: 4</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC19 - Deletar outro usuário

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é tentar deletar um usuário do sistema que não é o seu.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US03] Eu como usuário desejo deletar minha conta.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da url que faz a remoção de outro usuário.</li>
        <li>Quantidade de usuário: 5</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td> N/A </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 403 FORBIDDEN</li>
        <li>Mensagem: Você não tem autorização para realizar esse procedimento!</li>
        <li>Quantidade de usuários: 5</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC20 - Url invalida

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é tentar deletar um usuário acessando uma url invalida.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US03] Eu como usuário desejo deletar minha conta.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da url invalida</li>
        <li>Quantidade de usuário: 5</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td> N/A </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 404 NOT FOUND</li>
        <li>Mensagem: Página não encontrada!</li>
        <li>Quantidade de usuários: 5</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

### Atualizar senha

#### TC21 - Atualizar a senha com sucesso

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é conseguir atualizar a senha do usuário com sucesso.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US05] Eu como usuário desejo atualizar minha senha.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário logado no sistema.</li>
        <li>Usuário dentro da url que atualiza o senha.</li>
        <li>Senha atual: 123456789</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Senha antiga: 123456789</li>
        <li>Nova senha: 987654321</li>
        <li>Nova senha novamente: 987654321</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 200 OK</li>
        <li>Mensagem: Senha atualizada com sucesso!</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC22 - Erro na senha anterior

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não conseguir atualizar a senha do usuário devido a senha anterior inserida está incorreta.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US05] Eu como usuário desejo atualizar minha senha.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário logado no sistema.</li>
        <li>Usuário dentro da url que atualiza o senha.</li>
        <li>Senha atual: 123456789</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Senha antiga: 1234</li>
        <li>Nova senha: 987654321</li>
        <li>Nova senha novamente: 987654321</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 400 BAD REQUEST</li>
        <li>Mensagem: Senha antiga não está correta!</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC23 - Erro na confirmação da nova senha

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não conseguir atualizar a senha do usuário devido a confirmação da nova senha não bater.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US05] Eu como usuário desejo atualizar minha senha.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário logado no sistema.</li>
        <li>Usuário dentro da url que atualiza o senha.</li>
        <li>Senha atual: 123456789</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Senha antiga: 123456789</li>
        <li>Nova senha: 987654321</li>
        <li>Nova senha novamente: 98765</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 400 BAD REQUEST</li>
        <li>Mensagem: A confirmação de senha não bate!</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC24 - Tentar atualizar a senha de outro usuario

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não conseguir atualizar a senha de outro usuário.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US05] Eu como usuário desejo atualizar minha senha.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário logado no sistema.</li>
        <li>Usuário tenta acessar a url de edição de perfil de outro usuário.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td> N/A </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 403 FORBIDDEN</li>
        <li>Mensagem:  Você não tem autorização para atualizar esses dados.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC25 - URL de edição de senha invalida

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não conseguir acessar a página de edição de senha devido a url está invalida.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US05] Eu como usuário desejo atualizar minha senha.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário logado no sistema.</li>
        <li>Usuário tenta acessar a url de edição de senha com a url invalida.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td> N/A </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 404 NOT FOUND</li>
        <li>Mensagem:  Página não encontrada.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

### Login

#### TC26 - Usuário logado

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é identificar se o usuário está logado.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US01] Eu como usuário desejo me cadastrar no sistema TBL.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Aluno</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário dentro da url de login</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>email: fulano@gmail.com</li>
        <li>senha: fulano1234</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 200 OK</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC27 - Usuário não logado

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é identificar se o usuário não está logado.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US01] Eu como usuário desejo me cadastrar no sistema TBL.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Aluno</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário dentro da url de login</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>email: fulano@gmail.com</li>
        <li>senha: fulano12345</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 401 UNAUTHORIZED</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

## Turmas

### Criar turma

#### TC28 - Criar turma

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é criar uma turma com sucesso.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US21] - Eu como professor, desejo criar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da URL de criar turma</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título: Turma A</li>
        <li>Senha: 123456</li>
        <li>Limite de estudantes: 5</li>
        <li>Sala fechada: False</li>
        <li>Estudantes: Fulano de Tal</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 201 CREATED</li>
        <li>Mensagem: Turma criada com sucesso!</li>
        <li>Quantidade de turmas: 1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC29 - Criação inválida de turma sem posse da disciplina

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não criar uma turma utilizando como usuário um professor que não é dono da disciplina.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US21] - Eu como professor, desejo criar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor não dono da disciplina</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da URL de criar turma</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título: Turma A</li>
        <li>Senha: 123456</li>
        <li>Limite de estudantes: 5</li>
        <li>Sala fechada: False</li>
        <li>Estudantes: Fulano de Tal</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 403 FORBIDDEN</li>
        <li>Mensagem: Você não tem autorização para criar essa turma.</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC30 - Criação inválida de turma por estudante

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não criar uma turma utilizando como usuário um estudante.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US21] - Eu como professor, desejo criar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Estudante</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da URL de criar turma</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título: Turma A</li>
        <li>Senha: 123456</li>
        <li>Limite de estudantes: 5</li>
        <li>Sala fechada: False</li>
        <li>Estudantes: Fulano de Tal</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 403 FORBIDDEN</li>
        <li>Mensagem: Você não tem autorização para criar essa turma.</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC31 - Criação inválida de turma por usuário não logado

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não criar uma turma utilizando um usuário deslogado.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US21] - Eu como professor, desejo criar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário deslogado</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da URL de criar turma</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título: Turma A</li>
        <li>Senha: 123456</li>
        <li>Limite de estudantes: 5</li>
        <li>Sala fechada: False</li>
        <li>Estudantes: Fulano de Tal</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 401 UNAUTHORIZED</li>
        <li>Mensagem: Você não tem autorização para criar essa turma.</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC32 - Criação inválida de turma com título inválido

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não criar uma turma utilizando um título inválido.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US21] - Eu como professor, desejo criar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da URL de criar turma</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título: </li>
        <li>Senha: 123456</li>
        <li>Limite de estudantes: 5</li>
        <li>Sala fechada: False</li>
        <li>Estudantes: Fulano de Tal</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 400 BAD REQUEST</li>
        <li>Mensagem: Campo título não pode estar em branco.</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC33 - Criação inválida de turma com senha inválida

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não criar uma turma utilizando uma senha inválida.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US21] - Eu como professor, desejo criar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da URL de criar turma</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título: Turma A</li>
        <li>Senha: </li>
        <li>Limite de estudantes: 5</li>
        <li>Sala fechada: False</li>
        <li>Estudantes: Fulano de Tal</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 400 BAD REQUEST</li>
        <li>Mensagem: Campo senha não pode estar em branco.</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC34 - Criar turma válida vazia

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é criar uma turma vazia com sucesso.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US21] - Eu como professor, desejo criar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da URL de criar turma</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título: Turma A</li>
        <li>Senha: 123456</li>
        <li>Limite de estudantes: 5</li>
        <li>Sala fechada: False</li>
        <li>Estudantes: </li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 201 CREATED</li>
        <li>Mensagem: Turma criada com sucesso!</li>
        <li>Quantidade de turmas: 1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC35 - Criação inválida de turma com limite de alunos igual a zero

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não criar uma turma utilizando um limite de alunos igual a zero.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US21] - Eu como professor, desejo criar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da URL de criar turma</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título: Turma A</li>
        <li>Senha: 123456</li>
        <li>Limite de estudantes: 0</li>
        <li>Sala fechada: False</li>
        <li>Estudantes: Fulano de Tal</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 400 BAD REQUEST</li>
        <li>Mensagem: 0 não é maior que 0.</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC36 - Criação inválida de turma com limite de alunos negativo

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não criar uma turma utilizando um limite de alunos negativo.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US21] - Eu como professor, desejo criar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da URL de criar turma</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título: Turma A</li>
        <li>Senha: 123456</li>
        <li>Limite de estudantes: -5</li>
        <li>Sala fechada: False</li>
        <li>Estudantes: Fulano de Tal</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 400 BAD REQUEST</li>
        <li>Mensagem: -5 não é maior que 0.</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC37 - URL inválida para criar turma

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não criar uma turma utilizando uma URL inválida.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US21] - Eu como professor, desejo criar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário em URL inválida para criar turma</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título: Turma A</li>
        <li>Senha: 123456</li>
        <li>Limite de estudantes: 5</li>
        <li>Sala fechada: False</li>
        <li>Estudantes: Fulano de Tal</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 400 BAD REQUEST</li>
        <li>Mensagem: URL inválida</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

### Deletar turma

#### TC38 - Deletar turma

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é deletar uma turma do sistema com sucesso.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US24] - Eu como professor, desejo deletar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da URL que faz a deleção.</li>
        <li>Quantidade de turmas: 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 204 NO CONTENT</li>
        <li>Mensagem: Turma deletada com sucesso!</li>
        <li>Quantidade de turmas: 1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC39 - Deleção inválida de turma sem posse da disciplina

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não deletar uma turma do sistema com usuário professor sem posse da disciplina.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US24] - Eu como professor, desejo deletar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da URL que faz a deleção.</li>
        <li>Quantidade de turmas: 2</li>
        <li>Professor sem posse da disciplina</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 403 FORBIDDEN</li>
        <li>Mensagem: Você não tem autorização para realizar esse procedimento!</li>
        <li>Quantidade de turmas: 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC40 - Deleção inválida de turma por estudante

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não deletar uma turma do sistema com usuário estudante.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US24] - Eu como professor, desejo deletar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Estudante</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da URL que faz a deleção.</li>
        <li>Quantidade de turmas: 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 403 FORBIDDEN</li>
        <li>Mensagem: Você não tem autorização para realizar esse procedimento!</li>
        <li>Quantidade de turmas: 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC41 - Deleção inválida de turma por usuário não logado

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não deletar uma turma do sistema com usuário não logado.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US24] - Eu como professor, desejo deletar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário não logado</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da URL que faz a deleção.</li>
        <li>Quantidade de turmas: 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 401 UNAUTHORIZED</li>
        <li>Mensagem: Você não tem autorização para realizar esse procedimento!</li>
        <li>Quantidade de turmas: 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC42 - Turma não encontrada para deletar

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não deletar uma turma do sistema com URL inválida.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US24] - Eu como professor, desejo deletar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro de uma URL inválida</li>
        <li>Quantidade de turmas: 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 404 NOT FOUND</li>
        <li>Mensagem: Página não encontrada!</li>
        <li>Quantidade de turmas: 2</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

### Visualizar turma

#### TC43 - Listar turmas por usuário não logado

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é visualizar turmas cadastradas utilizando um usuário não logado.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US23] - Eu como professor, desejo visualizar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário não logado</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro de uma URL de listar turmas.</li>
        <li>Quantidade de turmas: 1</li>
        <li>Turma A cadastrada no sistema</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 200 OK</li>
        <li>Quantidade de turmas: 1</li>
        <li>Informações referentes à turma A</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC44 - Listar turmas por estudante logado

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é visualizar turmas cadastradas utilizando um usuário estudante logado.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US23] - Eu como professor, desejo visualizar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Estudante</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro de uma URL de listar turmas.</li>
        <li>Quantidade de turmas: 1</li>
        <li>Turma A cadastrada no sistema</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 200 OK</li>
        <li>Quantidade de turmas: 1</li>
        <li>Informações referentes à turma A</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC45 - Listar turmas com URL inválida

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não visualizar turmas cadastradas utilizando um usuário professor e uma URL inválida.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US23] - Eu como professor, desejo visualizar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro de uma URL inválida de listar turmas.</li>
        <li>Quantidade de turmas: 1</li>
        <li>Turma A cadastrada no sistema</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 404 NOT FOUND</li>
        <li>Mensagem: Página não encontrada!</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC46 - Visualizar própria turma

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é visualizar a própria turma utilizando um usuário professor.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US23] - Eu como professor, desejo visualizar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Quantidade de turmas: 1</li>
        <li>Turma A cadastrada no sistema</li>
        <li>Usuário dentro da URL da turma A</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 200 OK</li>
        <li>Informações referentes à turma A</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC47 - Visualizar turma por usuário não logado

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é visualizar uma turma utilizando um usuário não logado.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US23] - Eu como professor, desejo visualizar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário não logado</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Quantidade de turmas: 1</li>
        <li>Turma A cadastrada no sistema</li>
        <li>Usuário dentro da URL da turma A</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 200 OK</li>
        <li>Informações referentes à turma A</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC48 - Visualizar turma por estudante logado

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é visualizar uma turma utilizando um usuário estudante.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US23] - Eu como professor, desejo visualizar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Estudante</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Quantidade de turmas: 1</li>
        <li>Turma A cadastrada no sistema</li>
        <li>Usuário dentro da URL da turma A</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 200 OK</li>
        <li>Informações referentes à turma A</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC49 - Visualizar turma de outro professsor

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é visualizar uma turma utilizando um usuário professor sem posse da turma.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US23] - Eu como professor, desejo visualizar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor sem posse da turma A</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Quantidade de turmas: 1</li>
        <li>Turma A cadastrada no sistema</li>
        <li>Usuário dentro da URL da turma A</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 200 OK</li>
        <li>Informações referentes à turma A</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC50 - Visualizar turma com URL inválida

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não visualizar uma turma utilizando uma URL inválida.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US23] - Eu como professor, desejo visualizar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Quantidade de turmas: 1</li>
        <li>Turma A cadastrada no sistema</li>
        <li>Usuário dentro de uma URL inválida</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 404 NOT FOUND</li>
        <li>Mensagem: Página não encontrada!</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

### Editar turma

#### TC51 - Editar própria turma

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste tentar editar a própria turma</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US22] - Eu como professor, desejo editar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da url de edição de turma</li>
        <li>Título: Turma A</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Título: Turma B</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 200 OK</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>Ok</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC52 - Edição inválida de turma por usuário não logado

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste tentar editar uma turma com usuário não logado.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US22] - Eu como professor, desejo editar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário não logado</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Usuário entra da url de edição de turma.</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 401 UNAUTHORIZED</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC53 - Edição inválida de turma por estudante

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste tentar editar uma turma por um estudante</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US22] - Eu como professor, desejo editar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário logado como aluno</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Usuário tenta editar uma turma</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 403 FORBIDDEN</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC54 - Edição inválida de turma sem posse da turma

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste tentar editar uma turma de outro professor</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US22] - Eu como professor, desejo editar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário logado como professor</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Usuário tenta editar turma que não é de sua posse</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 403 FORBIDDEN</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC55 - Edição inválida de turma não encontrada

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste tentar editar uma turma não encontrada</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US22] - Eu como professor, desejo editar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário logado</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Usuário tenta editar uma turma não encontrada</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 404 NOT FOUND</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC56 - Edição inválida de turma com título inválido

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste tentar editar uma turma com título inválido</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US22] - Eu como professor, desejo editar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário dentro da url de edição de turma.</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Título: [vazio]</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 400 BAD REQUEST</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC57 - Edição inválida de turma com limite de estudantes negativo

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste tentar editar uma turma com título inválido</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US22] - Eu como professor, desejo editar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário dentro da url de edição de turma.</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Usuário insere valor negativo para limite de estudantes</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 400 BAD REQUEST</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC58 - Edição inválida de turma com limite de estudantes igual a zero

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste tentar editar uma turma com limite de estudantes igual a zero</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US22] - Eu como professor, desejo editar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário dentro da url de edição de turma.</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Usuário insere valor negativo para limite de estudantes</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 400 BAD REQUEST</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC59 - Editar turma sem estudantes

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste tentar editar uma turma sem estudantes</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>[US22] - Eu como professor, desejo editar turmas de uma determinada disciplina que irei ministrar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário dentro da url de edição de turma.</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Usuário edita uma turma sem alunos</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 200 OK</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

<!--##########################################################################################################################################
##############################################################################################################################################

Core

##############################################################################################################################################
##############################################################################################################################################
-->

## Core

### Criar notícia

<!--##########################################################################################################################################################
TC60 - Criação válida de notícia por administrador
##########################################################################################################################################################-->

#### TC60 - Criação válida de notícia por administrador

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td> O objetivo desse teste é criar uma notícia com sucesso.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td><!--[US04] Eu como usuário desejo visualizar as minhas informações-->.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Administrador</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Administrador logado no sistema.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título da notícia: Alunos criam testes em Verival</li>
        <li>Descrição: Os alunos do grupo 5 da disciplina de Verificação e Validação criaram testes para sua aplicação</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 201 CREATED</li>
        <li>Mensagem: Notícia criada com sucesso!</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

<!--##########################################################################################################################################################
TC61 - Criação inválida de notícia sem título
##########################################################################################################################################################-->

#### TC61 - Criação inválida de notícia sem título

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td> O objetivo desse teste é obter uma falha ao tentar criar uma notícia sem título.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td><!--[US04] Eu como usuário desejo visualizar as minhas informações-->.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Administrador</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Administrador logado no sistema.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título da notícia: null</li>
        <li>Descrição: Alunos são reprovados em Verival por não cumprir as exigências das disciplinas</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 400 BAD REQUEST</li>
        <li>Mensagem: Notícia não pode ser criada por não possuir um título</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

<!--##########################################################################################################################################################
Criação inválida de notícia sem descrição
##########################################################################################################################################################-->

#### TC62 - Criação inválida de notícia sem descrição

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td> O objetivo desse teste é obter uma falha ao tentar criar uma notícia sem descrição.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td><!--[US04] Eu como usuário desejo visualizar as minhas informações-->.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Administrador</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Administrador logado no sistema.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título da notícia: Incêndio na FGA</li>
        <li>Descrição: null</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 400 BAD REQUEST</li>
        <li>Mensagem: Notícia não pode ser criada por não possuir uma descrição</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

<!--##########################################################################################################################################################
Criação de notícia por usuário que não seja administrador
##########################################################################################################################################################-->

#### TC63 - Criação de notícia por usuário que não seja administrador

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td> O objetivo desse teste é obter uma falha ao tentar criar uma notícia sem descrição.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td><!--[US04] Eu como usuário desejo visualizar as minhas informações-->.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>usuário, administrador, professor, aluno</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td> N/A </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título da notícia: Incêndio na FGA</li>
        <li>Descrição: O incêndio criminoso iniciou essa manhã e os alunos ainda estão tentando apagá-lo</li>
        <li>Usuário Jeferson Migué como aluno</li>
        <li>Usuário Software da Depressão como professor</li>
        <li>Usuário Victor Arnaud como administrador</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 400 BAD REQUEST</li>
        <li>Código: 400 BAD REQUEST</li>
        <li>Código: 201 CREATED</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

### Deletar notícia

<!--##########################################################################################################################################################
TC64 - Deleção válida de notícia
TC
##########################################################################################################################################################-->

#### TC64 - Deleção válida de notícia

[Clique aqui para voltar ao índice](#Índice)


<table>
  <tr>
    <td>Objetivo</td>
    <td> O objetivo desse teste é deletar uma notícia com sucesso.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td><!--[US04] Eu como usuário desejo visualizar as minhas informações-->.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Administrador</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Administrador logado no sistema.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Notícia válida</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
        <li>Código: 204 NO CONTENT</li>
        <li>Mensagem: Notícia deletada com sucesso!</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

<!--##########################################################################################################################################################
TCXX - Deleção inválida de notícia
##########################################################################################################################################################-->

#### TC65 - Deleção inválida de notícia

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td> O objetivo desse teste é obter uma falha ao tentar deletar uma notícia com um usuário sem permissão.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td><!--[US04] Eu como usuário desejo visualizar as minhas informações-->.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>usuário, professor, aluno</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td> N/A </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Notícia</li>
        <li>Usuário Jeferson Migué como aluno</li>
        <li>Usuário Software da Depressão como professor</li>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 403 FORBIDDEN</li>
        <li>Código: 403 FORBIDDEN</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

<!--##########################################################################################################################################################
TCXX - Deleção de notícia não encontrada
##########################################################################################################################################################-->

#### TC66 - Deleção de notícia não encontrada

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td> O objetivo desse teste é obter uma falha ao tentar deletar uma notícia inexistente.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td><!--[US04] Eu como usuário desejo visualizar as minhas informações-->.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Administrador</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Administrador logado no sistema.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Notícia: null</li>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 404 NOT FOUND</li>
        <li>Mensagem: Notícia não encontrada</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

### Visualizar notícia

<!--##########################################################################################################################################################
TCXX - Visualização de notícias disponíveis
##########################################################################################################################################################-->

#### TC67 - Visualização de notícias disponíveis

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td> O objetivo desse teste é visualizar com sucesso uma notícia disponível.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td><!--[US04] Eu como usuário desejo visualizar as minhas informações-->.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Notícia válida</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 200 OK</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

<!--##########################################################################################################################################################
TCXX - Visualização dos detalhes de uma notícia disponível
##########################################################################################################################################################-->

#### TC68 - Visualização dos detalhes de uma notícia disponível

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td> O objetivo desse teste é visualizar com sucesso detalhes de uma notícia disponível.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td><!--[US04] Eu como usuário desejo visualizar as minhas informações-->.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Notícia válida</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 200 OK</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

<!--##########################################################################################################################################################
TCXX - Visualização dos detalhes de uma notícia indisponível
TC
##########################################################################################################################################################-->

#### TC69 - Visualização dos detalhes de uma notícia indisponível

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td> O objetivo desse teste é falhar ao tentar visualizar detalhes de uma notícia indisponível.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td><!--[US04] Eu como usuário desejo visualizar as minhas informações-->.</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>usuário</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Notícia: null</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 404 NOT FOUND</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

### Editar notícia

#### TC70 - Editar notícia por admin

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é editar uma notícia</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Admin</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário dentro da url de editar notícia</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Título: News 1</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 200 OK</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>



#### TC71 - Editar notícia por não admin

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é editar uma notícia por um não admin</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Não Admin</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário dentro da url de editar notícia</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Título: News 1</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 403 UNFORBIDDEN</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>




#### TC72 - Editar notícia com título vazio

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é editar uma notícia com título vazio</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Admin</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário dentro da url de editar notícia</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Título: [vazio]</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 400 BAD REQUEST</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>




#### TC73 - Editar notícia com descrição vazia

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é editar uma notícia com descrição vazia</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Admin</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário dentro da url de editar notícia</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Descrição: [vazio]</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 400 BAD REQUEST</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>


#### TC74 - Encontrar notícia que não existe

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é encontrar uma notícia que não existe</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Admin</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário dentro da url de editar notícia</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Título: News 2</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 404 NOT FOUND</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

<!--##########################################################################################################################################
##############################################################################################################################################

Disciplina
TC
##############################################################################################################################################
##############################################################################################################################################
-->
## Disciplina

### Criar disciplina


#### TC75 - Criar disciplina

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é cadastrar uma disciplina com sucesso.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Integração</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário professor dentro da url que faz o cadastro.</li>
        <li>Quantidade de disciplinas: 0</li>
        <li>Quantidade de usuário: 2</li>
        <li>Quantidade de professores: 1</li>
        <li>Quantidade de alunos: 1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título: Disciplina 01</li>
        <li>Descrição: Descrição 01</li>
        <li>Curso: Curso 01</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 201 CREATE</li>
        <li>Mensagem: Disciplina cadastrada com sucesso!</li>
        <li>Quantidade de disciplinas: 1</li>
        <li>Quantidade de usuários: 2</li>
        <li>Quantidade de professores: 1</li>
        <li>Quantidade de alunos: 1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC76 - Criação inválida de disciplina por estudante

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não criar uma disciplina utilizando como usuário um estudante.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Estudante</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário estudante dentro da url que faz o cadastro.</li>
        <li>Quantidade de disciplinas: 0</li>
        <li>Quantidade de usuário: 2</li>
        <li>Quantidade de professores: 1</li>
        <li>Quantidade de alunos: 1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título: Disciplina 01</li>
        <li>Descrição: Descrição 01</li>
        <li>Curso: Curso 01</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 403 FORBIDDEN</li>
        <li>Mensagem: Você não tem autorização para criar uma disciplina!</li>
        <li>Quantidade de disciplinas: 0</li>
        <li>Quantidade de usuários: 2</li>
        <li>Quantidade de professores: 1</li>
        <li>Quantidade de alunos: 1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC77 - Criação inválida de disciplina com usuário não logado

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não criar uma disciplina utilizando um usuário não logado no sistema.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário não logado</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário não logado dentro da url que faz o cadastro.</li>
        <li>Quantidade de disciplinas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título: Disciplina 01</li>
        <li>Descrição: Descrição 01</li>
        <li>Curso: Curso 01</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 401 UNAUTHORIZED</li>
        <li>Mensagem: Você não tem autorização para criar uma disciplina!</li>
        <li>Quantidade de disciplinas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC78 - Criação inválida de disciplina com título inválido

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não criar uma disciplina sem título.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário professor dentro da url que faz o cadastro.</li>
        <li>Quantidade de disciplinas: 0</li>
        <li>Quantidade de usuário: 2</li>
        <li>Quantidade de professores: 1</li>
        <li>Quantidade de alunos: 1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título: Disciplina 01</li>
        <li>Descrição: Descrição 01</li>
        <li>Curso: Curso 01</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 400 BAD REQUEST</li>
        <li>Mensagem: Esse campo é obrigatório!</li>
        <li>Quantidade de disciplinas: 0</li>
        <li>Quantidade de usuário: 2</li>
        <li>Quantidade de professores: 1</li>
        <li>Quantidade de alunos: 1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC79 - Criação inválida de disciplina com descrição inválida

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não criar uma disciplina sem descrição.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário professor dentro da url que faz o cadastro.</li>
        <li>Quantidade de disciplinas: 0</li>
        <li>Quantidade de usuário: 2</li>
        <li>Quantidade de professores: 1</li>
        <li>Quantidade de alunos: 1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título: Disciplina 01</li>
        <li>Descrição: Descrição 01</li>
        <li>Curso: Curso 01</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 400 BAD REQUEST</li>
        <li>Mensagem: Esse campo é obrigatório!</li>
        <li>Quantidade de disciplinas: 0</li>
        <li>Quantidade de usuário: 2</li>
        <li>Quantidade de professores: 1</li>
        <li>Quantidade de alunos: 1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC80 - Criação inválida de disciplina com curso inválido

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não criar uma disciplina sem curso.
    </td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento ou Teste</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Usuário professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário professor dentro da url que faz o cadastro.</li>
        <li>Quantidade de disciplinas: 0</li>
        <li>Quantidade de usuário: 2</li>
        <li>Quantidade de professores: 1</li>
        <li>Quantidade de alunos: 1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>Título: Disciplina 01</li>
        <li>Descrição: Descrição 01</li>
        <li>Curso: Curso 01</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 400 BAD REQUEST</li>
        <li>Mensagem: Esse campo é obrigatório!</li>
        <li>Quantidade de disciplinas: 0</li>
        <li>Quantidade de usuário: 2</li>
        <li>Quantidade de professores: 1</li>
        <li>Quantidade de alunos: 1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

### Deletar disciplina

#### TC81 - Deletar disciplina

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é deletar uma disciplina do sistema com sucesso.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dono da disciplina dentro da URL que faz a deleção.</li>
        <li>Quantidade de disciplinas: 1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 204 NO CONTENT</li>
        <li>Mensagem: Turma deletada com sucesso!</li>
        <li>Quantidade de turmas: 0</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC82 - Deleção inválida de disciplina por outro professor

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não deletar uma turma do sistema com usuário professor sem posse da disciplina.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da URL que faz a deleção.</li>
        <li>Quantidade de turmas: 1</li>
        <li>Professor sem posse da disciplina</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 403 FORBIDDEN</li>
        <li>Mensagem: Você não tem autorização para realizar esse procedimento!</li>
        <li>Quantidade de turmas: 1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC83 - Deleção inválida de disciplina por estudante

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não deletar uma turma do sistema com usuário estudante.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Estudante</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro da URL que faz a deleção.</li>
        <li>Quantidade de turmas: 1</li>
        <li>Usuário estudante</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 403 FORBIDDEN</li>
        <li>Mensagem: Você não tem autorização para realizar esse procedimento!</li>
        <li>Quantidade de turmas: 1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

#### TC84 - Deleção inválida de disciplina inexistente

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é não deletar uma disciplina do sistema com URL inválida.</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>Usuário dentro de uma URL inválida</li>
        <li>Quantidade de turmas: 1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>Código: 404 NOT FOUND</li>
        <li>Mensagem: Página não encontrada!</li>
        <li>Quantidade de turmas: 1</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>

### Editar disciplina

#### TC93 - Editar própria disciplina

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é editar uma disciplina própria</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário dentro da url de editar disciplina</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Título: Discipline 2</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 200 OK</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>


#### TC94 - Editar disciplina não logado

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é editar uma disciplina não logado</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário dentro da url de editar disciplina não logado</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Título: Discipline 2</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 401 UNAUTHORIZED</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>




#### TC95 - Editar disciplina por aluno

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é editar uma disciplina por aluno</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Aluno</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário dentro da url de editar disciplina</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Título: Discipline 2</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 403 UNFORBIDDEN</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>


#### TC96 - Editar disciplina com descrição vazia

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é editar uma disciplina com descrição vazia</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário dentro da url de editar disciplina</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Título: Discipline 2</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 403 UNFORBIDDEN</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>




#### TC97 - Editar disciplina com título vazio

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é editar uma disciplina com título vazio</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário dentro da url de editar disciplina</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Título: [Vazio]</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 400 BAD REQUEST</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>




#### TC98 - Encontrar disciplina que não existe

[Clique aqui para voltar ao índice](#Índice)

<table>
  <tr>
    <td>Objetivo</td>
    <td>O objetivo desse teste é encontrar uma disciplina que não existe</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td></td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa preta</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>Usuário dentro da url de editar disciplina</td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>Título: discipline 2</td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>Código: 404 NOT FOUND</td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>N/A</td>
  </tr>
</table>