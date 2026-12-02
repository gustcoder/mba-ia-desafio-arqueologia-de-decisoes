# ADR-012: Anexos no S3 privado, com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO), Thiago Fonseca (infra) e Juliana Prado
- **Relações:**
  - depends on [ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)
  - relates to [ADR-013](ADR-013-sessao-no-redis.md)

## Contexto

Desde 2019 os anexos (exames e documentos) ficavam no disco local do servidor, em `storage/app/anexos`, e o download passava pelo Laravel (`docs/ARQUITETURA.md`). Em 2021-08-09 Thiago subiu uma segunda instância da aplicação atrás do balanceador ([ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)). No dia seguinte, a Clínica Movimento reclamou que "o anexo sumiu": o exame dava 404 "uma vez sim uma vez não", porque o "upload caiu numa instância e o download na outra" (Juliana, Slack #arquitetura, 2021-08-10). A segunda instância foi retirada até a correção.

## Opções consideradas

- **Armazenamento de objetos (S3) com URL pré-assinada**, a opção adotada.
- **Needs Input:** nenhuma fonte registra alternativas avaliadas, como disco compartilhado entre as instâncias ou afinidade de sessão no balanceador. Rafael anunciou a solução diretamente.

## Decisão

"anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público" (Rafael, 2021-08-10). Detalhes acertados na mesma conversa:

- bucket com bloqueio de acesso público e criptografia, e uma role para a aplicação "só com put/get nele" (Thiago);
- disco `s3` no Laravel e um serviço S3 local no compose de desenvolvimento (Thiago);
- comando `anexos:migrar-para-s3` para copiar os arquivos existentes e atualizar o caminho no banco (`220dd2e`). Cerca de 41 mil arquivos foram copiados, e os locais foram apagados depois de conferidas as contagens.

No HEAD: `app/Anexos/ArmazenamentoAnexos.php` grava em `tenants/{tenant_id}/agendamentos/{id}/{uuid}.{ext}`, e o `AnexoController@show` redireciona para uma URL temporária válida por 10 minutos (`VALIDADE_MINUTOS = 10`).

## Consequências

### Positivas

- Upload e download funcionam em qualquer instância. Em 2021-08-18 as duas instâncias voltaram ao balanceador, e o teste "alternando instância" passou (Marcos).
- O arquivo não é servido pela aplicação nem fica público. A URL expira.

### Negativas

- Depois de gerada, a URL dá acesso ao arquivo a quem a tiver, até expirar. O controle de acesso acontece só no momento da geração (rota autenticada do painel).
- Mais uma dependência externa e uma migração única de dados (o comando foi removido depois de usado, em `d7a7363`).
- Ajuste de `Content-Type` dos anexos depois da mudança (`6ac7756`).

## Evidências

- **Commits:** `72295a3` (disco s3 e serviço s3 local no compose), `1eec607` (anexos no S3 com URL temporária), `220dd2e` (comando para migrar anexos locais para o S3), `6ac7756` (content-type dos anexos), `e1f518b` (testes com storage fake), `d7a7363` (remove os comandos de migração já executados).
- **Arquivos:** `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php` (removido em `d7a7363`), `tests/Feature/Painel/AnexoTest.php`.
- **Rastros:** `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19), `docs/ARQUITETURA.md` (seção "Anexos", estado anterior).
