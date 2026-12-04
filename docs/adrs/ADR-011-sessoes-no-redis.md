# ADR-011: Sessões no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:**
  - depends on [ADR-009](ADR-009-migracao-para-aws.md)

## Contexto

Em 2021-08-10, com a segunda instância da aplicação atrás do balanceador (`contexto/slack/arquitetura.md`, linha 113; [ADR-009](ADR-009-migracao-para-aws.md)), além do problema dos anexos, tratado na [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md), Thiago Fonseca disse que isso explicava "outra reclamação de hoje: gente sendo deslogada do nada" (linha 117). Juliana Prado completou: "sessão também tá em arquivo, storage/framework/sessions. trocou de instância, perdeu a sessão" (linha 118).

## Opções consideradas

1. **Guardar a sessão no Redis.** Escolhida. Rafael Lima: "e no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" (linha 122); mais adiante: "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (linha 126).

As fontes não registram outras opções avaliadas; ver Needs Input.

## Decisão

A sessão deixa de ficar em arquivo e passa a usar o Redis, pela conexão que já existia, trocando o valor de SESSION_DRIVER para redis (Slack #arquitetura, 2021-08-10, linhas 122 e 126).

O que o código mostra:

- `4e96d46` (2021-08-17, "sessões no redis") troca `SESSION_DRIVER=file` por `SESSION_DRIVER=redis` no `.env.example` e o valor padrão do driver em `config/session.php` de `file` para `redis`. No mesmo commit, `CACHE_DRIVER` também passa de `file` para `redis`, no `.env.example` e em `config/cache.php`; a conversa de Slack não menciona o cache.

Em 2021-08-18, Thiago registrou "sessão no redis, duas instâncias de volta no balanceador" (linha 131).

## Consequências

### Positivas

- Com a sessão no Redis e os anexos fora do disco local, as duas instâncias voltaram ao balanceador em 2021-08-18, e o teste alternando a instância no upload e no download passou (Slack, linhas 131 e 132).
- O Redis gerenciado (ElastiCache) passou a servir à fila e às sessões, segundo o postmortem de 2022-04-12, seção "Contexto da infraestrutura" (`docs/postmortems/2022-04-12-deploy-travado.md`, linha 30).

### Negativas

- As fontes não registram consequências negativas desta decisão.

## Needs Input

- Foram consideradas alternativas à sessão no Redis (por exemplo, sessão no banco ou sticky session no balanceador), e por que o Redis foi escolhido sobre elas? A única razão registrada é que o Redis já existia no ElastiCache e a conexão já estava configurada (linhas 122 e 126); nenhuma fonte cita outras opções.
- Por que o cache (`CACHE_DRIVER`) foi movido para o Redis no mesmo commit `4e96d46`? A conversa de Slack trata só da sessão e nenhuma fonte registra o motivo da troca do cache.

## Evidências

- Critério da data: a Data é a do primeiro registro da decisão, o Slack de 2021-08-10 (linha 122, 11:06). O commit `4e96d46` é de 2021-08-17, posterior.
- Commit: `4e96d46` (2021-08-17).
- Slack #arquitetura: `contexto/slack/arquitetura.md`, linhas 113, 117, 118, 122, 126, 131 e 132.
- Postmortem: `docs/postmortems/2022-04-12-deploy-travado.md`, linha 30.
- Arquivos no repositório atual: `config/session.php`, `config/cache.php`, `.env.example`.
