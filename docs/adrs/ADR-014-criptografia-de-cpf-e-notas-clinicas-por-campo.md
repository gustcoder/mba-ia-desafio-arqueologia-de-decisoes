# ADR-014: Criptografia por campo de CPF e notas clínicas, com hash com chave para buscar por CPF

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima (CTO), seguindo a orientação de Paula Mendes (DPO, consultoria externa), com Helena Duarte (CEO) em cópia
- **Relações:** nenhuma declarada nesta ADR.

> **Sobre a data:** a recomendação da DPO é de 2022-05-03. A aceitação da decisão, "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu", está na resposta do Rafael em 2022-05-04, no mesmo arquivo de e-mail.

## Contexto

Depois do incidente de 2022-04-12 (postmortem), a equipe passou a avaliar a unificação dos dados das clínicas num banco só ([ADR-015](ADR-015-banco-unico-com-tenant-id-e-escopo-global.md)). Rafael e Helena consultaram a DPO. Ela respondeu que a unificação "não é proibida, mas muda o nível de proteção que hoje vem 'de graça' pela separação" por schema ([ADR-004](ADR-004-isolamento-por-schema-por-clinica.md)).

## Opções consideradas

1. **Contar apenas com a criptografia em repouso do banco gerenciado.** Descartada pela DPO: ela "protege contra outro tipo de risco (alguém levar o disco ou um backup)", mas não protege "contra acesso pela aplicação nem contra consultas", inclusive "uma consulta mal escrita que traga registros de outra clínica".
2. **Criptografar campo a campo na aplicação, com um hash com chave para a busca por CPF**, a opção adotada.
3. **Unificar primeiro e "criptografar depois"**, ou fazer as duas coisas ao mesmo tempo. Descartada: "Não recomendo fazer as duas coisas ao mesmo tempo nem 'criptografar depois'".

## Decisão

Opção 2, nos termos da DPO e da ata de 2022-05-20:

- `cpf` (pacientes) e `notas_clinicas` (agendamentos) gravados com o cast `encrypted` do Laravel, ou seja, criptografados pela aplicação com a `APP_KEY`;
- coluna `cpf_hash` com HMAC-SHA256 do CPF normalizado, usando uma chave própria (`CPF_HASH_KEY`), separada do banco. A busca e a verificação de duplicidade por CPF comparam esse hash;
- dados existentes convertidos pelo comando `pacientes:criptografar`;
- tudo isso em produção **antes** da unificação, como condição explícita para a [ADR-015](ADR-015-banco-unico-com-tenant-id-e-escopo-global.md).

## Consequências

### Positivas

- Quem olhar a tabela diretamente vê só texto cifrado em `cpf` e `notas_clinicas`.
- A busca exata por CPF continua funcionando (`PacienteController@busca`) sem expor o número.

### Negativas

- Não dá para fazer busca parcial nem ordenação por CPF ou notas no banco. A busca por CPF só funciona com o número completo.
- Duas chaves críticas (`APP_KEY` e `CPF_HASH_KEY`): perder ou trocar qualquer uma delas sem rotação planejada torna os dados ilegíveis ou a busca por CPF inútil.
- A verificação de "já criptografado" no comando de conversão tenta decifrar cada valor (`CriptografarDadosPacientes::jaCriptografado`), o que custa um processamento por linha.

## Needs Input

- A DPO pediu também para atualizar o RIPD, restringir e registrar o acesso direto ao banco de produção e manter testes de isolamento. Os testes existem (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`). **Needs Input:** nenhuma fonte confirma se o RIPD foi atualizado nem se o acesso direto ao banco foi restringido.

## Evidências

- **Commits:** `1be1d22` (criptografia de CPF e notas clínicas), `98ff77d` (busca de paciente por CPF com hash), `1896d92` (comando para criptografar os dados existentes), `0b019de` (testes de criptografia e busca por CPF).
- **Arquivos:** `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`, `tests/Feature/CriptografiaTest.php`, `tests/Unit/HashCpfTest.php`.
- **Rastros:** `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração").
