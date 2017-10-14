# Casos de teste - Gabarito

## Teste de instalação

<table>
  <tr>
    <td colspan="2"><b>TC01: Teste de instalação automatizada</b></td>
  </tr>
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

## Testes unitários

<table>
  <tr>
    <td colspan="2"><b>TC02: Nome completo do usuário</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC03: Nome curto do usuário</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC04: Professor ou Aluno</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC05: Cria um novo usuário professor</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC06: Cria um novo usuário aluno</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC07: Email invalido</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC08: Email já existe</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC09: Senha invalida</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC10: Atualizar usuário com sucesso.</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC11: Atualizar email com email de usuário já existente</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC12: Atualizar email invalido</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC13: Tentar atualizar os dados de outro usuário</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC14: URL invalida</b></td>
  </tr>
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


<table>
  <tr>
    <td colspan="2"><b>TC15: Visualizar seu proprio perfil</b></td>
  </tr>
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


<table>
  <tr>
    <td colspan="2"><b>TC16: Visualizar perfil de outro usuário</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC17: Url invalida</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC18: Deletar usuário com sucesso.</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC19: Deletar outro usuário.</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC20: Url invalida.</b></td>
  </tr>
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
        <li>Usuário dentro da url invalida.</li>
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

<table>
  <tr>
    <td colspan="2"><b>TC21: Atualizar a senha com sucesso</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC22: Erro na senha anterior</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC23: Erro na confirmação da nova senha.</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC24: Tentar atualizar a senha de outro usuario.</b></td>
  </tr>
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

<table>
  <tr>
    <td colspan="2"><b>TC25: URL de edição de senha invalida</b></td>
  </tr>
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