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
| 014 | Tenant da API identificado pelo dono do token | Accepted | 2022-07-12 | [ADR-014-tenant-da-api-pelo-dono-do-token.md](ADR-014-tenant-da-api-pelo-dono-do-token.md) |
| 015 | WhatsApp como canal principal dos lembretes, com SMS de fallback | Accepted | 2023-09-12 | [ADR-015-whatsapp-com-fallback-para-sms.md](ADR-015-whatsapp-com-fallback-para-sms.md) |
| 016 | Remoção do canal de e-mail dos lembretes | Accepted | 2023-12-05 | [ADR-016-remocao-do-canal-de-email.md](ADR-016-remocao-do-canal-de-email.md) |

Por ano de decisão:

- **2019**: ADR-001, ADR-002, ADR-003, ADR-004
- **2020**: ADR-005, ADR-006
- **2021**: ADR-007, ADR-008, ADR-009, ADR-010, ADR-011
- **2022**: ADR-012, ADR-013, ADR-014
- **2023**: ADR-015, ADR-016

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
    ADR014["014 Tenant da API identificado pelo dono do token"]
    ADR015["015 WhatsApp como canal principal dos lembretes, com SMS de fallback"]
    ADR016["016 Remoção do canal de e-mail dos lembretes"]
    ADR005 -->|supersedes| ADR004
    ADR006 -->|depends on| ADR005
    ADR007 -->|depends on| ADR001
    ADR008 -->|relates to| ADR007
    ADR009 -->|supersedes| ADR003
    ADR010 -->|depends on| ADR009
    ADR011 -->|depends on| ADR009
    ADR013 -->|supersedes| ADR002
    ADR013 -->|depends on| ADR012
    ADR014 -->|amends| ADR013
    ADR014 -->|depends on| ADR008
    ADR015 -->|amends| ADR006
    ADR016 -->|amends| ADR006
```

A seta parte da ADR que declara a relação e aponta para a ADR alvo. Cada relação aparece uma vez, no sentido declarado (`superseded by` e `amended by` são os pares reversos e não geram aresta própria).

## Legenda

- **Accepted**: decisão vigente.
- **Superseded**: decisão substituída por outra ADR (ver `superseded by` nos metadados).
- **supersedes**: a ADR de origem substitui a de destino.
- **amends**: a ADR de origem altera parte da decisão de destino, que continua vigente.
- **depends on**: a decisão de origem pressupõe a de destino.
- **relates to**: relação de assunto, sem substituição nem dependência.
