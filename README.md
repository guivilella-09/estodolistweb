EsToDoList
[Uma frase sobre o projeto. Exemplo: Sistema web para organizar tarefas com categoria, prazo e prioridade.]

Autor(a): [Seu nome completo] Turma: [Ex.: Técnico em Desenvolvimento de Sistemas, 2026/2] Unidades curriculares: Projetos de Software I - Programação Back-end - Banco de Dados Professores: João Paulo Lepinsk de Macedo | Rafael Ribas de Lima Escola: SENAI/SESI Itapeva

---

Sobre o projeto
[Escreva aqui.]

Funcionalidades
[x] Entrar no sistema com login e sair (logout)
[x] Proteger as páginas: sem login, o sistema manda para a tela de entrada
[x] Cadastrar tarefa, com nome, descrição, categoria, prazo e prioridade
[x] Listar as tarefas, com a prioridade e o status de cada uma
[x] Validar o formulário (campos obrigatórios e prazo válido)
[x] Concluir tarefa
[x] Editar tarefa
[x] Excluir tarefa, com tela de confirmação
[x] Reabrir tarefa concluída (desafio da Aula 19)
[ ] Publicar o sistema na internet (deploy), previsto para a próxima aula
[ ] [Outra funcionalidade que você criou, se houver]
Telas
Estrutura do projeto
EsToDoList/
├── app.py                 # Rotas do site (o "cérebro")
├── database.py            # Funções que conversam com o banco (SQL)
├── scriptbd.sql           # Cria o banco e a tabela
├── static/
│   └── style.css          # Estilos próprios
├── templates/
│   ├── base.html          # Molde de todas as páginas
│   ├── \_mensagens.html    # Mensagens (flash) de aviso
│   ├── index.html         # Lista de tarefas
│   ├── formulario.html    # Cadastrar e editar tarefa
│   ├── confirmar\_exclusao.html
│   └── login.html
└── README.md
Rotas do sistema
Rota	Método	O que faz
/	GET	Mostra a lista de tarefas
/login	GET e POST	Mostra o formulário e confere e-mail e senha
/logout	GET	Encerra o acesso e volta para o login
/adicionar	GET e POST	Mostra o formulário e cadastra a tarefa
/editar/<id>	GET e POST	Mostra o formulário preenchido e salva a alteração
/concluir/<id>	POST	Muda o status da tarefa para Concluída
/reabrir/<id>	POST	Volta a tarefa concluída para Pendente
/excluir/<id>	GET e POST	Pede a confirmação e apaga a tarefa
Banco de dados
Tabela tarefa:

Coluna	Tipo	Observação
idTarefa	INT	Chave primária, numerada sozinha pelo MySQL
nomeTarefa	VARCHAR(30)	Obrigatório
descricao	VARCHAR(100)	Opcional
categoria	VARCHAR(30)	Obrigatório
dataPrazo	DATE	Obrigatório
prioridade	ENUM	ALTA, MEDIA ou BAIXA
status	ENUM	Pendente, Concluída ou Não realizada (padrão: Pendente)
Desafio da Aula 19: reabrir tarefa
O problema: [Por que o botão Reabrir é útil? O que acontecia antes dele?]

Como resolvi:

Em database.py: [O que faz a função reabrir\_tarefa e qual comando SQL ela usa?]
Em app.py: [O que a rota /reabrir/<id> confere antes de reabrir? Por que ela aceita só POST?]
Em index.html: [Como o botão aparece só nas tarefas concluídas?]
O que aprendi / maior dificuldade: [Escreva aqui.]

Limitações conhecidas
A chave secreta da sessão, a senha do MySQL e o login de teste ainda estão escritos dentro do código. Isso é aceitável só no seu computador. Antes de publicar o sistema na internet, esses segredos vão para variáveis de ambiente (assunto da próxima aula).
Existe um único usuário de teste; não há cadastro de usuários.
[Outra limitação que você percebeu.]
Próximos passos
[ ] Publicar o sistema na internet (deploy)
[ ] Mover os segredos do código para variáveis de ambiente
[ ] [Uma ideia sua: filtrar por categoria, ordenar por prazo, buscar por nome...]
Autor(a)
[Seu nome completo]

GitHub: https://github.com/SEU-USUARIO
E-mail: [seu-email@exemplo.com]
