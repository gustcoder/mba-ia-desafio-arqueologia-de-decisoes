# Decisões arquiteturais da Horalis (2019–2025)

Esta pasta é a porta de entrada para entender **por que** a Horalis é como é. Cada ADR registra uma única decisão reconstruída a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`). O formato é o MADR, com os status do curso.

- O que as fontes não respondem está marcado como **`Needs Input`**.
- Quando as fontes divergem, a ADR registra a divergência e a fonte adotada.
- Para o retrato da arquitetura **de hoje**, veja o [`docs/HLD.md`](../HLD.md) e os diagramas em [`docs/c4/`](../c4/).

## Linha do tempo

| # | Título | Status | Data | Relações |
|---|---|---|---|---|
| [ADR-001](ADR-001-monolito-laravel-com-blade.md) | Monólito Laravel com telas renderizadas no servidor em Blade | Accepted | 2019-04-01 | — |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | PostgreSQL como banco de dados | Accepted | 2019-04-01 | — |
| [ADR-003](ADR-003-hospedagem-em-vps-unica.md) | Hospedagem de produção em uma única VPS | Superseded | 2019-04-02 | superseded by ADR-011 |
| [ADR-004](ADR-004-isolamento-por-schema-por-clinica.md) | Isolamento de dados com um schema PostgreSQL por clínica | Superseded | 2019-04-02 | depends on ADR-002; superseded by ADR-015 |
| [ADR-005](ADR-005-lembretes-sincronos-por-comando-agendado.md) | Envio síncrono de lembretes por um comando agendado no cron | Superseded | 2019-06-03 | superseded by ADR-006 |
| [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md) | Fila no Redis com worker dedicado para os lembretes | Accepted | 2020-02-12 | supersedes ADR-005 |
| [ADR-007](ADR-007-interface-de-canal-para-lembretes.md) | Interface `CanalLembrete` para desacoplar o job dos canais de envio | Accepted | 2020-03-10 | depends on ADR-006 |
| [ADR-008](ADR-008-lembretes-por-sms-via-twilio.md) | Lembretes por SMS via Twilio no lugar do e-mail | Accepted | 2020-03-10 | depends on ADR-007; amended by ADR-016 |
| [ADR-009](ADR-009-api-rest-versionada-na-url.md) | API REST do app do paciente, versionada na URL (`/api/v1`), dentro do monólito | Accepted | 2021-02-17 | depends on ADR-001 |
| [ADR-010](ADR-010-autenticacao-da-api-com-sanctum.md) | Autenticação da API com tokens opacos do Laravel Sanctum | Accepted | 2021-02-17 | depends on ADR-009 |
| [ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md) | Migração da infraestrutura da VPS para a AWS | Accepted | 2021-06-07 | supersedes ADR-003 |
| [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) | Anexos no S3 privado, com download por URL pré-assinada | Accepted | 2021-08-10 | depends on ADR-011; relates to ADR-013 |
| [ADR-013](ADR-013-sessao-no-redis.md) | Sessões do painel no Redis | Accepted | 2021-08-10 | depends on ADR-006; relates to ADR-012 |
| [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md) | Criptografia por campo de CPF e notas clínicas, com hash com chave para buscar por CPF | Accepted | 2022-05-04 | — |
| [ADR-015](ADR-015-banco-unico-com-tenant-id-e-escopo-global.md) | Schema único com `tenant_id` e escopo global na aplicação | Accepted | 2022-05-20 | supersedes ADR-004; depends on ADR-014 |
| [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md) | WhatsApp pela Cloud API da Meta como canal principal, com fallback para SMS | Accepted | 2023-09-12 | amends ADR-008; depends on ADR-007 |

### Por ano

```mermaid
timeline
    title Decisões arquiteturais da Horalis
    2019 : ADR-001 Monólito Laravel + Blade
         : ADR-002 PostgreSQL
         : ADR-003 VPS única
         : ADR-004 Schema por clínica
         : ADR-005 Lembretes síncronos no cron
    2020 : ADR-006 Fila Redis + worker
         : ADR-007 Interface CanalLembrete
         : ADR-008 SMS via Twilio
    2021 : ADR-009 API REST /api/v1
         : ADR-010 Sanctum
         : ADR-011 Migração para AWS
         : ADR-012 Anexos no S3
         : ADR-013 Sessão no Redis
    2022 : ADR-014 Criptografia por campo
         : ADR-015 Banco único com tenant_id
    2023 : ADR-016 WhatsApp + fallback SMS
```

De 2024 e 2025, o histórico tem ajustes, correções, refatorações internas e atualizações de versão. Nenhum desses registros passou pela regra dos 3 Es (veja os candidatos descartados abaixo).

## Grafo de relações

Cada seta corresponde a uma relação declarada nos metadados das ADRs. Os pares `supersedes`/`superseded by` e `amends`/`amended by` aparecem como uma única seta, no sentido da ADR mais nova para a mais antiga. As ADRs com status `Superseded` estão em cinza.

```mermaid
flowchart LR
    A001["ADR-001<br/>Monólito Laravel + Blade"]
    A002["ADR-002<br/>PostgreSQL"]
    A003["ADR-003<br/>VPS única"]:::superseded
    A004["ADR-004<br/>Schema por clínica"]:::superseded
    A005["ADR-005<br/>Lembretes síncronos"]:::superseded
    A006["ADR-006<br/>Fila Redis + worker"]
    A007["ADR-007<br/>Interface CanalLembrete"]
    A008["ADR-008<br/>SMS via Twilio"]
    A009["ADR-009<br/>API REST /api/v1"]
    A010["ADR-010<br/>Sanctum"]
    A011["ADR-011<br/>Migração para AWS"]
    A012["ADR-012<br/>Anexos no S3"]
    A013["ADR-013<br/>Sessão no Redis"]
    A014["ADR-014<br/>Criptografia por campo"]
    A015["ADR-015<br/>Banco único com tenant_id"]
    A016["ADR-016<br/>WhatsApp + fallback SMS"]

    A004 -->|depends on| A002
    A011 -->|supersedes| A003
    A015 -->|supersedes| A004
    A006 -->|supersedes| A005
    A007 -->|depends on| A006
    A008 -->|depends on| A007
    A016 -->|amends| A008
    A016 -->|depends on| A007
    A009 -->|depends on| A001
    A010 -->|depends on| A009
    A012 -->|depends on| A011
    A012 -.-|relates to| A013
    A013 -->|depends on| A006
    A015 -->|depends on| A014

    classDef superseded fill:#e5e5e5,stroke:#888,color:#555
```

## Candidatos avaliados que não pediram ADR

Os candidatos abaixo foram avaliados pela **regra dos 3 Es**: para virar ADR, uma decisão precisa ser **Estrutural** (molda a arquitetura), **Evidente** (está visível nas fontes) e **Estável** (perdura no tempo). Cada item diz qual E faltou.

| # | Candidato | Evidência | Por que não virou ADR (3 Es) |
|---|---|---|---|
| 1 | **Teste de busca de pacientes com Laravel Scout + Meilisearch** (2023) | `a08461f`, `0494bd3`, `8629f57`; revertidos em `c99efbb`, `307e564`, `a9de541`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | **Não é Estável.** Foi uma prova de conceito com prazo ("é teste. duas semanas e a gente decide"), revertida em três semanas. Nunca fez parte da arquitetura: no HEAD não há Scout nem Meilisearch, e a busca continua no PostgreSQL. Registrar como ADR, mesmo com status `Rejected`, transformaria um experimento descartado em decisão arquitetural. |
| 2 | **Troca do php-cs-fixer pelo Laravel Pint** (2023) | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | **Não é Estrutural.** É ferramenta de formatação de código: não muda componentes, dados, integrações nem implantação. É matéria de guideline de engenharia, não de ADR. |
| 3 | **Upgrades de Laravel e PHP** (5.8 → 6 → 8 → 9 → 10; PHP 7.4 → 8.2) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05) | **Não é Estrutural.** É manutenção de versão dentro da mesma stack decidida na [ADR-001](ADR-001-monolito-laravel-com-blade.md), sem escolha entre alternativas: "nada, só dependência" (Rafael, sobre o Laravel 10). |
| 4 | **Upgrades de versão do PostgreSQL e do Redis no ambiente** (13, 15, 16; Redis 7) | `ea99585`, `3962b4f`, `c83bd4a`, `989d7cc` | **Não é Estrutural.** São atualizações de versão das tecnologias já decididas nas [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) e [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md). |
| 5 | **Remoção do canal de e-mail dos lembretes** (2023-12-05) e do mailhog (2024-06-11) | `5b4aca3`, `9ca4b39`, `ecca671` | **Não é Estrutural nem Evidente como decisão.** É limpeza de código morto: o e-mail deixou de ser o canal em 2020-03-16 (`ecca671`, padrão `sms`), o que já está registrado na [ADR-008](ADR-008-lembretes-por-sms-via-twilio.md). Nenhum rastro discute a remoção. |
| 6 | **Ajuste de timeout, tentativas e backoff do job de lembrete** (2024-03-12) | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | **Não é Estrutural.** É calibragem operacional da fila da [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md), em resposta a um incidente com o Twilio, sem mudança de arquitetura nem alternativas em disputa. |
| 7 | **Correção dos lembretes saindo 3h adiantados** (2022-11-08) | `81c9949`; `contexto/slack/geral.md` (2022-11-08) | **Não é Estrutural.** É uma correção de bug (comparação de horário em UTC), consequência registrada na [ADR-015](ADR-015-banco-unico-com-tenant-id-e-escopo-global.md). Corrigir um bug não é decidir uma arquitetura. |
| 8 | **Extração do cálculo de disponibilidade para um serviço** (2025) | `e3b2252`, `a09664a`, `8cd4f7d`; `app/Agenda/Disponibilidade.php` | **Não é Estrutural nem Evidente.** É uma refatoração interna do monólito (uma classe de domínio reaproveitada pelo painel e pela API), sem rastro que explique a motivação. Não muda containers, dados nem integrações. |
| 9 | **Evento `AgendamentoStatusAlterado` com listeners síncronos** (2022–2023) | `8aad4ed`, `9c5c3ab`, `3f24942`; `app/Providers/EventServiceProvider.php` | **Não é Evidente como decisão.** Não há rastro com motivo ou alternativas, e o mecanismo é o padrão do framework, em processo (os listeners não usam fila). É detalhe de implementação, descrito no [HLD](../HLD.md). |
| 10 | **Sentry para captura de erros** (2019) | `2bc64ae`, `4e03756`; `config/sentry.php`; postmortem de 2022 | **Não é Estrutural.** É ferramenta de observabilidade plugada por SDK, que não molda a arquitetura da aplicação, e não há rastro com motivo ou alternativas. Aparece no [HLD](../HLD.md) e no C4 como sistema externo. |
| 11 | **Planos do `docs/ARQUITETURA.md` que não aconteceram**: app consumindo GraphQL e a agenda como microsserviço em 2020 | `docs/ARQUITETURA.md` (seção "Próximos passos"); `fd9a487`, `dd800dc` | **Não é Evidente nem Estável.** Eram intenções, nunca implementadas: a API ficou REST ([ADR-009](ADR-009-api-rest-versionada-na-url.md)) e a agenda continua no monólito ([ADR-001](ADR-001-monolito-laravel-com-blade.md)). O desvio está anotado como `Needs Input` nessas ADRs. |
| 12 | **Regras de processo de deploy** (sem deploy na sexta, janela fora do horário comercial, congelamento de fim de ano) | `contexto/slack/arquitetura.md` (2020-02-14, 2020-11-27, 2022-12-15); `contexto/slack/geral.md` (2024-12-13); `docs/postmortems/2022-04-12-deploy-travado.md` | **Não é Estrutural.** São regras de processo e operação do time, não decisões sobre a estrutura do sistema. |
| 13 | **Sessão em arquivo e anexos em disco local** (2019) | `33e9bfb`; `docs/ARQUITETURA.md` (seções "Anexos" e "Autenticação") | **Não é Evidente como decisão.** Eram os padrões do Laravel, adotados sem escolha registrada ("A sessão é a padrão do Laravel"). As decisões que os substituíram estão nas [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) e [ADR-013](ADR-013-sessao-no-redis.md), que registram o estado anterior como contexto. |

## Artefatos intermediários

- [`analise/architectural-report-2026-12-02.md`](analise/architectural-report-2026-12-02.md): relatório gerado pelo agente `architectural-analyzer` do plugin `project-analizer` do professor. Foi usado como segunda opinião para o HLD e o C4, e tem no topo uma nota sobre o que foi confirmado e o que estava errado.
