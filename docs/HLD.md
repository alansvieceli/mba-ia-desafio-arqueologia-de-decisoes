# HLD: Horalis no HEAD

Retrato do sistema como ele está no HEAD do repositório, conferido no código. Cada afirmação cita o arquivo (e a linha, quando útil) ou uma ADR vigente em [docs/adrs](adrs/README.md). O que não pôde ser conferido no código aparece marcado como **Inferência**, com a evidência em que se apoia, ou como **Não registrado**.

**Escopo deste arquivo.** Ele está sendo entregue em duas partes. Esta parte traz as cinco primeiras seções: Objetivo técnico, Arquitetura geral, Componentes, Fluxo de requisição e Modelo de dados. As outras cinco (Interfaces públicas, Escalabilidade, Segurança, Observabilidade e Riscos) serão acrescentadas a este mesmo arquivo na parte seguinte. Até lá, o que esta parte afirma sobre esses assuntos se limita ao que é necessário para entender o fluxo.

## Objetivo técnico

O Horalis é um sistema de agendamento para clínicas. Cada clínica é um tenant: a recepção e os profissionais usam o painel web, e os pacientes usam uma API para consultar horários e marcar ou cancelar consultas. O sistema envia lembretes dos agendamentos para reduzir faltas.

- Escala informada: "chegamos a 900 clínicas ativas" (`contexto/slack/geral.md`, linha 125, 2025-02-03).
- Por que os lembretes importam: as faltas medidas numa clínica subiram a 22% em fevereiro de 2020 (`contexto/slack/arquitetura.md`, linha 47), e no piloto do WhatsApp caíram de 18% para 11% (`contexto/slack/geral.md`, linha 87).
- O isolamento entre clínicas é requisito central: a decisão atual está na [ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md) e na [ADR-014](adrs/ADR-014-tenant-da-api-pelo-dono-do-token.md).

## Arquitetura geral

É um monólito Laravel com telas em Blade e uma API REST no mesmo código ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md), [ADR-007](adrs/ADR-007-api-rest-versionada-na-url.md)).

- Versões: Laravel `^10.10` (`composer.json`, linha 9), instalado em v10.50.3 (`composer.lock`); PHP `^8.2` (`composer.json`, linha 7), imagem `php:8.2.34-fpm-bookworm` (`docker/Dockerfile`, linha 3).
- Dependências de integração: `laravel/sanctum` (tokens da API), `predis/predis` (Redis), `league/flysystem-aws-s3-v3` (S3), `sentry/sentry-laravel` (erros) (`composer.json`, linhas 10 a 14).
- Painel: rotas em `routes/web.php`, views Blade em `resources/views`, sem front-end separado.
- API: rotas em `routes/api.php`, prefixo `/api` (`app/Providers/RouteServiceProvider.php`, linha 33) e `v1` (`routes/api.php`, linha 8).
- Processos além do web: um worker de fila e um scheduler, ambos executando o mesmo código com comandos diferentes (`docker-compose.yml`, linhas 40 a 46). A fila é Redis com worker dedicado ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado.md)).
- Banco: Postgres, conexão `pgsql` com `search_path` fixo em `public` (`config/database.php`, linhas 18 e 77). Sessão, cache e fila usam Redis por padrão (`config/session.php`, linha 21; `config/cache.php`, linha 18; `config/queue.php`, linha 16; [ADR-011](adrs/ADR-011-sessoes-no-redis.md)).
- Anexos ficam no S3, fixo no disco `s3` (`app/Anexos/ArmazenamentoAnexos.php`, linha 14; [ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)).
- Produção roda na AWS ([ADR-009](adrs/ADR-009-migracao-para-aws.md)).

### Desenvolvimento e produção

O `docker-compose.yml` descreve o ambiente de desenvolvimento, com sete serviços. A produção não está descrita no repositório; a coluna da direita vem do postmortem de 2022-04-12, seção "Contexto da infraestrutura" (`docs/postmortems/2022-04-12-deploy-travado.md`, linhas 25 a 32), do Slack e da ADR-009, e cada linha diz de onde vem.

| Serviço do compose | Papel no desenvolvimento | Equivalente em produção | Fonte do equivalente |
| --- | --- | --- | --- |
| `nginx` | nginx 1.27.5, porta 8080, repassa PHP por FastCGI para `app:9000` (`docker-compose.yml`, linhas 11 a 19; `docker/nginx/default.conf`, linha 21) | Balanceador de carga na frente das instâncias da aplicação. O tipo do balanceador não está registrado; a configuração de proxies confiáveis cita o cabeçalho do ELB da AWS (`app/Http/Middleware/TrustProxies.php`, linha 27) | Postmortem, linha 28; Slack, 2021-08-10, linha 113 |
| `app` | PHP-FPM 8.2 com o Laravel; na subida roda `migrate` e `db:seed` (`docker/entrypoint.sh`, linhas 4 a 13) | Duas instâncias da aplicação atrás do balanceador | Postmortem, linha 28 |
| `worker` | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` (`docker-compose.yml`, linha 42) | Um contêiner de worker | Postmortem, linha 29 |
| `scheduler` | `php artisan schedule:work` (`docker-compose.yml`, linha 46) | **Inferência:** um contêiner de scheduler próprio | Ver nota abaixo |
| `postgres` | Postgres 16.15 (`docker-compose.yml`, linha 49) | Postgres gerenciado, RDS, instância única | Postmortem, linha 27; ADR-009 |
| `redis` | Redis 7.2.16 (`docker-compose.yml`, linha 64) | Redis gerenciado, ElastiCache, para fila e sessões | Postmortem, linha 30 |
| `s3` | `adobe/s3mock` 4.7.0 com o bucket `horalis-anexos`, porta 9090 (`docker-compose.yml`, linhas 72 a 77) | Bucket S3 com bloqueio de acesso público; o bucket e a role da aplicação estavam prontos em produção em 2021-08-12 | Slack, 2021-08-10, linha 123; 2021-08-12, linha 127 |

- Nas versões, só as do compose e do Dockerfile foram conferidas. As versões de produção do Postgres, do Redis e do PHP não estão registradas.
- Sentry também é parte da produção descrita pelo postmortem (linha 31); o código que o aciona está em `app/Exceptions/Handler.php`, linha 28.
- **Inferência sobre o scheduler.** Nenhuma fonte descreve o scheduler em produção. Dois fatos conferidos no histórico sustentam a leitura de que ele roda como contêiner próprio: o commit `cad4e26` remove `scripts/crontab` junto com o deploy anterior, e o commit `d93c79b` ("scheduler em contêiner próprio", 2021-06-15) adiciona o serviço `scheduler` ao compose uma semana depois (ADR-009, linhas 27 e 28). O postmortem de 2022 lista só um contêiner de worker e não cita o scheduler, então a leitura continua sendo inferência.
- **Inferência sobre o nginx.** O contêiner `app` fala FastCGI (`docker/Dockerfile`, linha 26: `CMD ["php-fpm"]`), e um balanceador HTTP não fala FastCGI; é de se esperar algum servidor web por instância. As fontes não registram qual.
- **Não registrado:** como o deploy de produção é feito hoje. O repositório não tem pipeline nem script de deploy.

## Componentes

| Componente | Onde está | O que faz | ADR vigente |
| --- | --- | --- | --- |
| Tenancy | `app/Tenancy/TenantContext.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/BelongsToTenant.php`, `app/Http/Middleware/IdentificarTenant.php` | `TenantContext` guarda a clínica da requisição (singleton, `app/Providers/AppServiceProvider.php`, linha 17). `BelongsToTenant` aplica `TenantScope` e preenche `tenant_id` ao criar. O middleware `tenant` define o contexto a partir do `tenant_id` do usuário autenticado. | [ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md), [ADR-014](adrs/ADR-014-tenant-da-api-pelo-dono-do-token.md) |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/`, `config/lembretes.php` | Comando agendado enfileira, job envia por um canal abstrato (`CanalLembrete`). `CanalComFallback` tenta WhatsApp e, se falhar, SMS. | [ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado.md), [ADR-006](adrs/ADR-006-canal-de-lembrete-abstrato-com-sms.md), [ADR-015](adrs/ADR-015-whatsapp-com-fallback-para-sms.md), [ADR-016](adrs/ADR-016-remocao-do-canal-de-email.md) |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php` | Grava o arquivo no S3 em `tenants/{tenant}/agendamentos/{agendamento}/{uuid}.{ext}` e abre o download por redirecionamento para uma URL temporária de 10 minutos. | [ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md) |
| Criptografia | `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php` | Casts `encrypted` em `cpf` e `notas_clinicas`; `cpf_hash` (HMAC) para busca por CPF; comando para cifrar dados gravados antes. | [ADR-012](adrs/ADR-012-criptografia-de-campos-sensiveis.md) |
| Autenticação | `routes/web.php`, `routes/api.php`, `app/Http/Controllers/Auth/LoginController.php`, `app/Http/Controllers/Api/V1/AuthController.php` | Painel: login por sessão (guard `web`, modelo `User`). API: token Sanctum emitido para o `Paciente`. | [ADR-008](adrs/ADR-008-autenticacao-da-api-com-sanctum.md), [ADR-011](adrs/ADR-011-sessoes-no-redis.md) |
| Agenda e disponibilidade | `app/Agenda/Disponibilidade.php`, `config/feriados.php`, `app/Models/Bloqueio.php` | Calcula horários livres, detecta conflito de horário (`conflita`, linha 61) e dias bloqueados por feriado ou bloqueio (`diaBloqueado`, linha 72). | Sem ADR |
| Eventos de status | `app/Models/Agendamento.php`, `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` | `alterarStatus` salva e dispara `AgendamentoStatusAlterado` (linhas 75 a 87). Dois listeners (`app/Providers/EventServiceProvider.php`, linhas 24 a 27): `RegistrarMudancaDeStatus` grava log; `AvisarListaEspera` marca `avisado_em` e grava log quando um agendamento é cancelado. | Sem ADR: o candidato foi avaliado e não virou ADR (seção "Candidatos avaliados que não viraram ADR" em [adrs/README.md](adrs/README.md)) |
| Relatório de faltas | `app/Console/Commands/RelatorioFaltas.php` | Comando `relatorios:faltas` com a taxa de faltas por profissional no mês, para uma clínica informada pelo slug. | Sem ADR |

- Nove modelos usam `BelongsToTenant`: `Agendamento`, `Anexo`, `Bloqueio`, `Disponibilidade`, `ListaEspera`, `Paciente`, `Profissional`, `Servico` e `User`. `Tenant` não usa.
- O escopo só filtra quando há um tenant ativo no contexto (`app/Tenancy/TenantScope.php`, linha 15). Sem contexto, a consulta não recebe filtro. Esse fato é consequência direta do código; a análise de seus efeitos fica para a parte seguinte deste documento.
- O envio real só acontece com o driver do canal diferente de `log`. O padrão de `LEMBRETES_WHATSAPP_DRIVER` e de `LEMBRETES_SMS_DRIVER` é `log` (`config/lembretes.php`, linhas 10 e 18), e a fábrica embrulha o canal em `LogCanal` nesse caso (`app/Lembretes/FabricaDeCanais.php`, linhas 29 a 31).
- O e-mail não é canal de lembrete ([ADR-016](adrs/ADR-016-remocao-do-canal-de-email.md)); a lista de canais é `['whatsapp', 'sms']` (`config/lembretes.php`, linha 7).

## Fluxo de requisição

### Painel (navegador)

1. O navegador chega ao nginx, que serve `public/` e encaminha os `.php` ao PHP-FPM do contêiner `app` (`docker/nginx/default.conf`, linhas 13 a 24).
2. Middleware global: `TrustProxies`, CORS, tamanho do POST, `TrimStrings` e outros (`app/Http/Kernel.php`, linhas 40 a 48). O grupo `web` inicia a sessão, que fica no Redis (linhas 56 a 63).
3. Rotas do painel passam por `auth` e `tenant` (`routes/web.php`, linha 21). `auth` resolve o `User` pela sessão; `IdentificarTenant` carrega a clínica por `Tenant::find($usuario->tenant_id)` e responde 401 sem usuário ou 403 sem clínica (`app/Http/Middleware/IdentificarTenant.php`, linhas 17 a 25).
4. O controller consulta os modelos Eloquent, que recebem o filtro de `tenant_id` pelo escopo global. Os controllers do painel também repetem o `tenant_id` em regras de validação (por exemplo, `app/Http/Controllers/AgendamentoController.php`, linhas 31 a 36).
5. A resposta é uma view Blade. Anexos são exceção: o download responde com um redirecionamento para a URL temporária do S3 (`app/Http/Controllers/AnexoController.php`, linha 30).

`GET /health` está no grupo `web`, sem `auth` (`routes/web.php`, linha 12).

### API (app do paciente)

1. `POST /api/v1/auth/token` recebe `email`, `senha` e `clinica` (o slug). O controller busca a clínica pelo slug, define o contexto, procura o paciente por e-mail dentro dela, confere a senha e emite o token (`app/Http/Controllers/Api/V1/AuthController.php`, linhas 17 a 36). Credencial inválida responde 422 (linha 33).
2. As demais rotas passam por `auth:sanctum` e `tenant` (`routes/api.php`, linha 11). O tenant vem do dono do token: `IdentificarTenant` lê o `tenant_id` do usuário autenticado, que aqui é o `Paciente` ([ADR-014](adrs/ADR-014-tenant-da-api-pelo-dono-do-token.md)). A API não recebe a clínica por cabeçalho nas requisições seguintes.
3. `POST /api/v1/agendamentos` valida a entrada e abre uma transação. Dentro dela, trava a linha do profissional com `lockForUpdate` (`app/Http/Controllers/Api/V1/AgendamentoController.php`, linha 52), verifica conflito de horário e responde 409 se já estiver ocupado (linhas 54 e 55), responde 422 se o horário estiver fora da agenda (linha 62) e, caso contrário, cria o agendamento e responde 201. Em reagendamento, cancela o agendamento anterior na mesma transação (linha 75).
4. `DELETE /api/v1/agendamentos/{id}` cancela por `alterarStatus` (mesmo controller, linha 87), o que dispara o evento de status (`app/Models/Agendamento.php`, linha 86).

### Lembrete

1. O scheduler executa `lembretes:enfileirar` a cada 10 minutos, com `withoutOverlapping` (`app/Console/Kernel.php`, linha 15).
2. O comando percorre as clínicas. Para cada uma, usa o horário local dela (`$tenant->agora()`), seleciona os agendamentos `agendado` ou `confirmado` sem `lembrete_enviado_em` nas próximas 24 horas (`config/lembretes.php`, linha 5) e despacha um job por agendamento. Uma chave de cache `lembretes:enfileirado:{id}` com validade de uma hora evita despachar o mesmo agendamento duas vezes (`app/Console/Commands/EnfileirarLembretes.php`, linhas 21 a 38).
3. O job entra na fila `notificacoes` (`app/Jobs/EnviarLembreteAgendamento.php`, linha 25). O worker consome `notificacoes` e depois `default` (`docker-compose.yml`, linha 42).
4. O job relê o agendamento; se não estiver mais ativo ou já tiver `lembrete_enviado_em`, encerra sem enviar (linhas 30 a 34). Senão, envia pelo `CanalLembrete` resolvido em `app/Providers/AppServiceProvider.php`, linha 19, e grava `lembrete_enviado_em` (linha 38).
5. `CanalComFallback` percorre `whatsapp` e `sms` nessa ordem. Um canal só é tentado se aceitar o paciente: WhatsApp exige `aceita_whatsapp` e telefone (`app/Lembretes/Canais/WhatsAppCloud.php`, linha 21); SMS exige telefone (`app/Lembretes/Canais/SmsTwilio.php`, linha 21). Se um canal lança exceção, registra um aviso e passa ao próximo; se nenhum conseguir, lança `FalhaNoEnvioDoLembrete` (`app/Lembretes/CanalComFallback.php`, linhas 36 a 59) e o job é repetido conforme `tries` e `backoff` (`app/Jobs/EnviarLembreteAgendamento.php`, linhas 17 a 21).
6. As chamadas externas são ao WhatsApp Cloud API (`https://graph.facebook.com`, `app/Lembretes/Canais/WhatsAppCloud.php`, linha 27) e ao Twilio (`https://api.twilio.com`, `app/Lembretes/Canais/SmsTwilio.php`, linha 31), ambas com timeout de 10 segundos (linhas 33 e 30).

## Modelo de dados

Um único schema do Postgres, `public`, com `tenant_id` nas tabelas das clínicas ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)). A migração que adicionou `tenant_id` às sete tabelas existentes é `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, e a coluna de schema da tabela `tenants` foi removida em `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`.

| Tabela | Modelo | Observações conferidas nas migrations e nos modelos |
| --- | --- | --- |
| `tenants` | `app/Models/Tenant.php` | `nome`, `slug` único e `timezone` (padrão `America/Sao_Paulo`); `agora()` devolve a hora local da clínica. Não tem `tenant_id`. |
| `users` | `app/Models/User.php` | Equipe da clínica; `tenant_id` indexado (`database/migrations/2014_10_12_000000_create_users_table.php`, linha 18); papéis `admin`, `recepcao` e `profissional`. |
| `pacientes` | `app/Models/Paciente.php` | `cpf` cifrado (coluna `text`), `cpf_hash` com 64 caracteres e índice, `senha` com hash, `aceita_whatsapp`; e-mail único por clínica (`tenant_id`, `email`). |
| `profissionais`, `servicos`, `disponibilidades`, `bloqueios` | `app/Models/Profissional.php`, `Servico.php`, `Disponibilidade.php`, `Bloqueio.php` | Cadastros da agenda de cada clínica. |
| `agendamentos` | `app/Models/Agendamento.php` | Status `agendado`, `confirmado`, `cancelado`, `faltou` e `realizado`; `inicio` e `fim`; `notas_clinicas` cifrada; `lembrete_enviado_em`; `link_teleconsulta`; `convenio`. Índice em (`profissional_id`, `inicio`). |
| `anexos` | `app/Models/Anexo.php` | Guarda `caminho` no S3, nome original, tipo e tamanho; remoção em cascata com o agendamento. |
| `lista_espera` | `app/Models/ListaEspera.php` | `tenant_id` obrigatório, `data_desejada`, `avisado_em`; índice em (`tenant_id`, `data_desejada`). |
| `personal_access_tokens` | tokens do Sanctum | Relação polimórfica com o dono do token, que é o `Paciente` na API; tem coluna `expires_at`. |
| `failed_jobs` | fila | Jobs que esgotaram as tentativas. |

- `tenant_id` foi adicionado como coluna anulável com chave estrangeira e índice nas sete tabelas da migração acima. `lista_espera` já nasceu com `tenant_id` obrigatório.
- Campos cifrados: `pacientes.cpf` e `agendamentos.notas_clinicas`, por cast `encrypted` ([ADR-012](adrs/ADR-012-criptografia-de-campos-sensiveis.md)). A busca por CPF usa `cpf_hash`, um HMAC-SHA256 dos dígitos com a chave `app.cpf_hash_key` (`app/Criptografia/HashCpf.php`, linha 15), mantido pelo hook `saving` do modelo (`app/Models/Paciente.php`, linhas 44 a 48).
- Estado fora do Postgres, no Redis: sessões do painel ([ADR-011](adrs/ADR-011-sessoes-no-redis.md)), fila de jobs ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado.md)) e cache, usado para a deduplicação dos lembretes (`app/Console/Commands/EnfileirarLembretes.php`, linha 33). Arquivos de anexo ficam no S3 ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)); no banco só o caminho.
- Todas as tabelas, inclusive `users` e `personal_access_tokens`, ficam no `search_path` `public` (`config/database.php`, linha 77).
