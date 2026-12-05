# ADR-013: Schema único com tenant_id e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Relações:**
  - supersedes [ADR-002](ADR-002-schema-por-clinica.md)
  - depends on [ADR-012](ADR-012-criptografia-de-campos-sensiveis.md)

## Contexto

Cada clínica tinha seu próprio schema no Postgres ([ADR-002](ADR-002-schema-por-clinica.md)). Em 12/04/2022, a release 2.14 exigiu uma coluna nova na tabela `agendamentos` de todos os schemas, e o `tenants:migrate` precisou passar por 380 schemas. O postmortem registra que o comando levou cerca de 5h30 (das 10h12 às 15h44, linhas 11 e 17) e que cada schema levou "perto de 50 segundos" (linha 42, `docs/postmortems/2022-04-12-deploy-travado.md`). A conta 380 × 50 s dá cerca de 5h17, abaixo das 5h32 medidas entre 10h12 e 15h44. Durante esse intervalo, schemas migrados e não migrados conviveram com o código novo, e clínicas ficaram com erro 500 (linhas 13 e 18). A causa raiz registrada é a migration por schema em sequência, cujo tempo "cresce com o número de clínicas" (linha 57), somada à troca do código antes de todos os schemas estarem migrados (linha 58). Uma das ações do postmortem foi avaliar o modelo de multi-tenancy (linha 80).

A ata da reunião de 2022-05-20 (`contexto/atas/2022-05-20-reuniao-tenancy.md`, linhas 14 a 17) resumiu os dois problemas que qualquer opção precisava resolver: o tempo de migration cresce com o número de clínicas (380 na época, previsão comercial de passar de 600 até o fim de 2023) e o deploy tem um estado misto. Com a mesma conta de 50 s por schema, 600 clínicas dariam 30.000 s, ou 8h20; esse número é cálculo feito aqui, não consta de nenhuma fonte. A ata também registra que foi lido o e-mail da DPO de 03/05/2022 (linha 19), tratado na [ADR-012](ADR-012-criptografia-de-campos-sensiveis.md).

## Opções consideradas

Todas as opções abaixo constam da ata, seção "Opções avaliadas" (linhas 21 a 62).

1. **Manter um schema por clínica e rodar as migrations em paralelo por schema.** Descartada. Juliana apresentou um protótipo: em teste com cópia do banco, 8 processos em paralelo reduziriam o tempo de 5h30 para algo perto de 50 minutos (linha 25). Motivos do descarte: só reduz o tempo, que continua crescendo com o número de clínicas; o estado misto continua existindo, por menos tempo; e o paralelismo é limitado pela carga que o banco aguenta durante o horário de uso. Thiago lembrou que índices em tabelas grandes em paralelo podem derrubar o desempenho para todos (linha 27).
2. **Um banco por clínica.** Descartada. Levantada por Thiago "por completude" (linha 31). Piora a migração (380 bancos em vez de 380 schemas, cada um com conexão separada) e complica o custo e a gestão de conexões; a ata registra que o limite de conexões do RDS "já é uma preocupação hoje" (linha 33).
3. **Schema único com Row Level Security (RLS) do Postgres.** Descartada, por dois motivos registrados (linhas 39 a 42). Primeiro, conflita com o pool de conexões: seria preciso definir uma variável de sessão com a clínica a cada request ou transação e garantir que ela seja limpa, e com conexões reaproveitadas uma requisição poderia herdar a variável da anterior e enxergar dados de outra clínica; os jobs do worker teriam o mesmo cuidado. Segundo, ninguém do time domina RLS, erros nas políticas são difíceis de perceber em testes e o time não se sentiu seguro em operar isso em produção naquele momento. Rafael registrou que a ideia "não é ruim em si" e pode ser revisitada se o time ganhar experiência, mas não como base da mudança (linha 44).
4. **Schema único com coluna `tenant_id` e escopo global na aplicação.** Escolhida. Proposta de Rafael e Marcos (linha 48).

As fontes não registram outras alternativas.

## Decisão

Todas as tabelas de clínica passam a ter `tenant_id` e a morar num schema único. Uma trait nos models (`BelongsToTenant`) aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação. Um middleware identifica a clínica do usuário logado (ou do token, na API) e guarda o tenant atual para a requisição, e os jobs carregam o `tenant_id` no payload. O comando `tenants:migrate` deixa de existir e volta a ser `php artisan migrate` normal (ata, linhas 50 a 53). O motivo registrado: "A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto" (linha 55).

A unificação só começa depois que a criptografia de campos pedida pela DPO estiver em produção (ata, linhas 66 a 70), o que está na [ADR-012](ADR-012-criptografia-de-campos-sensiveis.md). A ata lista responsáveis e prazos para a trait, o escopo e o middleware, as migrations com `tenant_id`, o comando de cópia dos dados, os testes de isolamento e o ensaio e a janela de migração (linhas 76 a 85).

O que o código mostra:

- `396964c` (2022-06-07, "escopo global de tenant nos models") cria `app/Tenancy/TenantScope.php`, `app/Tenancy/BelongsToTenant.php` e `app/Tenancy/TenantContext.php` e aplica a trait aos models de clínica. O escopo só acrescenta o filtro por `tenant_id` quando há um tenant ativo no contexto.
- `e75b0d0` (2022-06-08, "middleware IdentificarTenant") cria `app/Http/Middleware/IdentificarTenant.php`, que obtém o tenant a partir do usuário logado (resposta 401 sem usuário e 403 sem tenant) e o guarda no contexto.
- `08fab1a` (2022-06-09, "tabelas da clínica no schema public com tenant_id") traz uma migration que adiciona `tenant_id` (com chave estrangeira e índice) às tabelas `profissionais`, `servicos`, `disponibilidades`, `bloqueios`, `pacientes`, `agendamentos` e `anexos`, e uma restrição de unicidade de `tenant_id` com `email` em `pacientes`. A coluna é criada como nula.
- `f60eb60` (2022-06-14, "comando para copiar os dados dos schemas") cria o comando `tenancy:unificar-schemas`, que copia os dados de cada schema para as tabelas do schema `public`, preenchendo `tenant_id`; ele avisa que os tokens do app não são copiados e que os pacientes precisarão entrar de novo.
- `f61f605` (2022-06-21, "test: isolamento entre clínicas") adiciona `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- `827b1b7` (2022-06-28, "refactor: remove schema por clínica") remove `TenantsMigrate`, `DefinirSchemaTenant` e `GerenciadorSchemas` e tira o middleware tenant.schema das rotas. O Slack #arquitetura registra em 2022-06-27 que a janela de sábado foi concluída, com contagens batendo em todas as tabelas (`contexto/slack/arquitetura.md`, linha 147).
- `config/database.php` tem `search_path` igual a `public` na conexão do Postgres; essa configuração foi introduzida em `9cae2ef` (2022-09-13, upgrade para Laravel 9), e nenhum dos seis commits acima altera `config/database.php`.

Alterações do commit `827b1b7` que a ata não menciona, registradas como fato do código: as rotas da API passam a usar um middleware novo, `app/Http/Middleware/IdentificarTenantPorCabecalho.php`, que lê o cabeçalho X-Clinica e busca a clínica pelo `slug`, e o login da API passa a definir o tenant no contexto a partir do campo `clinica` do pedido. Ver Needs Input.

Episódio posterior, registrado como fato do código: `9356b12` (2022-07-12, "fix(api): tenant identificado pelo dono do token") remove `app/Http/Middleware/IdentificarTenantPorCabecalho.php` e o apelido tenant.cabecalho do `app/Http/Kernel.php`, e as rotas da API passam a usar `auth:sanctum` seguido de `tenant`, o `IdentificarTenant`, que obtém o tenant de `tenant_id` do usuário autenticado. Isso é o que a ata já decide ("ou do token, na API", `contexto/atas/2022-05-20-reuniao-tenancy.md`, linha 52); a implementação voltou à decisão da ata e a Decisão desta ADR não muda. O mesmo commit acrescenta `test_paciente_do_app_nao_cancela_agendamento_de_outra_clinica` em `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`. A mensagem do commit não registra por que o cabeçalho havia sido usado antes nem o que motivou a correção.

## Divergência entre fontes

Duas fontes dão motivos diferentes para a mudança.

- Ata de 2022-05-20 (`contexto/atas/2022-05-20-reuniao-tenancy.md`, linha 62): "Efeito colateral bem-vindo, citado pelo Thiago: com um schema só, o número de conexões e o volume de metadados caem, e provavelmente dá para usar uma instância de RDS menor depois da migração. **Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy."
- Slack #geral, 2023-10-17 (`contexto/slack/geral.md`, linhas 103 e 104): Helena Duarte escreveu "o custo de infra caiu bem desde o ano passado, né? a unificação do banco foi pra economizar no RDS" e Thiago Fonseca respondeu "sim, a conta caiu bastante depois disso".

Esta ADR adota a ata: o motivo da escolha foi o tempo de migration e o estado misto no deploy, e a economia no RDS é consequência, não motivo. Fatos que sustentam essa escolha:

- A ata é de 2022-05-20, escrita por Marcos Teixeira (linha 8) na reunião em que a decisão foi tomada; a mensagem do Slack é de 2023-10-17, quase um ano e meio depois.
- A ata nega de forma explícita que a economia tenha sido o motivo e registra o pedido de Rafael para não apresentá-la assim. O Slack não cita a ata nem a reunião.
- Os motivos ligados ao deploy aparecem nas duas fontes anteriores à decisão: o postmortem de 2022-04-14 (linhas 57 e 58) e o contexto da própria ata (linhas 14 a 17). Nenhuma delas fala de custo de infraestrutura.
- Helena não consta da lista de participantes da reunião (ata, linha 7). A resposta de Thiago, que consta, confirma que a conta caiu, mas não diz que foi esse o motivo da decisão.
- O próprio texto da ata admite a queda de custo como efeito esperado ("provavelmente dá para usar uma instância de RDS menor"), o que é compatível com o relato do Slack sobre o resultado. O que as duas fontes não registram são valores, nem o tamanho da instância antes e depois.
- `contexto/LEIA-ME.md` pede que o material seja tratado como fonte, não como verdade absoluta, e avisa que as pessoas falam de memória.

## Consequências

### Positivas

- A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto: ou a tabela tem a coluna nova para todo mundo, ou não tem para ninguém (ata, linha 55).
- Com um schema só, o número de conexões e o volume de metadados caem, e a ata considera provável poder usar uma instância de RDS menor (linha 62). Pelo Slack de 2023-10-17, Thiago confirma que a conta de infraestrutura caiu depois da unificação (`contexto/slack/geral.md`, linha 104). Não é o motivo da decisão; ver a seção de divergência.

### Negativas

- Uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. Mitigação registrada na ata: testes de isolamento entre clínicas e revisão obrigatória de qualquer uso de `withoutGlobalScopes` ou `DB::table` (linha 59). Os testes de isolamento entraram em `f61f605`.
- A separação física deixa de existir, o que aumenta o peso dos dados sensíveis em texto claro. Mitigação registrada: a criptografia de campos, condição para a migração (ata, linhas 60 e 66; [ADR-012](ADR-012-criptografia-de-campos-sensiveis.md)).
- A ata não registra outras consequências negativas. No código atual, `DB::table` aparece em `app/Console/Commands/CriptografarDadosPacientes.php`, e nenhuma fonte descreve a revisão feita sobre esse uso.

## Needs Input

- O commit `827b1b7` trocou o middleware das rotas da API por um que identifica a clínica pelo cabeçalho X-Clinica, e a ata diz apenas "do token, na API" (linha 52). Por que o cabeçalho foi escolhido e como ele se relaciona com o token? Nenhuma fonte registra o motivo; o episódio de `9356b12`, descrito na seção Decisão, mostra a volta ao token, mas não explica a escolha anterior.
- A coluna `tenant_id` foi criada como nula em `08fab1a`. Foi uma escolha para a fase de cópia dos dados ou ficou assim em definitivo? A ata não diz.
- Qual foi a redução de custo medida depois da migração, e a instância do RDS foi de fato reduzida? Slack e ata falam em queda ou possibilidade, sem valores.
- Houve a revisão de usos de `DB::table` e `withoutGlobalScopes` que a ata exige, e onde ela foi registrada? Não há fonte.

## Evidências

- Critério da data: a Data é a da reunião de 2022-05-20, primeiro registro da decisão (`contexto/atas/2022-05-20-reuniao-tenancy.md`, linha 5, opção "Escolhida" na linha 55). O Slack #arquitetura de 2022-05-20 12:30 apenas aponta para a ata (`contexto/slack/arquitetura.md`, linha 146). O primeiro commit da implementação, `396964c`, é de 2022-06-07.
- Commits: `396964c` (2022-06-07), `e75b0d0` (2022-06-08), `08fab1a` (2022-06-09), `f60eb60` (2022-06-14), `f61f605` (2022-06-21), `827b1b7` (2022-06-28), `9356b12` (2022-07-12).
- Postmortem: `docs/postmortems/2022-04-12-deploy-travado.md`, linhas 11, 13, 17, 18, 42, 57, 58 e 80. Os números 5h30, 380 schemas e cerca de 50 s por schema vêm do arquivo; 5h17 e 8h20 são contas feitas nesta ADR sobre esses números.
- Ata: `contexto/atas/2022-05-20-reuniao-tenancy.md`, linhas 5, 7, 12, 14 a 19, 21 a 62, 66 a 70 e 76 a 85.
- Slack: `contexto/slack/geral.md`, linhas 103 e 104; `contexto/slack/arquitetura.md`, linhas 146 e 147; `contexto/LEIA-ME.md`.
- Arquivos no repositório atual: `app/Tenancy/TenantScope.php`, `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `config/database.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`, `app/Console/Commands/CriptografarDadosPacientes.php`.
- Arquivos removidos, só no histórico: `app/Console/Commands/TenantsMigrate.php`, `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php` (removidos em `827b1b7`) e `app/Console/Commands/UnificarSchemas.php` (criado em `f60eb60`, removido em `d7a7363`, 2022-08-09) e `app/Http/Middleware/IdentificarTenantPorCabecalho.php` (criado em `827b1b7`, removido em `9356b12`).
