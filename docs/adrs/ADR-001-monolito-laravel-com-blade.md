# ADR-001: Monólito Laravel com telas renderizadas no servidor em Blade

- **Status:** Accepted
- **Data:** 2019-04-01
- **Decisores:** Rafael Lima (CTO), Juliana Prado (desenvolvedora), com Helena Duarte (CEO) na reunião de kickoff
- **Relações:** nenhuma declarada nesta ADR.

> **Sobre a data:** o commit `92b00f0` ("remove frontend do skeleton, vamos de blade puro") é de 2019-04-01, um dia antes da ata do kickoff (2019-04-02) que registra a decisão com motivos e alternativas. A data adotada é a do primeiro registro, o commit. A ata formalizou o que já estava sendo feito.

## Contexto

A Horalis nasceu como um MVP de três meses para três clínicas parceiras (Clínica Movimento, Odonto Vila Mariana e Clínica Integrar). O prazo era "inegociável", porque a primeira mensalidade das parceiras começava a contar em julho de 2019. O escopo era de formulários e listagens: agenda por profissional, cadastro de pacientes, marcação e cancelamento pela recepção, lembrete por e-mail e um relatório simples. O time técnico tinha duas pessoas, Rafael e Juliana, que segundo a ata "domina[m] PHP e Laravel e já entregou projetos assim".

## Opções consideradas

1. **Monólito em PHP/Laravel com telas renderizadas no servidor em Blade, sem front-end separado.**
2. **Back-end em Node com uma SPA em React.**

## Decisão

Opção 1. Um único projeto Laravel (5.8 na época), com as telas em Blade e o visual vindo de um CSS simples (`public/css/painel.css`), sem build de JavaScript. O scaffolding de front-end do skeleton (Vue, Sass, Laravel Mix) foi removido no mesmo dia em que o projeto foi criado.

Motivos registrados na ata do kickoff:

- o time domina PHP e Laravel;
- com três meses de prazo, não havia espaço para aprender uma stack nova nem para manter dois projetos (API + front);
- as telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica.

A opção 2 foi descartada porque "ninguém do time tem experiência real com essa combinação e o prazo do MVP não comporta a curva de aprendizado". Rafael ressalvou que "pode fazer sentido rever no futuro se houver app ou front mais rico, mas não agora".

## Consequências

### Positivas

- Um só projeto para construir, testar e publicar. O MVP entrou no ar para as três parceiras em 2019-07-01 (Slack #arquitetura).
- O mesmo monólito absorveu, sem criar um novo serviço, a API do app do paciente em 2021 ([ADR-009](ADR-009-api-rest-versionada-na-url.md)), a fila de lembretes ([ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)) e o scheduler.
- O framework foi atualizado em etapas sem trocar de stack: Laravel 6 (`5f57d55`), 8 (`2069974`), 9 (`9cae2ef`) e 10 (`40d1dc9`).

### Negativas

- Não existe front-end rico. Toda interação do painel é um ciclo requisição/resposta de página inteira.
- Quando veio o app do paciente, foi preciso criar uma segunda interface (API JSON) ao lado das telas Blade. Hoje o monólito atende os dois públicos.
- Painel, API, worker e scheduler compartilham código e são publicados juntos. Uma migration com problema afeta os dois públicos ao mesmo tempo, como mostra o postmortem de 2022-04-12.

## Needs Input

- O `docs/ARQUITETURA.md` (2019) lista como próximo passo "separar a agenda num microsserviço em 2020, quando o número de clínicas justificar". Isso nunca aconteceu: no HEAD, a agenda continua no monólito, e em 2025 a disponibilidade virou só uma classe interna (`app/Agenda/Disponibilidade.php`, commit `e3b2252`). **Needs Input:** nenhuma fonte diz se o plano do microsserviço foi abandonado de forma explícita, nem por quê.

## Evidências

- **Commits:** `c5c258b` (projeto inicial, Laravel 5.8), `92b00f0` (remove o front-end do skeleton: "vamos de blade puro"), `5a498bb` (layout base do painel), `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9` (upgrades sem troca de stack).
- **Arquivos:** `composer.json`, `resources/views/layouts/painel.blade.php`, `public/css/painel.css`, `routes/web.php`, `webpack.mix.js` (removido em `92b00f0`).
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Stack e forma de construir o sistema"), `docs/ARQUITETURA.md` (seção "Visão geral"), `contexto/slack/arquitetura.md` (2019-07-01, MVP no ar).
