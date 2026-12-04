# ADR-002: Um schema por clínica no Postgres

- **Status:** Superseded
- **Data:** 2019-04-02
- **Relações:**
  - superseded by [ADR-013](ADR-013-schema-unico-com-tenant-id.md)

## Contexto

O Horalis guarda dados de saúde de pacientes, que a LGPD trata como dados sensíveis. A ata do kickoff técnico (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3, linhas 53 a 62) registra a orientação do advogado da empresa: os dados de cada clínica devem ficar isolados "da forma mais forte que for viável", para que um erro de programação não exponha pacientes de uma clínica para outra (linha 55). `docs/ARQUITETURA.md` (linha 28) repete que o isolamento por schema existe por causa da LGPD e que essa foi a orientação do advogado.

## Opções consideradas

1. **Um schema por clínica no mesmo banco, chamado `clinica_<slug>`, com as mesmas tabelas.** Escolhida (ata, linha 57).
2. **Banco único com uma coluna `clinica_id` em cada tabela, filtrando por ela nas consultas.** Descartada na ata "pelo risco de vazamento de dados entre clínicas": basta uma consulta sem o filtro para mostrar dados de outra clínica (linhas 59 e 60).

## Decisão

Isolar os dados por um schema por clínica. A aplicação identifica a clínica pelo usuário logado e aponta para o schema certo em cada requisição (ata, linha 57). `docs/ARQUITETURA.md` (linhas 25 a 35) descreve o resultado: o schema `public` guarda a tabela `tenants` e a `users`; cada clínica tem um schema `clinica_<slug>` com as tabelas do dia a dia. O middleware `DefinirSchemaTenant` troca o `search_path` da conexão, as migrations das clínicas ficam em `database/migrations/tenant` e rodam com `php artisan tenants:migrate`.

No código, o primeiro commit da implementação é `3b304c1` ("wip tenancy", 2019-05-06). O middleware e a separação das migrations vêm em `7a4da6a`, o comando de migração em `797ec44` e o de criação de clínica em `47031f4`.

Esta decisão foi substituída pela [ADR-013](ADR-013-schema-unico-com-tenant-id.md). O commit `827b1b7` ("refactor: remove schema por clínica", 2022-06-28) retirou o modelo do código.

## Consequências

### Positivas

- "Com schemas separados, uma consulta esquecida não enxerga outra clínica" (ata do kickoff, linha 60). `docs/ARQUITETURA.md` (linha 28) diz o mesmo: um filtro esquecido numa consulta não tem como mostrar o paciente de outra clínica.

### Negativas

- Foi preciso criar um jeito de rodar as migrations em todos os schemas e de criar o schema quando uma clínica nova entra (ata do kickoff, linha 62), o que deu origem aos comandos `tenants:migrate` (`797ec44`) e `tenants:criar` (`47031f4`).
- Migration nova de tabela da clínica tem de ir para `database/migrations/tenant`; se for para a pasta normal, "a tabela é criada só no `public` e a tela quebra" (`docs/ARQUITETURA.md`, linha 37).
- O tempo de migration cresce com o número de clínicas e o deploy passa por um estado misto, com parte das clínicas no schema novo e parte no antigo (ata de 2022-05-20, `contexto/atas/2022-05-20-reuniao-tenancy.md`, linhas 16 e 17). No deploy de 12/04/2022, o `tenants:migrate` levou 5h30 para passar por 380 schemas e clínicas ficaram com erro 500 (mesma ata, linha 12).

## Evidências

- Critério da data: a Data é a da ata do kickoff, de 2019-04-02, que registra a decisão como "Decidido" (linha 57). Não há commit anterior a ela com esse modelo; o primeiro é `3b304c1`, de 2019-05-06.
- Commits: `3b304c1` (início da tenancy, 2019-05-06), `7a4da6a` (schema por clínica, middleware e migrations separadas, 2019-05-08), `797ec44` (`tenants:migrate`, 2019-05-10), `47031f4` (`tenants:criar`, 2019-05-17), `827b1b7` (remoção do modelo, 2022-06-28).
- Ata do kickoff: `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3 (linhas 53 a 62).
- Ata da reunião de multi-tenancy: `contexto/atas/2022-05-20-reuniao-tenancy.md` (linhas 12, 16 e 17).
- Documento de arquitetura: `docs/ARQUITETURA.md` (linhas 21 a 37).
- Caminhos históricos, existentes nos commits indicados e removidos depois: `app/Http/Middleware/DefinirSchemaTenant.php` (`7a4da6a`), `app/Console/Commands/TenantsMigrate.php` (`797ec44`), `database/migrations/tenant` (`7a4da6a`).
