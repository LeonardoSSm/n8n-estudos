# Primeiros Workflows

## 1. Webhook de teste

Objetivo: receber uma requisicao HTTP e devolver um JSON.

Fluxo:

1. `Webhook`
2. `Set`
3. `Respond to Webhook`

Teste com:

```bash
curl -X POST http://localhost:5678/webhook-test/seu-caminho \
  -H "Content-Type: application/json" \
  -d '{"nome":"Leonardo","origem":"curl"}'
```

## 2. Arquivo local

Objetivo: usar a pasta `local-files` do projeto como area de entrada e saida.

No host:

```bash
echo "produto,quantidade" > local-files/exemplo.csv
echo "ovo liquido,10" >> local-files/exemplo.csv
```

Dentro do N8N, essa pasta aparece como:

```text
/files
```

## 3. Agendamento

Objetivo: rodar uma tarefa automaticamente todo dia.

Fluxo:

1. `Schedule Trigger`
2. `HTTP Request`
3. `IF`
4. Acao final, como e-mail, arquivo ou webhook.

## 4. Consumo de API local

Se for consumir uma API que roda em outro container, coloque os containers na mesma network do Docker Compose ou use o nome do servico como host.

Se a API estiver rodando diretamente no host, em Linux normalmente use:

```text
host.docker.internal
```

Se esse host nao resolver, podemos ajustar o `docker-compose.yml` com `extra_hosts`.
