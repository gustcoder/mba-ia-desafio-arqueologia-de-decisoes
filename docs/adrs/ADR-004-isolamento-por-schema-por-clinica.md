# ADR-004: Isolamento de dados com um schema PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado e Helena Duarte (CEO), seguindo a orientação do advogado da empresa (Dr. Otávio)
- **Relações:**
  - depends on [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)
  - superseded by [ADR-015](ADR-015-banco-unico-com-tenant-id-e-escopo-global.md)

## Contexto

O sistema ia guardar dados de saúde de pacientes, que a LGPD trata como dados sensíveis. O advogado da empresa recomendou que os dados de cada clínica ficassem isolados "da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra" (ata do kickoff).

## Opções consideradas

1. **Um schema por clínica** no mesmo banco PostgreSQL (`clinica_<slug>`), com as mesmas tabelas em cada um.
2. **Banco único com uma coluna `clinica_id`** em cada tabela, filtrando por ela nas consultas.

## Decisão

Opção 1. A aplicação identifica a clínica pelo usuário logado e aponta a conexão para o schema certo em cada requisição. A opção 2 foi descartada "pelo risco de vazamento de dados entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica" (ata do kickoff). O `docs/ARQUITETURA.md` repete o motivo: "um filtro esquecido numa consulta não tem como mostrar o paciente de outra clínica. Essa foi a orientação do advogado da empresa."

Como foi implementada:

- o schema `public` guarda `tenants` e `users`; cada `clinica_<slug>` guarda as tabelas do dia a dia;
- o middleware `DefinirSchemaTenant` troca o `search_path` para `clinica_<slug>, public` (`7a4da6a`);
- as migrations da clínica ficam em `database/migrations/tenant` e rodam em todos os schemas com `php artisan tenants:migrate` (`797ec44`);
- `php artisan tenants:criar` cria a clínica, o schema e o usuário admin (`47031f4`).

## Consequências

### Positivas

- Uma consulta esquecida sem filtro não enxerga outra clínica: a separação era física, no nível do schema.

### Negativas

- Toda mudança de tabela da clínica exige percorrer todos os schemas. O próprio `docs/ARQUITETURA.md` avisa que, se a migration for para a pasta errada, "a tabela é criada só no `public` e a tela quebra".
- O tempo de deploy cresce com o número de clínicas. Em 2022-04-12, com 380 schemas, o `tenants:migrate` levou cerca de 5h30. Durante esse tempo, as clínicas ainda não migradas receberam erro 500 no painel e no app (postmortem).
- Por causa do schema, a API de 2021 precisou receber a clínica num cabeçalho `X-Clinica` antes da autenticação, para que o Sanctum encontrasse a tabela de tokens no schema certo (Slack #arquitetura, 2021-02-18).
- A tabela de jobs de uma fila no banco teria o problema de "em qual schema essa tabela ficaria", o que pesou contra a fila em banco em 2020 ([ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)).
- Foi substituída em 2022 por um banco único com `tenant_id` ([ADR-015](ADR-015-banco-unico-com-tenant-id-e-escopo-global.md)). Os comandos e o middleware deste modelo foram removidos em `827b1b7`.

## Evidências

- **Commits:** `3b304c1` (wip tenancy), `7a4da6a` (schema por clínica, `search_path` no middleware), `797ec44` (`tenants:migrate`), `47031f4` (`tenants:criar`), `a9fcba1`, `6d40f5d`, `827eee1`, `d2bbdab` (ajustes no `tenants:migrate`), `827b1b7` (remoção do schema por clínica).
- **Arquivos:** `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php` (todos removidos em `827b1b7`), `database/migrations/2019_05_06_140000_create_tenants_table.php`.
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3, "Dados das clínicas e LGPD"), `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas"), `contexto/slack/arquitetura.md` (2019-05-14, 2021-02-18), `docs/postmortems/2022-04-12-deploy-travado.md`.
