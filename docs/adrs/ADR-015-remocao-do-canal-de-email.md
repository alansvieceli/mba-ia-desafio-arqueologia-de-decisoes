# ADR-015: Remoção do canal de e-mail dos lembretes

- **Status:** Accepted
- **Data:** 2023-12-05
- **Relações:**
  - amends [ADR-006](ADR-006-canal-de-lembrete-abstrato-com-sms.md)

## Contexto

O e-mail foi o primeiro canal dos lembretes ([ADR-004](ADR-004-lembrete-por-email-sincrono.md)). Em 2020-03-10, Helena Duarte relatou no Slack #arquitetura que as clínicas diziam que o "paciente não lê e-mail" (`contexto/slack/arquitetura.md`, linha 46), e a [ADR-006](ADR-006-canal-de-lembrete-abstrato-com-sms.md) deixou o e-mail como uma implementação de `CanalLembrete` ao lado do SMS. Esse relato é só contexto: nenhuma fonte o liga à remoção de 2023.

Em 2023-09-12, a [ADR-014](ADR-014-whatsapp-com-fallback-para-sms.md) trocou o canal único por uma lista ordenada, `['whatsapp', 'sms']`, em `config/lembretes.php`. Nesse commit (`16d93d2`), `app/Providers/AppServiceProvider.php` deixou de importar a classe de e-mail e a nova `app/Lembretes/FabricaDeCanais.php` só cria `whatsapp` e `sms`; qualquer outro nome lança `InvalidArgumentException`. A classe `app/Lembretes/Canais/EmailCanal.php` continuou no repositório, recebendo no mesmo commit o método `aceita`, mas, conforme `git grep EmailCanal 16d93d2`, nada mais a referenciava. A fonte de 2023-09-12 (Slack #geral, `contexto/slack/geral.md`, linhas 85 a 97) trata do WhatsApp e do SMS e não cita o e-mail; assim, nenhuma fonte anterior a `5b4aca3` registra a saída do e-mail.

## Opções consideradas

Nenhuma fonte registra alternativas. O que o histórico mostra é o estado antes e depois:

1. **Manter a classe de e-mail no código**, sem uso pela fábrica de canais, estado entre `16d93d2` (2023-09-12) e `5b4aca3` (2023-12-05).
2. **Remover a classe de e-mail.** Adotada em `5b4aca3`.

Se houve a opção de manter o e-mail como terceiro canal de fallback ou outra, nenhuma fonte diz; ver Needs Input.

## Decisão

O canal de e-mail dos lembretes é removido: `5b4aca3` (2023-12-05, mensagem do commit: "chore: remove canal de e-mail dos lembretes", sem corpo) apaga `app/Lembretes/Canais/EmailCanal.php`, a implementação de `CanalLembrete` que enviava o lembrete com `Mail::raw` para o e-mail do paciente. O commit altera só esse arquivo (31 linhas removidas).

Depois dele, os canais dos lembretes são os dois de `config/lembretes.php`, WhatsApp e SMS. A interface `app/Lembretes/CanalLembrete.php` permanece; esta ADR altera a [ADR-006](ADR-006-canal-de-lembrete-abstrato-com-sms.md), que previa o e-mail como uma das implementações.

## Consequências

### Positivas

- Nenhuma fonte registra benefícios da remoção. Fato do código: no estado anterior a `5b4aca3`, `EmailCanal` era o único ponto do diretório `app` que usava `Mail::`, e no repositório atual nenhum arquivo de `app` ou `tests` usa `Mail::`, conforme `git grep` nos dois estados.

### Negativas

- Nenhuma fonte registra consequências negativas. Fato do código: o lembrete deixa de ter qualquer implementação por e-mail; o paciente sem `aceita_whatsapp` marcado e sem telefone não é aceito por nenhum dos canais restantes (`app/Lembretes/Canais/SmsTwilio.php` aceita só com telefone). Se a fonte tratou esse caso, ela não foi encontrada.

## Needs Input

- Por que o canal de e-mail foi removido em 2023-12-05, quase três meses depois de `16d93d2` o ter tirado da fábrica de canais? A mensagem do commit só descreve o resultado e nenhuma ata, e-mail ou conversa do Slack trata do assunto. Esta ADR não afirma o motivo.
- Foi considerada alguma alternativa, como manter o e-mail como terceiro fallback depois do SMS? Não há registro.
- A remoção foi comunicada às clínicas ou aos pacientes que só tinham e-mail cadastrado? Não há registro.

## Evidências

- Critério da data: a Data é a do commit `5b4aca3` (2023-12-05 14:50 -0300), o único registro da remoção. Nenhuma ata, e-mail ou conversa do Slack posterior a 2023-09-12 trata dos lembretes; as mensagens do Slack #geral e #arquitetura de 2023-09-13 a 2024-02-07 foram lidas e nenhuma menciona o e-mail.
- Commits: `16d93d2` (2023-09-12), `5b4aca3` (2023-12-05).
- Slack #arquitetura: `contexto/slack/arquitetura.md`, linha 46 (2020-03-10, contexto).
- Slack #geral: `contexto/slack/geral.md`, linhas 85 a 97 (2023-09-12).
- Comando: `git show 16d93d2 -- app/Lembretes/Canais/EmailCanal.php` mostra o acréscimo de `aceita` à classe de e-mail.
- Arquivos no repositório atual: `config/lembretes.php`, `app/Lembretes/CanalLembrete.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Providers/AppServiceProvider.php`, `app/Lembretes/Canais/SmsTwilio.php`.
- Arquivo removido, só no histórico: `app/Lembretes/Canais/EmailCanal.php` (criado em `850b301`, removido em `5b4aca3`, conforme `git log --all -- <caminho>`).
