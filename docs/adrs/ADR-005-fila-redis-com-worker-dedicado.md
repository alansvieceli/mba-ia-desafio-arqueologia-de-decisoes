# ADR-005: Fila Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Relações:**
  - supersedes [ADR-004](ADR-004-lembrete-por-email-sincrono.md)

## Contexto

Em 2020-02-11, a Clínica Movimento reclamou que pacientes receberam o lembrete duas ou três vezes. Marcos Teixeira achou a causa no log: o `lembretes:enviar` de 18h levou 14 minutos e, como o cron o chama a cada 10, a execução seguinte começou antes da anterior terminar e as duas pegaram os mesmos agendamentos (`contexto/slack/arquitetura.md`, linhas 12 a 16). O envio era síncrono, com uma conexão SMTP por e-mail, e o SMTP da VPS ficava lento à tarde (linha 16). Rafael Lima propôs `withoutOverlapping` como paliativo (linha 17); Juliana Prado respondeu que isso resolve a duplicação, não o tempo (linha 18). Rafael então decidiu "tirar o envio de dentro do comando", com o `withoutOverlapping` junto (linha 19), e Marcos sugeriu fila (linha 20). Rafael respondeu "provavelmente. amanhã a gente fecha" (linha 21).

## Opções consideradas

Marcos listou, em 2020-02-12, três drivers de fila: database, Redis e SQS (linha 23).

1. **Driver `database`.** Descartada. Marcos: é o mais fácil, só a tabela `jobs` e nada novo para subir (linha 24). Rafael: "o worker fica fazendo polling e lock na tabela jobs o tempo todo, isso pesaria no Postgres, que já fica apertado na VPS de tarde", além da dúvida sobre em qual schema a tabela ficaria (linhas 25 e 26).
2. **SQS.** Descartada. Juliana: "sqs seria legal mas a gente nem tá na aws"; Rafael: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (linhas 27 e 28).
3. **Redis, com o worker em um container separado.** Escolhida. Marcos propõe subir um container de Redis na VPS e rodar o worker num container separado (linha 29); Juliana concorda: "redis eu topo, é leve" (linha 30).

## Decisão

Rafael fecha em 2020-02-12: "redis + worker dedicado. o comando vira `lembretes:enfileirar`, só seleciona o que tem que sair e despacha um job por lembrete" (linha 31). O job é `EnviarLembreteAgendamento`, na fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá" (linha 32). Juliana pede uma trava para não despachar o mesmo lembrete duas vezes se o worker atrasar, e Marcos propõe "um lock no cache por agendamento" (linhas 34 e 35).

No código, em ordem de data:

- `e4cf1d5` (2020-02-12) adiciona ao `docker-compose.yml` os serviços `redis` e `worker` (`php artisan queue:work redis --queue=notificacoes,default --tries=5`), um arquivo de configuração do supervisor para o worker na VPS e `php artisan queue:restart` no `scripts/deploy.sh`.
- `2fb26b9` (2020-02-13) cria o job `app/Jobs/EnviarLembreteAgendamento.php`, com `onQueue('notificacoes')`, `$tries = 5` e `$timeout = 120`, e troca `QUEUE_CONNECTION` de `sync` para `redis` no `.env.example`.
- `d79772d` (2020-02-17) substitui `lembretes:enviar` por `lembretes:enfileirar` (`app/Console/Commands/EnfileirarLembretes.php`), que despacha um job por agendamento, e passa o agendamento no `app/Console/Kernel.php` a `->everyTenMinutes()->withoutOverlapping()`.
- `6252025` (2020-02-19) adiciona a migration da tabela de jobs que falharam.
- `8142e75` (2020-02-27) implementa a trava: `Cache::add("lembretes:enfileirado:{tenant}:{id}", true, now()->addHour())` antes de despachar o job.

Esta decisão substitui a [ADR-004](ADR-004-lembrete-por-email-sincrono.md).

## Consequências

### Positivas

- O comando de enfileirar passou a rodar em 3 segundos (Marcos, Slack, 2020-02-17, linha 43), contra os 14 minutos relatados em 2020-02-11 (linha 13).
- Marcos relata "nenhuma reclamação de duplicado desde ontem" em 2020-02-18 (linha 44).
- O worker roda no container `worker`, com supervisor reiniciando se cair (Marcos, 2020-02-17, linha 42).

### Negativas

- Passam a existir mais dois serviços para operar, `redis` e `worker` (`e4cf1d5`, `docker-compose.yml`), e o deploy passa a executar `php artisan queue:restart` (`e4cf1d5`, `scripts/deploy.sh`).
- A proteção contra duplicação pedida em 2020-02-12 (linha 34) só entrou no código em `8142e75`, de 2020-02-27, depois de a fila entrar no ar em 2020-02-17 (linha 42).

## Evidências

- Critério da data: a Data é a da decisão no Slack, em 2020-02-12 às 10:25 (linha 31). O commit `e4cf1d5` é do mesmo dia, às 15:20. A conversa de 2020-02-11 não decidiu: terminou em "amanhã a gente fecha" (linha 21).
- Commits: `e4cf1d5` (2020-02-12), `2fb26b9` (2020-02-13), `d79772d` (2020-02-17), `6252025` (2020-02-19), `8142e75` (2020-02-27).
- Slack #arquitetura: `contexto/slack/arquitetura.md`, linhas 12 a 35 (2020-02-11 e 2020-02-12) e 42 a 44 (2020-02-17 e 2020-02-18).
- Arquivos no repositório atual: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `docker-compose.yml`.
- Arquivos históricos, presentes nos commits indicados e removidos depois: `scripts/deploy.sh` e `scripts/supervisor/horalis-worker.conf` (`e4cf1d5`).
