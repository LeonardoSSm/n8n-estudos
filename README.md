# N8N Estudos

Ambiente local para estudar automacoes com N8N usando Docker Compose, Postgres e persistencia em volumes Docker.

## Requisitos

- Docker
- Docker Compose

## Subir o ambiente

```bash
cd /var/www/n8n-estudos
docker compose up -d
```

Depois acesse:

```text
http://localhost:5678
```

No primeiro acesso, o N8N vai pedir a criacao do usuario dono da instancia.

## Parar o ambiente

```bash
docker compose down
```

## Ver logs

```bash
docker compose logs -f n8n
```

## Estrutura

```text
.
├── docker-compose.yml
├── .env.example
├── docs/
├── local-files/
└── workflows/
```

- `workflows/`: guarde exports JSON dos workflows criados no N8N.
- `local-files/`: pasta montada no container em `/files`, util para automacoes que leem ou geram arquivos.
- `docs/`: anotacoes de estudo e ideias de automacoes.

## Variaveis importantes

Antes de usar com dados reais, ajuste o arquivo `.env`:

- `POSTGRES_PASSWORD`: senha do banco.
- `N8N_ENCRYPTION_KEY`: chave usada para criptografar credenciais salvas no N8N.
- `WEBHOOK_URL`: URL publica quando for expor webhooks.
- `N8N_SECURE_COOKIE`: use `true` quando estiver com HTTPS.

Para gerar uma chave:

```bash
openssl rand -hex 32
```

## Primeiras automacoes sugeridas

1. Webhook de teste recebendo dados e retornando JSON.
2. Leitura de arquivo em `/files` e envio para outro sistema.
3. Agendamento diario com envio de e-mail ou mensagem.
4. Integracao com uma API local em `/var/www`.

Veja [docs/primeiros-workflows.md](docs/primeiros-workflows.md).
