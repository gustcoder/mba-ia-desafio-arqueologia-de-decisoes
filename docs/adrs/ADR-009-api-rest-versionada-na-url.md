# ADR-009: API REST do app do paciente, versionada na URL (`/api/v1`), dentro do monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO) e Beatriz Nogueira, com Marcos Teixeira e Juliana Prado
- **Relações:**
  - depends on [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto

Em 2021-02-17, Rafael e Beatriz fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então "tudo é Blade" ([ADR-001](ADR-001-monolito-laravel-com-blade.md)). O app seria distribuído pelas lojas, e "app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada" (Beatriz).

## Opções consideradas

Onde a API mora:

- **No mesmo monólito, em `routes/api.php`**, a opção adotada. **Needs Input:** nenhuma alternativa, como um serviço separado, aparece nas fontes. É uma afirmação do Rafael ("a api mora no mesmo monolito").

Como versionar:

1. **Versão na URL (`/api/v1/...`)**, a proposta da Beatriz.
2. **Versão no cabeçalho**, sugerida por Marcos como mais "correta".

Estilo da API:

- **REST**, a opção adotada. **Needs Input:** o `docs/ARQUITETURA.md` (2019) previa "App do paciente em React Native, consumindo uma API GraphQL". Na discussão de 2021 o GraphQL não aparece, e nenhuma fonte explica por que foi deixado de lado.

## Decisão

API REST no mesmo monólito, com a versão na URL: "fechado: REST, /api/v1" (Rafael). Motivos:

- contrato estável para apps antigos: "a gente não pode quebrar contrato. se mudar muito, vira /api/v2 e a v1 continua viva até o pessoal atualizar";
- versão na URL e não no cabeçalho porque "é mais fácil de enxergar no log e de rotear. e no app é só a base url" (Beatriz). Rafael fechou com "vai de URL. simples".

## Consequências

### Positivas

- `/api/v1` entrou em produção em 2021-03-24. O app 3.0 (2023-08-01) "continua usando /api/v1, não precisou de v2" (Slack #arquitetura).
- O contrato foi crescendo de forma compatível: paginação (`1cd87ff`), profissional e serviço no agendamento (`5da94bb`), convênio (`bc6e413`) e reagendamento como campo opcional `reagendar_de` no mesmo `POST /api/v1/agendamentos` (`09c6423`).

### Negativas

- O compromisso de não quebrar o contrato limita mudanças na v1. Uma mudança incompatível exigiria manter duas versões ao mesmo tempo.
- API e painel dividem o mesmo processo e o mesmo deploy. No incidente de 2022-04-12, os dois caíram juntos (postmortem).
- A documentação do contrato ficou fora do repositório (workspace do Postman), e o link chegou a quebrar (Slack, 2022-01-19).

## Evidências

- **Commits:** `e75f608` (login do paciente por token), `c1f87bc` (horários livres), `5d1b376` (agendamentos do paciente), `b267361` (cancelamento pelo app), `4f09b9c` (testes da v1), `1cd87ff` (paginação), `09c6423` (reagendamento pelo app).
- **Arquivos:** `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Http/Resources/AgendamentoResource.php`.
- **Rastros:** `contexto/slack/arquitetura.md` (2021-02-17, 2021-02-22, 2021-03-24, 2022-01-19, 2023-08-01), `docs/ARQUITETURA.md` (seção "Próximos passos").
