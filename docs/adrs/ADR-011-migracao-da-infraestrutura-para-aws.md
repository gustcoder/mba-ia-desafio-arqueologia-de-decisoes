# ADR-011: Migração da infraestrutura da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** **Needs Input.** Rafael Lima (CTO) anuncia a conclusão, mas nenhuma fonte registra quem decidiu.
- **Relações:**
  - supersedes [ADR-003](ADR-003-hospedagem-em-vps-unica.md)

> **Sobre a data:** a decisão em si não está registrada. A data adotada é a do primeiro registro explícito, a mensagem do Rafael no Slack #arquitetura em 2021-06-07: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30". A decisão é anterior. O commit `69b2887` (2021-05-11, configuração para rodar atrás de load balancer) provavelmente faz parte da preparação, mas nenhuma fonte liga explicitamente esse commit à migração.

## Contexto

Desde 2019 a produção rodava numa única VPS ([ADR-003](ADR-003-hospedagem-em-vps-unica.md)). Em 2020 já havia sinais de aperto: Postgres e SMTP lentos à tarde, disco a 85% (Slack #arquitetura). Ao descartar o SQS em 2020-02-12, Rafael disse: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê".

**Needs Input:** nenhuma fonte diz **por que** a empresa migrou para a AWS em 2021, **quais alternativas** foram avaliadas (outra VPS maior, outros provedores de nuvem, PaaS) nem **quando** a decisão foi tomada. Os sinais de aperto de 2020 são compatíveis com a mudança, mas nenhuma fonte os apresenta como motivo, então não são registrados aqui como tal.

## Opções consideradas

- **Migrar para a AWS com serviços gerenciados**, a opção adotada.
- **Needs Input:** as alternativas não estão registradas.

## Decisão

A produção saiu da VPS e foi para a AWS. Pelos rastros de 2021 e 2022:

- banco em PostgreSQL gerenciado (RDS), uma instância;
- Redis gerenciado (ElastiCache) para fila e, depois, sessões ([ADR-013](ADR-013-sessao-no-redis.md));
- aplicação e worker rodando na AWS, e em 2022 "duas instâncias da aplicação Laravel atrás de um balanceador" mais "um contêiner de worker" (postmortem);
- deploy por pipeline (postmortem), no lugar do `scripts/deploy.sh` da VPS, removido em `cad4e26`;
- scheduler em contêiner próprio (`d93c79b`, 2021-06-15) no lugar do cron do servidor.

## Consequências

### Positivas

- Banco e Redis passam a ser serviços gerenciados.
- A aplicação passa a rodar atrás de um balanceador, o que abriu caminho para várias instâncias. Em `69b2887` (2021-05-11), o `TrustProxies` passou a confiar em qualquer proxy (`$proxies = '*'`) e o log foi para `stderr`. **Observação sobre o HEAD:** o upgrade para o Laravel 10 (`40d1dc9`, 2023-07-11) voltou o `$proxies` para o valor padrão, sem proxies confiáveis. **Needs Input:** nenhuma fonte diz se isso foi intencional ou se a produção configura os proxies de outra forma. O risco está registrado no HLD.
- Os anexos foram para o S3, no mesmo provedor ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)).

### Negativas

- Subir a segunda instância expôs o estado local que a aplicação guardava em disco: anexos e sessões. Isso exigiu duas novas decisões em 2021-08 ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) e [ADR-013](ADR-013-sessao-no-redis.md)).
- O limite de conexões do RDS virou "uma preocupação" e pesou contra a opção de um banco por clínica em 2022 (ata de 2022-05-20).
- Manutenções do provedor passam a gerar indisponibilidade agendada: atualização do RDS em 2024-02-07, "uns 10 min de indisponibilidade" (Slack #arquitetura).

## Evidências

- **Commits:** `69b2887` (configuração para rodar atrás do load balancer), `cad4e26` (remove o script de deploy da VPS), `d93c79b` (scheduler em contêiner próprio).
- **Arquivos:** `app/Http/Middleware/TrustProxies.php`, `scripts/deploy.sh` (removido em `cad4e26`), `docker-compose.yml`.
- **Rastros:** `contexto/slack/arquitetura.md` (2020-02-12, 2021-06-07, 2021-08-10, 2024-02-07), `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura"), `contexto/atas/2022-05-20-reuniao-tenancy.md` (opção b).
