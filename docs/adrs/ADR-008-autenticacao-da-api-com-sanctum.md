# ADR-008: Autenticação da API com Laravel Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:**
  - relates to [ADR-007](ADR-007-api-rest-versionada-na-url.md)

## Contexto

Na mesma conversa de 2021-02-17 sobre a API do app do paciente ([ADR-007](ADR-007-api-rest-versionada-na-url.md)), a autenticação foi a segunda pergunta. Beatriz Nogueira disse ter pensado em JWT com tymon/jwt-auth, "que eu usava no meu emprego anterior" (`contexto/slack/arquitetura.md`, linha 88).

## Opções consideradas

1. **JWT com tymon/jwt-auth.** Descartada. Juliana Prado: "jwt stateless é chato de revogar", e perguntou como derrubar o token quando o paciente perde o celular ou a clínica bloqueia o paciente (linha 89). Beatriz sugeriu blacklist no cache ou token curto com refresh (linha 90). Rafael Lima: "aí a gente reinventa sessão em cima de jwt" (linha 91).
2. **Laravel Sanctum.** Escolhida. Rafael: "token opaco guardado no banco, revogar é apagar a linha" (linha 91). Beatriz concordou: "é oficial do laravel, menos uma dependência de terceiro. topo Sanctum" (linha 92).

## Decisão

A API autentica com o Laravel Sanctum, com token opaco guardado no banco e um token por dispositivo. Rafael registrou o fechamento às 10:30: "REST, /api/v1, Sanctum com um token por dispositivo" (linha 93). A parte de versionamento desse fechamento é tratada na [ADR-007](ADR-007-api-rest-versionada-na-url.md).

No código, em ordem de data:

- `4381c6b` (2021-03-02) adiciona laravel/sanctum ao composer.json, cria `config/sanctum.php` e a migração da tabela de tokens, e troca o middleware da rota de exemplo de `auth:api` para `auth:sanctum` em `routes/api.php`.
- `e75f608` (2021-03-04) cria `app/Http/Controllers/Api/V1/AuthController.php`: o login recebe e-mail, senha, o slug da clínica e um nome de dispositivo opcional, e devolve um token criado com `createToken`, usando o nome do dispositivo (ou "app").

No repositório atual, as rotas de agendamentos e horários em `routes/api.php` usam o middleware `auth:sanctum`.

## Consequências

### Positivas

- Revogar um token é apagar a linha do banco (Rafael, linha 91), o que responde à pergunta de Juliana sobre perda do celular e bloqueio do paciente (linha 89).
- O Sanctum é oficial do Laravel, o que evita uma dependência de terceiro (Beatriz, linha 92).
- Um token por dispositivo: no login, o nome do dispositivo vira o nome do token (`e75f608`).

### Negativas

- Em 2021-02-18, a tabela de tokens ficou no schema da clínica e o app passou a mandar o slug da clínica no login, já que o paciente loga antes de a clínica ser conhecida (Beatriz e Rafael, linhas 94 e 95; o campo de clínica obrigatório no login está em `e75f608`).

## Evidências

- Critério da data: a Data é a do primeiro registro da decisão, a proposta de JWT no Slack, em 2021-02-17 às 10:20 (linha 88), com o fechamento do Sanctum às 10:28 (linha 92) e às 10:30 (linha 93). O primeiro commit, `4381c6b`, é de 2021-03-02.
- Commits: `4381c6b` (2021-03-02), `e75f608` (2021-03-04).
- Slack #arquitetura: `contexto/slack/arquitetura.md`, linhas 88 a 93 (decisão, 2021-02-17) e 94 e 95 (2021-02-18).
- Arquivos no repositório atual: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `routes/api.php`, `composer.json`.
