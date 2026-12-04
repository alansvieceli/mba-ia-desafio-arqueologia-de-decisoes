# ADR-004: Lembrete por e-mail enviado de forma síncrona pelo comando agendado

- **Status:** Superseded
- **Data:** 2019-06-03
- **Relações:**
  - superseded by [ADR-005](ADR-005-fila-redis-com-worker-dedicado.md)

## Contexto

O kickoff técnico (`contexto/atas/2019-04-02-kickoff-tecnico.md`) definiu, entre os "outros pontos de stack", o envio de e-mail pelo "SMTP do provedor da VPS por enquanto" (linha 49) e os lembretes como "comando agendado no cron (detalhes com a Juliana)" (linha 50). No Slack #arquitetura, em 2019-06-03, Juliana Prado informa: "lembrete por e-mail pronto. comando `lembretes:enviar` no cron a cada 10 min, pega quem tem atendimento nas próximas 24h e manda" (`contexto/slack/arquitetura.md`, linha 7). A ata não registra como o envio seria feito dentro do comando; a conversa de 2019-06-03 é o primeiro registro dessa escolha.

## Opções consideradas

1. **Enviar cada e-mail dentro do próprio comando agendado, de forma síncrona.** Escolhida. Rafael Lima: "por enquanto síncrono mesmo, são 3 clínicas" (Slack, 2019-06-03, linha 8).

Nenhuma outra opção aparece nas fontes; ver Needs Input.

## Decisão

O comando `lembretes:enviar`, agendado a cada 10 minutos, busca os agendamentos das próximas 24 horas e envia o e-mail na hora, um por vez, pelo SMTP configurado nas variáveis de ambiente. `docs/ARQUITETURA.md` (linhas 47 a 51) descreve o resultado: o comando é agendado em `app/Console/Kernel.php`, o cron do servidor chama `schedule:run` a cada minuto e o envio é "de forma síncrona". O commit `2187466` ("lembrete de consulta por email", 2019-06-04) adiciona o comando `app/Console/Commands/EnviarLembretes.php`, o agendamento `->everyTenMinutes()` em `app/Console/Kernel.php` e o envio com `Mail::to(...)->send(new LembreteConsulta(...))`.

Esta decisão foi substituída pela [ADR-005](ADR-005-fila-redis-com-worker-dedicado.md), que tirou o envio de dentro do comando.

## Consequências

### Positivas

- Juliana relata que, quando escreveu o comando, "eram 3 clínicas e rodava em 20 segundos" (Slack, 2020-02-11, linha 15).

### Negativas

- O tempo de execução cresceu com a base de clínicas: o comando de 18h do dia anterior levou 14 minutos, mais que o intervalo de 10 minutos do cron (Slack, 2020-02-11, linhas 13 e 14).
- Duas execuções passaram a rodar ao mesmo tempo e pegaram os mesmos agendamentos; a Clínica Movimento reclamou de pacientes que receberam o lembrete duas, "às vezes três" vezes (Slack, 2020-02-11, linhas 12, 14 e 16).
- O envio abre "uma conexão smtp por e-mail" e o SMTP da VPS "fica lento de tarde" (Juliana, 2020-02-11, linha 16).
- Proteger o agendamento com `withoutOverlapping` resolveria a duplicação, mas "a execução seguinte só pula e os lembretes atrasam" (Juliana, 2020-02-11, linha 18).

## Needs Input

- Quais alternativas ao envio síncrono foram consideradas em 2019 e por que ele foi escolhido? A ata e o Slack de 2019 só registram "síncrono mesmo, são 3 clínicas".

## Evidências

- Critério da data: a Data é a da conversa no Slack (2019-06-03), que registra a decisão de enviar de forma síncrona (linha 8). O commit `2187466` é do dia seguinte (2019-06-04). A ata do kickoff, de 2019-04-02, só registra o SMTP e o comando no cron, sem tratar do envio síncrono.
- Commits: `2187466` (lembrete de consulta por e-mail, 2019-06-04).
- Ata do kickoff: `contexto/atas/2019-04-02-kickoff-tecnico.md`, linhas 49 e 50.
- Slack #arquitetura: `contexto/slack/arquitetura.md`, linhas 7 e 8 (2019-06-03) e linhas 12 a 16 e 18 (2020-02-11).
- Documento de arquitetura: `docs/ARQUITETURA.md`, linhas 47 a 51.
- Arquivos históricos, presentes no commit indicado e removidos depois: `app/Console/Commands/EnviarLembretes.php` e o agendamento `lembretes:enviar` em `app/Console/Kernel.php` (`2187466`). O arquivo `scripts/crontab` não existe no commit `2187466`; foi adicionado depois em `48fa4b5` (2019-06-25) e removido em `cad4e26` (2021-06-08).
