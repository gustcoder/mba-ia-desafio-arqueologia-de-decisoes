# ADR-013: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima (CTO), com Thiago Fonseca e Juliana Prado
- **Relações:**
  - depends on [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)
  - relates to [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)

## Contexto

A sessão do painel era a padrão do Laravel, em arquivo (`storage/framework/sessions`, segundo o `docs/ARQUITETURA.md`). Quando a segunda instância entrou no balanceador, em 2021-08-09, houve "gente sendo deslogada do nada". Juliana explicou: "sessão também tá em arquivo... trocou de instância, perdeu a sessão" (Slack #arquitetura, 2021-08-10). É o mesmo problema de estado local que afetou os anexos ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)).

## Opções consideradas

- **Sessão no Redis que já existia**, a opção adotada. O Redis já estava em produção por causa da fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)), no ElastiCache.
- **Needs Input:** nenhuma fonte registra alternativas, como sessão em banco ou afinidade de sessão (*sticky sessions*) no balanceador.

## Decisão

"no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache" e "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (Rafael, 2021-08-10).

O commit da mudança (`4e96d46`) também passou o **cache** de `file` para `redis`. **Needs Input:** a troca do cache não aparece na conversa. Fica implícito que o motivo é o mesmo (estado compartilhado entre instâncias), mas nenhuma fonte o declara. Hoje o cache guarda, por exemplo, a trava `lembretes:enfileirado:{id}` usada pelo `lembretes:enfileirar`.

## Consequências

### Positivas

- A sessão independe da instância que atende a requisição. Desde 2021-08-18 o painel roda com duas instâncias no balanceador.
- Nenhum componente novo: reaproveita a conexão Redis da fila.

### Negativas

- O Redis passa a concentrar fila, cache e sessões. Se ele ficar indisponível, o painel perde o login e os lembretes param de ser enfileirados e enviados.
- Sessão e fila usam a mesma conexão `default` do Redis (`config/session.php` sem `SESSION_CONNECTION` definido; `config/queue.php`).

## Evidências

- **Commits:** `4e96d46` (sessões no Redis, também cache no Redis).
- **Arquivos:** `config/session.php`, `config/cache.php`, `.env.example`, `docker-compose.yml`.
- **Rastros:** `contexto/slack/arquitetura.md` (2021-08-10, 2021-08-18), `docs/ARQUITETURA.md` (seção "Autenticação", estado anterior), `docs/postmortems/2022-04-12-deploy-travado.md` ("Redis gerenciado (ElastiCache) para fila e sessões").
