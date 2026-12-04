# ADR-003: Hospedagem em uma VPS única

- **Status:** Superseded
- **Data:** 2019-04-02
- **Relações:**
  - superseded by [ADR-009](ADR-009-migracao-para-aws.md)

## Contexto

A ata do kickoff técnico (`contexto/atas/2019-04-02-kickoff-tecnico.md`) lista, entre os "outros pontos de stack", a hospedagem: "uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups" (linha 48). O prazo do MVP era de três meses, com uso em produção no começo de julho (linha 28). A ata não registra os motivos dessa escolha nem outras opções de hospedagem.

## Opções consideradas

1. **Uma VPS contratada pelo Rafael, com um único servidor.** Escolhida (ata, linha 48).

A ata não registra alternativas de hospedagem; ver Needs Input.

## Decisão

Hospedar o Horalis em uma VPS contratada pelo Rafael, que cuida do servidor e dos backups (ata, linha 48). `docs/ARQUITETURA.md` (linhas 63 a 65), de julho de 2019, descreve o resultado: produção roda numa única VPS, com nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor, e o deploy é feito com `scripts/deploy.sh`. O commit `48fa4b5` ("script de deploy na vps", 2019-06-25) adiciona esse script.

Esta decisão foi substituída pela [ADR-009](ADR-009-migracao-para-aws.md). No Slack #arquitetura, em 2021-06-07, Rafael registra que "a migração da VPS pra AWS terminou na sexta" e que a VPS desliga no dia 30 (`contexto/slack/arquitetura.md`, linha 105).

## Consequências

### Positivas

- O deploy é um único script, `scripts/deploy.sh` (`48fa4b5`): ele entra na VPS por `ssh`, coloca a aplicação em manutenção (`php artisan down`), faz `git pull`, `composer install`, `php artisan migrate --force` e `php artisan tenants:migrate`, e sobe a aplicação de novo.

### Negativas

- O Postgres divide a VPS com o restante da pilha: "o Postgres, que já fica apertado na VPS de tarde" (Rafael, Slack #arquitetura, 2020-02-12, `contexto/slack/arquitetura.md`, linha 25).
- O SMTP da VPS foi citado como lento: "o smtp da VPS fica lento de tarde" (Juliana, 2020-02-11, linha 16).
- O disco da VPS estava em 85% em 2020-05-06; Rafael respondeu que havia "dump velho" lá e que limparia no mesmo dia (linhas 68 a 70), e em 2020-05-11 informou "52% agora" (linha 71).
- O deploy coloca a aplicação em manutenção com `php artisan down` enquanto roda as migrations (`scripts/deploy.sh`, `48fa4b5`).

## Needs Input

- Quais alternativas de hospedagem foram avaliadas em 2019 e por que a VPS foi escolhida? A ata do kickoff só registra a VPS contratada pelo Rafael.

## Evidências

- Critério da data: a Data é a da ata do kickoff, de 2019-04-02, que registra a hospedagem (linha 48). Não há commit anterior a ela sobre hospedagem; o primeiro commit relacionado é `48fa4b5`, de 2019-06-25.
- Commits: `48fa4b5` (script de deploy na VPS, 2019-06-25).
- Ata do kickoff: `contexto/atas/2019-04-02-kickoff-tecnico.md`, linhas 28 e 48.
- Documento de arquitetura: `docs/ARQUITETURA.md`, linhas 63 a 65.
- Slack #arquitetura: `contexto/slack/arquitetura.md`, linhas 16, 25, 68 a 71 e 105.
- Arquivo histórico, presente no commit indicado e removido depois: `scripts/deploy.sh` (`48fa4b5`).
