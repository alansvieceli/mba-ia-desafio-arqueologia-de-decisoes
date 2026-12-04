# ADR-009: Migração da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Relações:**
  - supersedes [ADR-003](ADR-003-hospedagem-em-vps-unica.md)

## Contexto

Desde o kickoff de 2019, o Horalis rodava em uma VPS única, descrita na [ADR-003](ADR-003-hospedagem-em-vps-unica.md). Em 2020-02-12, ao discutir a fila, Juliana disse que "a gente nem tá na aws" e Rafael respondeu: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (`contexto/slack/arquitetura.md`, linhas 27 e 28). Essa fala só mostra que a AWS não era usada na época; não diz por que a mudança aconteceu depois.

Em 2021-06-07, Rafael registrou no Slack #arquitetura: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30" (linha 105). O mesmo dia foi o primeiro de Thiago Fonseca, que passou a cuidar da infraestrutura (linha 103). As fontes não registram a data de início da migração, nem quem a decidiu, nem por quê.

## Opções consideradas

1. **Migrar para a AWS**, com Postgres no RDS, Redis no ElastiCache, a aplicação e o worker rodando lá. Escolhida (Slack, linha 105).

As fontes não registram outras opções avaliadas (outro provedor, uma VPS maior ou outras); ver Needs Input.

## Decisão

Mover a produção da VPS para a AWS: banco no RDS, Redis no ElastiCache, aplicação e worker rodando na AWS, com a VPS desligada no dia 30 (Slack #arquitetura, 2021-06-07, linha 105).

O que o código mostra da mudança:

- `69b2887` (2021-05-11, "configuração para rodar atrás do load balancer") define `$proxies = '*'` em `app/Http/Middleware/TrustProxies.php` e troca `LOG_CHANNEL` de `daily` para `stderr` no `.env.example`. O commit não cita a AWS.
- `cad4e26` (2021-06-08, "remove script de deploy da vps") remove `scripts/deploy.sh`, `scripts/supervisor/horalis-worker.conf` e `scripts/crontab`, além da seção "Deploy" do `README.md` (que apontava para `./scripts/deploy.sh` e exigia acesso SSH à VPS).
- `d93c79b` (2021-06-15, "scheduler em contêiner próprio") adiciona o serviço `scheduler` (`php artisan schedule:work`) ao `docker-compose.yml`. O commit não diz que o motivo é a migração.

O ambiente resultante é descrito no postmortem de 2022-04-12, seção "Contexto da infraestrutura": Postgres gerenciado na AWS (RDS), duas instâncias da aplicação atrás de um balanceador, um contêiner de worker, Redis gerenciado (ElastiCache) para fila e sessões (`docs/postmortems/2022-04-12-deploy-travado.md`, linhas 25 a 32). A segunda instância atrás do balanceador foi ao ar em 2021-08-09, segundo Thiago (Slack, 2021-08-10, linha 113).

## Consequências

### Positivas

- A aplicação passou a rodar em duas instâncias atrás de um balanceador: Thiago subiu "a segunda instância da aplicação atrás do balanceador" em 2021-08-09 (Slack, linha 113) e o postmortem de 2022 descreve duas instâncias (linha 28).
- O Redis passou a ser gerenciado (ElastiCache) e o Postgres também (RDS), segundo o postmortem (linhas 27 e 30).

### Negativas

- Atualizações do RDS passam por janela de indisponibilidade: em 2024-02-07, Thiago agendou uma "atualização do RDS" para quinta às 22h, "uns 10 min de indisponibilidade" (Slack, linha 159).
- O deploy deixou de ser o script único da VPS (`cad4e26` removeu `scripts/deploy.sh`). O postmortem descreve que o deploy passou a ser feito "pela pipeline", que atualiza o código nas duas instâncias, roda `php artisan tenants:migrate` e reinicia o worker (linha 32).

## Needs Input

- Por que a produção saiu da VPS para a AWS? Nenhuma fonte registra o motivo; a fala de 2020-02-12 só menciona que a equipe ainda não estava na AWS.
- Quais alternativas (outro provedor, uma VPS maior, outras) foram avaliadas, e por que a AWS foi escolhida? Nenhuma fonte registra.

## Evidências

- Critério da data: a Data é a do primeiro registro textual da decisão que cita a AWS, o Slack de 2021-06-07 (linha 105). O commit `69b2887` (2021-05-11) é anterior, mas trata de rodar atrás de um load balancer e não cita a AWS; `cad4e26` é de 2021-06-08, um dia depois do Slack.
- Commits: `69b2887` (2021-05-11), `cad4e26` (2021-06-08), `d93c79b` (2021-06-15).
- Slack #arquitetura: `contexto/slack/arquitetura.md`, linhas 27, 28, 103, 105, 113 e 159.
- Postmortem: `docs/postmortems/2022-04-12-deploy-travado.md`, linhas 25 a 32.
- Arquivos no repositório atual: `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml`.
- Arquivos históricos, presentes no commit anterior a `cad4e26` e removidos nele: `scripts/deploy.sh`, `scripts/supervisor/horalis-worker.conf`, `scripts/crontab`.
