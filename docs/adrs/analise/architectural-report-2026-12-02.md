# Architectural Analysis Report - Horalis

> **Nota de conferência (adicionada depois da geração).** Este relatório foi gerado pelo agente `architectural-analyzer` do plugin `project-analizer` (devfullcycle/claude-mkt-place), com o prompt do plugin sem alterações. Ele é um **artefato intermediário**, usado como segunda opinião para o `docs/HLD.md` e o `docs/c4/`. Não é uma ADR. As afirmações foram conferidas contra o código e o histórico:
>
> - **Erro:** as seções 3.3 e 9.2 dizem que `scripts/deploy.sh` é um "arquivo inexistente no repositório". Ele não existe no HEAD, mas existiu: foi criado em `48fa4b5` (2019-06-25) e removido em `cad4e26` (2021-06-08), quando a produção saiu da VPS (ver ADR-003 e ADR-011).
> - **Acerto que corrigiu um erro meu:** a seção 8.2 diz que `TrustProxies` está sem proxies confiáveis. Confere: o `'*'` definido em `69b2887` foi removido no upgrade para o Laravel 10 (`40d1dc9`).
> - **Escopo:** a seção 6 e a seção 8 trazem riscos. Os que foram confirmados no código entraram na seção de riscos do `docs/HLD.md`. As métricas de acoplamento são contagens manuais (ordem de grandeza).

Data da analise: 2026-12-02
Escopo: raiz do projeto (`.`)
Pastas e arquivos ignorados: `vendor`, `node_modules`, `.git`, `.specs`, `storage`, `docs/adrs`, `docs/HLD.md`, `docs/c4`, `README.md`

Observacao de metodo: este relatorio descreve o estado atual do codigo. Quando o codigo diverge da documentacao existente (`docs/ARQUITETURA.md`) ou das conversas exportadas em `contexto/`, a divergencia e registrada explicitamente. O codigo e tratado como fonte primaria; `contexto/` e `docs/postmortems/` sao usados apenas como evidencia complementar, e o proprio `contexto/LEIA-ME.md` avisa que esse material e incompleto.

---

## 1. Executive Summary

O Horalis e uma aplicacao de agendamento para clinicas (profissionais de saude, servicos, pacientes, agenda, lembretes, anexos de exames). E um **monolito Laravel 10 / PHP 8.2** com duas superficies de entrada no mesmo codigo:

- um painel web para a equipe da clinica, renderizado no servidor com Blade (`routes/web.php`, `resources/views/`);
- uma API REST versionada (`/api/v1`, `routes/api.php`) consumida por um app de paciente, autenticada com Laravel Sanctum (token opaco por dispositivo).

Pontos principais:

- **Multi-tenancy por coluna.** Um unico schema PostgreSQL, com `tenant_id` nas tabelas de dominio, aplicado por um escopo global do Eloquent (`app/Tenancy/`). O isolamento entre clinicas depende exclusivamente da camada de aplicacao (nao ha RLS nem schema/banco separado no codigo atual). A documentacao `docs/ARQUITETURA.md` ainda descreve o modelo antigo (schema por clinica com `search_path`), que nao existe mais no codigo.
- **Lembretes assincronos.** Um comando agendado (`lembretes:enfileirar`) despacha um job por agendamento para a fila Redis `notificacoes`; o job envia por uma abstracao de canais (`CanalLembrete`) com fallback WhatsApp -> SMS (Twilio) e driver `log` para desenvolvimento.
- **Dados sensiveis protegidos por campo.** `pacientes.cpf` e `agendamentos.notas_clinicas` usam o cast `encrypted` do Laravel; a busca por CPF usa uma coluna `cpf_hash` (HMAC-SHA256 com chave propria).
- **Anexos em armazenamento de objetos (S3)** com download por URL pre-assinada de curta duracao; sessoes, cache e filas em Redis (condicao para operar com mais de uma instancia).
- **Infraestrutura em containers** para desenvolvimento (`docker-compose.yml`: nginx, PHP-FPM, worker, scheduler, PostgreSQL, Redis, S3 mock). Nao ha, no repositorio, definicao de infraestrutura de producao nem pipeline de CI/CD.
- **Observabilidade:** Sentry (`sentry/sentry-laravel`) e logs para `stderr`.

Principais achados arquiteturais: (i) isolamento de tenant "fail-open" quando o contexto nao esta ativo (CLI, workers, login); (ii) papeis de usuario (`papel`) existem, mas nao ha autorizacao baseada neles; (iii) documentacao arquitetural desatualizada em relacao ao codigo; (iv) ausencia de CI/CD e de definicao de infraestrutura de producao no repositorio; (v) varios pontos de confianca em configuracao de ambiente (chaves, `APP_DEBUG`, seeds) com valores de desenvolvimento versionados em `.env.example`.

---

## 2. System Overview

### 2.1 Estrutura do projeto

```
./
├── app/
│   ├── Agenda/              # Regra de disponibilidade/conflito de horarios (Disponibilidade)
│   ├── Anexos/              # Armazenamento de anexos em S3 (ArmazenamentoAnexos)
│   ├── Console/
│   │   ├── Kernel.php       # Agenda: lembretes:enfileirar a cada 10 min (withoutOverlapping)
│   │   └── Commands/        # EnfileirarLembretes, RelatorioFaltas, CriptografarDadosPacientes
│   ├── Criptografia/        # HashCpf (HMAC-SHA256 para busca por CPF)
│   ├── Events/              # AgendamentoStatusAlterado
│   ├── Listeners/           # RegistrarMudancaDeStatus, AvisarListaEspera
│   ├── Http/
│   │   ├── Controllers/     # Painel web (Blade)
│   │   │   ├── Api/V1/      # API REST do app do paciente
│   │   │   └── Auth/        # Login do painel
│   │   ├── Middleware/      # IdentificarTenant (alias "tenant") + middlewares padrao Laravel
│   │   └── Resources/       # AgendamentoResource (JSON)
│   ├── Jobs/                # EnviarLembreteAgendamento (fila "notificacoes")
│   ├── Lembretes/           # Interface CanalLembrete, fabrica, fallback e canais (WhatsApp, SMS, Log)
│   ├── Models/              # Entidades Eloquent (Tenant, User, Paciente, Agendamento, ...)
│   ├── Providers/           # Bindings (TenantContext singleton, CanalLembrete), eventos, rotas, rate limit
│   ├── Rules/               # Cpf (validacao)
│   └── Tenancy/             # TenantContext, TenantScope, BelongsToTenant
├── bootstrap/               # Bootstrap do Laravel
├── config/                  # app, auth, database, filesystems, queue, sanctum, lembretes, feriados, sentry, ...
├── database/
│   ├── migrations/          # Migrations unicas (schema unico, tenant_id adicionado em 2022_06_09)
│   ├── seeders/             # ClinicaBemEstarSeeder, FisioMovimentoSeeder
│   └── factories/
├── docker/                  # Dockerfile, entrypoint, nginx, php.ini, init do Postgres de testes
├── docker-compose.yml       # Ambiente local: nginx, app (PHP-FPM), worker, scheduler, postgres, redis, s3
├── docs/
│   ├── ARQUITETURA.md       # Documento de 2019 (desatualizado, ver secao 3.3)
│   └── postmortems/         # Postmortem do deploy travado de 2022-04-12
├── contexto/                # Atas, e-mail da DPO e exports do Slack (fonte de contexto historico)
├── public/                  # Front controller e CSS do painel
├── resources/views/         # Views Blade (agenda, agendamentos, pacientes, profissionais, lista-espera, login)
├── routes/                  # web.php, api.php, console.php, channels.php
└── tests/                   # Feature (Api, Painel, Tenancy, Lembretes, ...) e Unit
```

### 2.2 Padroes arquiteturais identificados

Mais de um padrao coexiste; cada um e documentado separadamente.

1. **Monolito em camadas com MVC (Laravel).** Rotas -> Controllers -> Models/servicos de dominio -> PostgreSQL. Nao ha camada de repositorios nem de servicos de aplicacao formal; os controllers acessam diretamente os models Eloquent. A logica de dominio mais relevante fica em `app/Agenda/Disponibilidade.php` e nos proprios models (`Agendamento::alterarStatus`).
2. **Multi-tenancy "shared schema, tenant_id" com escopo global.** `BelongsToTenant` (trait) + `TenantScope` (global scope) + `TenantContext` (singleton por processo) + `IdentificarTenant` (middleware). Evidencia: `app/Tenancy/*`, `app/Http/Middleware/IdentificarTenant.php`, migration `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`.
3. **Estrategia (Strategy) + Decorator/Composite para canais de lembrete.** `CanalLembrete` (interface), `WhatsAppCloud` e `SmsTwilio` (implementacoes), `LogCanal` (decorator para o driver `log`), `CanalComFallback` (composite sequencial com fallback), `FabricaDeCanais` (factory) e binding no `AppServiceProvider`.
4. **Orientacao a eventos (in-process, sincrona).** `AgendamentoStatusAlterado` -> `RegistrarMudancaDeStatus` e `AvisarListaEspera` (listeners nao implementam `ShouldQueue`, logo executam no mesmo processo da requisicao).
5. **Processamento assincrono por fila.** `lembretes:enfileirar` (scheduler) -> Redis -> worker -> `EnviarLembreteAgendamento`.
6. **API REST versionada por URL** (`/api/v1`) no mesmo monolito, com autenticacao por token opaco (Sanctum).
7. **Criptografia por campo + indice cego (blind index)** para CPF (`cpf` cifrado + `cpf_hash` HMAC).

---

## 3. Critical Components Analysis

### 3.1 Metodologia das metricas de acoplamento

**Acoplamento aferente (Ca)** e o numero de componentes que dependem do componente analisado (dependencias de entrada: quantos outros o importam, estendem, instanciam ou referenciam). **Acoplamento eferente (Ce)** e o numero de componentes dos quais o componente analisado depende (dependencias de saida). Aqui, os valores foram obtidos por inspecao estatica manual do codigo-fonte em `app/`, `routes/`, `config/` e `database/` (declaracoes `use`, instanciacoes, referencias de classe, bindings do container e registros de rotas/eventos), **excluindo testes e as classes internas do framework** (que so entram quando sao um ponto de integracao relevante). Por serem contagens manuais, devem ser lidas como ordem de grandeza e nao como medicao exata; referencias por string (ex.: nome do comando no scheduler, alias de middleware) foram contadas quando identificadas. Controllers do painel e da API foram agrupados em dois componentes por terem papel e dependencias homogeneos.

### 3.2 Tabela de componentes

| Component | Type | Location | Afferent Coupling | Efferent Coupling | Architectural Role |
|-----------|------|----------|-------------------|-------------------|-------------------|
| TenantContext | Infrastructure (Tenancy) | `app/Tenancy/TenantContext.php` | 6 | 1 | Singleton por processo que guarda a clinica ativa; base de todo o isolamento |
| TenantScope | Infrastructure (Tenancy) | `app/Tenancy/TenantScope.php` | 1 | 1 | Escopo global Eloquent que filtra por `tenant_id` (so quando o contexto esta ativo) |
| BelongsToTenant | Infrastructure (Tenancy) | `app/Tenancy/BelongsToTenant.php` | 9 | 3 | Trait aplicada a 9 models; adiciona o escopo e preenche `tenant_id` na criacao |
| IdentificarTenant | Middleware | `app/Http/Middleware/IdentificarTenant.php` (alias `tenant` em `app/Http/Kernel.php`) | 1 | 2 | Resolve a clinica do usuario/paciente autenticado e ativa o contexto; 401/403 se ausente |
| Tenant | Model (Domain) | `app/Models/Tenant.php` | 8 | 1 | Entidade clinica (nome, slug, timezone); fornece `agora()` no fuso da clinica; nao usa o escopo |
| User | Model (Identity) | `app/Models/User.php` | 1 | 1 | Equipe da clinica (papeis admin, recepcao, profissional); guard `web` |
| Paciente | Model (Domain/Identity) | `app/Models/Paciente.php` | 10 | 4 | Paciente; tambem principal autenticavel da API (Sanctum); CPF cifrado + `cpf_hash` |
| Agendamento | Model (Core Domain) | `app/Models/Agendamento.php` | 11 | 6 | Entidade central; maquina de status; dispara `AgendamentoStatusAlterado`; `notas_clinicas` cifradas |
| Profissional | Model (Domain) | `app/Models/Profissional.php` | 10 | 4 | Profissional de saude; raiz de disponibilidades, bloqueios e agendamentos |
| Servico | Model (Domain) | `app/Models/Servico.php` | 6 | 1 | Tipo de atendimento e duracao em minutos (usada para calcular o fim do agendamento) |
| Disponibilidade (model) | Model (Domain) | `app/Models/Disponibilidade.php` | 1 | 2 | Faixas de horario por dia da semana de cada profissional |
| Bloqueio | Model (Domain) | `app/Models/Bloqueio.php` | 2 | 2 | Dias bloqueados (por profissional ou da clinica inteira, com intervalo opcional) |
| ListaEspera | Model (Domain) | `app/Models/ListaEspera.php` | 2 | 4 | Fila de espera por data desejada; marcada como avisada quando um horario e liberado |
| Anexo | Model (Domain) | `app/Models/Anexo.php` | 3 | 2 | Metadados de arquivos (caminho no S3, nome, tipo, tamanho) ligados a um agendamento |
| Agenda\Disponibilidade (servico) | Domain Service | `app/Agenda/Disponibilidade.php` | 3 | 4 | Calculo de horarios livres, deteccao de conflito e bloqueio de dia (inclui feriados de `config/feriados.php`) |
| Painel Web Controllers (Agenda, Agendamento, Anexo, Paciente, Profissional, ListaEspera, Login) | Controllers (Presentation) | `app/Http/Controllers/*.php`, `app/Http/Controllers/Auth/LoginController.php` | 1 | 14 | Camada de apresentacao do painel Blade; orquestra models, disponibilidade, anexos e validacoes |
| API V1 Controllers (Auth, Agendamento, Horario) | Controllers (API) | `app/Http/Controllers/Api/V1/*.php` | 1 | 10 | API REST do app do paciente: token, horarios livres, marcar/reagendar/cancelar |
| AgendamentoResource | API Resource | `app/Http/Resources/AgendamentoResource.php` | 1 | 0 | Contrato JSON de agendamento da API v1 (nao expoe CPF nem notas clinicas) |
| ArmazenamentoAnexos | Service / Storage | `app/Anexos/ArmazenamentoAnexos.php` | 1 | 2 | Upload para o disco `s3` e geracao de URL temporaria (10 min); suporta endpoint publico distinto do interno |
| HashCpf | Security Utility | `app/Criptografia/HashCpf.php` | 3 | 0 | HMAC-SHA256 do CPF normalizado com `CPF_HASH_KEY` (indice cego para busca/unicidade) |
| Cpf (Rule) | Validation | `app/Rules/Cpf.php` | 1 | 0 | Validacao de digitos verificadores do CPF |
| CanalLembrete | Interface (Port) | `app/Lembretes/CanalLembrete.php` | 7 | 1 | Contrato de canal de envio de lembretes (`nome`, `aceita`, `enviar`) |
| FabricaDeCanais | Factory | `app/Lembretes/FabricaDeCanais.php` | 1 | 5 | Monta a cadeia de canais a partir de `config/lembretes.php`; envolve em `LogCanal` quando o driver e `log` |
| CanalComFallback | Composite / Resilience | `app/Lembretes/CanalComFallback.php` | 1 | 3 | Tenta cada canal que "aceita" o paciente em ordem; lanca `FalhaNoEnvioDoLembrete` se todos falharem |
| WhatsAppCloud | Integration Adapter | `app/Lembretes/Canais/WhatsAppCloud.php` | 1 | 3 | Envio por WhatsApp Cloud API (Graph API da Meta), apenas para quem tem `aceita_whatsapp` |
| SmsTwilio | Integration Adapter | `app/Lembretes/Canais/SmsTwilio.php` | 1 | 3 | Envio de SMS pela API REST do Twilio |
| LogCanal | Decorator | `app/Lembretes/Canais/LogCanal.php` | 1 | 2 | Substitui o envio real por log (driver `log`, padrao de dev/teste) |
| Telefone | Utility | `app/Lembretes/Telefone.php` | 2 | 0 | Normalizacao de telefone para E.164 (DDI 55 e DDD 11 padrao) |
| EnfileirarLembretes | Console Command (Scheduled) | `app/Console/Commands/EnfileirarLembretes.php` | 1 (scheduler, por string) | 3 | Seleciona agendamentos das proximas 24h por clinica e despacha jobs, com trava de deduplicacao no cache |
| EnviarLembreteAgendamento | Job (Async) | `app/Jobs/EnviarLembreteAgendamento.php` | 1 | 2 | Job da fila `notificacoes` (3 tentativas, timeout 30s, backoff 30/120/300s); envia e grava `lembrete_enviado_em` |
| AgendamentoStatusAlterado + Listeners (RegistrarMudancaDeStatus, AvisarListaEspera) | Event / Listeners | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/*.php`, `app/Providers/EventServiceProvider.php` | 4 | 3 | Reacao a mudanca de status: log de auditoria e marcacao da lista de espera ao cancelar |
| RelatorioFaltas | Console Command (Reporting) | `app/Console/Commands/RelatorioFaltas.php` | 0 | 2 | Taxa de faltas por profissional por mes; filtra o tenant explicitamente (SQL com join) |
| CriptografarDadosPacientes | Console Command (Data migration) | `app/Console/Commands/CriptografarDadosPacientes.php` | 0 | 1 | Cifra retroativamente `cpf` e `notas_clinicas`; usa `DB::table` (fora do escopo global) |
| Roteamento e Middleware HTTP (RouteServiceProvider, Http\Kernel, routes/*.php) | Infrastructure (Web) | `app/Providers/RouteServiceProvider.php`, `app/Http/Kernel.php`, `routes/web.php`, `routes/api.php` | 2 | 20 | Define grupos `web`/`api`, rate limit `api` (60/min por usuario ou IP), aliases de middleware e protecao das rotas |
| AppServiceProvider (composition root) | Infrastructure (DI) | `app/Providers/AppServiceProvider.php` | 1 | 3 | Registra `TenantContext` como singleton e vincula `CanalLembrete` a `FabricaDeCanais` |
| PostgreSQL (persistencia) | Infrastructure (Data store) | `config/database.php`, `database/migrations/`, servico `postgres` em `docker-compose.yml` | 16 (models, comandos e jobs) | 0 | Armazenamento transacional unico (schema unico, `tenant_id`) |
| Redis (fila, cache, sessao) | Infrastructure (Messaging/Cache) | `config/queue.php`, `config/cache.php`, `config/session.php`, servico `redis` | 4 (fila, cache, sessao, locks do scheduler) | 0 | Fila `notificacoes`/`default`, trava de deduplicacao dos lembretes, sessoes do painel |
| Worker de filas | Runtime process | servico `worker` em `docker-compose.yml` | 1 | 3 | `queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` |
| Scheduler | Runtime process | servico `scheduler` em `docker-compose.yml`, `app/Console/Kernel.php` | 1 | 2 | `schedule:work`; executa `lembretes:enfileirar` a cada 10 minutos sem sobreposicao |
| Armazenamento de objetos S3 | Infrastructure (Object store) | `config/filesystems.php` (disco `s3`), servico `s3` (adobe/s3mock) | 1 | 0 | Armazenamento dos anexos (`tenants/{tenant}/agendamentos/{id}/{uuid}.ext`) |
| Observabilidade (Sentry) | Infrastructure (Monitoring) | `config/sentry.php`, `app/Exceptions/Handler.php` | 1 | 0 | Captura de excecoes e tracing; `send_default_pii` desligado por padrao |
| Container runtime (Dockerfile, entrypoint, nginx) | Infrastructure (Deployment) | `docker/Dockerfile`, `docker/entrypoint.sh`, `docker/nginx/default.conf`, `docker-compose.yml` | 6 (servicos do compose) | 0 | Imagem unica PHP-FPM reutilizada por app, worker e scheduler; nginx como proxy FastCGI |

### 3.3 Observacao sobre a documentacao existente

`docs/ARQUITETURA.md` (ultima atualizacao julho/2019) diverge do codigo em varios pontos verificaveis:

| Tema | `docs/ARQUITETURA.md` | Codigo atual |
|------|----------------------|--------------|
| Versao do framework | Laravel 5.8 | Laravel 10, PHP 8.2 (`composer.json`) |
| Multi-tenancy | Schema PostgreSQL por clinica, middleware `DefinirSchemaTenant`, `tenants:migrate` | `tenant_id` + escopo global; nao existe `tenants:migrate` nem `DefinirSchemaTenant`; migration `2022_06_28_113000_remove_schema_from_tenants_table.php` remove a coluna `schema` |
| Lembretes | E-mail sincrono, comando `lembretes:enviar` | Fila Redis, job por lembrete, WhatsApp/SMS com fallback; comando `lembretes:enfileirar`; nao ha canal de e-mail em `app/Lembretes/` |
| Anexos | Disco local `storage/app/anexos` | Disco `s3` com URL pre-assinada |
| Sessao | Arquivo | Redis (`config/session.php`) |
| API | "Pacientes nao acessam o sistema" | API REST `/api/v1` para pacientes (Sanctum) |
| Infra de dev | app, nginx, postgres, mailhog; `scripts/deploy.sh` | app, nginx, worker, scheduler, postgres, redis, s3 mock; `scripts/deploy.sh` nao existe no repositorio |
| Status do agendamento | agendado, confirmado, cancelado | agendado, confirmado, cancelado, faltou, realizado |

---

## 4. Dependency Mapping

### 4.1 Dependencias de alto nivel

```
High-Level Dependencies:

Navegador --> nginx --> PHP-FPM (Laravel)
App do paciente --> nginx --> PHP-FPM (Laravel, /api/v1)

Rotas web  --> middleware auth + tenant --> Painel Web Controllers --> Models (Eloquent + TenantScope) --> PostgreSQL
Rotas API  --> middleware auth:sanctum + tenant + throttle --> API V1 Controllers --> Models --> PostgreSQL
                                                                        |
                                                                        +--> AgendamentoResource (JSON)

Controllers (web e API) --> Agenda\Disponibilidade --> Models (Agendamento, Bloqueio, Profissional, Servico) + config/feriados
Painel AnexoController   --> ArmazenamentoAnexos --> S3 (put / temporaryUrl)
Painel/Pacientes         --> HashCpf, Rules\Cpf

Models (9) --> BelongsToTenant --> TenantScope --> TenantContext <-- IdentificarTenant (middleware)
Agendamento::alterarStatus --> evento AgendamentoStatusAlterado --> RegistrarMudancaDeStatus (log)
                                                              \--> AvisarListaEspera --> ListaEspera (PostgreSQL)

Scheduler (schedule:work) --> lembretes:enfileirar --> Tenant / Agendamento --> Redis (lock de deduplicacao + fila "notificacoes")
Worker (queue:work)       --> EnviarLembreteAgendamento --> CanalLembrete (FabricaDeCanais -> CanalComFallback)
                                                           |--> WhatsAppCloud --> Graph API (Meta)
                                                           |--> SmsTwilio     --> API Twilio
                                                           \--> LogCanal (driver log)
Sessao do painel / cache / locks --> Redis
Excecoes --> Sentry
```

### 4.2 Fluxo de identificacao de clinica (controle)

```
Painel:  Auth (guard web, User) --> IdentificarTenant: Tenant::find(user->tenant_id) --> TenantContext.definir()
API:     POST /api/v1/auth/token (slug da clinica no corpo) --> TenantContext.definir() --> Paciente por e-mail --> token Sanctum
         Requisicoes seguintes: auth:sanctum (Paciente) --> IdentificarTenant (usa tenant_id do paciente)
Worker / CLI: nenhum middleware; TenantContext permanece inativo (escopo global nao filtra)
```

### 4.3 Observacoes de acoplamento

- **Maior acoplamento aferente no dominio:** `Paciente`, `Profissional`, `Agendamento` (10-11 dependentes cada) e `BelongsToTenant` (9 models). Mudancas nesses pontos tem alto raio de impacto.
- **Maior acoplamento eferente:** controllers do painel (14) e o conjunto de roteamento/middleware (20, em grande parte classes do framework). Os controllers acessam models diretamente, sem camada intermediaria.
- **Dependencia circular entre models (esperada em Eloquent):** `Agendamento <-> Paciente/Profissional/Anexo`, `Profissional <-> Disponibilidade/Bloqueio`.
- **Acoplamento implicito (por string/configuracao):** alias de middleware `tenant` (`app/Http/Kernel.php`), nome do comando `lembretes:enfileirar` no scheduler, nome da fila `notificacoes` (job e `docker-compose.yml`), disco `s3` fixo na constante `ArmazenamentoAnexos::DISCO`, chaves `config('lembretes.*')`.
- **Camada de dominio dependente do framework:** `Agenda\Disponibilidade`, listeners e jobs usam diretamente Eloquent, `config()`, `Log` e `Cache`.

---

## 5. Integration Points

| Integration | Type | Location | Purpose | Risk Level |
|-------------|------|----------|---------|------------|
| PostgreSQL 16 | Database | `config/database.php`, `docker-compose.yml`, `database/migrations/` | Armazenamento unico de todos os dados de todas as clinicas, incluindo dados de saude | High |
| Redis 7 (via Predis) | Queue / Cache / Session store | `config/queue.php`, `config/cache.php`, `config/session.php`, `.env.example` | Fila de lembretes, deduplicacao, sessoes do painel e locks do scheduler | High |
| S3 (AWS S3; `adobe/s3mock` em dev) | Object storage | `config/filesystems.php`, `app/Anexos/ArmazenamentoAnexos.php` | Anexos de exames/documentos (dados de saude) com URL pre-assinada de 10 min | High |
| WhatsApp Cloud API (Graph API, Meta) | External API | `app/Lembretes/Canais/WhatsAppCloud.php`, `config/lembretes.php` | Envio de lembretes por template; mensagem contem nome, clinica, profissional, horario e eventual link de teleconsulta | High |
| Twilio SMS API | External API | `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php` | Envio de SMS de lembrete (fallback do WhatsApp) | Medium |
| Sentry | Observability (SaaS) | `config/sentry.php`, `composer.json` | Captura de erros e traces; DSN vazio por padrao | Medium |
| App do paciente (cliente mobile) | Consumidor da API | `routes/api.php`, `app/Http/Controllers/Api/V1/` | Consumo de `/api/v1` (horarios, agendamentos, token por dispositivo); o app em si nao esta neste repositorio | Medium |
| Laravel Sanctum | Authentication library | `config/sanctum.php`, tabela `personal_access_tokens` | Tokens opacos de API por dispositivo | Medium |
| SMTP / mailer | Messaging (configurado, sem uso identificado) | `config/mail.php`, `.env.example` (`MAIL_MAILER=log`) | Configuracao padrao do framework; nao foi identificado envio de e-mail no codigo de `app/` alem do listener padrao `SendEmailVerificationNotification` | Low |
| Broadcasting | Configurado, sem uso identificado | `config/broadcasting.php`, `routes/channels.php`, `BROADCAST_DRIVER=log` | Esqueleto padrao do Laravel; nenhum evento de broadcast encontrado | Low |

---

## 6. Architectural Risks & Single Points of Failure

| Risk Level | Component | Issue | Impact | Details |
|------------|-----------|-------|--------|---------|
| Critical | TenantScope / TenantContext | Isolamento "fail-open": o escopo so filtra quando `TenantContext::ativo()` e verdadeiro | Vazamento de dados entre clinicas | Em CLI, workers de fila e no login o contexto nao esta ativo, e consultas Eloquent nesses contextos nao recebem filtro. Os pontos sao tratados caso a caso com filtro manual (`where('tenant_id', ...)` em `EnfileirarLembretes`, `RelatorioFaltas`, `AvisarListaEspera`), e `CriptografarDadosPacientes` usa `DB::table`. `EnviarLembreteAgendamento` carrega por id sem contexto. Ha testes de isolamento (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`), mas a garantia depende de disciplina em cada novo ponto de entrada |
| Critical | PostgreSQL | Ponto unico de falha e de isolamento de todas as clinicas | Indisponibilidade global; um erro de escopo expoe dados de todas | Instancia unica no compose; nao ha, no repositorio, replicacao, failover nem politica de backup (o postmortem cita RDS de instancia unica) |
| High | TenantContext | Singleton de processo sem limpeza automatica | Contaminacao de contexto entre requisicoes/jobs em processos longos | `TenantContext::limpar()` existe mas nao e chamado em nenhum ponto de `app/`. Em PHP-FPM o processo da requisicao reinicia o estado; em workers de longa duracao o contexto nunca e definido ou limpo explicitamente |
| High | Autorizacao (papeis) | `User.papel` (admin, recepcao, profissional) nao e usado para autorizar | Qualquer usuario autenticado da clinica acessa os mesmos dados e acoes | Nao ha Gates, Policies ou checagens de `papel` (`AuthServiceProvider` sem uso). `notas_clinicas` sao exibidas em `resources/views/pacientes/show.blade.php` a qualquer usuario do painel |
| High | Redis | Dependencia unica para fila, sessao, cache e locks | Perda de sessoes, lembretes e travas de deduplicacao se indisponivel | `SESSION_DRIVER`, `CACHE_DRIVER` e `QUEUE_CONNECTION` apontam para o mesmo Redis; o comando de lembretes e o `withoutOverlapping` dependem do cache |
| High | Fluxo de lembretes | Efeito externo nao idempotente com marca de envio gravada apos o envio | Lembretes duplicados ou perdidos em falhas parciais | `EnviarLembreteAgendamento` envia e so depois grava `lembrete_enviado_em`; timeout/retry podem reenviar. O historico em `contexto/slack/arquitetura.md` (2024-03-12) registra incidente dessa natureza e ajuste de `$timeout`, `$tries`, `$backoff` |
| High | Agendamento no painel web | Verificacao de conflito sem trava de concorrencia | Possivel sobreposicao de horarios do mesmo profissional | `AgendamentoController::store` (web) chama `conflita()` e depois `create` sem transacao nem `lockForUpdate`; a API faz `lockForUpdate` no profissional dentro de transacao. Nao ha restricao de exclusao no banco (so indice `profissional_id, inicio`) |
| High | Migrations de dados sensiveis | Convivencia de dados em texto claro e cifrados durante a transicao | Exposicao de CPF/notas se a conversao nao tiver sido executada | `CriptografarDadosPacientes` converte retroativamente; o codigo nao garante que a conversao foi aplicada em todos os ambientes |
| Medium | Acoplamento da cifragem a `APP_KEY` | Perda ou rotacao da chave inutiliza `cpf` e `notas_clinicas` | Perda de acesso a dados | Cifra padrao do Laravel (`AES-256-CBC`, `config/app.php`); `cpf_hash` depende separadamente de `CPF_HASH_KEY` |
| Medium | Worker e Scheduler | Processos unicos, sem supervisao definida no repositorio | Parada silenciosa dos lembretes | `docker-compose.yml` define um unico `worker` e um unico `scheduler`; nao ha politica de restart nos servicos do compose (o historico cita supervisor em producao, nao verificavel aqui) |
| Medium | Listeners sincronos | `AvisarListaEspera` roda dentro da requisicao e apenas registra em log / marca `avisado_em` | Latencia no cancelamento; o aviso ao paciente nao e efetivamente enviado | O listener nao implementa `ShouldQueue` e nao chama nenhum canal de `CanalLembrete`; marca como avisado sem notificar |
| Medium | Servico externo de mensageria | Falha de WhatsApp e SMS | Lembretes nao enviados | `CanalComFallback` tenta em ordem e lanca excecao se todos falharem; dependem de `timeout(10)` por canal e de retries do job |
| Medium | Escalabilidade de consultas | Agenda e `Disponibilidade::horariosLivres` carregam e iteram em memoria | Degradacao com volume | Consultas por dia/profissional carregam colecoes completas do dia; `pacientes.index` filtra com `ilike '%q%'` sem indice dedicado (nao ha evidencia de indice trigram) |
| Medium | Feriados | Lista fixa de feriados moveis em arquivo | Calendario incorreto apos 2020 | `config/feriados.php` lista feriados moveis apenas de 2019 e 2020 |
| Medium | Documentacao arquitetural | `docs/ARQUITETURA.md` desatualizado (secao 3.3) | Decisoes erradas por consulta a documento obsoleto | Descreve modelo de tenancy, filas, anexos e infra que nao existem mais |
| Low | Health check raso | `/health` retorna sempre `ok` | Falsa sensacao de saude | `routes/web.php` nao verifica banco, Redis ou S3 |
| Low | DDD padrao em telefones | `Telefone::e164` assume DDI 55 e DDD 11 padrao | Telefones incompletos recebem DDD 11 | `app/Lembretes/Telefone.php` |

---

## 7. Technology Stack Assessment

| Camada | Tecnologia | Evidencia |
|--------|-----------|-----------|
| Linguagem / runtime | PHP 8.2 (FPM, Debian bookworm) | `composer.json`, `docker/Dockerfile` |
| Framework | Laravel 10 (`laravel/framework ^10.10`) | `composer.json` |
| Renderizacao | Blade no servidor, CSS simples (`public/css/painel.css`), sem build de JavaScript | `resources/views/`, ausencia de `package.json` |
| API | REST JSON versionada em URL (`/api/v1`), `JsonResource` | `routes/api.php`, `app/Http/Resources/` |
| Autenticacao | Sessao (guard `web`, `User`) para o painel; Laravel Sanctum (token opaco, `Paciente`) para a API | `config/auth.php`, `config/sanctum.php` |
| ORM / dados | Eloquent; PostgreSQL 16 (`pdo_pgsql`) | `config/database.php`, `docker/Dockerfile`, `docker-compose.yml` |
| Fila / cache / sessao | Redis 7 via Predis | `composer.json` (`predis/predis`), `.env.example` |
| Armazenamento de arquivos | Flysystem S3 (`league/flysystem-aws-s3-v3`); `adobe/s3mock` em dev | `composer.json`, `docker-compose.yml` |
| Integracoes HTTP | Laravel `Http` (Guzzle) para WhatsApp Cloud e Twilio | `composer.json`, `app/Lembretes/Canais/` |
| Observabilidade | `sentry/sentry-laravel` | `composer.json`, `config/sentry.php` |
| Servidor web | nginx 1.27 (proxy FastCGI para `app:9000`) | `docker/nginx/default.conf` |
| Testes | PHPUnit 10, Mockery, Faker; banco `horalis_test` | `phpunit.xml`, `tests/` |
| Qualidade | Laravel Pint | `pint.json` |

Padroes de projeto em uso: Strategy, Decorator, Composite e Factory (canais de lembrete); Observer (eventos/listeners); Global Scope (tenancy); Trait (BelongsToTenant); Resource/Transformer (API); Command (comandos Artisan); Job/Queue.

Cobertura de testes (por estrutura de `tests/`): isolamento entre clinicas, API (token, horarios, agendamentos), painel (agenda, agendamento, anexo, paciente, login), lembretes (enfileirar, enviar, fallback, telefone), criptografia, hash de CPF, relatorio de faltas e disponibilidade. Nao ha testes para `ArmazenamentoAnexos`, `WhatsAppCloud`, `SmsTwilio` nem `AvisarListaEspera` diretamente (nenhuma referencia encontrada em `tests/`).

---

## 8. Security Architecture and Risks

### 8.1 Fronteiras e controles existentes

- **Autenticacao do painel:** sessao Laravel com `Auth::attempt`, regeneracao de sessao no login e invalidacao no logout (`app/Http/Controllers/Auth/LoginController.php`); CSRF ativo no grupo `web`; cookies `http_only` e `same_site=lax` (`config/session.php`).
- **Autenticacao da API:** Sanctum com token opaco por dispositivo; senha do paciente com cast `hashed`; resposta uniforme "Credenciais invalidas" para clinica, e-mail ou senha incorretos (`app/Http/Controllers/Api/V1/AuthController.php`).
- **Isolamento entre clinicas:** escopo global + `tenant_id` + validacoes `Rule::exists(...)->where('tenant_id', ...)` no cadastro de agendamentos; filtros explicitos em comandos; testes dedicados.
- **Protecao de dados sensiveis:** `cpf` e `notas_clinicas` cifrados por campo; `cpf` e `cpf_hash` ocultos na serializacao (`$hidden`); `AgendamentoResource` nao expoe esses campos; `send_default_pii=false` no Sentry.
- **Anexos:** validacao de tipo/tamanho (`pdf,jpg,jpeg,png,txt`, ate 10 MB), caminho com UUID por tenant, download por URL temporaria de 10 minutos; o proprio Laravel valida o acesso ao registro `Anexo` (escopado por tenant) antes de gerar a URL.
- **Rate limiting da API:** 60 requisicoes/min por usuario ou IP (`RouteServiceProvider`).
- **Container:** a imagem executa como `www-data`; nginx bloqueia arquivos ocultos (`location ~ /\.(?!well-known)`).

### 8.2 Riscos e pontos de atencao

| Severidade | Area | Observacao |
|-----------|------|------------|
| Critical | Isolamento multi-tenant (aplicacao) | Toda a separacao de dados de saude entre clinicas depende de um escopo global que e desativado quando nao ha contexto; uma consulta com SQL cru, `DB::table`, `withoutGlobalScopes` ou executada fora de uma requisicao autenticada nao e filtrada. Nao ha segunda camada (RLS ou schema por clinica) no codigo atual |
| High | Autorizacao | Papeis (`admin`, `recepcao`, `profissional`) sao armazenados e exibidos, mas nao aplicados. Nao ha controle de acesso por papel nem por vinculo profissional-paciente sobre prontuario (`notas_clinicas`) e anexos |
| High | Segredos versionados | `.env.example` contem `APP_KEY` e `CPF_HASH_KEY` com valores reais de formato valido, descritos como chaves de desenvolvimento. Se reaproveitados em outro ambiente, cifragem e hash de CPF ficam previsiveis. `docker-compose.yml` fixa credenciais do Postgres (`horalis/horalis`) e o S3 mock expoe a porta 9090 no host |
| High | Dados pessoais em logs | `LogCanal` registra `telefone` e o texto completo da mensagem (nome, clinica, profissional, horario, link de teleconsulta) em nivel `info`; `LOG_CHANNEL=stderr` e `APP_DEBUG=true` por padrao no exemplo. `RegistrarMudancaDeStatus` registra ids de usuario/tenant/agendamento |
| High | Seeds e credenciais padrao | `docker/entrypoint.sh` executa `migrate --force` e `db:seed --force` a cada subida do container `app`; o seeder grava usuarios e pacientes com senha `password` quando a tabela `tenants` esta vazia (`database/seeders/DatabaseSeeder.php`). Nao ha, no codigo, distincao por `APP_ENV` |
| High | Dados de saude enviados a terceiros | Mensagens de lembrete trafegam por Meta (WhatsApp) e Twilio (SMS) com nome do paciente, clinica, profissional e link de teleconsulta. O consentimento e modelado apenas para WhatsApp (`aceita_whatsapp`); SMS e enviado a qualquer paciente com telefone |
| Medium | Autenticacao da API | `config/sanctum.php` define `expiration => null` (tokens sem expiracao por configuracao; existe a coluna `expires_at` em `personal_access_tokens`); o endpoint de token tem apenas o limite geral de 60/min por IP e nao ha bloqueio por tentativas falhas. O login web nao possui limitador especifico |
| Medium | Identificacao de IP e proxies | `app/Http/Middleware/TrustProxies.php` declara `$proxies` sem valor; atras de nginx/balanceador, o IP usado no rate limit pode ser o do proxy (comportamento nao verificavel apenas pelo codigo) |
| Medium | CORS | `config/cors.php` permite `allowed_origins => ['*']` (sem credenciais); relevante para a API por Bearer token |
| Medium | Cookies de sessao | `SESSION_SECURE_COOKIE` nao tem valor padrao no exemplo; o atributo `secure` depende de configuracao do ambiente |
| Medium | Indice cego de CPF | `cpf_hash` e deterministico (HMAC com chave unica para todas as clinicas); o espaco de CPFs e pequeno, entao a protecao depende do sigilo de `CPF_HASH_KEY`. A unicidade de CPF e verificada via escopo do tenant |
| Medium | Upload de arquivos | Validacao por extensao/MIME do Laravel; o conteudo nao e inspecionado por antivirus (nao ha evidencia) e o arquivo e servido por URL pre-assinada diretamente do bucket |
| Medium | Cifragem de anexos | Nao ha cifragem em nivel de aplicacao; a protecao do conteudo no bucket depende de configuracao de infraestrutura fora do repositorio (o historico cita criptografia e bloqueio de acesso publico no bucket de producao, nao verificavel aqui) |
| Low | Dependencias | `composer.lock` esta versionado; nao ha varredura automatica de vulnerabilidades nem CI no repositorio |
| Low | Exposicao de depuracao | `spatie/laravel-ignition` esta em `require-dev` (nao deve existir em producao com `--no-dev`); a imagem Docker usa `composer install` sem `--no-dev` |

---

## 9. Infrastructure Analysis

### 9.1 Topologia de desenvolvimento (`docker-compose.yml`)

```
host:8080 --> nginx (1.27.5-alpine) --FastCGI--> app (php-fpm, PHP 8.2.34) --> postgres (16.15-alpine)
                                                       |                    --> redis (7.2.16-alpine)
                                                       |                    --> s3 (adobe/s3mock 4.7.0, bucket horalis-anexos, porta 9090)
worker    (mesma imagem) : php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60
scheduler (mesma imagem) : php artisan schedule:work
```

- **Imagem unica** (`docker/Dockerfile`, build em `app`, `pull_policy: never` nos demais) reutilizada por `app`, `worker` e `scheduler` via ancora YAML `x-app`.
- **Ordem de subida:** `app` aguarda Postgres e Redis saudaveis e o S3; o entrypoint (`docker/entrypoint.sh`) espera o banco (`docker/aguardar-banco.php`), executa `migrate --force` e `db:seed --force` e cria o arquivo `/tmp/horalis-pronto`, usado como healthcheck; `worker`, `scheduler` e `nginx` dependem de `app` saudavel.
- **Versoes fixas** de imagens (commit `989d7cc`) e do Composer no build.
- **Persistencia:** volume `postgres-data`; Redis e S3 mock sem volume (dados efemeros).
- **Banco de testes:** `docker/postgres/criar-banco-testes.sql` cria `horalis_test`; `phpunit.xml` usa fila `sync`, cache e sessao `array`.
- **Nginx:** `client_max_body_size 20M` (coerente com `docker/php/horalis.ini`: `upload_max_filesize`/`post_max_size` 20M; a validacao de anexos limita a 10 MB), gzip para CSS/JSON/texto, bloqueio de arquivos ocultos. Nao ha TLS configurado no repositorio.
- **Volumes de codigo:** o `.env` e montado somente leitura nos containers; o codigo e copiado para a imagem (sem bind mount do codigo-fonte, exceto `public/` no nginx).

### 9.2 Producao

O repositorio nao contem definicao de infraestrutura de producao (Terraform, Kubernetes, scripts de deploy, pipelines de CI/CD). As unicas referencias sao documentais e divergentes entre si:

- `docs/ARQUITETURA.md` (2019): VPS unica com nginx, PHP-FPM, PostgreSQL e cron, deploy por `scripts/deploy.sh` (arquivo inexistente no repositorio).
- `docs/postmortems/2022-04-12-deploy-travado.md` e `contexto/slack/arquitetura.md`: PostgreSQL gerenciado (RDS), Redis gerenciado (ElastiCache), duas instancias de aplicacao atras de balanceador, um container de worker, S3 para anexos e Sentry; deploy por pipeline.

Essas informacoes de producao nao puderam ser confirmadas pelo codigo e devem ser tratadas como evidencia historica, nao verificada.

### 9.3 Configuracao e ambientes

- Configuracao por variaveis de ambiente (`.env`, nao versionado; `.env.example` versionado). O compose monta o `.env` local em todos os servicos.
- Canais de lembrete e provedores externos ativados por driver (`LEMBRETES_WHATSAPP_DRIVER`, `LEMBRETES_SMS_DRIVER`; padrao `log`), o que permite execucao completa em desenvolvimento sem credenciais externas.
- Estado das migrations: 26 migrations em `database/migrations/` em historico unico; a migration `2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` introduz `tenant_id` como coluna anulavel (`nullable`) com chave estrangeira e indice, e `unique(tenant_id, email)` em `pacientes`.
