# ADR-007: Interface `CanalLembrete` para desacoplar o job dos canais de envio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima (CTO), a pedido de Helena Duarte (CEO), com Juliana Prado e Marcos Teixeira
- **Relações:**
  - depends on [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)

## Contexto

Na mesma conversa em que se decidiu trocar o e-mail por SMS ([ADR-008](ADR-008-lembretes-por-sms-via-twilio.md)), Helena pediu para deixar o sistema preparado para outro canal: "um dia vai ter WhatsApp, deixa preparado" (Slack #arquitetura, 2020-03-10). O envio dos lembretes já acontecia num job da fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)).

## Opções consideradas

1. **O job chamar o provedor de SMS diretamente.** Descartada por Rafael: "o job não chama o Twilio direto".
2. **Uma interface de canal com uma implementação por meio de envio**, a opção escolhida.

## Decisão

Opção 2. Rafael definiu: "cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela. O SMS é outra implementação. quando vier whatsapp é só mais uma". Quem escolhe o canal: "por enquanto simples: um canal pra todo mundo, configurado no .env".

A interface foi criada em `850b301`, com o e-mail como primeira implementação (`EmailCanal`). Depois vieram o SMS (`8aad430`) e um canal de log para desenvolvimento (`8e6ba6a`). Em 2023, a interface ganhou `nome()` e `aceita()` para permitir a cadeia de fallback ([ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)).

## Consequências

### Positivas

- O WhatsApp entrou em 2023 "como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms. quase não mexemos no job". Juliana resumiu: "a interface de 2020 se pagou" (Slack #geral, 2023-09-12).
- O `LogCanal` permite rodar os lembretes em desenvolvimento sem chamar provedores reais (`LEMBRETES_*_DRIVER=log` no `.env.example`).

### Negativas

- Até 2023, o canal era global, um só para todas as clínicas, definido no `.env` (`LEMBRETES_CANAL`). Não havia escolha por clínica nem por paciente.
- O `EmailCanal` ficou no código sem uso desde que o canal padrão virou `sms` (`ecca671`, 2020-03-16) e só foi removido em 2023-12-05 (`5b4aca3`).

## Evidências

- **Commits:** `850b301` (interface de canal para os lembretes), `8e6ba6a` (canal de log em dev), `16d93d2` (`aceita()`, fábrica e cadeia de fallback), `5b4aca3` (remove o canal de e-mail).
- **Arquivos:** `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/EmailCanal.php` (removido em `5b4aca3`), `app/Lembretes/Canais/LogCanal.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Providers/AppServiceProvider.php`.
- **Rastros:** `contexto/slack/arquitetura.md` (2020-03-10), `contexto/slack/geral.md` (2023-09-12).
