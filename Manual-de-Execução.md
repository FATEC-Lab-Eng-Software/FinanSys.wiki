# Manual de execução do FinanSys

Este manual descreve como preparar, iniciar, validar e desligar o ambiente local do FinanSys. Os comandos devem ser executados a partir da raiz do repositório.

## 1. Pré-requisitos

- Docker Desktop (com Docker Compose v2) em execução.
- Node.js compatível com pnpm 11.9.
- pnpm 11.9 ou versão compatível.
- Python 3.11 ou superior apenas se o backend for executado fora do Docker.
- Portas livres: `3000` (web), `8000` (API), `8080` (gateway), `8025` (Mailpit), `3001` (Studio) e `5432` (PostgreSQL).

Confirme as ferramentas:

```powershell
docker --version
docker compose version
node --version
pnpm --version
```

## 2. Configuração do `.env` e do Supabase local

Crie o arquivo de ambiente na raiz, sem versioná-lo:

```powershell
Copy-Item .env.example .env
```

Preencha pelo menos `POSTGRES_PASSWORD` e `JWT_SECRET`. Use um `JWT_SECRET` local com no mínimo 32 caracteres. O valor de `POSTGRES_PASSWORD` deve ser mantido consistente enquanto o volume do banco for reutilizado.

Gere as chaves locais do Supabase depois de configurar o segredo JWT:

```powershell
pnpm install
pnpm supabase:keys
```

Esse comando grava `ANON_KEY` e `SUPABASE_SERVICE_ROLE_KEY` no `.env` e não imprime os valores no terminal. Para usar outro arquivo:

```powershell
pnpm supabase:keys -- --env-file caminho/para/.env
```

O gerador preserva chaves já existentes. Se for necessário recriá-las, altere primeiro o `JWT_SECRET` e execute:

```powershell
pnpm supabase:keys -- --force
```

Não publique `.env`, `ANON_KEY` ou `SUPABASE_SERVICE_ROLE_KEY`. A chave de serviço possui privilégios administrativos.

## 3. Instalação das dependências

Na raiz do monorepo:

```powershell
pnpm install
```

O frontend instala suas dependências durante o build da imagem. Para executar o backend diretamente no host, instale também:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r apps/server/requirements.txt
```

## 4. Inicialização com Docker Compose

Para iniciar a aplicação e os serviços auxiliares em segundo plano:

```powershell
docker compose up -d --build
```

Acompanhe a inicialização:

```powershell
docker compose ps
docker compose logs -f server
```

Acesse:

- Aplicação web: <http://localhost:3000>
- API e documentação OpenAPI: <http://localhost:8000/docs>
- Studio: <http://localhost:3001>
- Mailpit: <http://localhost:8025>
- Gateway local: <http://localhost:8080>

Para iniciar somente partes da stack, use os scripts existentes:

```powershell
pnpm dev          # web e server em segundo plano
pnpm dev:web      # web em primeiro plano
pnpm dev:server   # server em primeiro plano
```

## 5. Migrations e dados iniciais

Com a stack em execução, aplique todas as migrations do Alembic dentro do container do backend:

```powershell
docker compose exec server alembic upgrade head
```

As migrations versionadas estão em `apps/server/alembic/versions/`. Para conferir a revisão atual:

```powershell
docker compose exec server alembic current
```

O seed sincroniza usuários do Auth com as tabelas da aplicação e cria/atualiza estas contas de desenvolvimento:

| Perfil | E-mail | Senha |
| --- | --- | --- |
| admin | `admin@finansys.com` | `123456789` |
| client | `pedro@gmail.com` | `123456789` |
| client | `maria@gmail.com` | `123456789` |

Execute-o somente em ambiente local:

```powershell
docker compose exec server python -m src.seeds.run
```

O seed exige `SUPABASE_URL` e `SUPABASE_SERVICE_ROLE_KEY`; no Compose local o backend usa o gateway interno. Não reutilize essas credenciais nem essa senha em ambiente compartilhado.

## 6. Testes e qualidade

Lint do frontend:

```powershell
pnpm --dir apps/web lint
```

Testes do backend:

```powershell
pnpm --dir apps/server test
```

Testes E2E do frontend (o Playwright inicia um servidor temporário na porta `3100`):

```powershell
pnpm --dir apps/web test
```

Para testar o backend dentro do container, quando a imagem já estiver em execução:

```powershell
docker compose exec server python -m pytest -q --override-ini="python_files=*.test.py" --import-mode=importlib
```

## 7. Troubleshooting

### Containers não iniciam ou ficam `unhealthy`

Verifique o estado e os logs dos serviços envolvidos:

```powershell
docker compose ps
docker compose logs supabase-db supabase-auth supabase-kong server
```

Confirme que o Docker Desktop está ativo e que as portas listadas nos pré-requisitos estão livres.

### Erro de autenticação ou chaves ausentes

Confirme que `.env` existe na raiz, que `JWT_SECRET` tem pelo menos 32 caracteres e que `ANON_KEY` e `SUPABASE_SERVICE_ROLE_KEY` foram geradas. Depois recrie os serviços:

```powershell
docker compose up -d --build
```

### Banco não conecta ou migrations falham

Aguarde o healthcheck do PostgreSQL e tente novamente:

```powershell
docker compose ps supabase-db
docker compose exec server alembic upgrade head
```

Se o problema for senha incompatível com um volume criado anteriormente, preserve os dados e corrija o `.env` para usar a senha original. Remover volumes apaga o banco local e só deve ser feito quando os dados puderem ser descartados:

```powershell
docker compose down -v
docker compose up -d --build
```

### Seed não conecta ao Auth

Confira se o gateway e o Auth estão em execução e se as chaves do `.env` não estão vazias:

```powershell
docker compose ps supabase-auth supabase-kong
docker compose logs supabase-auth supabase-kong
```

### Frontend não alcança a API

Por padrão, o frontend usa `http://localhost:8000`. Verifique se o serviço `server` está ativo e abra <http://localhost:8000/docs> antes de testar novamente.

## 8. Desligamento e limpeza

Para parar os containers mantendo os volumes e os dados locais:

```powershell
docker compose stop
```

Para parar e remover os containers e a rede da aplicação, mantendo os volumes:

```powershell
docker compose down
```

Para remover também os volumes do PostgreSQL e do Storage, apagando os dados locais:

```powershell
docker compose down -v
```

Use `down -v` apenas quando a perda dos dados locais for intencional.
