# ADR-003: Hospedagem de produção em uma única VPS

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), na reunião de kickoff com Helena Duarte e Juliana Prado
- **Relações:**
  - superseded by [ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)

## Contexto

O MVP tinha três meses de prazo e três clínicas ([ADR-001](ADR-001-monolito-laravel-com-blade.md)). Na divisão de responsabilidades do kickoff, Rafael ficou com "estrutura do projeto, servidor, banco".

## Opções consideradas

- **Uma VPS contratada pelo Rafael**, a opção adotada.
- **Needs Input:** nenhuma fonte registra alternativas avaliadas em 2019 (nuvem gerenciada, PaaS etc.).

## Decisão

Produção em uma única VPS. Segundo a ata, ela era "contratada pelo Rafael; ele cuida do servidor e dos backups". O `docs/ARQUITETURA.md` detalha: "nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor, com backup diário do banco feito pelo provedor". O e-mail saía pelo "SMTP do provedor da VPS". O deploy era feito pelo `scripts/deploy.sh`.

**Needs Input:** a ata não registra o motivo da escolha nem o provedor. O contexto de prazo curto e time pequeno é compatível com a escolha, mas não é dado como motivo em nenhuma fonte.

## Consequências

### Positivas

- Ambiente simples, operado por uma pessoa. Em 2020 a VPS ainda absorveu o Redis e o worker da fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado.md), `e4cf1d5`, `scripts/supervisor/horalis-worker.conf`).

### Negativas

- Todos os componentes disputavam os mesmos recursos. Em 2020-02 o Postgres "já fica apertado na VPS de tarde" e "o smtp da VPS fica lento de tarde" (Slack #arquitetura).
- Operação manual: em 2020-05-06 o disco chegou a 85% por causa de dumps antigos, que foram limpos à mão.
- Um único servidor, sem redundância.
- A decisão foi desfeita em 2021, com a migração para a AWS ([ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)). O script de deploy, o crontab e a configuração do supervisor da VPS foram removidos em `cad4e26`.

## Evidências

- **Commits:** `48fa4b5` (script de deploy na VPS), `e4cf1d5` (supervisor do worker na VPS), `cad4e26` (remove o script de deploy da VPS).
- **Arquivos:** `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf` (todos removidos em `cad4e26`).
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Hospedagem"), `docs/ARQUITETURA.md` (seção "Infraestrutura"), `contexto/slack/arquitetura.md` (2020-02-11, 2020-02-12, 2020-05-06, 2021-06-07).
