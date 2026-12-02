# ADR-010: Autenticação da API com tokens opacos do Laravel Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima (CTO) e Beatriz Nogueira, com Juliana Prado
- **Relações:**
  - depends on [ADR-009](ADR-009-api-rest-versionada-na-url.md)

## Contexto

A API do app do paciente ([ADR-009](ADR-009-api-rest-versionada-na-url.md)) precisava autenticar pacientes, que até então não tinham acesso ao sistema. Um requisito apareceu na discussão: poder derrubar o acesso. "paciente perde o celular, clínica bloqueia o paciente, como derruba o token?" (Juliana, Slack #arquitetura, 2021-02-17).

## Opções consideradas

1. **JWT com `tymon/jwt-auth`**, proposta da Beatriz, "que eu usava no meu emprego anterior". Para revogar, ela sugeriu "blacklist no cache, ou token curto com refresh".
2. **Laravel Sanctum**, com token opaco guardado no banco.

## Decisão

Opção 2: "fechado: REST, /api/v1, Sanctum com um token por dispositivo" (Rafael). Motivos registrados:

- JWT stateless "é chato de revogar" (Juliana). Com blacklist ou refresh, "a gente reinventa sessão em cima de jwt" (Rafael);
- com o Sanctum, "token opaco guardado no banco, revogar é apagar a linha" (Rafael);
- "é oficial do laravel, menos uma dependência de terceiro" (Beatriz).

## Consequências

### Positivas

- Revogar um acesso é apagar o registro do token em `personal_access_tokens`.
- Um token por dispositivo: o login recebe um nome de `dispositivo` (`app/Http/Controllers/Api/V1/AuthController.php`).

### Negativas

- Cada requisição autenticada consulta o banco para validar o token.
- No modelo de schema por clínica ([ADR-004](ADR-004-isolamento-por-schema-por-clinica.md)), a tabela de tokens ficava no schema da clínica, e o app precisava mandar o slug da clínica no login e no cabeçalho `X-Clinica` para o middleware ajustar o `search_path` antes do Sanctum (Slack, 2021-02-18). Depois da unificação ([ADR-015](ADR-015-banco-unico-com-tenant-id-e-escopo-global.md)), a clínica passou a ser identificada pelo dono do token (`9356b12`), e o cabeçalho deixou de existir.
- O paciente virou um usuário autenticável (`Paciente extends Authenticatable`, com `HasApiTokens`), com uma senha própria gerenciada pela recepção na ficha (`7e10085`).

## Evidências

- **Commits:** `4381c6b` (instala o Sanctum), `e75f608` (login do paciente por token), `7e10085` (senha do app na ficha do paciente), `9356b12` (tenant identificado pelo dono do token).
- **Arquivos:** `config/sanctum.php`, `app/Models/Paciente.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`, `routes/api.php`.
- **Rastros:** `contexto/slack/arquitetura.md` (2021-02-17, 2021-02-18).
