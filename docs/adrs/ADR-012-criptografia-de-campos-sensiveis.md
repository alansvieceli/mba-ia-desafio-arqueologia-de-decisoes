# ADR-012: Criptografia de campos sensíveis

- **Status:** Accepted
- **Data:** 2022-05-04

## Contexto

Em 2022-05-03, Paula Mendes, encarregada de dados (DPO) em consultoria externa, respondeu por escrito à consulta da Horalis sobre unificar os dados das clínicas, hoje cada uma em seu próprio espaço no banco ([ADR-002](ADR-002-schema-por-clinica.md)), em uma base única (`contexto/emails/2022-05-03-dpo-criptografia.md`, linhas 14 e 17). Segundo ela, unificar não é proibido pela LGPD, mas muda o nível de proteção que "vem de graça" pela separação (linha 14). A orientação foi que as notas clínicas, dado de saúde e portanto sensível, e o CPF dos pacientes sejam gravados já criptografados pela aplicação, campo a campo (linha 17).

A recepção busca paciente por CPF o tempo todo, e o CPF criptografado não pode ser pesquisado diretamente (linha 23).

## Opções consideradas

1. **Criptografia por campo na aplicação (CPF e notas clínicas), com um hash com chave do CPF para a busca.** Escolhida. A DPO descreveu um valor calculado a partir do número com uma chave secreta, que dá sempre o mesmo resultado para o mesmo CPF e não permite voltar ao número; a busca compara esse valor, e a chave fica separada do banco (linha 23). Rafael Lima respondeu em 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu" (linha 52).
2. **Contar só com a criptografia em repouso do banco gerenciado.** A DPO registrou que o banco na AWS já tinha criptografia de disco, que deve continuar, mas que ela protege contra outro tipo de risco (levar o disco ou um backup) e não contra acesso pela aplicação nem contra consultas; com tudo numa base só, qualquer pessoa ou rotina com acesso ao banco, ou uma consulta mal escrita que traga registros de outra clínica, enxerga os dados em texto claro (linha 20).
3. **Criptografar depois da unificação.** A DPO se posicionou contra fazer as duas coisas ao mesmo tempo e contra "criptografar depois" (linha 26).

As fontes não registram outras opções avaliadas; ver Needs Input.

## Decisão

CPF e notas clínicas passam a ser gravados criptografados pela aplicação, e a busca por CPF passa a usar uma coluna com o hash com chave do CPF. Essa criptografia vem antes da unificação dos dados das clínicas (e-mail de 2022-05-03, linhas 17, 23 e 26; resposta de 2022-05-04, linha 52; encaminhamento à equipe, linha 65).

Na reunião de 2022-05-20, a ata registrou essa criptografia como condição para a migração para a base única: `cpf` e `notas_clinicas` com o cast `encrypted` do Laravel, coluna `cpf_hash` (HMAC-SHA256 com chave própria) para a busca por CPF e dados existentes convertidos em todos os schemas (`contexto/atas/2022-05-20-reuniao-tenancy.md`, linhas 66 a 70). A mudança de modelo de tenancy em si é tratada na [ADR-013](ADR-013-schema-unico-com-tenant-id.md).

O que o código mostra:

- `1be1d22` (2022-05-10, "criptografia de cpf e notas clínicas") coloca o cast `encrypted` em `cpf` no modelo `app/Models/Paciente.php` e em `notas_clinicas` no modelo `app/Models/Agendamento.php`, e inclui uma migration que altera a coluna de CPF para `text`.
- `98ff77d` (2022-05-12, "busca de paciente por cpf com hash") cria `app/Criptografia/HashCpf.php`, que calcula `hash_hmac('sha256', ...)` sobre os dígitos do CPF com a chave da configuração `cpf_hash_key` (lida da variável CPF_HASH_KEY em `config/app.php`), adiciona a coluna `cpf_hash` e faz o modelo `app/Models/Paciente.php` preencher o hash ao gravar o CPF. A busca em `app/Http/Controllers/PacienteController.php` compara `cpf_hash`.
- `1896d92` (2022-05-17, "comando para criptografar dados existentes") cria o comando `app/Console/Commands/CriptografarDadosPacientes.php` (`pacientes:criptografar`), que criptografa o CPF e as notas clínicas gravados antes da criptografia por campo e preenche `cpf_hash`, passando por todos os schemas de clínica.
- `0b019de` (2022-05-24, "criptografia de campos e busca por cpf") adiciona `tests/Feature/CriptografiaTest.php` e `tests/Unit/HashCpfTest.php`.

Alterações do mesmo commit `1be1d22` que o e-mail da DPO e a ata não mencionam, registradas aqui como fato do código: troca de `Carbon` por `CarbonImmutable` no controller de agendamentos, método `cpfFormatado()` em `Paciente`, `cpf` incluído em `$hidden` e, em `Agendamento`, o campo `notas_clinicas` incluído em `$fillable`, na validação do controller e no formulário de criação de agendamento. Ver Needs Input.

## Consequências

### Positivas

- A recepção continua buscando paciente por CPF: a busca compara `cpf_hash` (e-mail, linha 23; `98ff77d`, `app/Http/Controllers/PacienteController.php`).
- A criptografia é a mitigação registrada na ata para o aumento do peso dos dados sensíveis em texto claro quando a separação física deixa de existir (`contexto/atas/2022-05-20-reuniao-tenancy.md`, linhas 60 e 66).
- Os dados existentes passaram a ter um comando de conversão (`1896d92`). A ata de 2022-05-20 registra que os casts e o `cpf_hash` estavam em produção desde 17/05 (Rafael e Juliana) e que faltava confirmar que o comando rodou em todos os schemas sem pendência (linha 72).

### Negativas

- O CPF criptografado não pode ser pesquisado diretamente, o que exigiu a coluna adicional `cpf_hash` e a chave própria do cálculo (e-mail, linha 23; `98ff77d`).
- A criptografia de disco do banco gerenciado, mantida, não cobre acesso pela aplicação nem consultas, por isso não substitui a criptografia por campo (e-mail, linha 20).

## Needs Input

- Foram avaliadas outras abordagens de criptografia de campo (por exemplo, criptografia no banco ou outro esquema de busca por CPF), e por que o cast `encrypted` do Laravel foi escolhido? O e-mail e a ata descrevem a abordagem escolhida e as duas alternativas citadas na seção de opções, nada além.
- Por que o commit `1be1d22` incluiu, além da criptografia, a troca para `CarbonImmutable`, o método `cpfFormatado()` e o campo `notas_clinicas` no formulário e na validação de agendamentos? Nenhuma fonte registra o motivo.
- Onde fica guardada a chave de CPF_HASH_KEY em produção, separada do banco como pediu a DPO? Em `98ff77d`, o arquivo .env.example passou a trazer um valor preenchido para CPF_HASH_KEY, e nenhuma fonte descreve a gestão da chave em produção.

## Evidências

- Critério da data: a Data é a do primeiro registro da decisão, a resposta de Rafael Lima de 2022-05-04, 09:15 (`contexto/emails/2022-05-03-dpo-criptografia.md`, linha 52). O pedido da DPO é de 2022-05-03, 17:42 (linhas 7 e 14 a 26), e o primeiro commit, `1be1d22`, é de 2022-05-10.
- Commits: `1be1d22` (2022-05-10), `98ff77d` (2022-05-12), `1896d92` (2022-05-17), `0b019de` (2022-05-24).
- E-mail: `contexto/emails/2022-05-03-dpo-criptografia.md`, linhas 7, 14, 17, 20, 23, 26, 52 e 65.
- Ata: `contexto/atas/2022-05-20-reuniao-tenancy.md`, linhas 60 e 66 a 72.
- Arquivos no repositório atual: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `app/Http/Controllers/PacienteController.php`, `config/app.php`, `tests/Feature/CriptografiaTest.php`, `tests/Unit/HashCpfTest.php`.
