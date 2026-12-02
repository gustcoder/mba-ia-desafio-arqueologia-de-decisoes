# ADR-015: Schema único com `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira, Juliana Prado, Thiago Fonseca e Beatriz Nogueira (participantes da reunião)
- **Relações:**
  - supersedes [ADR-004](ADR-004-isolamento-por-schema-por-clinica.md)
  - depends on [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md)

## Contexto

Em 2022-04-12, um deploy com uma coluna nova em `agendamentos` fez o `tenants:migrate` percorrer 380 schemas em cerca de 5h30. As clínicas ainda não migradas tiveram erro 500 no painel e no app (postmortem). Uma das ações do postmortem foi "Avaliar o modelo de multi-tenancy". A reunião de 2022-05-20 cumpriu essa ação, e Rafael listou os dois problemas que qualquer opção precisava resolver:

1. o tempo de migration cresce com o número de clínicas (380, com previsão de passar de 600 até o fim de 2023);
2. durante o deploy existe um estado misto, com parte das clínicas no schema novo e parte no antigo.

## Opções consideradas

1. **(a) Manter um schema por clínica, migrando em paralelo** (protótipo da Juliana: de 5h30 para cerca de 50 min com 8 processos). Descartada: "Só reduz o tempo; não muda a natureza do problema". O estado misto continua, e índices em tabelas grandes em paralelo "podem derrubar o desempenho para todos" (Thiago).
2. **(b) Um banco por clínica.** Descartada: piora a migração (380 bancos) e a gestão de conexões, e "o limite de conexões do RDS já é uma preocupação hoje".
3. **(c) Schema único com Row Level Security do PostgreSQL** (proposta da Beatriz). Descartada: conflita com o pool de conexões (risco de uma requisição "herdar a variável da anterior e enxergar dados de outra clínica") e "ninguém do time domina RLS". Rafael registrou que a ideia "pode ser revisitada se o time ganhar experiência".
4. **(d) Schema único com coluna `tenant_id` e escopo global na aplicação** (proposta do Rafael e do Marcos). **Escolhida.**

## Decisão

Opção (d). "A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto: ou a tabela tem a coluna nova para todo mundo, ou não tem para ninguém" (ata de 2022-05-20).

- Todas as tabelas da clínica ganham `tenant_id`. A trait `BelongsToTenant` aplica um escopo global (`TenantScope`) e preenche o campo na criação.
- O middleware `IdentificarTenant` define o tenant atual (`TenantContext`) a partir do usuário logado ou, na API, do dono do token (`9356b12`). A ata previa que "os jobs carregam o `tenant_id` no payload". No HEAD, porém, o `EnviarLembreteAgendamento` recebe só o `agendamentoId` e obtém a clínica pelo próprio agendamento (`tenant_id` e relação `tenant`). Sem tenant ativo no worker, o escopo global não filtra essa leitura.
- O `tenants:migrate` deixa de existir e volta a ser o `php artisan migrate` normal.
- **Condição:** a migração só começa depois da criptografia por campo em produção ([ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md)).
- Mitigação dos riscos: testes de isolamento entre clínicas e revisão obrigatória de qualquer uso de `withoutGlobalScopes` ou `DB::table`.

A cópia dos dados foi feita numa janela de sábado, concluída com "contagens batendo em todas as tabelas" (Slack #arquitetura, 2022-06-27). O código do modelo antigo foi removido em `827b1b7`.

## Divergência entre fontes sobre o motivo

- **Ata da reunião (2022-05-20):** o motivo é o deploy (tempo de migration e estado misto). A economia de infraestrutura aparece só como "efeito colateral bem-vindo", e a ata é explícita: "**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy."
- **Slack #geral (2023-10-17):** Helena, preparando uma apresentação para o conselho, afirma que "a unificação do banco foi pra economizar no RDS", e Thiago responde "sim, a conta caiu bastante depois disso".

**Fonte adotada: a ata.** Ela é contemporânea à decisão, foi escrita por um participante (Marcos Teixeira) e registra a discussão das opções, inclusive a rejeição explícita do argumento de custo. Helena não está entre os participantes da reunião, e a mensagem de 2023 foi escrita mais de um ano depois, para uma apresentação. A resposta do Thiago confirma que o custo caiu, o que bate com o "efeito colateral" que a própria ata previa, mas não diz que esse foi o motivo. Este registro não corrige a fonte: ela continua como está, e a divergência fica documentada aqui.

## Consequências

### Positivas

- Uma migration roda uma única vez para todas as clínicas, e o deploy não tem mais estado misto.
- Menos conexões e menos metadados no banco ("provavelmente dá para usar uma instância de RDS menor", Thiago, na ata). Esse foi um efeito colateral, não o motivo.

### Negativas

- O isolamento passa a depender da aplicação. Uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica (risco registrado na ata).
- O escopo só filtra quando há um tenant ativo no `TenantContext` (`app/Tenancy/TenantScope.php`). Comandos e jobs precisam filtrar explicitamente por `tenant_id`, como faz o `lembretes:enfileirar`.
- A reescrita do comando de lembretes na unificação introduziu uma comparação de horário em UTC que fez os lembretes saírem 3h adiantados até o hotfix de 2022-11-08 (`81c9949`, Slack #geral).
- A separação física que motivou a [ADR-004](ADR-004-isolamento-por-schema-por-clinica.md) deixa de existir. Essa perda é compensada pela [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-por-campo.md) e pelos testes de isolamento.

## Evidências

- **Commits:** `396964c` (escopo global de tenant nos models), `e75b0d0` (middleware `IdentificarTenant`), `08fab1a` (tabelas da clínica no schema `public` com `tenant_id`), `f60eb60` (comando para copiar os dados dos schemas), `f61f605` (testes de isolamento entre clínicas), `827b1b7` (remove o schema por clínica), `9356b12` (tenant identificado pelo dono do token), `d7a7363` (remove os comandos de migração já executados).
- **Arquivos:** `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`, `app/Console/Commands/UnificarSchemas.php` (removido em `d7a7363`), `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- **Rastros:** `contexto/atas/2022-05-20-reuniao-tenancy.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/slack/arquitetura.md` (2022-05-20, 2022-06-27), `contexto/slack/geral.md` (2022-11-08, 2023-10-17).
