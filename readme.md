# SIGAE WEB
## Sistema Inteligente de Gerenciamento de Atendimentos de Emergência

### 1. Sobre o projeto

O SIGAE WEB é uma aplicação web desenvolvida como projeto acadêmico para a disciplina de Estrutura de Dados Avançados I.

Seu objetivo é simular o gerenciamento de atendimentos em uma unidade de pronto atendimento, organizando o cadastro de pacientes, a classificação de risco, a fila de espera e a distribuição de consultas entre médicos clínicos.

O sistema utiliza estruturas de dados implementadas pela equipe para organizar as operações, respeitando as regras de prioridade e distribuição estabelecidas no projeto.

**Importante:** O SIGAE WEB é uma simulação exclusivamente acadêmica, sem finalidade assistencial ou clínica.

### 2. Funcionalidades

- Cadastro de pacientes com identificadores automáticos.
- Registro de sintomas e horário de chegada.
- Classificação e reclassificação de risco.
- Organização da fila de espera por prioridade.
- Cadastro e gerenciamento de médicos.
- Controle de disponibilidade dos profissionais.
- Distribuição automática de pacientes entre médicos disponíveis.
- Controle de início e conclusão de atendimentos.
- Cancelamento de operações com justificativa.
- Desfazimento de cancelamentos.
- Histórico de atendimentos e movimentações.
- Pesquisa de pacientes por identificador.
- Painel inicial com indicadores do sistema.

### 3. Tecnologias utilizadas

- **HTML:** estrutura das páginas.
- **CSS:** estilização da interface.
- **JavaScript:** implementação da lógica e das estruturas de dados.
- **Node.js:** ambiente de execução do backend.
- **Módulo HTTP nativo do Node.js:** criação e gerenciamento do servidor.
- **SQLite3:** banco de dados para armazenamento persistente das informações.

### 4. Estruturas de dados

O projeto utiliza estruturas de dados próprias para atender às necessidades de gerenciamento:

- **Tabela Hash:** busca e localização de registros por identificador.
- **Fila comum:** organização dos registros por ordem de chegada.
- **Fila de prioridade:** seleção de pacientes conforme classificação de risco e critérios de desempate.
- **Heap Binário:** seleção de médicos conforme quantidade de consultas concluídas, tempo desde a última atribuição e identificador.

A implementação, as justificativas técnicas e a análise de complexidade dessas estruturas são apresentadas nos documentos complementares do projeto.

### 5. Arquitetura da aplicação

O sistema está organizado em frontend, backend e banco de dados.

**Frontend:** responsável pela interface visual e interação com o usuário.

**Backend:** responsável pelo processamento das requisições, aplicação das regras de negócio e comunicação com o banco de dados.

**Banco de dados:** responsável pela persistência das informações de pacientes, médicos, atendimentos e histórico.

A comunicação entre frontend e backend ocorre por meio de requisições HTTP, com utilização de respostas no formato JSON.

### 6. Banco de dados

O sistema utiliza SQLite3 para armazenar as informações de maneira persistente.

O banco de dados está localizado em:

`backend/database/sigae.db`

### 7. Instalação e execução

**Pré-requisitos:**
- Node.js instalado.
- npm disponível no terminal.

**Passo 1 — Acessar a pasta do backend**

Abra o terminal na pasta `backend` do projeto.

**Passo 2 — Instalar as dependências**

```bash
npm install
```

**Passo 3 — Iniciar o servidor**

```bash
npm start
```

**Passo 4 — Acessar a aplicação**

Abra o navegador e acesse:

`http://localhost:3000`

O servidor disponibiliza a interface web e as rotas da API.

### 8. Rotas principais da API

| Rota | Método | Finalidade |
|---|---|---|
| `/api/health` | GET | Verificar o funcionamento da API |
| `/api/painel` | GET | Consultar indicadores do sistema |
| `/api/pacientes` | GET/POST | Listar e cadastrar pacientes |
| `/api/pacientes/:id/triagem` | POST | Realizar triagem |
| `/api/chamadas/proximo` | POST | Realizar chamada de paciente |
| `/api/atendimentos/:id/finalizar` | POST | Finalizar atendimento |
| `/api/atendimentos/:id/cancelar` | POST | Cancelar atendimento |
| `/api/operacoes/desfazer` | POST | Desfazer cancelamento |
| `/api/medicos` | GET/POST | Listar e cadastrar médicos |
| `/api/medicos/:id/disponibilidade` | PATCH | Alterar disponibilidade |
| `/api/historico` | GET | Consultar histórico |

### 9. Considerações finais

O SIGAE WEB demonstra a aplicação prática de estruturas de dados no desenvolvimento de um sistema de gerenciamento de atendimentos.

O projeto busca relacionar os conceitos estudados na disciplina com uma situação simulada, priorizando a organização dos registros, a eficiência das operações, a consistência das informações e o cumprimento das regras de negócio.
