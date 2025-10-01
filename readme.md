# Planner Case - Ambiente de Desenvolvimento com Docker

Este repositório contém a infraestrutura como código para o projeto **Planner Case**, utilizando Docker e Docker Compose para orquestrar um ambiente de desenvolvimento completo e consistente.

O ambiente é composto por três serviços principais:

-   `frontend`: A aplicação Next.js.
-   `backend`: A API Node.js com Fastify e Prisma.
-   `db`: O banco de dados PostgreSQL.

## Pré-requisitos

-   [Docker](https://www.docker.com/get-started)
-   [Docker Compose](https://docs.docker.com/compose/install/) (geralmente incluído na instalação do Docker Desktop).

## Como Executar o Ambiente

1.  **Clone o repositório** para a sua máquina local.

2.  **Inicie os contêineres:** Na raiz do projeto, execute o seguinte comando. Ele irá buildar as imagens (se ainda não existirem) e iniciar todos os serviços.

    ```bash
    docker-compose up --build
    ```

3.  **Acesse os serviços:**
    -   **Frontend:** [http://localhost:3000](http://localhost:3000)
    -   **Backend API:** [http://localhost:4000](http://localhost:4000)

## Gerenciamento do Banco de Dados

### Executando as Migrations

Na primeira vez que você iniciar o ambiente, o banco de dados estará vazio. É necessário executar as migrações do Prisma para criar as tabelas.

Com os contêineres em execução, abra um novo terminal e rode o comando:

```bash
docker-compose exec backend npx prisma migrate dev
```

Este comando executa o cliente do Prisma *dentro* do contêiner do `backend` para aplicar as migrações no banco de dados `db`.

### Visualizando o Banco de Dados

Para abrir o Prisma Studio e visualizar/gerenciar os dados diretamente, execute:

```bash
docker-compose exec backend npx prisma studio
```

O Prisma Studio estará disponível no endereço fornecido pelo terminal (geralmente [http://localhost:5555](http://localhost:5555)).

## Detalhes dos Serviços

-   **`frontend`**
    -   **Build:** `./frontend`
    -   **Porta:** `3000:3000`
    -   **Detalhes:** Roda a aplicação Next.js em modo de desenvolvimento com hot-reload.

-   **`backend`**
    -   **Build:** `./BackEnd`
    -   **Porta:** `4000:4000` (API) e `5555:5555` (Prisma Studio)
    -   **Detalhes:** Roda a API Node.js. Depende do serviço `db` para a conexão com o banco de dados.

-   **`db`**
    -   **Imagem:** `postgres:15`
    -   **Porta:** `5432:5432`
    -   **Detalhes:** O armazenamento dos dados é persistido através de um volume Docker chamado `pg_data`, garantindo que os dados não sejam perdidos ao parar os contêineres.

## Como Parar o Ambiente

Para parar todos os serviços, pressione `Ctrl + C` no terminal onde o `docker-compose up` está rodando, ou execute o seguinte comando em outro terminal na mesma pasta:

```bash
docker-compose down
```

Este comando irá parar e remover os contêineres, mas o volume `pg_data` com os dados do banco será preservado.
