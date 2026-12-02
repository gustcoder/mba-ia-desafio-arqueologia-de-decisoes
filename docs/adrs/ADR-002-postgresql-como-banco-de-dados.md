# ADR-002: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-01
- **Decisores:** Rafael Lima (CTO). **Needs Input** sobre quem mais participou.
- **Relações:** nenhuma declarada nesta ADR.

> **Sobre a data:** o commit inicial `c5c258b` (2019-04-01) já sai com `DB_CONNECTION=pgsql` no `.env.example` e um serviço `postgres:11` no `docker-compose.yml`. A ata do kickoff (2019-04-02) só registra o fato consumado: "Banco: Postgres (o Rafael já deixou configurado)". A data adotada é a do commit, o primeiro registro. A decisão pode ser anterior.

## Contexto

O MVP precisava de um banco relacional para agenda, pacientes e clínicas ([ADR-001](ADR-001-monolito-laravel-com-blade.md)). A escolha aparece nas fontes já tomada: a ata do kickoff a lista em "Outros pontos de stack", sem discussão.

## Opções consideradas

- **PostgreSQL**, a opção adotada.
- **Needs Input:** nenhuma fonte registra alternativas avaliadas.

## Decisão

Usar PostgreSQL como único banco relacional da aplicação.

**Needs Input:** o motivo da escolha não está registrado. A ata diz apenas que Rafael "já deixou configurado". Não é possível afirmar a partir das fontes que o PostgreSQL foi escolhido por causa dos schemas (usados depois na [ADR-004](ADR-004-isolamento-por-schema-por-clinica.md)). Essa ligação parece plausível, mas não tem prova.

## Consequências

### Positivas

- O isolamento por schema de 2019 ([ADR-004](ADR-004-isolamento-por-schema-por-clinica.md)) usou recursos próprios do PostgreSQL: um schema `clinica_<slug>` por clínica e a troca de `search_path` por requisição.
- A busca de pacientes por nome usa `ilike` (`app/Http/Controllers/PacienteController.php`), um operador do PostgreSQL. Isso pesou em 2023 para não adotar um buscador externo ("a busca de hoje no banco dá conta", Slack #geral 2023-06-06).
- Na migração para a AWS, o banco foi para um serviço gerenciado (RDS) sem trocar de motor ([ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)).

### Negativas

- Parte do código depende de recursos específicos do PostgreSQL (`ilike`; o `search_path` até 2022), o que amarra a aplicação a esse banco.
- As versões precisam de atualização periódica: 13 (`ea99585`), 15 (`3962b4f`) e 16 (`c83bd4a`) no ambiente de desenvolvimento.

## Evidências

- **Commits:** `c5c258b` (projeto inicial com `pgsql` e `postgres:11`), `ea99585`, `3962b4f`, `c83bd4a` (atualizações de versão).
- **Arquivos:** `config/database.php`, `.env.example`, `docker-compose.yml`, `app/Http/Controllers/PacienteController.php`.
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Outros pontos de stack"), `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas").
