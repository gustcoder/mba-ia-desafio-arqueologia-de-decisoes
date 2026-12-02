# ADR-006: Fila no Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima (CTO), Marcos Teixeira e Juliana Prado
- **Relações:**
  - supersedes [ADR-005](ADR-005-lembretes-sincronos-por-comando-agendado.md)

## Contexto

Com mais clínicas, o comando síncrono de lembretes ([ADR-005](ADR-005-lembretes-sincronos-por-comando-agendado.md)) passou a demorar mais que o intervalo do cron. Em 2020-02-10 uma execução levou 14 minutos. A execução seguinte começou antes do fim da anterior, e as duas enviaram os mesmos lembretes. A Clínica Movimento reclamou de pacientes que receberam o lembrete "duas vezes, às vezes três". O envio era "uma conexão smtp por e-mail, e o smtp da VPS fica lento de tarde" (Slack #arquitetura, 2020-02-11).

## Opções consideradas

1. **Só `withoutOverlapping()` no agendamento**, como paliativo. Descartada como solução isolada: "a execução seguinte só pula e os lembretes atrasam. resolve a duplicação, não o tempo" (Juliana).
2. **Fila com driver `database`**: "o mais fácil, não precisa subir nada novo" (Marcos). Descartada por Rafael: "o worker fica fazendo polling e lock na tabela jobs o tempo todo, isso pesaria no Postgres, que já fica apertado na VPS de tarde", e "ainda tem a dúvida de em qual schema essa tabela ficaria" (por causa da [ADR-004](ADR-004-isolamento-por-schema-por-clinica.md)).
3. **Amazon SQS.** Descartada: "a gente nem tá na aws" e "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (Rafael).
4. **Redis com worker em processo separado**, a opção escolhida.

## Decisão

Opção 4, decidida em 2020-02-12 ("fechado: redis + worker dedicado"):

- o envio sai de dentro do comando. O `lembretes:enviar` vira `lembretes:enfileirar`, que só seleciona o que precisa sair e despacha um job por lembrete;
- job `EnviarLembreteAgendamento`, na fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá";
- trava no cache por agendamento para não despachar o mesmo lembrete duas vezes;
- `withoutOverlapping()` entra junto no agendamento do comando.

## Consequências

### Positivas

- O `lembretes:enfileirar` passou a rodar em 3 segundos, e não houve mais reclamações de lembrete duplicado (Slack, 2020-02-17 e 2020-02-18).
- Jobs que falham ficam registrados (`failed_jobs`, `6252025`) e podem ser reprocessados. No incidente de 2022-04-12, os lembretes "ficaram no Redis e puderam ser reprocessados" com `queue:retry` (postmortem).
- O Redis passou a servir também para sessão e cache ([ADR-013](ADR-013-sessao-no-redis.md)).
- A fila deu o ponto de extensão para os canais de lembrete ([ADR-007](ADR-007-interface-de-canal-para-lembretes.md)).

### Negativas

- Mais dois componentes para operar: Redis e worker (hoje os serviços `redis` e `worker` do `docker-compose.yml`).
- Timeouts mal combinados entre job e worker geraram jobs presos e SMS repetidos quando o Twilio ficou instável. Em 2024-03-12 foi preciso ajustar `$timeout`, `$tries` e `$backoff` do job e o `--timeout` do worker (`83763e2`).
- Num deploy com migration, os jobs das clínicas não migradas falham em massa. O postmortem de 2022 registra a pausa manual do worker e uma ação para automatizá-la.

## Inconsistência nas fontes

No Slack (2020-02-17), Marcos diz que o worker roda "no container `worker`, com supervisor reiniciando se cair". O arquivo `scripts/supervisor/horalis-worker.conf`, do commit `e4cf1d5`, configura o supervisor direto na VPS (`/var/www/horalis/artisan`, usuário `deploy`). **Needs Input:** não dá para saber pelas fontes se o worker de produção rodava em contêiner ou direto no host da VPS. Isso não muda a decisão registrada aqui.

## Evidências

- **Commits:** `e4cf1d5` (Redis e worker no docker-compose, supervisor), `2fb26b9` (job de envio, `QUEUE_CONNECTION=redis`, predis), `d79772d` (`lembretes:enviar` vira `lembretes:enfileirar`, com `withoutOverlapping`), `6252025` (tabela de failed jobs), `8142e75` (evita lembrete duplicado na fila), `83763e2` (ajuste de timeout, tries e backoff).
- **Arquivos:** `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`, `scripts/supervisor/horalis-worker.conf`.
- **Rastros:** `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18; 2024-03-12), `docs/postmortems/2022-04-12-deploy-travado.md`.
