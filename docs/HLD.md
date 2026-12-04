# HLD: Horalis no HEAD

Retrato do sistema como ele está no HEAD do repositório, conferido no código. Cada afirmação cita o arquivo (e a linha, quando útil) ou uma ADR vigente em [docs/adrs](adrs/README.md). O que não pôde ser conferido no código aparece marcado como **Inferência**, com a evidência em que se apoia, ou como **Não registrado**.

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

O `docker-compose.yml` descreve o ambiente de desenvolvimento, com sete serviços. A produção não está descrita no repositório; a coluna da direita vem do postmortem de 2022-04-12, seção "Contexto da infraestrutura" (`docs/postmortems/2022-04-12-deploy-travado.md`, linhas 25 a 32), do Slack e da ADR-009, e cada linha diz de onde vem. **A coluna "Equivalente em produção" descreve a produção como as fontes a registram, e as fontes param em datas antigas:** o postmortem é de 2022-04-12 e o Slack citado é de agosto de 2021. Mudanças posteriores, como o WhatsApp de 2023 e o `TrustProxies` de julho de 2023, não têm descrição de produção em nenhuma fonte; "duas instâncias" e "um contêiner de worker" valem para abril de 2022, não necessariamente para o HEAD.

| Serviço do compose | Papel no desenvolvimento | Equivalente em produção | Fonte do equivalente |
| --- | --- | --- | --- |
| `nginx` | nginx 1.27.5, porta 8080, repassa PHP por FastCGI para `app:9000` (`docker-compose.yml`, linhas 11 a 19; `docker/nginx/default.conf`, linha 21) | Balanceador de carga na frente das instâncias da aplicação. O tipo do balanceador não está registrado; a configuração de proxies confiáveis cita o cabeçalho do ELB da AWS (`app/Http/Middleware/TrustProxies.php`, linha 27) | Postmortem, linha 28; `contexto/slack/arquitetura.md`, 2021-08-10, linha 113 |
| `app` | PHP-FPM 8.2 com o Laravel; na subida roda `migrate` e `db:seed` (`docker/entrypoint.sh`, linhas 4 a 13) | Duas instâncias da aplicação atrás do balanceador | Postmortem, linha 28 |
| `worker` | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` (`docker-compose.yml`, linha 42) | Um contêiner de worker | Postmortem, linha 29 |
| `scheduler` | `php artisan schedule:work` (`docker-compose.yml`, linha 46) | **Inferência:** um contêiner de scheduler próprio | Ver nota abaixo |
| `postgres` | Postgres 16.15 (`docker-compose.yml`, linha 49) | Postgres gerenciado, RDS, instância única | Postmortem, linha 27; ADR-009 |
| `redis` | Redis 7.2.16 (`docker-compose.yml`, linha 64) | Redis gerenciado, ElastiCache, para fila e sessões | Postmortem, linha 30 |
| `s3` | `adobe/s3mock` 4.7.0 com o bucket `horalis-anexos`, porta 9090 (`docker-compose.yml`, linhas 72 a 77) | Bucket S3 com bloqueio de acesso público; o bucket e a role da aplicação estavam prontos em produção em 2021-08-12 | `contexto/slack/arquitetura.md`, 2021-08-10, linha 123, e 2021-08-12, linha 127 |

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
- O escopo só filtra quando há um tenant ativo no contexto (`app/Tenancy/TenantScope.php`, linha 15). Sem contexto, a consulta não recebe filtro. Esse fato é consequência direta do código; os efeitos aparecem em Segurança e Riscos.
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

## Interfaces públicas

### API REST do paciente

Prefixo `/api` (`app/Providers/RouteServiceProvider.php`, linha 33) e `v1` (`routes/api.php`, linha 8), versionada na URL ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url.md)). Autenticação por token Sanctum ([ADR-008](adrs/ADR-008-autenticacao-da-api-com-sanctum.md)).

| Método e caminho | Autenticação | O que faz | Respostas conferidas no código |
| --- | --- | --- | --- |
| `POST /api/v1/auth/token` | nenhuma (`routes/api.php`, linha 9) | Recebe `email`, `senha`, `clinica` (slug) e `dispositivo` opcional; emite o token (`app/Http/Controllers/Api/V1/AuthController.php`, linhas 19 a 24 e 36) | 201 com o token (linha 45); 422 para credencial inválida (linha 33) |
| `GET /api/v1/horarios` | `auth:sanctum` e `tenant` (`routes/api.php`, linhas 11 e 12) | Horários livres de um profissional e serviço numa data: exige `profissional_id`, `servico_id` e `data` (`app/Http/Controllers/Api/V1/HorarioController.php`, linhas 19 a 23) | 200; a validação falha com a resposta padrão do framework |
| `GET /api/v1/agendamentos` | idem (linha 13) | Agendamentos do próprio paciente, mais recentes primeiro, 20 por página (`app/Http/Controllers/Api/V1/AgendamentoController.php`, linhas 22 a 26) | 200 paginado |
| `POST /api/v1/agendamentos` | idem (linha 14) | Cria agendamento, ou reagenda com `reagendar_de` | 201 (linha 79); 409 se o horário foi ocupado (linha 55); 422 se fora da agenda (linha 62) |
| `DELETE /api/v1/agendamentos/{id}` | idem (linha 15) | Cancela um agendamento do próprio paciente (linhas 83 a 89) | 204 (linha 89); `findOrFail` sobre os agendamentos do paciente (linha 85) |

- Limite de uso: o grupo `api` aplica `throttle:api` (`app/Http/Kernel.php`, linha 67), 60 requisições por minuto por usuário autenticado, ou por IP quando não há usuário (`app/Providers/RouteServiceProvider.php`, linhas 27 e 28). O efeito sobre o IP atrás do balanceador está em Riscos.
- CORS: caminhos `api/*` e `sanctum/csrf-cookie`, qualquer origem, sem credenciais (`config/cors.php`, linhas 18, 22 e 32).
- A API não recebe a clínica por cabeçalho depois do login; o tenant vem do dono do token ([ADR-014](adrs/ADR-014-tenant-da-api-pelo-dono-do-token.md)).

### Painel web

Rotas em `routes/web.php`: `/login` e `/logout` (linhas 14 a 19); com `auth` e `tenant` (linha 21): `/agenda`, `/agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`, `/pacientes` (lista, `busca`, detalhe e criação), `/profissionais` e `/lista-espera`. O grupo `web` inclui proteção CSRF (`app/Http/Kernel.php`, linha 61).

### Verificação de saúde

`GET /health` responde `{"status":"ok"}` sem autenticação (`routes/web.php`, linha 12). A rota só devolve a resposta fixa: não consulta Postgres, Redis nem S3.

### Saídas para sistemas externos

| Destino | Uso | Onde |
| --- | --- | --- |
| WhatsApp Cloud API | Lembrete, canal principal ([ADR-015](adrs/ADR-015-whatsapp-com-fallback-para-sms.md)) | `app/Lembretes/Canais/WhatsAppCloud.php`, linhas 27 e 33 |
| Twilio | Lembrete por SMS, fallback ([ADR-006](adrs/ADR-006-canal-de-lembrete-abstrato-com-sms.md)) | `app/Lembretes/Canais/SmsTwilio.php`, linhas 30 e 31 |
| S3 | Anexos; o download usa URL pré-assinada de 10 minutos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)) | `app/Anexos/ArmazenamentoAnexos.php`, linhas 16 e 41 a 46 |
| Sentry | Exceções não tratadas | `app/Exceptions/Handler.php`, linha 28 |

## Escalabilidade

- **Aplicação sem estado local.** A sessão do painel fica no Redis ([ADR-011](adrs/ADR-011-sessoes-no-redis.md); `config/session.php`, linha 21), os anexos ficam no S3 ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)) e a deduplicação dos lembretes usa o cache compartilhado (`app/Console/Commands/EnfileirarLembretes.php`, linha 33). **Inferência:** por isso mais de uma instância da aplicação pode atender o mesmo tráfego; a produção registrada em 2022 tinha duas (postmortem, linha 28), e o Slack de 2021-08-18 diz "duas instâncias de volta no balanceador" depois de mover a sessão para o Redis (`contexto/slack/arquitetura.md`, linha 131). Nenhuma fonte registra teste de carga nem o número de instâncias de hoje.
- **Fila com worker dedicado** ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado.md)). O worker consome `notificacoes` e depois `default` (`docker-compose.yml`, linha 42). Em 2022 havia um contêiner de worker (postmortem, linha 29). Nenhuma fonte registra mais de um worker na mesma fila.
- **Um scheduler.** O compose tem um serviço `scheduler` (`docker-compose.yml`, linha 46) e o comando agendado usa `withoutOverlapping` (`app/Console/Kernel.php`, linha 15). Não foi verificado se rodar mais de um scheduler é seguro.
- **Enfileiramento sequencial por clínica.** `lembretes:enfileirar` percorre os tenants um a um (`app/Console/Commands/EnfileirarLembretes.php`, linha 21). **Inferência:** a duração de cada execução cresce com o número de clínicas; ela não foi medida.
- **Postgres único.** Um banco e um schema para todas as clínicas ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)); em 2022, uma instância RDS (postmortem, linha 27). Nenhuma réplica está registrada. A marcação de consulta trava a linha do profissional (`lockForUpdate`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, linha 52), então marcações concorrentes do mesmo profissional são serializadas e as de profissionais diferentes não.
- **Cadeia de timeouts.** O ajuste de timeout, tentativas e `backoff` (`83763e2`) está listado em [adrs/README.md](adrs/README.md) como candidato que não virou ADR.

| Camada | Valor | Onde |
| --- | --- | --- |
| Chamada HTTP ao WhatsApp ou ao Twilio | 10 s | `WhatsAppCloud.php`, linha 33; `SmsTwilio.php`, linha 30 |
| Job `EnviarLembreteAgendamento` | 30 s | `app/Jobs/EnviarLembreteAgendamento.php`, linha 19 |
| Worker (`--timeout`) | 60 s | `docker-compose.yml`, linha 42 |
| `retry_after` da fila Redis | 90 s | `config/queue.php`, linha 69 |

Cada valor é menor que o seguinte. **Inferência:** com WhatsApp e SMS em sequência, o pior caso de chamadas externas é de 20 s (duas chamadas de 10 s), dentro dos 30 s do job, e um job só volta à fila depois de 90 s, mais que o tempo máximo que o worker o deixa rodar. Esse cálculo não foi medido. Tentativas: 3, com `backoff` de 30, 120 e 300 s (`EnviarLembreteAgendamento.php`, linhas 17 e 21).

Escala informada: 900 clínicas ativas (`contexto/slack/geral.md`, linha 125); o postmortem de 2022 cita 380.

## Segurança

- **Isolamento entre clínicas.** `TenantScope` acrescenta `tenant_id` às consultas dos nove modelos que usam `BelongsToTenant`, e o middleware `tenant` define o contexto (`app/Tenancy/TenantScope.php`, linha 15; `app/Http/Middleware/IdentificarTenant.php`, linhas 17 a 25; [ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md), [ADR-014](adrs/ADR-014-tenant-da-api-pelo-dono-do-token.md)). Os controllers do painel repetem o `tenant_id` nas regras de validação (`app/Http/Controllers/AgendamentoController.php`, linhas 31 a 36). O escopo só filtra com tenant ativo; ver Riscos.
- **Dados sensíveis cifrados.** `pacientes.cpf` e `agendamentos.notas_clinicas` por cast `encrypted`; busca por CPF por HMAC-SHA256 (`cpf_hash`) com chave própria, `app.cpf_hash_key` (`config/app.php`, linha 133; `app/Criptografia/HashCpf.php`, linha 15; [ADR-012](adrs/ADR-012-criptografia-de-campos-sensiveis.md)). Onde a chave fica em produção não está registrado (Needs Input da ADR-012).
- **Autenticação.** Painel: sessão no Redis com validade de 120 minutos por padrão (`config/session.php`, linha 34). API: token Sanctum opaco, um por dispositivo ([ADR-008](adrs/ADR-008-autenticacao-da-api-com-sanctum.md)); a senha do paciente é conferida com `Hash::check` (`AuthController.php`, linha 32). A credencial inválida responde 422 com a mesma mensagem para e-mail e senha (linha 33). Sobre expiração dos tokens, ver Riscos.
- **Anexos.** Validação de `max:10240` (10 MB) e tipos `pdf,jpg,jpeg,png,txt` (`app/Http/Controllers/AnexoController.php`, linha 18); o nginx do compose aceita até 20 MB (`docker/nginx/default.conf`, linha 8). O download é um redirecionamento para URL temporária de 10 minutos (`AnexoController.php`, linha 30). Em 2021-08-10 o bucket de produção foi planejado com bloqueio de acesso público e criptografia, e uma role da aplicação só com `put` e `get` (`contexto/slack/arquitetura.md`, linha 123); em 2021-08-12 ele estava pronto (linha 127).
- **Limite de uso da API:** 60 por minuto (ver Interfaces públicas). CORS aberto a qualquer origem, sem credenciais.
- **Segredos.** Chaves e credenciais vêm de variáveis de ambiente (`config/app.php`, linhas 129 e 133; `config/filesystems.php`, linhas 49 a 52). O `.env.example` traz valores de exemplo para `APP_KEY` e `CPF_HASH_KEY` (linhas 3 e 43).
- **Não registrado:** política de backup, rotação de chaves e controle de acesso aos logs.

## Observabilidade

- **Erros:** Sentry recebe as exceções não tratadas (`app/Exceptions/Handler.php`, linha 28), com DSN por variável de ambiente (`config/sentry.php`, linha 11). O Sentry faz parte da produção descrita pelo postmortem (linha 31), e foi ele que alertou no incidente de 2022-04-12 (linha do tempo, 10h14).
- **Logs:** `LOG_CHANNEL=stderr` (`.env.example`, linha 7), canal `stderr` com `LOG_LEVEL` padrão `debug` (`config/logging.php`, linhas 97 a 106). Eventos de aplicação registrados com `Log`: mudança de status (`app/Listeners/RegistrarMudancaDeStatus.php`, linha 12), aviso da lista de espera (`app/Listeners/AvisarListaEspera.php`, linha 34) e falha de canal de lembrete (`app/Lembretes/CanalComFallback.php`, linha 48). Para onde o stderr vai em produção não está registrado.
- **Jobs que falharam:** a tabela `failed_jobs` (`config/queue.php`, linhas 103 a 107). Em 2022 os jobs falhos foram reenviados com `queue:retry` (postmortem, linha do tempo, 15h50). Nenhum alerta de `failed_jobs` foi encontrado no repositório.
- **Saúde:** `GET /health` (`routes/web.php`, linha 12) só prova que a aplicação responde. O healthcheck do contêiner `app` no compose usa um arquivo sentinela, não essa rota (`docker-compose.yml`, linhas 34 e 35). Quem consome `/health` em produção não está registrado.
- **Métricas, tracing e alertas:** uma busca nos arquivos PHP, YAML, JSON e Dockerfile do repositório (sem `vendor`) por prometheus, newrelic, datadog, telescope, horizon e cloudwatch não encontrou nada; a única menção a métricas é a opção `enable_metrics` do Sentry, ligada por padrão (`config/sentry.php`, linha 45). **Não registrado:** quais alertas existem no Sentry ou na AWS.

## Riscos

Cada risco cita a evidência no código ou na documentação. O que é consequência provável, mas não foi executado, está marcado como **Inferência** (o diretório `vendor` não estava instalado ao escrever este documento, então o comportamento do framework não foi exercitado).

| Risco | Evidência | Efeito |
| --- | --- | --- |
| Proxies confiáveis nulos | `$proxies` sem valor (`app/Http/Middleware/TrustProxies.php`, linha 15). Antes do commit `40d1dc9` (2023-07-11, upgrade para Laravel 10) o valor era `'*'` (`git show 40d1dc9`). O motivo da mudança não está registrado. | **Inferência:** atrás de um balanceador, o Laravel não confia nos cabeçalhos `X-Forwarded-*`, de modo que IP e esquema da requisição seriam os do balanceador. O limite de 60 por minuto por IP (login, sem token) passaria a contar todos os clientes juntos, e URLs geradas poderiam sair em `http`. Só vale se a produção atual ainda estiver atrás de balanceador, o que as fontes registram até 2022. |
| Tokens da API sem expiração | `'expiration' => null` (`config/sanctum.php`, linha 52); `createToken` chamado só com o nome (`AuthController.php`, linha 36); a coluna `expires_at` existe (`database/migrations/2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php`) | **Inferência:** o token emitido vale até ser revogado. `routes/api.php` não tem rota de revogação. |
| Consultas fora do escopo do tenant | `TenantScope` só filtra com tenant ativo (`app/Tenancy/TenantScope.php`, linha 15). `pacientes:criptografar` usa `DB::table`, sobre todas as clínicas (`app/Console/Commands/CriptografarDadosPacientes.php`, linhas 22 e 35). `relatorios:faltas` filtra à mão por `agendamentos.tenant_id` (`app/Console/Commands/RelatorioFaltas.php`, linha 33) e faz `join` em `profissionais` sem filtro de tenant (linha 32). `lembretes:enfileirar` (linha 26) e `AvisarListaEspera` (linha 21) também filtram à mão. | Em comandos, jobs e listeners não há contexto de tenant, então o isolamento depende de cada consulta ter o `where` de `tenant_id`. Nos pontos citados, só `pacientes:criptografar` não filtra, e ele percorre todas as clínicas de propósito (**Inferência:** a descrição do comando é cifrar dados gravados antes). Uma consulta nova sem contexto retornaria dados de todas as clínicas. |
| Banco e Redis únicos | Postgres único para todas as clínicas ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)); RDS de instância única e um Redis para fila e sessões em 2022 (postmortem, linhas 27 e 30) | **Inferência:** a queda do Postgres afeta todas as clínicas; a queda do Redis derruba a fila de lembretes e as sessões do painel ([ADR-011](adrs/ADR-011-sessoes-no-redis.md)). Réplicas e failover não estão registrados. |
| Worker e scheduler únicos | Um contêiner de worker (postmortem, linha 29); o scheduler não aparece no postmortem | **Inferência:** se o scheduler ou o worker parar, os lembretes deixam de sair até a retomada. Nenhum alerta para isso está registrado. |
| Aviso da lista de espera não chega ao paciente | `AvisarListaEspera` marca `avisado_em` e grava log, e não chama nenhum canal de lembrete (`app/Listeners/AvisarListaEspera.php`, linhas 30 a 36); `avisado_em` só é gravado nesse listener (busca em `app` e `routes`) | A entrada fica marcada como avisada sem que o paciente seja notificado. O listener foi avaliado e não virou ADR (seção "Candidatos avaliados que não viraram ADR" em [adrs/README.md](adrs/README.md)). |
| `docs/ARQUITETURA.md` desatualizado | O arquivo descreve o sistema anterior: pacientes que só recebem lembrete por e-mail (linha 9), um schema por clínica (linhas 23 a 28), lembrete enviado de forma síncrona por e-mail (linhas 49 a 51), sessão em arquivo (linha 59), produção em servidor único e deploy por script (linhas 63 e 65), e "Próximos passos" que nunca foram decididos (linhas 67 a 70) | Quem ler esse arquivo vai ver a arquitetura de antes das decisões registradas em [docs/adrs](adrs/README.md). Este HLD segue o código e as ADRs vigentes, e o arquivo antigo não foi alterado. |
| Produção só documentada até 2022 | Não há pipeline, script de deploy nem descrição de infraestrutura no repositório; as fontes de produção são de 2021 e abril de 2022 | O que mudou na produção depois, inclusive o tipo do balanceador, o scheduler e as versões, não é conhecido por este documento. |
| Perguntas em aberto nas ADRs | 9 das 13 ADRs vigentes têm seção "Needs Input": [ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md), [009](adrs/ADR-009-migracao-para-aws.md), [010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md), [011](adrs/ADR-011-sessoes-no-redis.md), [012](adrs/ADR-012-criptografia-de-campos-sensiveis.md), [013](adrs/ADR-013-schema-unico-com-tenant-id.md), [014](adrs/ADR-014-tenant-da-api-pelo-dono-do-token.md), [015](adrs/ADR-015-whatsapp-com-fallback-para-sms.md) e [016](adrs/ADR-016-remocao-do-canal-de-email.md) | Os motivos de várias decisões não estão registrados; por exemplo, onde fica a chave do CPF em produção (ADR-012) e por que a produção saiu do servidor anterior (ADR-009). |
