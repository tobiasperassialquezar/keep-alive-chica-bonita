# keep-alive-chica-bonita

Workflow de manutenção que mantém o backend da **Chica Bonita**
(`https://chica-bonita-api.onrender.com`) acordado no plano gratuito do Render.

- Faz uma requisição a `/health` a cada **10 minutos** (via GitHub Actions cron).
- Rota leve, sem acesso ao banco.
- Repositório público de propósito: assim os minutos do GitHub Actions são gratuitos.

## Disparar manualmente
Aba **Actions** → **keep-alive** → **Run workflow**.

## Importante
O GitHub desativa workflows agendados após **60 dias sem atividade** no repositório.
Se isso acontecer, reative na aba **Actions** (ou faça qualquer commit).
