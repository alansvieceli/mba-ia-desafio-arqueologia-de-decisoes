# ADR-006: Canal de lembrete abstrato com SMS pelo Twilio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relações:**
  - depends on [ADR-005](ADR-005-fila-redis-com-worker-dedicado.md)
  - amended by [ADR-015](ADR-015-whatsapp-com-fallback-para-sms.md)
  - amended by [ADR-016](ADR-016-remocao-do-canal-de-email.md)

## Contexto

Em 2020-03-10, Helena Duarte relatou no Slack #arquitetura que, depois de conversar com 6 clínicas, "todas falam a mesma coisa: paciente não lê e-mail", e que a Odonto Vila Mariana mediu faltas de 22% em fevereiro (`contexto/slack/arquitetura.md`, linhas 46 e 47). As clínicas pedem SMS e muitas pedem WhatsApp (linha 49). Os lembretes saíam por e-mail, pelo job `EnviarLembreteAgendamento` na fila definida na [ADR-005](ADR-005-fila-redis-com-worker-dedicado.md).

## Opções consideradas

1. **Continuar só com e-mail, melhorando texto e horário.** Descartada. Marcos Teixeira propôs mandar 24h antes e de novo 2h antes (linha 51). Helena: "o paciente não abre o e-mail, não é questão de horário" (linha 52). Rafael Lima: "ficar só no e-mail não resolve as faltas. vamos de SMS" (linha 53).
2. **SMS por provedor externo.** Escolhida. Rafael: "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro" (linha 54). Juliana Prado: "sms dá pra fazer rápido" (linha 50).
3. **WhatsApp.** Não adotada agora. Helena sabe que é "mais complicado" (linha 49) e Juliana diz que o WhatsApp oficial "hoje é bem burocrático" (linha 50). Helena pede: "um dia vai ter WhatsApp, deixa preparado" (linha 55).

## Decisão

Rafael decide em 2020-03-10 que o job não chama o Twilio direto: cria-se a interface `CanalLembrete` com `enviar($paciente, $mensagem)`, o e-mail "vira só uma implementação dela", o SMS é outra e o WhatsApp, quando vier, "é só mais uma" (linhas 56 e 57). Quanto a quem escolhe o canal, a resposta é "por enquanto simples: um canal pra todo mundo, configurado no .env" (linhas 58 e 59). Rafael faz a interface e Marcos liga o Twilio em cima (linhas 60 e 61).

No código, em ordem de data:

- `850b301` (2020-03-10) cria a interface `app/Lembretes/CanalLembrete.php` (métodos `nome()` e `enviar(Paciente $paciente, $mensagem)`) e a implementação `app/Lembretes/Canais/EmailCanal.php`, registrada em `app/Providers/AppServiceProvider.php`. O job `EnviarLembreteAgendamento` passa a receber o `CanalLembrete` e monta a mensagem de texto.
- `8aad430` (2020-03-12) adiciona o canal `app/Lembretes/Canais/SmsTwilio.php`, a dependência guzzlehttp/guzzle no composer.json e `config/lembretes.php`, com a chave `canal` lida de `LEMBRETES_CANAL` e as credenciais `TWILIO_SID`, `TWILIO_TOKEN` e `TWILIO_FROM`. O `AppServiceProvider` escolhe `SmsTwilio` quando o canal configurado é `sms` e `EmailCanal` nos demais casos.
- `ecca671` (2020-03-16) acrescenta as variáveis ao `.env.example` com `LEMBRETES_CANAL=sms` e muda o valor padrão de `canal` em `config/lembretes.php` de `email` para `sms`.

## Consequências

### Positivas

- O job deixa de depender do e-mail: um novo canal, como o WhatsApp, entra como mais uma implementação de `CanalLembrete` (Rafael, linhas 56 e 57). No código, `WhatsAppCloud` passou a implementar `CanalLembrete` em `174d1ba` e `16d93d2` troca o canal único da configuração por uma lista com WhatsApp e SMS.
- O SMS entrou em produção nas 3 clínicas parceiras em 2020-03-16, com o restante na semana seguinte "se não aparecer problema" (Marcos, linha 65).

### Negativas

- O canal é um só para todas as clínicas, definido no .env; a clínica não escolhe nas configurações (Rafael, linha 59, em resposta à pergunta de Juliana na linha 58).
- Cada SMS tem custo: "uns centavos", segundo Marcos (linhas 63 e 64).
- Passa a haver dependência de um provedor externo, com credenciais no .env de produção (Marcos, linha 62) e a biblioteca guzzlehttp/guzzle no composer.json (`8aad430`).

## Evidências

- Critério da data: a Data é a da decisão no Slack, em 2020-03-10, com a escolha do SMS às 10:15 (linha 53) e a interface `CanalLembrete` às 10:24 (linha 56). O commit `850b301` é do mesmo dia, às 10:40.
- Commits: `850b301` (2020-03-10), `8aad430` (2020-03-12), `ecca671` (2020-03-16).
- Slack #arquitetura: `contexto/slack/arquitetura.md`, linhas 46 a 61 (decisão, 2020-03-10) e 62 a 66 (2020-03-11 e 2020-03-16).
- Arquivos no repositório atual: `app/Lembretes/CanalLembrete.php`, `config/lembretes.php`.
- Arquivo histórico, presente nos commits indicados e removido depois: `app/Lembretes/Canais/EmailCanal.php` (`850b301`; removido em `5b4aca3`, 2023-12-05).
