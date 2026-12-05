# Arqueologia de Decisões da Horalis: como conduzi a IA

Enunciado original do desafio: https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes

Este README conta como o trabalho foi feito: quais ferramentas usei, em que ordem, quais prompts enviei, onde a IA errou e como o erro foi pego. O resultado está em `docs/adrs/`, `docs/HLD.md` e `docs/c4/`. O código, a configuração e os rastros em `contexto/` não foram alterados.

## Ferramentas de IA e papel de cada uma

| Ferramenta | Papel |
| --- | --- |
| Claude Code, com quatro agentes em sequência (analista, planejador, implementador e revisor) | O analista leu o enunciado e montou o inventário de requisitos e critérios de aceite. O planejador o transformou em tarefas por fase, cada uma com critério de pronto verificável. O implementador redigiu ADRs, índice, HLD e C4, uma tarefa por vez. O revisor reexecutou os critérios de cada tarefa e apontou erros. |
| git (`log`, `show`, `cat-file`, `grep`) | Fonte de prova. Todo hash, data e caminho citado nas ADRs foi conferido com ele, e não com a memória da IA. |
| PlantUML 1.2026.10 com Java 21, rodado localmente | Compilar os diagramas C4 (`-checkonly`) antes de aceitá-los. |
| mermaid-cli (`npx @mermaid-js/mermaid-cli`) | Renderizar o bloco Mermaid do índice das ADRs para validar a sintaxe. |
| Script local de verificação em bash/awk (não versionado) | Checar o formato das ADRs, a existência de cada hash e caminho citados, as relações entre ADRs, o Mermaid e os diagramas. |

A IA redigiu e conferiu. As decisões de escopo foram minhas, por exemplo quais candidatos viram ADR e quais ficam de fora (as respostas estão no prompt do plano, abaixo).

## Como organizei o trabalho

Ordem das fontes e das partes, como foi feita:

1. Enunciado do desafio, para gerar o inventário de requisitos e critérios de aceite.
2. Inventário e enunciado, para gerar o plano de tarefas por fase.
3. Conferência do ambiente: o commit base, o clone completo com histórico e a compilação de um C4 mínimo.
4. Histórico git, atas, e-mail, Slack e postmortem em `contexto/`, junto com o código atual, para escrever as 14 ADRs, uma tarefa por vez. Cada ADR foi revisada antes de seguir. Ao final, uma conferência cruzada do conjunto (relações entre ADRs e coerência das frases com as fontes).
5. Índice das ADRs: tabela, Mermaid das relações e lista dos candidatos que não viraram ADR, cada um julgado pela regra dos 3 Es (estrutural, evidente, estável).
6. HLD do sistema no HEAD, conferido no código atual. O que não dá para provar no código está marcado como inferência, com a evidência, ou como "não registrado".
7. Diagramas C4: o nível 1 primeiro, compilado cedo para pegar problema de ferramenta, depois os níveis 2 e 3.
8. Este README, por último.
9. Auditoria final: reexecutei os critérios de aceite num clone limpo, como o avaliador faria. Dela saíram o rebaixamento de uma ADR (o tenant da API pelo dono do token, que a ata e a ADR-013 já decidiam) e a renumeração das ADRs seguintes, que levou o conjunto de 16 para 15 decisões. Uma conferência posterior rebaixou também a remoção da classe de e-mail (código sem uso desde a ADR-014, que passou a registrar a saída do e-mail), e o conjunto ficou com 14 decisões. O README foi revisto depois disso.

Cada tarefa seguia o mesmo ciclo: o implementador fazia, rodava os critérios de pronto, o revisor reexecutava tudo de forma independente e os achados voltavam como correção. Algumas tarefas (a ADR-001, a ADR-004 e a ADR-013, por exemplo) voltaram por esse caminho.

## Prompts

Os textos abaixo foram os enviados aos agentes, na ordem. Troquei apenas nomes de arquivos internos de trabalho, códigos de tarefa e de questão por termos entre colchetes, porque esses arquivos não fazem parte da entrega.

Análise (agente analista):

```text
Analise o desafio deste repositório. Enunciado congelado em [arquivo do enunciado]. Gere [arquivo de análise] seguindo integralmente o seu processo e autoverificação.
```

Plano (agente planejador), com as minhas respostas às questões em aberto da análise:

```text
Gere [arquivo de plano] a partir de [arquivo de análise] e [arquivo do enunciado], seguindo seu processo e autoverificação. Orientação do usuário (respostas às questões em aberto da análise):
- [questões 5 e 7]: separar quando couber. REST/versionamento e Sanctum em duas ADRs; sessão no Redis em ADR própria se houver vaga até o teto de 16, senão na lista de não-ADR com justificativa; nunca juntar S3 com Redis.
- [questão 8]: no máximo uma ADR. Só o tenant pelo dono do token vira ADR com Needs Input e relação amends com a tenancy; evento AgendamentoStatusAlterado e Sentry vão para a lista de não-ADR com justificativa.
- [questões 6 e 11]: WhatsApp com fallback faz amends na ADR de canais/SMS; a remoção do e-mail ganha ADR própria com Needs Input.
- [questão 1]: commit do base = 683762f.
- Demais questões (2, 3, 4, 9, 10, 12): use as suposições padrão da análise.
```

Primeira ADR (agente implementador):

```text
Execute a tarefa [da primeira ADR] de [arquivo de plano] seguindo seu processo. Autorização de commit: NÃO. Ao registrar em [arquivo de progresso], use títulos `###` (o arquivo deve manter exatamente 4 seções `##`); se a IA errou alguma afirmação desmentida por evidência, registre na seção "Erros da IA". Na resposta final, liste os arquivos versionados alterados por esta tarefa.
```

Primeira metade do HLD (agente implementador):

```text
Execute a tarefa [da primeira metade do HLD] de [arquivo de plano] seguindo seu processo (primeira metade de `docs/HLD.md`, o sistema como está HOJE no HEAD). Cada afirmação do HLD deve sair do código atual (arquivo:linha conferido) ou de ADR vigente/rastro citado; o que for inferência (ex.: scheduler como contêiner próprio em produção, [premissa do plano]) deve vir marcado como inferência com a evidência. Confirme fatos no HEAD (`docker-compose.yml`, `composer.json`, `routes/`, `app/`, `config/`), não na análise. Links para ADRs com os nomes de arquivo reais em `docs/adrs/`. Deixe claro no topo o que [a segunda metade] completará, sem placeholders que soem como conteúdo. Só o scratchpad para temporários, nunca `/tmp`. Em [arquivo de progresso] use `###` (manter 4 seções `##`); em "Erros da IA" só afirmações desmentidas por evidência. Autorização de commit: NÃO. Na resposta final, liste os arquivos versionados alterados.
```

As demais tarefas de implementação usaram o mesmo molde dos dois últimos prompts, trocando a tarefa.

## Erros da IA que eu peguei

Formato: afirmação da IA | evidência que denunciou | correção.

1. **`scripts/crontab` "não aparece no histórico".** A ADR-004 (rascunho) dizia isso, e a conclusão da IA era que o arquivo nunca existiu. A revisão desmentiu: `git log --all --format='%h %ad %s' --date=short -- scripts/crontab` lista `48fa4b5` (2019-06-25, "script de deploy na vps") e `cad4e26` (2021-06-08, "chore: remove script de deploy da vps"). O plano estava certo e a IA errou ao ler o histórico. Correção: a ADR-004 (linha 48) agora diz que o arquivo não existe em `2187466`, foi adicionado em `48fa4b5` e removido em `cad4e26`.

2. **`search_path` em `config/database.php`.** A ADR-013 (rascunho) dizia que o histórico do arquivo "só mostra `c5c258b` e `9cae2ef`" mexendo no `search_path`. Evidência: `git log main -- config/database.php` lista cinco commits (`97ab0bf`, `9cae2ef`, `2fb26b9`, `5f57d55`, `c5c258b`), e `git show c5c258b:config/database.php | grep -c search_path` dá `0`. O `'search_path' => 'public'` (linha 77 do arquivo atual) entrou só em `9cae2ef` (2022-09-13, upgrade para Laravel 9). Correção: a ADR-013 (linha 41) passou a dizer que a configuração foi introduzida em `9cae2ef` e que nenhum dos seis commits da migração altera o arquivo.

3. **Consequências sem fonte na ADR-001.** A primeira versão trazia "construir, testar e publicar" e "mesmo deploy" como consequências. A ata do kickoff (`contexto/atas/2019-04-02-kickoff-tecnico.md`, linhas 38-39) só registra que o time domina PHP e Laravel e que, com três meses, "não há espaço" para aprender stack nova nem para manter dois projetos. Os itens foram removidos ou presos a essas linhas. Na mesma revisão, a data da ADR (2019-04-01, commit `92b00f0`) era anterior à ata (2019-04-02), sem explicação. O critério passou a constar nas Evidências e foi usado nas ADRs seguintes.

4. **Causa do disco cheio na ADR-003.** O rascunho dizia que o disco da VPS chegou a 85% "por causa de dumps antigos de backup". `contexto/slack/arquitetura.md`, linhas 68-71, só diz "tem dump velho lá, limpo hoje" e depois "52% agora": a causa do uso não é afirmada. Corrigi antes de salvar. Na conferência cruzada vi ainda que o "52%" é de 2020-05-11 (linha 71), e não de 2020-05-06 (linha 69).

5. **`9356b12` classificado como decisão nova.** Ao escrever as ADRs, a IA tratou o commit `9356b12` (2022-07-12, "fix(api): tenant identificado pelo dono do token") como uma decisão própria, com ADR e relação de emenda à de tenancy, e manteve a classificação mesmo depois de ver a ata de 2022-05-20 (`contexto/atas/2022-05-20-reuniao-tenancy.md`, linha 52: "ou do token, na API"). A auditoria final, feita sobre um clone limpo, mostrou que a ata (linha 52) e a Decisão da ADR-013 já decidiam o token, e que o commit tem prefixo `fix`: `git show 827b1b7` troca o middleware das rotas da API por um que lê o cabeçalho X-Clinica, e `git show 9356b12` remove esse middleware e volta ao token. Correção: a ADR foi removida, o caso virou candidato no índice, porque a decisão já era a da ADR-013, o episódio dos dois commits passou para a ADR-013 como fato do código, e as ADRs seguintes foram renumeradas (14 e 15).

6. **Upgrade de Redis no índice.** O plano listava "upgrades Laravel/PHP/Postgres/Redis (`40d1dc9`, `c83bd4a`)". `git show 40d1dc9 -- composer.json` sobe PHP e Laravel e, no que toca Redis, só muda a biblioteca cliente `predis/predis` de ^2.0 para ^2.2, e `c83bd4a` só troca `postgres:15-alpine` por `postgres:16-alpine`. Nenhum dos dois muda o Redis servidor. A linha do índice cita só Laravel, PHP e Postgres.

Houve também erros menores, do tipo "caminho entre crases que não existe no histórico" (por exemplo `.env`, que não está versionado, na ADR-004). O script de verificação os pegou, e as crases foram removidas.

## Como navegar a entrega

Ordem de leitura sugerida: índice, ADRs, HLD, C4.

| Arquivo | O que tem |
| --- | --- |
| `docs/adrs/README.md` | Porta de entrada: linha do tempo das 14 ADRs, diagrama Mermaid das relações entre elas e a lista dos candidatos avaliados que não viraram ADR, cada um com a justificativa pelos 3 Es. |
| `docs/adrs/ADR-001-*.md` a `ADR-014-*.md` | Uma decisão por arquivo: contexto, opções, decisão, consequências e evidências (hashes e caminhos). O que as fontes não respondem fica em `Needs Input`. |
| `docs/HLD.md` | O sistema como está no HEAD: objetivo, arquitetura, componentes, fluxo, dados, interfaces, escalabilidade, segurança, observabilidade e riscos. Inferências e lacunas aparecem marcadas. |
| `docs/c4/horalis-c1.puml` | C4 nível 1, contexto. |
| `docs/c4/horalis-c2.puml` | C4 nível 2, containers. |
| `docs/c4/horalis-c3.puml` | C4 nível 3, componentes. |

Fora desses arquivos, o repositório está como veio do repositório base. `docs/ARQUITETURA.md`, `docs/postmortems/` e `contexto/` são as fontes que usei, e as ADRs as citam com linha quando útil.

Limitações: os diagramas C4 foram compilados localmente, mas não os conferi renderizados no GitHub. O Mermaid foi validado com mermaid-cli, e não no renderizador do GitHub.
