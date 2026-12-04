# ADR-014: Tenant da API identificado pelo dono do token

- **Status:** Accepted
- **Data:** 2022-07-12
- **Relações:**
  - amends [ADR-013](ADR-013-schema-unico-com-tenant-id.md)
  - depends on [ADR-008](ADR-008-autenticacao-da-api-com-sanctum.md)

## Contexto

Em 2021-02-18, Beatriz Nogueira perguntou em qual schema ficaria a tabela de tokens do Sanctum, já que "o paciente loga antes de a gente saber a clínica" (`contexto/slack/arquitetura.md`, linha 94). Rafael Lima respondeu: "no schema da clínica. o app manda o slug da clínica no login e no header X-Clinica, e o middleware ajusta o search_path antes do sanctum" (linha 95). Esse era o modelo da API sob o schema por clínica ([ADR-002](ADR-002-schema-por-clinica.md), [ADR-008](ADR-008-autenticacao-da-api-com-sanctum.md)): a clínica vinha do cabeçalho de cada requisição.

Com a unificação em um schema único com `tenant_id` ([ADR-013](ADR-013-schema-unico-com-tenant-id.md)), o `search_path` por clínica deixou de existir. A ata de 2022-05-20 previa um middleware que identifica a clínica "do usuário logado (ou do token, na API)" (`contexto/atas/2022-05-20-reuniao-tenancy.md`, linha 52) e uma tarefa de Beatriz para ajustar a API para carregar o tenant "(token e payload)", com prazo em 2022-06-10 (linha 81).

O commit `827b1b7` (2022-06-28, "refactor: remove schema por clínica") trocou o middleware da API: criou `app/Http/Middleware/IdentificarTenantPorCabecalho.php`, que lê o cabeçalho X-Clinica, busca a clínica pelo `slug` e a guarda no contexto, e o registrou como tenant.cabecalho antes de `auth:sanctum` nas rotas de /api/v1. Esse middleware ficou 14 dias nas rotas, até o commit abaixo.

## Opções consideradas

Nenhuma fonte registra uma discussão sobre alternativas. As duas abordagens que aparecem no histórico são:

1. **Clínica pelo cabeçalho X-Clinica**, lida a cada requisição e buscada pelo `slug` (`827b1b7`, herdada do modelo de 2021-02-18). Substituída.
2. **Clínica pelo dono do token**: depois da autenticação pelo Sanctum, o tenant é o `tenant_id` do usuário autenticado. Escolhida.

Se alguma outra alternativa foi considerada (por exemplo, manter o cabeçalho e validá-lo contra o token), nenhuma fonte diz; ver Needs Input.

## Decisão

Nas rotas autenticadas da API, o tenant é o `tenant_id` do dono do token Sanctum. O middleware `app/Http/Middleware/IdentificarTenant.php`, registrado como `tenant`, roda depois de `auth:sanctum`: lê `$request->user()`, responde 401 sem usuário e 403 se a clínica do usuário não existe, e guarda o tenant no contexto da requisição. O cabeçalho X-Clinica deixa de ser usado.

O login continua exigindo o slug da clínica no corpo do pedido (`app/Http/Controllers/Api/V1/AuthController.php`): o paciente ainda se autentica antes de a clínica ser conhecida. O controller busca a clínica pelo `slug` e a define no contexto; se a clínica não existe ou a senha não confere, a resposta é 422 com a mesma mensagem.

O que o código mostra:

- `9356b12` (2022-07-12, mensagem do commit: "fix(api): tenant identificado pelo dono do token", sem corpo) remove o middleware de cabeçalho (`app/Http/Middleware/IdentificarTenantPorCabecalho.php`) e o alias tenant.cabecalho de `app/Http/Kernel.php`, e troca em `routes/api.php` o grupo `['tenant.cabecalho', 'auth:sanctum']` por `['auth:sanctum', 'tenant']`. A ordem muda: a autenticação vem primeiro e o middleware de tenant usa o usuário autenticado.
- No mesmo commit, `tests/Feature/Api/AgendamentosTest.php` é reescrito sem o cabeçalho X-Clinica e passa a usar `Sanctum::actingAs` com pacientes de uma clínica criada para o teste. São adicionados `tests/Feature/Api/AuthTokenTest.php` (emissão do token, 422 para senha ou clínica erradas, exigência de token), `tests/Feature/Api/HorariosTest.php` e, em `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`, um teste em que um paciente de uma clínica tenta cancelar o agendamento de outra e recebe 404, sem alterar o agendamento.
- Nenhum outro commit toca `app/Http/Middleware/IdentificarTenantPorCabecalho.php` além de `827b1b7` (cria) e `9356b12` (remove), conforme `git log --all -- <caminho>`. No repositório atual não há mais o cabeçalho X-Clinica no código.

## Consequências

### Positivas

- As consultas da API usam como tenant a clínica do usuário autenticado, não um valor enviado a cada requisição. O teste acrescentado em `9356b12` verifica que um paciente não cancela agendamento de outra clínica (404).
- O app deixa de precisar enviar o cabeçalho X-Clinica depois do login (fato do código: `AgendamentosTest` deixa de enviá-lo). A fonte não registra isso como motivo.

### Negativas

- Nenhuma fonte registra consequências negativas desta mudança. Fato do código: o tenant de uma requisição autenticada passa a depender de `tenant_id` do usuário; se a clínica do usuário não existir, a resposta é 403.
- O login continua dependendo do slug enviado pelo app, de modo que o app ainda precisa conhecer a clínica na autenticação (`AuthController`).

## Needs Input

- Por que o modelo foi trocado em 2022-07-12, 14 dias depois de `827b1b7` ter instalado o cabeçalho? A mensagem do commit só descreve o resultado e nenhuma ata, e-mail ou conversa do Slack trata do assunto. Esta ADR não afirma o motivo.
- Por que o cabeçalho X-Clinica foi usado em `827b1b7` se a ata de 2022-05-20 dizia "do token, na API"? Não há fonte.
- Foram consideradas alternativas, como manter o cabeçalho e validá-lo contra o token? Não há registro.
- Há alguma versão do app que ainda envia X-Clinica, e isso foi tratado? O contrato da API é versionado na URL ([ADR-007](ADR-007-api-rest-versionada-na-url.md)), mas nenhuma fonte diz como a mudança foi comunicada ao app.

## Evidências

- Critério da data: a Data é a do `9356b12` (2022-07-12 14:45 -0300), o primeiro e único registro da troca para o dono do token e o último commit que a implementa. A ata de 2022-05-20 (linhas 52 e 81) cita "do token, na API" como intenção, mas o commit `827b1b7` (2022-06-28) implementou o cabeçalho; a troca para o dono do token só aparece em `9356b12`. Não há conversa nem documento sobre ela.
- Commits: `827b1b7` (2022-06-28), `9356b12` (2022-07-12).
- Slack #arquitetura: `contexto/slack/arquitetura.md`, linhas 94 e 95.
- Ata: `contexto/atas/2022-05-20-reuniao-tenancy.md`, linhas 52 e 81.
- Arquivos no repositório atual: `app/Http/Middleware/IdentificarTenant.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Http/Kernel.php`, `routes/api.php`, `tests/Feature/Api/AgendamentosTest.php`, `tests/Feature/Api/AuthTokenTest.php`, `tests/Feature/Api/HorariosTest.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- Arquivo removido, só no histórico: `app/Http/Middleware/IdentificarTenantPorCabecalho.php` (criado em `827b1b7`, removido em `9356b12`).
