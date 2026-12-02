# HLD: Horalis (estado atual)

- **Retrata:** o HEAD da branch `main` (último commit do código: `989d7cc`, 2025-11-18), conferido no código.
- **Fontes:** código e configuração do repositório. Os rastros (`contexto/`, `docs/postmortems/`) entram só onde o código não alcança, sempre indicados como tal.
- **Decisões:** cada escolha com ADR vigente aponta para ela. O índice está em [`docs/adrs/README.md`](adrs/README.md).
- **Diagramas:** [`docs/c4/horalis-c1.puml`](c4/horalis-c1.puml), [`docs/c4/horalis-c2.puml`](c4/horalis-c2.puml), [`docs/c4/horalis-c3.puml`](c4/horalis-c3.puml).

> **Atenção:** o `docs/ARQUITETURA.md` é de 2019 e está desatualizado. Ele ainda descreve schema por clínica, lembretes por e-mail, anexos em disco local, sessão em arquivo e uma VPS única, e **nada disso vale hoje**. Use este HLD e as ADRs vigentes.

---

## 1. Objetivo técnico

A Horalis é um SaaS multi-clínica (multi-tenant) de agendamento de consultas. Tecnicamente, o sistema precisa:

- oferecer à **equipe da clínica** (admin, recepção, profissional) um painel web para agenda, pacientes, profissionais, anexos e lista de espera;
- oferecer ao **app do paciente** uma API estável e versionada para consultar horários livres, marcar, reagendar, listar e cancelar agendamentos;
- enviar **lembretes automáticos** de consulta, cerca de 24 horas antes, por WhatsApp com fallback para SMS;
- manter os dados de cada clínica **isolados** num banco compartilhado e proteger dados pessoais sensíveis (CPF e notas clínicas);
- publicar mudanças de esquema **uma única vez para todas as clínicas**, sem estado misto durante o deploy ([ADR-015](adrs/ADR-015-banco-unico-com-tenant-id-e-escopo-global.md)).

## 2. Arquitetura geral

Um **monólito Laravel 10 (PHP 8.2)** ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)), com duas portas de entrada HTTP no mesmo código (painel Blade e API REST `/api/v1`) e dois processos de segundo plano a partir da mesma imagem (worker de fila e scheduler).

```
Navegador (equipe) ──HTTPS──┐
                            ├──> nginx ──FastCGI──> app (PHP-FPM / Laravel) ──SQL──> PostgreSQL
App do paciente ──HTTPS─────┘                           │   │                     ▲
                                                        │   └──S3 API──> Armazenamento de objetos (anexos)
                                                        └──RESP──> Redis (sessão, cache, fila)
                                                                     ▲      │
scheduler (schedule:work) ── lembretes:enfileirar ───────────────────┘      ▼
                                                              worker (queue:work) ──HTTPS──> WhatsApp Cloud API (Meta)
                                                                     │                └─────> Twilio (SMS)
                                                                     └──SQL──> PostgreSQL
app / worker ──HTTPS──> Sentry (erros)
```

| Container (C4) | Tecnologia (HEAD) | Papel | ADR vigente |
|---|---|---|---|
| Servidor web | nginx 1.27 (`docker/nginx/default.conf`) | Recebe HTTP, serve `public/` e repassa PHP por FastCGI para o `app:9000`, com gzip | — |
| Aplicação web | PHP-FPM 8.2 + Laravel 10 (`docker/Dockerfile`) | Painel Blade e API `/api/v1` | [ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md), [ADR-009](adrs/ADR-009-api-rest-versionada-na-url.md) |
| Worker | mesma imagem, `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | Processa os jobs de lembrete | [ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md) |
| Scheduler | mesma imagem, `php artisan schedule:work` | Roda `lembretes:enfileirar` a cada 10 min (`withoutOverlapping`) | [ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md) |
| Banco de dados | PostgreSQL (16 no compose) | Banco único, schema `public`, com `tenant_id` | [ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md), [ADR-015](adrs/ADR-015-banco-unico-com-tenant-id-e-escopo-global.md) |
| Cache/fila/sessão | Redis (7.2 no compose), cliente Predis | Fila `notificacoes`/`default`, cache (travas) e sessões | [ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md), [ADR-013](adrs/ADR-013-sessao-no-redis.md) |
| Armazenamento de objetos | API S3 (disco `s3`; `adobe/s3mock` no compose) | Anexos privados, baixados por URL pré-assinada | [ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md) |

**Desenvolvimento x produção.** O repositório só define o ambiente de desenvolvimento (`docker-compose.yml`). Não há IaC, pipeline nem manifestos de produção. Pelos rastros mais recentes (Slack de 2021 e postmortem de 2022-04-12), a produção roda na AWS ([ADR-011](adrs/ADR-011-migracao-da-infraestrutura-para-aws.md)), com PostgreSQL no RDS (uma instância), Redis no ElastiCache, bucket S3, duas instâncias da aplicação atrás de um balanceador, um contêiner de worker e deploy por pipeline. **Needs Input:** essa topologia não é confirmada por nenhuma fonte posterior a 2022.

## 3. Componentes

Componentes do container **Aplicação web**, que são também o código executado pelo worker e pelo scheduler (detalhados no [C3](c4/horalis-c3.puml)):

| Componente | Onde | Responsabilidade |
|---|---|---|
| Controllers do painel | `app/Http/Controllers/*.php`, `app/Http/Controllers/Auth/LoginController.php`, `resources/views/` | Login por sessão, agenda do dia, novo agendamento, mudança de status, pacientes (cadastro, ficha e busca por CPF), profissionais, lista de espera e anexos. Renderiza Blade. |
| Controllers da API v1 | `app/Http/Controllers/Api/V1/` e `app/Http/Resources/AgendamentoResource.php` | `POST /auth/token`, horários livres, listar, criar ou reagendar e cancelar agendamentos. Responde JSON. |
| Tenancy | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/{TenantContext,TenantScope,BelongsToTenant}.php` | Define a clínica da requisição a partir do usuário ou do paciente autenticado e filtra os models por `tenant_id` com um escopo global ([ADR-015](adrs/ADR-015-banco-unico-com-tenant-id-e-escopo-global.md)). |
| Agenda / disponibilidade | `app/Agenda/Disponibilidade.php`, `config/feriados.php` | Calcula horários livres, conflitos e dias bloqueados (bloqueios e feriados). Usado pelo painel e pela API. |
| Modelos de domínio | `app/Models/` | `Tenant`, `User`, `Profissional`, `Servico`, `Disponibilidade`, `Bloqueio`, `Paciente`, `Agendamento`, `Anexo`, `ListaEspera` (9 deles com `BelongsToTenant`). |
| Proteção de dados | `app/Criptografia/HashCpf.php`, casts `encrypted` em `Paciente` e `Agendamento`, `app/Rules/Cpf.php` | Criptografia por campo e HMAC do CPF para busca e unicidade ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md)). |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava no S3 em `tenants/{tenant}/agendamentos/{id}/{uuid}.{ext}` e gera URL temporária de 10 min ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)). |
| Enfileiramento de lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php` | Para cada clínica, calcula "agora" no fuso dela, seleciona os agendamentos ativos das próximas 24h sem lembrete e despacha um job por agendamento, com trava `Cache::add` por 1h ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md)). |
| Job de lembrete | `app/Jobs/EnviarLembreteAgendamento.php` | Fila `notificacoes`; `tries=3`, `timeout=30`, `backoff=[30,120,300]`. Monta a mensagem, envia pelo canal e grava `lembrete_enviado_em`. |
| Canais de lembrete | `app/Lembretes/` (`CanalLembrete`, `FabricaDeCanais`, `CanalComFallback`, `Canais/WhatsAppCloud`, `Canais/SmsTwilio`, `Canais/LogCanal`, `Telefone`) | Interface de canal ([ADR-007](adrs/ADR-007-interface-de-canal-para-lembretes.md)) e cadeia WhatsApp → SMS conforme `config/lembretes.php` ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md), [ADR-008](adrs/ADR-008-lembretes-por-sms-via-twilio.md)). Com o driver `log`, o envio vira log. |
| Eventos de agendamento | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` | `Agendamento::alterarStatus()` dispara o evento. Os listeners **síncronos** registram a mudança no log e, quando o agendamento é cancelado, marcam como avisadas (`avisado_em`) as entradas da lista de espera da mesma data. |
| Comandos operacionais | `app/Console/Commands/` | `lembretes:enfileirar`, `relatorios:faltas {clinica} --mes=`, `pacientes:criptografar` (conversão única de dados legados). |
| Autenticação da API | `laravel/sanctum`, `config/sanctum.php`, `Paciente` com `HasApiTokens` | Token opaco por dispositivo ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-sanctum.md)). |

## 4. Fluxo de requisição

### 4.1 Painel (equipe da clínica)

1. O navegador chama `nginx:80`, que repassa por FastCGI ao `app:9000`.
2. Grupo `web`: cookies criptografados, sessão no Redis ([ADR-013](adrs/ADR-013-sessao-no-redis.md)) e CSRF.
3. `auth` (guard `session`, provider `users`) e depois `tenant` (`IdentificarTenant`), que carrega o `Tenant` de `user->tenant_id` e o guarda no `TenantContext`.
4. O controller consulta os models. O `TenantScope` acrescenta `where tenant_id = ?` a toda consulta Eloquent.
5. A view Blade é renderizada e devolvida como HTML.

**Exemplo, novo agendamento** (`POST /agendamentos`): valida que paciente, profissional e serviço são da clínica (`Rule::exists(...)->where('tenant_id')`), calcula o fim pela duração do serviço, checa conflito em `Disponibilidade::conflita()` e cria o registro.

**Exemplo, anexo:** `POST /agendamentos/{id}/anexos` grava no S3. `GET /anexos/{id}` confere o anexo dentro do escopo da clínica e **redireciona** para uma URL pré-assinada de 10 min. O arquivo não passa pela aplicação no download.

### 4.2 API do app do paciente

1. `POST /api/v1/auth/token {email, senha, clinica, dispositivo?}`: a clínica é encontrada pelo `slug`, o `TenantContext` é ativado, o paciente é buscado pelo e-mail dentro da clínica, a senha é conferida e um token Sanctum é emitido.
2. Nas demais rotas: grupo `api` (limite de 60 req/min por usuário ou IP), depois `auth:sanctum` (resolve o `Paciente` dono do token) e depois `tenant` (a clínica do paciente, `9356b12`).
3. `POST /api/v1/agendamentos`: transação com `lockForUpdate` no profissional, checagem de conflito (409) e de horário livre na agenda (422), criação e, se houver `reagendar_de`, cancelamento do agendamento anterior.

### 4.3 Lembretes

1. O `scheduler` roda `lembretes:enfileirar` a cada 10 min, sem sobreposição.
2. Para cada `Tenant`, o comando seleciona os agendamentos `agendado`/`confirmado` com início entre agora (no fuso da clínica) e +24h e sem `lembrete_enviado_em`. Ele despacha `EnviarLembreteAgendamento` na fila `notificacoes` se `Cache::add("lembretes:enfileirado:{id}")` conseguir a trava.
3. O `worker` consome a fila. O job recarrega o agendamento e ignora os inativos ou já lembrados. Depois chama `CanalComFallback`: tenta o WhatsApp (só com `aceita_whatsapp` e telefone) e, se o paciente não aceitar ou o envio falhar, tenta o SMS. Por fim, grava `lembrete_enviado_em`.
4. Se todos os canais falham, o job lança `FalhaNoEnvioDoLembrete` e é tentado de novo (3x, com backoff). Esgotadas as tentativas, vai para `failed_jobs`.

## 5. Modelo de dados

Banco PostgreSQL único, schema `public`. As tabelas da clínica têm `tenant_id` (FK para `tenants`, com índice).

| Tabela | Principais colunas | Observações |
|---|---|---|
| `tenants` | `nome`, `slug`, `timezone` | A clínica. A coluna `schema` foi removida em 2022 (`database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`). |
| `users` | `tenant_id`, `name`, `email` (único global), `password`, `papel` (`admin`/`recepcao`/`profissional`) | Equipe da clínica, guard `web`. |
| `profissionais` | `tenant_id`, `nome`, `especialidade`, `registro`, `email`, `ativo` | |
| `servicos` | `tenant_id`, `nome`, `duracao_minutos` | A duração define o `fim` do agendamento. |
| `disponibilidades` | `tenant_id`, `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim` | Faixas semanais. |
| `bloqueios` | `tenant_id`, `profissional_id` (nulo = clínica toda), `data`, `data_fim`, `motivo` | |
| `pacientes` | `tenant_id`, `nome`, `cpf` (**criptografado**), `cpf_hash` (HMAC-SHA256), `telefone`, `email` (único por clínica), `data_nascimento`, `senha` (hash, para o app), `aceita_whatsapp` | [ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md) |
| `agendamentos` | `tenant_id`, `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), `notas_clinicas` (**criptografado**), `link_teleconsulta`, `convenio`, `lembrete_enviado_em` | Índice `(profissional_id, inicio)`. |
| `anexos` | `tenant_id`, `agendamento_id`, `caminho` (chave no S3), `nome_original`, `tipo`, `tamanho` | O conteúdo fica no armazenamento de objetos. |
| `lista_espera` | `tenant_id`, `paciente_id`, `profissional_id` (opcional), `servico_id`, `data_desejada`, `observacao`, `avisado_em` | Índice `(tenant_id, data_desejada)`. |
| `personal_access_tokens` | `tokenable` (morph para `Paciente`), `name` (dispositivo), `token` (hash), `last_used_at`, `expires_at` | Sanctum ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-sanctum.md)). |
| `failed_jobs` | `uuid`, `connection`, `queue`, `payload`, `exception` | Jobs que esgotaram as tentativas. |

Os horários (`inicio`, `fim`) são gravados no horário local da clínica. O "agora" é calculado em PHP com `Tenant::agora()` (`timezone` da clínica). O banco de testes é o `horalis_test` (`docker/postgres/criar-banco-testes.sql`).

## 6. Interfaces públicas

**API do app do paciente**, REST JSON versionada na URL ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url.md)). Todas as rotas, menos a do token, pedem `Authorization: Bearer <token>`.

| Método e rota | Entrada | Saída |
|---|---|---|
| `POST /api/v1/auth/token` | `email`, `senha`, `clinica` (slug), `dispositivo?` | 201 `{token, tipo: "Bearer", paciente}` ou 422 |
| `GET /api/v1/horarios` | `profissional_id`, `servico_id`, `data` (≥ hoje no fuso da clínica) | `{data, profissional_id, servico_id, horarios: ["HH:MM"]}` |
| `GET /api/v1/agendamentos` | — | Lista paginada (20) de `AgendamentoResource` |
| `POST /api/v1/agendamentos` | `profissional_id`, `servico_id`, `inicio` (`Y-m-d H:i`), `convenio?`, `reagendar_de?` | 201 com o agendamento, 409 (horário ocupado) ou 422 (fora da agenda) |
| `DELETE /api/v1/agendamentos/{id}` | — | 204. 404 se o agendamento não for do paciente (`c982411`). |

**Painel web** (HTML, sessão): `/login`, `/logout`, `/agenda`, `/agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`, `/pacientes` (+ `/busca`, `/{id}`, `POST`), `/profissionais`, `/lista-espera`.

**Operação:** `GET /health` → `{"status":"ok"}`. Comandos Artisan: `lembretes:enfileirar`, `relatorios:faltas`, `pacientes:criptografar`.

**Interfaces de saída**, para sistemas externos:

- WhatsApp Cloud API: `POST https://graph.facebook.com/{versao}/{phone_number_id}/messages`, com template `lembrete_consulta`;
- Twilio: `POST https://api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json`;
- S3: `put` e URLs pré-assinadas;
- Sentry, via SDK.

## 7. Escalabilidade

- **Aplicação sem estado local:** sessão e cache no Redis ([ADR-013](adrs/ADR-013-sessao-no-redis.md)) e anexos no S3 ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)). Por isso a aplicação pode rodar em várias instâncias atrás de um balanceador. Pelos rastros, eram duas em produção em 2022.
- **Banco único** ([ADR-015](adrs/ADR-015-banco-unico-com-tenant-id-e-escopo-global.md)): uma migration roda uma vez para todas as clínicas. O custo de deploy deixou de crescer com o número de clínicas (380 em 2022; "900 clínicas ativas" em 2025-02, Slack #geral). Em compensação, o banco é um recurso único compartilhado por todas.
- **Trabalho assíncrono:** o envio de lembretes fica fora da requisição e do comando agendado ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md)). O throughput escala com o número de processos `worker`, que hoje é um no compose. O `lembretes:enfileirar` percorre as clínicas em sequência a cada 10 min.
- **Limites conhecidos:** a agenda e o cálculo de horários livres carregam os agendamentos do dia em memória. A busca por nome usa `ilike '%termo%'`, que não aproveita índice B-tree comum. Em 2023 isso foi considerado suficiente para o volume ("a maior clínica tem uns 30 mil pacientes", Slack #geral 2023-06-06).
- **API:** rate limit de 60 req/min por usuário ou IP.

## 8. Segurança

- **Isolamento entre clínicas:** `tenant_id` mais o escopo global `TenantScope`, preenchimento automático na criação, validações `Rule::exists(...)->where('tenant_id')` e testes de isolamento (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`) ([ADR-015](adrs/ADR-015-banco-unico-com-tenant-id-e-escopo-global.md)).
- **Dados sensíveis:** `pacientes.cpf` e `agendamentos.notas_clinicas` com o cast `encrypted` (chave `APP_KEY`, AES-256-CBC). A busca e a unicidade por CPF usam o `cpf_hash` (HMAC-SHA256 com `CPF_HASH_KEY`). `cpf`, `cpf_hash` e `senha` ficam ocultos na serialização ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md)).
- **Autenticação:** painel por sessão (regeneração no login, invalidação no logout, CSRF). API por token opaco Sanctum, revogável apagando a linha ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-sanctum.md)). A senha do paciente fica com cast `hashed`.
- **Anexos:** validação de tipo (`pdf,jpg,jpeg,png,txt`) e tamanho (10 MB). Bucket privado, com download só por URL pré-assinada de 10 min ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)). Pelos rastros, o bucket de produção tem bloqueio de acesso público, criptografia e uma role restrita a put/get.
- **Terceiros:** o Sentry roda com `send_default_pii=false`. As mensagens de lembrete trafegam pela Meta e pelo Twilio, e o WhatsApp exige opt-in (`aceita_whatsapp`).
- **Contêiner:** a imagem roda como `www-data`, e o nginx nega arquivos ocultos.

## 9. Observabilidade

- **Erros:** Sentry (`sentry/sentry-laravel` 4, `config/sentry.php`, DSN em `SENTRY_LARAVEL_DSN`). Tracing configurável por `SENTRY_TRACES_SAMPLE_RATE` (0 no `.env.example`). O postmortem de 2022 mostra o Sentry como principal meio de detecção de incidentes.
- **Logs:** `LOG_CHANNEL=stderr` no `.env.example`, ou seja, logs na saída dos contêineres. Logs de domínio: mudança de status de agendamento (`RegistrarMudancaDeStatus`, com `tenant_id`, de/para e usuário), aviso à lista de espera, falha de envio por canal (`CanalComFallback`, nível `warning`) e envios com driver `log`.
- **Filas:** os jobs que esgotam as tentativas ficam em `failed_jobs` e podem ser reprocessados com `queue:retry`.
- **Saúde:** `GET /health` retorna `ok` estático. No compose, a saúde do `app` é a existência de `/tmp/horalis-pronto` (criado depois do migrate e do seed), e postgres e redis têm healthchecks próprios.
- **Relatório operacional:** `relatorios:faltas` (taxa de faltas por profissional no mês).
- **Needs Input:** o postmortem de 2022 lista ações como "alerta no Sentry quando um mesmo erro passar de 500 eventos em 5 minutos" e "pausar o worker automaticamente durante deploys". Nada disso é verificável no repositório.

## 10. Riscos

Riscos e problemas observados no HEAD. **Não são decisões**: foram registrados aqui, e não corrigidos, conforme as restrições do trabalho.

| # | Risco | Evidência | Impacto |
|---|---|---|---|
| R1 | **Isolamento "fail-open".** O `TenantScope` só filtra quando há tenant ativo. Em worker, scheduler, CLI e no login web, as consultas Eloquent não são filtradas, e cada ponto precisa filtrar `tenant_id` à mão (como fazem `EnfileirarLembretes`, `RelatorioFaltas` e `AvisarListaEspera`). SQL cru e `DB::table` também escapam do escopo. | `app/Tenancy/TenantScope.php`, `app/Console/Commands/CriptografarDadosPacientes.php` | Vazamento de dados entre clínicas num novo ponto de entrada que esqueça o filtro. Risco já previsto na ata de 2022-05-20. |
| R2 | **Papéis não aplicados.** `users.papel` só aparece no layout. Não há gates nem policies. Qualquer usuário do painel vê as notas clínicas na ficha do paciente. | `resources/views/layouts/painel.blade.php`, `resources/views/pacientes/show.blade.php`, `app/Providers/AuthServiceProvider.php` | Acesso indevido a dado de saúde dentro da própria clínica. |
| R3 | **`TrustProxies` voltou ao padrão** no upgrade para o Laravel 10, sem proxies confiáveis. Antes era `'*'` (`69b2887`). | `40d1dc9`, `app/Http/Middleware/TrustProxies.php` | Atrás do balanceador, IP do cliente, esquema (`https`) e rate limit podem usar os dados do proxy. **Needs Input:** não se sabe se a produção compensa isso de outra forma. |
| R4 | **Lista de espera não notifica ninguém.** `AvisarListaEspera` só grava `avisado_em` e escreve um log. | `app/Listeners/AvisarListaEspera.php` | Pacientes marcados como "avisados" sem ter recebido aviso. |
| R5 | **Corrida na marcação pelo painel.** O `AgendamentoController@store` do painel checa conflito e cria o agendamento sem transação nem lock. A API usa `lockForUpdate`. Não há restrição de exclusão no banco. | `app/Http/Controllers/AgendamentoController.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php` | Dois agendamentos sobrepostos para o mesmo profissional. |
| R6 | **Feriados móveis fixos em configuração**, só de 2019 e 2020. | `config/feriados.php` | A partir de 2021, os feriados móveis (Carnaval, Sexta-feira Santa, Corpus Christi) não bloqueiam a agenda. |
| R7 | **Redis como ponto único** para sessão, cache (travas de lembrete) e fila. | `.env.example`, `config/session.php`, `config/queue.php` | Indisponibilidade do Redis derruba o login do painel e os lembretes. |
| R8 | **Lembrete enviado antes da marca.** O job envia e só depois grava `lembrete_enviado_em`. Timeout ou falha entre os dois passos gera reenvio. A trava de enfileiramento dura 1h. | `app/Jobs/EnviarLembreteAgendamento.php`, `contexto/slack/arquitetura.md` (2024-03-12) | Lembretes duplicados, o que já aconteceu em 2020 e em 2024. |
| R9 | **Tokens da API sem expiração** (`expiration => null`), e o login do app sem limitador específico além dos 60/min. | `config/sanctum.php`, `app/Providers/RouteServiceProvider.php` | Um token vazado vale até ser revogado, e há espaço para força bruta lenta. |
| R10 | **Chaves de dados.** Perder ou trocar a `APP_KEY` ou a `CPF_HASH_KEY` torna CPF e notas ilegíveis, ou quebra a busca por CPF. O `.env.example` versiona valores de desenvolvimento das duas chaves. | `.env.example`, `config/app.php` | Perda de dados ou previsibilidade se os valores forem reaproveitados. |
| R11 | **Dados pessoais em logs.** O `LogCanal` registra telefone e mensagem completa, e o `.env.example` vem com `APP_DEBUG=true`. | `app/Lembretes/Canais/LogCanal.php`, `.env.example` | Exposição de PII se o driver `log` ou o debug forem usados fora de desenvolvimento. |
| R12 | **Consentimento só para WhatsApp.** O SMS sai para qualquer paciente com telefone, e a API não tem endpoint para o paciente gerir o `aceita_whatsapp` ("no app entra na próxima versão", 2023). | `app/Lembretes/Canais/SmsTwilio.php`, `routes/api.php` | Questão de LGPD sobre dados enviados a terceiros. |
| R13 | **DDD padrão 11** na normalização de telefones sem DDD. | `app/Lembretes/Telefone.php` | Lembrete enviado para um número errado em clínicas fora de São Paulo. |
| R14 | **Produção não verificável.** Não há IaC nem CI no repositório. A topologia de produção conhecida é de 2022. A imagem instala dependências de desenvolvimento, e o entrypoint roda `migrate` e `db:seed` a cada subida. | `docker/Dockerfile`, `docker/entrypoint.sh`, `docs/postmortems/2022-04-12-deploy-travado.md` | Documentação de produção pode estar desatualizada. Seeds e dependências de dev representam risco se a imagem for usada em produção. |
| R15 | **Health check raso:** `/health` não verifica banco, Redis nem S3. | `routes/web.php` | O balanceador pode manter no ar uma instância degradada. |
| R16 | **Documento de arquitetura desatualizado.** O `docs/ARQUITETURA.md` (2019) descreve um sistema que não existe mais. | `docs/ARQUITETURA.md` | Pessoas e agentes de IA podem tratar como vigente o que já mudou. |
| R17 | **Worker e scheduler únicos**, sem política de restart no compose. | `docker-compose.yml` | Os lembretes param em silêncio se o processo cair. |
