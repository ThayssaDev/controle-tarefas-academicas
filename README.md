# Controle de Tarefas Acadêmicas

Projeto Integrador · Senac SP EAD
*Desenvolvimento de sistemas orientado a dispositivos móveis e baseados na web*

> **Etapa 1 — Planejamento do projeto.** Este repositório guarda o planejamento da aplicação. O código será implementado na Etapa 2.

## Integrantes

| Integrante | Responsabilidade |
|---|---|
| Agatha Micaely Lima De Sousa | Planejar: definir requisitos, modelo e rotas |
| Carina Mendes Lledo | Preparar o banco: criar a tabela e definir as validações |
| Igor Sampaio Guedes Vieira | Implementar a API: desenvolver e testar as seis operações |
| Guilherme De Oliveira Ribeiro | Construir a interface: criar telas responsivas e integrar a API |
| Thayssa Braga Dos Santos | Validar a entrega: testar em celular e computador e revisar a documentação |

## Problema e contexto

Datas de provas, trabalhos e entregas podem chegar pelo ambiente virtual, por mensagens ou por anotações pessoais. Quando essas informações ficam espalhadas, o estudante precisa consultar vários lugares para saber o que vence primeiro e o que ainda está pendente.

- **Público-alvo:** estudantes que organizam as próprias atividades acadêmicas, incluindo alunos de cursos EAD.
- **Necessidade:** consultar prazos, prioridades e andamento das atividades em um único lugar.

## Objetivo da aplicação

Permitir que o estudante registre tarefas, consulte seus prazos, atualize o andamento e exclua registros em uma aplicação web responsiva, acessível pelo navegador do celular ou do computador.

**Entidade Tarefa:** ID, título, descrição, prazo, prioridade e status.
Escopo da Etapa 2: protótipo de uso individual com uma única entidade.

## Requisitos funcionais

| Código | Requisito | Descrição |
|---|---|---|
| RF01 | Cadastrar tarefa | Informar título, prazo, prioridade e, se desejar, descrição. O status inicial será *Pendente*. |
| RF02 | Listar tarefas | Visualizar título, prazo, prioridade e status de cada tarefa, em ordem de prazo. |
| RF03 | Consultar tarefa | Abrir um registro pelo ID e visualizar todos os seus campos. |
| RF04 | Editar tarefa | Alterar título, descrição, prazo e prioridade de um registro. |
| RF05 | Atualizar status | Selecionar *Pendente*, *Em andamento* ou *Concluída*. |
| RF06 | Excluir tarefa | Remover o registro selecionado após confirmação na interface. |

## Tecnologias

| Camada | Tecnologia | Finalidade |
|---|---|---|
| Interface web | HTML, CSS e JavaScript | Estruturar as telas, adaptar o layout a diferentes larguras e consumir a API com Fetch. |
| Servidor | PHP e PDO | Receber requisições HTTP, validar os dados e executar operações no banco via PDO. |
| Banco de dados | SQLite | Armazenar os registros em uma tabela de tarefas em um arquivo local ao servidor. |
| Controle de versão | Git | Registrar alterações no código em commits e manter o histórico do projeto. |

## Arquitetura

```
┌──────────────────────────────┐
│  NAVEGADOR                   │
│  Interface responsiva        │
│  HTML, CSS e JavaScript      │
│  Exibe a lista e formulários │
└──────────────┬───────────────┘
               │ HTTP / JSON
┌──────────────▼───────────────┐
│  SERVIDOR                    │
│  Serviço REST em PHP         │
│  Valida dados e executa      │
│  as operações solicitadas    │
└──────────────┬───────────────┘
               │ PDO / SQL
┌──────────────▼───────────────┐
│  PERSISTÊNCIA                │
│  Banco de dados SQLite       │
│  Armazena a tabela tarefas   │
└──────────────────────────────┘
```

A interface e a API serão servidas pela mesma aplicação web. O navegador envia a requisição à API. O PHP consulta ou altera o banco e responde ao navegador. A interface usa a resposta para atualizar a tela ou informar um erro.

## Serviço REST

| Método | Rota | Operação | Finalidade |
|---|---|---|---|
| POST | `/api/tarefas` | Cadastrar · RF01 | Criar uma tarefa |
| GET | `/api/tarefas` | Listar · RF02 | Consultar todas as tarefas |
| GET | `/api/tarefas/{id}` | Consultar · RF03 | Visualizar um registro |
| PUT | `/api/tarefas/{id}` | Editar · RF04 | Atualizar os dados editáveis |
| PATCH | `/api/tarefas/{id}/status` | Alterar status · RF05 | Atualizar apenas o status |
| DELETE | `/api/tarefas/{id}` | Excluir · RF06 | Remover uma tarefa |

`{id}` representa o identificador numérico da tarefa.

## Protótipo das telas

Wireframes das três telas principais, em versão celular e computador: [ver no Figma](https://www.figma.com/design/brQEmk8bJwZXu7BFxtGVHZ).

## Organização das atividades

O planejamento orientará a implementação e a validação da Etapa 2.

1. **Planejar:** definir requisitos, modelo e rotas.
2. **Preparar o banco:** criar a tabela e definir as validações.
3. **Implementar a API:** desenvolver e testar as seis operações.
4. **Construir a interface:** criar telas responsivas e integrar a API.
5. **Validar a entrega:** testar em celular e computador e revisar a documentação.

## Computação em nuvem

A hospedagem em nuvem permitiria demonstrar o protótipo por um endereço HTTPS.

- **Hospedagem:** um servidor em nuvem poderia hospedar as telas e a API PHP no mesmo endereço, com acesso por computador ou celular.
- **Persistência:** o arquivo SQLite ficaria em um volume persistente no servidor, fora da pasta pública, com cópias de segurança.
- **Demonstração:** a infraestrutura poderia ser usada para avaliação remota do protótipo. Nesta etapa, a proposta de hospedagem é conceitual.

## Estrutura do repositório

```
controle-tarefas-academicas/
├── public/      # telas da interface (HTML, CSS, JS) · Etapa 2
├── api/         # serviço REST em PHP · Etapa 2
├── database/    # script de criação da tabela · Etapa 2
└── docs/        # documentação
```
