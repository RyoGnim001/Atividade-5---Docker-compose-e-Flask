# Docker Compose Quickstart — Flask e Redis

Projeto desenvolvido como atividade acadêmica, seguindo o tutorial oficial [Docker Compose Quickstart](https://docs.docker.com/compose/gettingstarted/), até o Step 3.

## Tecnologias utilizadas

- Python 3.12
- Flask
- Redis
- Docker
- Docker Compose

## Estrutura do projeto

```text
compose-demo/
├── app.py
├── compose.yaml
├── Dockerfile
├── requirements.txt
├── .dockerignore
├── .gitignore
└── .env
```

## Como executar o projeto

### 1. Pré-requisitos

É necessário ter instalado:

- Docker
- Docker Compose

### 2. Clonar o repositório

```bash
git clone https://github.com/RyoGnim001/Atividade-5---Docker-compose-e-Flask.git
```

Entre na pasta do projeto:

```bash
cd Atividade-5---Docker-compose-e-Flask
```

### 3. Configurar as variáveis de ambiente

Crie o arquivo `.env` na raiz do projeto:

```env
APP_PORT=8000
REDIS_HOST=redis
REDIS_PORT=6379
```

### 4. Iniciar os serviços

Execute:

```bash
docker compose up --build
```

O Docker Compose irá construir a imagem da aplicação Flask e iniciar os serviços `web` e `redis`.

### 5. Acessar a aplicação

Abra o navegador no endereço:

http://localhost:8000

A mensagem esperada é:

```text
Hello from Docker! I have been seen 1 time(s).
```

Atualize a página para incrementar o contador de acessos.

### 6. Verificar os contêineres

Em outro terminal, execute:

```bash
docker compose ps
```

O Redis deverá apresentar o estado `healthy`, indicando que passou na verificação de saúde.

### 7. Encerrar os serviços

Para parar e remover os contêineres e a rede do projeto:

```bash
docker compose down
```

## Funcionalidades implementadas

- Aplicação web utilizando Flask.
- Contador de acessos armazenado no Redis.
- Inicialização dos serviços com Docker Compose.
- Verificação de saúde do Redis utilizando `healthcheck`.
- Dependência de inicialização com `depends_on` e `condition: service_healthy`.

## Referência

[Docker Compose Quickstart — Documentação oficial](https://docs.docker.com/compose/gettingstarted/)

---

**Atividade acadêmica — Docker Compose Quickstart (Steps 1, 2 e 3).**
