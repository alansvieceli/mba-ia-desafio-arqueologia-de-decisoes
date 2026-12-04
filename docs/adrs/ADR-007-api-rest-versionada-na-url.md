# ADR-007: API REST versionada na URL

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:**
  - depends on [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto

Em 2021-02-17, Rafael Lima e Beatriz Nogueira fecharam o escopo do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar (`contexto/slack/arquitetura.md`, linha 80). Beatriz precisava de uma API e perguntou se "hoje tudo é Blade" (linha 81). Rafael confirmou que sim e que "a api mora no mesmo monolito, em routes/api.php" (linha 82), conforme a [ADR-001](ADR-001-monolito-laravel-com-blade.md).

## Opções consideradas

1. **REST com a versão na URL, em /api/v1.** Escolhida. Beatriz propôs e justificou: "app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada" (linha 83). Daí vem a regra de não quebrar o contrato: se mudar muito, vira /api/v2 "e a v1 continua viva até o pessoal atualizar" (linha 84).
2. **Versão no header.** Descartada. Marcos Teixeira perguntou se não seria mais "correto" (linha 85). Beatriz respondeu: "até seria, mas na URL é mais fácil de enxergar no log e de rotear. e no app é só a base url" (linha 86). Rafael: "vai de URL. simples" (linha 87).

## Decisão

A API é REST, mora no monolito e carrega a versão na URL, com o prefixo /api/v1. Rafael registrou o fechamento às 10:30: "REST, /api/v1, Sanctum com um token por dispositivo" (linha 93). A parte de autenticação desse fechamento é tratada na [ADR-008](ADR-008-autenticacao-da-api-com-sanctum.md).

No código, em ordem de data:

- `e75f608` (2021-03-04) cria `app/Http/Controllers/Api/V1/AuthController.php` e registra em `routes/api.php` o grupo com `Route::prefix('v1')`, com a rota de login `POST /api/v1/auth/token`.
- `c1f87bc` (2021-03-09) adiciona o controlador de horários livres no namespace `Api\V1`.
- `5d1b376` (2021-03-11) adiciona `app/Http/Controllers/Api/V1/AgendamentoController.php` com a listagem de agendamentos do paciente.
- `b267361` (2021-03-17) adiciona o cancelamento pelo app, no mesmo controlador.

No repositório atual, todas as rotas de `routes/api.php` continuam dentro do grupo `Route::prefix('v1')`.

## Consequências

### Positivas

- O app instalado numa versão antiga continua funcionando enquanto a v1 estiver viva (Beatriz, linhas 83 e 84).
- A versão aparece no log e facilita o roteamento; no app, é só a base url (Beatriz, linha 86).
- Em 2023-08-01, Beatriz registrou que o app 3.0 "continua usando /api/v1, não precisou de v2" (linha 157).

### Negativas

- Se o contrato mudar muito, será preciso manter a v1 e a v2 ao mesmo tempo até os usuários atualizarem o app (Beatriz, linha 84).
- A versão na URL foi escolhida em vez do header, que Beatriz reconheceu como o que "até seria" mais correto (linha 86).

## Evidências

- Critério da data: a Data é a do primeiro registro da decisão, a proposta de REST com versão na URL no Slack, em 2021-02-17 às 10:10 (linha 83), com o fechamento às 10:16 (linha 87). O primeiro commit da API, `e75f608`, é de 2021-03-04.
- Commits: `e75f608` (2021-03-04), `c1f87bc` (2021-03-09), `5d1b376` (2021-03-11), `b267361` (2021-03-17).
- Slack #arquitetura: `contexto/slack/arquitetura.md`, linhas 80 a 87 (decisão, 2021-02-17), 93 (fechamento), 100 (2021-03-24, a v1 em produção) e 157 (2023-08-01, o app 3.0 segue na v1).
- Arquivos no repositório atual: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`.
