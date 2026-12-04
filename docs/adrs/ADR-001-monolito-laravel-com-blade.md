# ADR-001: Monólito Laravel com telas em Blade

- **Status:** Accepted
- **Data:** 2019-04-01

## Contexto

O Horalis nasceu em abril de 2019 como um MVP de agenda para clínicas parceiras, com prazo de três meses e uso em produção no começo de julho (ata do kickoff técnico, `contexto/atas/2019-04-02-kickoff-tecnico.md`, linha 28). A mesma ata, seção 2 (linhas 32 a 44), registra os motivos da forma de construir o sistema:

- o time (Rafael e Juliana) domina PHP e Laravel e já entregou projetos assim;
- com três meses de prazo, não havia espaço para aprender uma stack nova nem para manter dois projetos (API e front);
- as telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica.

A mesma ata cita o Postgres como banco ("o Rafael já deixou configurado", linha 47). Isso é registrado aqui como fato de contexto, não como decisão desta ADR.

## Opções consideradas

1. **Monólito PHP com Laravel e telas renderizadas no servidor em Blade.** Escolhida.
2. **Back-end em Node com uma SPA em React.** Descartada na ata porque ninguém do time tinha experiência real com essa combinação e o prazo do MVP não comportava a curva de aprendizado. A ata registra que Rafael achou possível rever a escolha no futuro, se houvesse aplicativo ou front-end mais rico.

## Decisão

Construir o Horalis como um monólito em PHP com Laravel, com as telas renderizadas no servidor em Blade e sem front-end separado. O commit `92b00f0` ("remove frontend do skeleton, vamos de blade puro", 2019-04-01) tira o front-end do esqueleto do framework e fixa essa escolha no código.

## Consequências

### Positivas

- Um único projeto, sem manter API e front separados, para os quais, segundo a ata, com três meses de prazo "não há espaço" (linha 39).
- O time trabalha com a stack que domina (ata, linha 38).

### Negativas

- Interface mais dinâmica ou aplicativo próprio exigiria reavaliar a escolha, como a ata antecipa (linha 43).

## Needs Input

- Qual foi o motivo da escolha do Postgres e quais alternativas de banco foram avaliadas? As fontes disponíveis só informam que o Rafael já o havia configurado.

## Evidências

- Critério da data: a Data é a do commit da decisão (`92b00f0`, 2019-04-01); a ata de 2019-04-02 registra os motivos.
- Commits: `c5c258b` (projeto inicial em Laravel 5.8, 2019-04-01), `92b00f0` (Blade puro, 2019-04-01), `5a498bb` (layout base do painel em Blade, 2019-04-04).
- Ata do kickoff: `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2 (linhas 32 a 44) e linha 47 (Postgres).
- Arquivos: `composer.json` (dependência do Laravel), `routes/web.php` (rotas das telas), `resources/views` (telas em Blade).
