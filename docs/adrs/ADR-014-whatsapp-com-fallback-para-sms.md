# ADR-014: WhatsApp como canal principal dos lembretes, com SMS de fallback

- **Status:** Accepted
- **Data:** 2023-09-12
- **Relações:**
  - amends [ADR-006](ADR-006-canal-de-lembrete-abstrato-com-sms.md)

## Contexto

A [ADR-006](ADR-006-canal-de-lembrete-abstrato-com-sms.md) criou em 2020 a interface `CanalLembrete` e deixou o SMS pelo Twilio como canal único, configurado por variável de ambiente. Na mesma conversa, Helena Duarte pediu que o WhatsApp ficasse preparado e Rafael Lima respondeu que, quando viesse, "é só mais uma" implementação (`contexto/slack/arquitetura.md`, linhas 55 a 57).

Em 2023-09-12, Rafael Lima anunciou no Slack #geral que "a partir de hoje o WhatsApp é o canal principal dos lembretes em todas as clínicas" e que o SMS fica de fallback (`contexto/slack/geral.md`, linha 85). Os números do piloto, com 40 clínicas em julho e agosto, mostram faltas de 18% para 11% (linha 87).

## Opções consideradas

1. **Ficar só no SMS.** Descartada. Thiago Fonseca perguntou por que não ficar no SMS, "já que funcionava" (linha 93). Rafael Lima: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (linha 94).
2. **WhatsApp por um BSP (intermediário).** Descartada. Thiago perguntou por que a integração é direta na Cloud API da Meta e não por um BSP (linha 95). Juliana Prado: "olhamos dois BSPs. cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (linha 96).
3. **WhatsApp direto pela Cloud API da Meta, com SMS de fallback.** Escolhida. Rafael: "a Cloud API direta ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (linha 97).

## Decisão

O WhatsApp passa a ser o canal principal dos lembretes, pela Cloud API da Meta, e o SMS pelo Twilio permanece como fallback. Segundo Rafael, o WhatsApp só vai para o paciente com `aceita_whatsapp` marcado; "sem aceite, ou se a mensagem falhar, sai SMS como antes" (linha 86). Marcos Teixeira descreve a implementação como "mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms", com quase nenhuma mudança no job (linha 90). Beatriz Nogueira informa que o aceite fica no cadastro do paciente, no painel, e que no app entra na próxima versão (linha 92).

No código, em ordem de data:

- `174d1ba` (2023-09-05) adiciona o canal `app/Lembretes/Canais/WhatsAppCloud.php`, que envia um template pela Cloud API (graph.facebook.com), e a seção `whatsapp` em `config/lembretes.php`, com `LEMBRETES_WHATSAPP_DRIVER`, `WHATSAPP_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID` e `WHATSAPP_TEMPLATE`. Nesse commit a chave `canal` ainda tem o padrão sms.
- `e1dc55f` (2023-09-06) cria o campo `aceita_whatsapp` no paciente (migration, modelo, `app/Http/Controllers/PacienteController.php` e telas de `resources/views/pacientes`), com o aceite lido do formulário do cadastro.
- `16d93d2` (2023-09-12, 16:00) acrescenta `aceita(Paciente $paciente)` à interface `app/Lembretes/CanalLembrete.php`, cria `app/Lembretes/CanalComFallback.php` e `app/Lembretes/FabricaDeCanais.php`, e troca em `config/lembretes.php` a chave `canal` por `canais` com `['whatsapp', 'sms']`. `CanalComFallback` percorre os canais em ordem, pula os que não aceitam o paciente, registra um aviso no log quando um canal lança erro e tenta o seguinte; se nenhum envia, lança `app/Lembretes/FalhaNoEnvioDoLembrete.php`. O `WhatsAppCloud` aceita o paciente quando `aceita_whatsapp` está marcado e há telefone.
- Nesse mesmo `16d93d2`, `app/Providers/AppServiceProvider.php` deixa de importar `EmailCanal` e de criá-lo, e passa a pedir o canal a `app/Lembretes/FabricaDeCanais.php`, que só cria `whatsapp` e `sms` (outro nome lança `InvalidArgumentException`); com isso o e-mail deixa de ser canal de lembrete. A classe `app/Lembretes/Canais/EmailCanal.php` fica no repositório sem uso (`git grep EmailCanal 16d93d2` só acha a própria classe) até ser apagada em `5b4aca3` (2023-12-05).
- A interface `CanalLembrete`, criada pela ADR-006, é mantida; esta ADR a altera (novo método `aceita`) e substitui a escolha de um único canal por uma lista ordenada.

## Consequências

### Positivas

- As faltas caíram de 18% para 11% no piloto de 40 clínicas em julho e agosto (Rafael, linha 87).
- O job quase não mudou: o WhatsApp entrou como mais uma implementação de `CanalLembrete` (Marcos, linha 90), e Juliana comenta que "a interface de 2020 se pagou" (linha 91).
- A integração direta com a Cloud API é descrita como simples: um template aprovado e uma chamada HTTP por lembrete (Rafael, linha 97). A escolha evita o custo por mensagem dos BSPs e um intermediário a mais com dado de paciente (Juliana, linha 96).

### Negativas

- O WhatsApp só alcança o paciente com aceite registrado; sem aceite, o lembrete sai por SMS (Rafael, linha 86). No app, o aceite só entra na versão seguinte (Beatriz, linha 92).
- Cada mensagem exige um template aprovado no gerenciador da Meta (Rafael, linha 97) e credenciais da Cloud API nas variáveis de ambiente (`16d93d2`, `config/lembretes.php`).
- O SMS segue como fallback e, segundo Rafael, é "caro por mensagem" (linha 94).
- O e-mail deixa de ser canal de lembrete; a lista de canais é `['whatsapp', 'sms']` (`16d93d2`, `config/lembretes.php`).

## Needs Input

- O piloto de julho e agosto de 2023 (linha 87) é anterior ao primeiro commit do canal, `174d1ba` (2023-09-05). `git log --all -- app/Lembretes/Canais/WhatsAppCloud.php` só mostra `174d1ba` e `16d93d2`. Nenhuma fonte diz como o piloto foi executado nem com que código.
- As fontes não dizem por que o e-mail saiu da lista de canais nem se mantê-lo como terceiro canal foi considerado; o Slack #geral de 2023-09-12 (linhas 85 a 97) não cita o e-mail.

## Evidências

- Critério da data: a Data é a do anúncio no Slack, 2023-09-12 às 10:00 (linha 85), o primeiro registro de WhatsApp como canal principal com SMS de fallback. `174d1ba` (2023-09-05) e `e1dc55f` (2023-09-06) são anteriores, mas só adicionam o canal e o aceite, sem mudar o canal padrão, que segue sms. O commit `16d93d2`, que implementa a cadeia com fallback, é do mesmo dia do anúncio, às 16:00.
- Commits: `174d1ba` (2023-09-05), `e1dc55f` (2023-09-06), `16d93d2` (2023-09-12), `5b4aca3` (2023-12-05, só apaga a classe `EmailCanal`, já sem uso desde `16d93d2`).
- Comandos: `git show 16d93d2 -- app/Providers/AppServiceProvider.php` e `git grep EmailCanal 16d93d2`.
- Arquivo só no histórico: `app/Lembretes/Canais/EmailCanal.php` (criado em `850b301`, removido em `5b4aca3`).
- Slack #geral: `contexto/slack/geral.md`, linhas 85 a 97 (2023-09-12).
- Slack #arquitetura: `contexto/slack/arquitetura.md`, linhas 55 a 57 (2020-03-10).
- Arquivos no repositório atual: `app/Lembretes/CanalComFallback.php`, `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Lembretes/FalhaNoEnvioDoLembrete.php`, `app/Lembretes/CanalLembrete.php`, `config/lembretes.php`.
