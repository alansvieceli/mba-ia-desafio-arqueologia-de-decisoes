# ADR-010: Anexos no S3 com URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:**
  - depends on [ADR-009](ADR-009-migracao-para-aws.md)

## Contexto

Até então os anexos (exames e documentos enviados pela recepção) ficavam no disco local do servidor. Em 2021-08-10, Thiago Fonseca avisou que tinha subido, no fim do dia anterior, "a segunda instância da aplicação atrás do balanceador" (`contexto/slack/arquitetura.md`, linha 113), conforme a [ADR-009](ADR-009-migracao-para-aws.md). Marcos Teixeira relatou que a Clínica Movimento dizia que "o anexo sumiu": o exame que a recepção subiu de manhã dava 404 ao abrir, e ele só reproduzia o erro "uma vez sim uma vez não" (linhas 114 e 115).

Juliana Prado explicou que o anexo ia para o disco local do servidor, de modo que o upload caía numa instância e o download na outra (linha 116). Rafael Lima pediu para tirar a segunda instância por enquanto (linha 119), e Thiago confirmou que voltaram para uma (linha 120). Na mesma conversa apareceu um segundo problema, de login, tratado separadamente na [ADR-011](ADR-011-sessoes-no-redis.md).

## Opções consideradas

1. **Guardar os anexos no S3 e entregar o download por URL pré-assinada.** Escolhida. Rafael: "anexos vão pro S3. download por URL pré-assinada (temporaryUrl), expirando em poucos minutos. o arquivo nunca fica público" (linha 121).

As fontes não registram outras opções avaliadas, como um disco compartilhado entre as instâncias; ver Needs Input.

## Decisão

Os anexos passam a ser gravados em um bucket S3, e o download é feito por uma URL pré-assinada de curta duração, sem tornar o arquivo público (Slack #arquitetura, 2021-08-10, linha 121).

A divisão do trabalho, na mesma conversa:

- Thiago cria o bucket "com bloqueio de acesso público e criptografia, e uma role pra aplicação só com put/get nele" (linha 123), e o disco S3, com MinIO no compose de desenvolvimento, e um comando para copiar os anexos que já estavam no disco local (linha 125).
- Juliana faz "o código do upload e do download" (linha 124).

O que o código mostra, em ordem de data:

- `72295a3` (2021-08-10, "disco s3 e serviço s3 local no compose") adiciona a biblioteca league/flysystem-aws-s3-v3 ao `composer.json` e os serviços `s3` (imagem MinIO) e `s3-bucket` ao `docker-compose.yml`, com o bucket `horalis-anexos` no `.env.example`.
- `1eec607` (2021-08-11, "anexos no s3 com url temporária") cria `app/Anexos/ArmazenamentoAnexos.php`, com o disco `s3` e a validade da URL de 10 minutos, e troca em `app/Http/Controllers/AnexoController.php` o download direto por um redirecionamento para a URL temporária.
- `220dd2e` (2021-08-12, "comando para migrar anexos locais para o s3") adiciona o comando de cópia dos anexos já existentes. Ele foi removido depois, em `d7a7363` ("remove comandos de migração já executados").

Thiago registrou em 2021-08-12 que o bucket e a role estavam prontos em produção (linha 127) e que o comando `anexos:migrar-para-s3` copia "arquivo por arquivo e atualiza o caminho no banco" (linha 128).

## Consequências

### Positivas

- O teste feito em 2021-08-18, alternando a instância no upload e no download, passou: "testei upload e download alternando instância, tudo ok" (Marcos, linha 132). Nesse dia as duas instâncias voltaram ao balanceador (Thiago, linha 131).
- Os anexos já existentes foram copiados, "uns 41 mil arquivos" (Thiago, linha 131), e os arquivos do disco local foram apagados em 2021-08-19, depois de conferir as contagens (Juliana, linhas 133 e 134).

### Negativas

- Foi preciso copiar os anexos existentes para o S3 e atualizar o caminho de cada um no banco, o que exigiu um comando próprio (linha 128; `220dd2e`).
- A URL de download expira: a validade é de 10 minutos no código (`VALIDADE_MINUTOS` em `app/Anexos/ArmazenamentoAnexos.php`, `1eec607`).
- Para o desenvolvimento local, o endereço usado na URL assinada precisa ser configurável à parte do endereço interno do S3: `1eec607` adiciona `AWS_PUBLIC_ENDPOINT` ao `.env.example` e `endpoint_publico` ao `config/filesystems.php`.

## Needs Input

- Foram avaliadas alternativas ao S3 (por exemplo, um disco compartilhado entre as instâncias) e por que o S3 foi escolhido sobre elas? Nenhuma fonte registra; a conversa apresenta o S3 direto como solução (linha 121).

## Evidências

- Critério da data: a Data é a do primeiro registro da decisão, o Slack de 2021-08-10 (linha 121, 11:05). O commit `72295a3` é do mesmo dia (10:40), antes dessa mensagem; os demais commits citados são posteriores (`1eec607` em 2021-08-11 e `220dd2e` em 2021-08-12).
- Commits: `72295a3` (2021-08-10), `1eec607` (2021-08-11), `220dd2e` (2021-08-12), `d7a7363` (remoção do comando de migração).
- Slack #arquitetura: `contexto/slack/arquitetura.md`, linhas 113 a 116, 119 a 121, 123 a 125, 127, 128 e 131 a 134.
- Arquivos no repositório atual: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `docker-compose.yml`.
- Arquivo histórico, presente em `220dd2e` e removido em `d7a7363`: `app/Console/Commands/MigrarAnexosParaS3.php`.
