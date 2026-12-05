# Índice das ADRs

Decisões de arquitetura do sistema de agendamento, reconstruídas a partir do histórico git e dos registros em `contexto/`. Status e data de cada ADR vêm dos metadados do próprio arquivo.

## Linha do tempo

| Nº | Título | Status | Data | Link |
| --- | --- | --- | --- | --- |
| 001 | Monólito Laravel com telas em Blade | Accepted | 2019-04-01 | [ADR-001-monolito-laravel-com-blade.md](ADR-001-monolito-laravel-com-blade.md) |
| 002 | Um schema por clínica no Postgres | Superseded | 2019-04-02 | [ADR-002-schema-por-clinica.md](ADR-002-schema-por-clinica.md) |
| 003 | Hospedagem em uma VPS única | Superseded | 2019-04-02 | [ADR-003-hospedagem-em-vps-unica.md](ADR-003-hospedagem-em-vps-unica.md) |
| 004 | Lembrete por e-mail enviado de forma síncrona pelo comando agendado | Superseded | 2019-06-03 | [ADR-004-lembrete-por-email-sincrono.md](ADR-004-lembrete-por-email-sincrono.md) |
| 005 | Fila Redis com worker dedicado para os lembretes | Accepted | 2020-02-12 | [ADR-005-fila-redis-com-worker-dedicado.md](ADR-005-fila-redis-com-worker-dedicado.md) |
| 006 | Canal de lembrete abstrato com SMS pelo Twilio | Accepted | 2020-03-10 | [ADR-006-canal-de-lembrete-abstrato-com-sms.md](ADR-006-canal-de-lembrete-abstrato-com-sms.md) |
| 007 | API REST versionada na URL | Accepted | 2021-02-17 | [ADR-007-api-rest-versionada-na-url.md](ADR-007-api-rest-versionada-na-url.md) |
| 008 | Autenticação da API com Laravel Sanctum | Accepted | 2021-02-17 | [ADR-008-autenticacao-da-api-com-sanctum.md](ADR-008-autenticacao-da-api-com-sanctum.md) |
| 009 | Migração da VPS para a AWS | Accepted | 2021-06-07 | [ADR-009-migracao-para-aws.md](ADR-009-migracao-para-aws.md) |
| 010 | Anexos no S3 com URL pré-assinada | Accepted | 2021-08-10 | [ADR-010-anexos-no-s3-com-url-pre-assinada.md](ADR-010-anexos-no-s3-com-url-pre-assinada.md) |
| 011 | Sessões no Redis | Accepted | 2021-08-10 | [ADR-011-sessoes-no-redis.md](ADR-011-sessoes-no-redis.md) |
| 012 | Criptografia de campos sensíveis | Accepted | 2022-05-04 | [ADR-012-criptografia-de-campos-sensiveis.md](ADR-012-criptografia-de-campos-sensiveis.md) |
| 013 | Schema único com tenant_id e escopo global na aplicação | Accepted | 2022-05-20 | [ADR-013-schema-unico-com-tenant-id.md](ADR-013-schema-unico-com-tenant-id.md) |
| 014 | WhatsApp como canal principal dos lembretes, com SMS de fallback | Accepted | 2023-09-12 | [ADR-014-whatsapp-com-fallback-para-sms.md](ADR-014-whatsapp-com-fallback-para-sms.md) |
| 015 | Remoção do canal de e-mail dos lembretes | Accepted | 2023-12-05 | [ADR-015-remocao-do-canal-de-email.md](ADR-015-remocao-do-canal-de-email.md) |

Por ano de decisão:

- **2019**: ADR-001, ADR-002, ADR-003, ADR-004
- **2020**: ADR-005, ADR-006
- **2021**: ADR-007, ADR-008, ADR-009, ADR-010, ADR-011
- **2022**: ADR-012, ADR-013
- **2023**: ADR-014, ADR-015

## Relações entre as ADRs

```mermaid
flowchart LR
    ADR001["001 Monólito Laravel com telas em Blade"]
    ADR002["002 Um schema por clínica no Postgres"]
    ADR003["003 Hospedagem em uma VPS única"]
    ADR004["004 Lembrete por e-mail enviado de forma síncrona pelo comando agendado"]
    ADR005["005 Fila Redis com worker dedicado para os lembretes"]
    ADR006["006 Canal de lembrete abstrato com SMS pelo Twilio"]
    ADR007["007 API REST versionada na URL"]
    ADR008["008 Autenticação da API com Laravel Sanctum"]
    ADR009["009 Migração da VPS para a AWS"]
    ADR010["010 Anexos no S3 com URL pré-assinada"]
    ADR011["011 Sessões no Redis"]
    ADR012["012 Criptografia de campos sensíveis"]
    ADR013["013 Schema único com tenant_id e escopo global na aplicação"]
    ADR014["014 WhatsApp como canal principal dos lembretes, com SMS de fallback"]
    ADR015["015 Remoção do canal de e-mail dos lembretes"]
    ADR005 -->|supersedes| ADR004
    ADR006 -->|depends on| ADR005
    ADR007 -->|depends on| ADR001
    ADR008 -->|relates to| ADR007
    ADR009 -->|supersedes| ADR003
    ADR010 -->|depends on| ADR009
    ADR011 -->|depends on| ADR009
    ADR013 -->|supersedes| ADR002
    ADR013 -->|depends on| ADR012
    ADR014 -->|amends| ADR006
    ADR015 -->|amends| ADR006
```

A seta parte da ADR que declara a relação e aponta para a ADR alvo. Cada relação aparece uma vez, no sentido declarado (`superseded by` e `amended by` são os pares reversos e não geram aresta própria).

## Legenda

- **Accepted**: decisão vigente.
- **Superseded**: decisão substituída por outra ADR (ver `superseded by` nos metadados).
- **supersedes**: a ADR de origem substitui a de destino.
- **amends**: a ADR de origem altera parte da decisão de destino, que continua vigente.
- **depends on**: a decisão de origem pressupõe a de destino.
- **relates to**: relação de assunto, sem substituição nem dependência.

## Candidatos avaliados que não viraram ADR

Cada linha traz a evidência verificada no repositório e o critério que falha entre os três: **estrutural** (afeta a forma do sistema), **evidente** (a decisão e o motivo estão registrados) e **estável** (permaneceu no HEAD). Os hashes foram conferidos com `git show`.

| Candidato | Evidência | Critério que falha | Justificativa |
| --- | --- | --- | --- |
| Evento `AgendamentoStatusAlterado` com listeners | `8aad4ed` (2022-10-04, cria o evento), `9c5c3ab` (2022-10-06, listener de log), `3f24942` (2023-11-14, listener da lista de espera); `app/Providers/EventServiceProvider.php:24-27` | evidente (e estrutural só em alcance local) | O mecanismo de eventos do Laravel é usado em um único ponto, o modelo `Agendamento`. Nenhum Slack, ata ou e-mail em `contexto/` cita o evento ou o motivo de usá-lo, então não há registro da decisão. |
| Sentry para erros | `2bc64ae` (2019-09-10, adiciona `sentry/sentry-laravel` e `config/sentry.php`); `docs/postmortems/2022-04-12-deploy-travado.md:31` e `:65` | estrutural | O commit tem só a mensagem "sentry". O postmortem lista a ferramenta e registra que detectou o problema (seção "O que funcionou"), sem apresentar alternativas nem discussão. É uma ferramenta de observabilidade plugada no `Handler`, sem efeito na forma do sistema. |
| POC de busca com Scout e Meilisearch | `a08461f` (2023-05-16), revertido por `c99efbb`, `307e564` e `a9de541` (2023-06-06); Slack `contexto/slack/geral.md:66-81` | estável | O combinado no Slack era testar por duas semanas; o POC ficou no código de 2023-05-16 a 2023-06-06 e foi revertido; o Slack (linha 77) cita o custo de mais um serviço para manter. Não existe no HEAD. |
| Pint no lugar do php-cs-fixer | `d179407` (2023-01-10); Slack `contexto/slack/geral.md:49` | estrutural | Troca de formatador de código, sem efeito na arquitetura do sistema em execução. |
| Upgrades de Laravel, PHP e Postgres | `40d1dc9` (2023-07-11, Laravel 10 e PHP 8.2), `c83bd4a` (2024-05-14, imagem `postgres:16-alpine`) | estrutural | Atualizam versões de tecnologias já adotadas (Laravel, PHP, PostgreSQL); a adoção do Laravel está na ADR-001 (que registra o motivo do Postgres como Needs Input) e a infraestrutura na ADR-009. |
| Ajuste de timeout, tries e backoff dos jobs | `83763e2` (2024-03-12); Slack `contexto/slack/arquitetura.md:162-166` | estrutural | Ajuste de parâmetros de `EnviarLembreteAgendamento` e do worker após um incidente com o provedor de SMS. A fila e o worker já estão na ADR-005. |
| Correção do fuso dos lembretes | `81c9949` (2022-11-08); Slack `contexto/slack/geral.md:25-37` | estrutural | Correção de bug: o "agora" passou a ser calculado em PHP no fuso de cada clínica. Não muda a arquitetura. |
| Feriados em configuração | `20ed8e7` (2019-10-16, `config/feriados.php`) | estrutural | Regra de negócio da agenda, sem efeito na forma do sistema. |
| Log diário e depois stderr | `abd9fdd` (2019-08-20, `LOG_CHANNEL=daily`), `69b2887` (2021-05-11, `LOG_CHANNEL=stderr` no mesmo commit que mexe em `TrustProxies`) | estrutural | Configuração operacional de `.env.example`, sem registro de motivo em `contexto/`. |
| "Próximos passos" de GraphQL e microsserviço | `docs/ARQUITETURA.md:69-70`, adicionado em `fd9a487` (2019-06-14) | evidente (e estável) | São intenções de um documento. Nenhum commit adiciona GraphQL (`git log --all -i -S graphql -- . ':!docs/adrs'` só retorna `fd9a487`; sem o filtro aparecem também os commits deste índice, que cita a palavra), e nenhuma fonte registra a decisão de adotá-los. |
| Tenant da API pelo dono do token | `827b1b7` (2022-06-28, cabeçalho X-Clinica), `9356b12` (2022-07-12, "fix(api)"); `contexto/atas/2022-05-20-reuniao-tenancy.md:52` | estrutural (já decidida na ADR-013) | A decisão estrutural (tenant do usuário logado ou do token, na API) é a da ADR-013 (ata, linha 52); `9356b12` corrige a implementação de `827b1b7` e alinha o código à ata, sem decisão nova; o episódio está registrado na ADR-013. |

### Caso de fronteira mantido como ADR

A remoção do canal de e-mail (`5b4aca3`, 2023-12-05) virou a ADR-015. Pelos três critérios: é estrutural (elimina uma das implementações de `CanalLembrete` previstas na ADR-006), é evidente como fato (o commit remove só `app/Lembretes/Canais/EmailCanal.php`, mas o motivo não está registrado e fica como Needs Input) e é estável (o arquivo está ausente do HEAD desde então). A diferença para o tenant pelo token: ali a decisão já estava tomada na ata (linha 52) e o commit de correção só a implementou; aqui nenhuma fonte anterior decide a saída do e-mail, então o commit é o primeiro registro da decisão.
