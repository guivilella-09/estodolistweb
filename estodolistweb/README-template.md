# EsToDoList

Sistema web desenvolvido para organizar tarefas pessoais e escolares, permitindo cadastrar, editar, excluir, concluir e acompanhar atividades por categoria, prazo e prioridade.

**Autor:** Guilherme Vilella
**Turma:** Técnico em Desenvolvimento de Sistemas / 2º B
**Unidades curriculares:** Projetos de Software I – Programação Back-end – Banco de Dados
**Professores:** João Paulo Lepinsk de Macedo | Rafael Ribas de Lima
**Escola:** SENAI/SESI Itapeva

---

## Sobre o projeto

O EsToDoList é um sistema desenvolvido para facilitar a organização e o gerenciamento de tarefas do dia a dia. Ele permite que o usuário cadastre atividades, defina categorias, prazos e níveis de prioridade. Também é possível editar, excluir e acompanhar o andamento das tarefas, alterando seu status conforme elas são realizadas. O objetivo é tornar a organização das atividades mais simples e prática.

## Funcionalidades

- [X] Entrar no sistema com login e sair (logout).
- [X] Proteger as páginas, impedindo o acesso sem autenticação.
- [X] Cadastrar tarefas com nome, descrição, categoria, prazo e prioridade.
- [X] Listar as tarefas com suas informações e respectivos status.
- [X] Validar os campos do formulário e verificar se o prazo é válido.
- [X] Concluir tarefas.
- [X] Editar tarefas cadastradas.
- [X] Excluir tarefas com tela de confirmação.
- [X] Reabrir tarefas concluídas.
- [ ] Publicar o sistema na internet (deploy).

## Telas

Os prints do sistema podem ser adicionados nesta seção.

| Login                                   | Lista de tarefas                           |
| --------------------------------------- | ------------------------------------------ |
| ![Tela de login](docs/prints/login.png) | ![Lista de tarefas](docs/prints/lista.png) |

| Nova tarefa                                | Tarefa concluída                             |
| ------------------------------------------ | --------------------------------------------- |
| ![Formulário](docs/prints/formulario.png) | ![Tarefa concluída](docs/prints/reabrir.png) |

## Tecnologias usadas

| Parte                | Tecnologia             |
| -------------------- | ---------------------- |
| Linguagem            | Python 3               |
| Framework web        | Flask                  |
| Páginas             | HTML e Jinja           |
| Estilização        | Tailwind CSS e CSS     |
| Banco de dados       | MySQL                  |
| Conexão com o banco | mysql-connector-python |
| Controle de versão  | Git e GitHub           |

## Como rodar no seu computador

### Requisitos

- Python 3 instalado.
- MySQL Server e MySQL Workbench.
- Git instalado.

### Passo a passo

**1. Baixe o projeto**

```bash
git clone https://github.com/guivilella-09/NOME-DO-REPOSITORIO.git
cd NOME-DO-REPOSITORIO
```

**2. Instale as bibliotecas**

```bash
pip install flask mysql-connector-python
```

**3. Crie o banco de dados**

Abra o arquivo `scriptbd.sql` no MySQL Workbench e execute o script clicando no botão de raio.

> Atenção: o script pode apagar o banco `estodolist` e as tarefas cadastradas antes de recriá-lo. Confira o conteúdo antes de executar.

**4. Configure a conexão**

No arquivo `database.py`, dentro da função `conectar`, confira as informações de conexão com seu MySQL:

- host
- user
- password
- database

**5. Inicie o sistema**

```bash
python app.py
```

**6. Acesse pelo navegador**

Abra:

```text
http://localhost:5000
```

O e-mail e a senha de teste estão definidos no início do arquivo `app.py`, nas variáveis `ADMIN_EMAIL` e `ADMIN_SENHA`.

## Estrutura do projeto

```text
EsToDoList/
├── app.py
├── database.py
├── scriptbd.sql
├── static/
│   └── style.css
├── templates/
│   ├── base.html
│   ├── _mensagens.html
│   ├── index.html
│   ├── formulario.html
│   ├── confirmar_exclusao.html
│   └── login.html
└── README.md
```

## Rotas do sistema

| Rota               | Método    | O que faz                                  |
| ------------------ | ---------- | ------------------------------------------ |
| `/`              | GET        | Mostra a lista de tarefas.                 |
| `/login`         | GET e POST | Exibe o formulário e verifica o login.    |
| `/logout`        | GET        | Encerra a sessão do usuário.             |
| `/adicionar`     | GET e POST | Exibe o formulário e cadastra uma tarefa. |
| `/editar/<id>`   | GET e POST | Permite editar uma tarefa existente.       |
| `/concluir/<id>` | POST       | Altera o status para Concluída.           |
| `/reabrir/<id>`  | POST       | Altera o status para Pendente.             |
| `/excluir/<id>`  | GET e POST | Solicita confirmação e exclui a tarefa.  |

## Banco de dados

O projeto utiliza o MySQL para armazenar as tarefas cadastradas.

**Tabela: `tarefa`**

| Coluna          | Tipo         | Descrição                                  |
| --------------- | ------------ | -------------------------------------------- |
| `idtarefa`    | INT          | Chave primária com numeração automática. |
| `nome_tarefa` | VARCHAR(30)  | Nome da tarefa.                              |
| `descricao`   | VARCHAR(100) | Descrição da atividade.                    |
| `categoria`   | VARCHAR(30)  | Categoria da tarefa.                         |
| `data_prazo`  | DATE         | Data limite para realização.               |
| `prioridade`  | ENUM         | ALTA, MEDIA ou BAIXA.                        |
| `status`      | ENUM         | Pendente, Concluída ou Não realizada.      |

## Desafio da Aula 19: Reabrir tarefa

**O problema:**

Antes da implementação dessa funcionalidade, quando uma tarefa era concluída, não existia uma opção para voltar seu status para Pendente. Isso dificultava a correção de uma conclusão feita por engano ou a retomada de uma atividade.

**Como resolvi:**

- **Em `database.py`:** Criei a função `reabrir_tarefa`, responsável por atualizar o status da tarefa no banco de dados utilizando o comando SQL `UPDATE`, alterando o status para Pendente.
- **Em `app.py`:** Criei a rota `/reabrir/<id>`, que recebe o identificador da tarefa e solicita a alteração no banco de dados. Ela aceita apenas o método POST para evitar que uma simples abertura de link altere o status da tarefa.
- **Em `index.html`:** Adicionei uma condição utilizando Jinja para mostrar o botão Reabrir somente quando a tarefa estiver com o status Concluída.

**O que aprendi / maior dificuldade:**

Com esse desafio, aprendi a integrar melhor o Python, o Flask, o HTML e o banco de dados MySQL. Minha maior dificuldade foi fazer com que a alteração do status acontecesse corretamente e que o botão aparecesse apenas nas tarefas concluídas.

## Limitações conhecidas

- A chave secreta da sessão, a senha do MySQL e o login de teste ainda estão definidos diretamente no código. Antes da publicação, essas informações precisam ser configuradas por variáveis de ambiente.
- Existe apenas um usuário de teste, sem opção de cadastrar novos usuários.
- O sistema ainda não está publicado na internet.

## Próximos passos

- [ ] Publicar o sistema na internet (deploy).
- [ ] Mover as informações secretas para variáveis de ambiente.
- [ ] Implementar filtros por categoria e prioridade.
- [ ] Adicionar uma opção de pesquisa de tarefas pelo nome.

## Autor

**Guilherme Vilella**

- GitHub: [github.com/guivilella-09](https://github.com/guivilella-09)
- E-mail: guilherme.vilella.senai@gmail.com
