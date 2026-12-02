# ADR-008: Lembretes por SMS via Twilio no lugar do e-mail

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima (CTO), a partir da demanda de Helena Duarte (CEO), com Juliana Prado e Marcos Teixeira
- **Relações:**
  - depends on [ADR-007](ADR-007-interface-de-canal-para-lembretes.md)
  - amended by [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)

## Contexto

Os lembretes saíam por e-mail desde o MVP. Em 2020-03-10, Helena relatou que seis clínicas diziam a mesma coisa: "paciente não lê e-mail". A Odonto Vila Mariana mediu as faltas, que subiram para 22% em fevereiro. As clínicas pediam SMS e, muitas, WhatsApp (Slack #arquitetura).

## Opções consideradas

1. **Continuar só no e-mail, melhorando texto e horário**, por exemplo mandando 24h antes e de novo 2h antes (proposta do Marcos). Descartada: "o paciente não abre o e-mail, não é questão de horário" (Helena). Rafael concordou: "ficar só no e-mail não resolve as faltas".
2. **WhatsApp.** Adiado: "whatsapp oficial hoje é bem burocrático. sms dá pra fazer rápido" (Juliana).
3. **SMS por um provedor externo**, a opção escolhida.

## Decisão

Opção 3: "vamos de SMS", por um provedor externo ("não vou inventar nada"). O provedor escolhido foi o Twilio, porque tem "API simples e tem número brasileiro" (Rafael). O SMS entrou como uma implementação do `CanalLembrete` ([ADR-007](ADR-007-interface-de-canal-para-lembretes.md)), e o canal único passou a ser `sms` no `.env` (`LEMBRETES_CANAL=sms`, `ecca671`). O rollout foi feito primeiro nas três parceiras, em 2020-03-16, e depois no restante.

**Needs Input:** a única justificativa para o Twilio é a frase do Rafael. Nenhuma fonte registra outros provedores de SMS avaliados nem uma comparação de custo antes da escolha. Helena pergunta o preço depois da decisão, e Marcos responde "uns centavos, te mando a planilha", mas a planilha não está nos rastros.

## Consequências

### Positivas

- O lembrete passou a chegar por um canal que o paciente lê mais que o e-mail, segundo o relato das clínicas.
- O e-mail deixou de ser usado para lembretes: o canal padrão passou de `email` para `sms` em `ecca671`.

### Negativas

- Custo por mensagem, que antes não existia com o SMTP da VPS. Em 2023 Rafael dizia que o SMS "é caro por mensagem e paciente lê muito menos que whatsapp".
- Dependência de um provedor externo: em 2024-03-11 o Twilio ficou instável ("estourando timeout direto"), e houve jobs presos e SMS repetidos até o ajuste de `83763e2`.
- Telefones sem DDD exigiram normalização para o formato E.164 (`13eb367`, `app/Lembretes/Telefone.php`).
- Em 2023, a [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md) emendou esta decisão: o SMS deixou de ser o canal único e virou o canal de reserva do WhatsApp. O Twilio continua em uso.

## Evidências

- **Commits:** `8aad430` (canal de SMS pelo Twilio), `ecca671` (config dos lembretes no env, padrão `sms`), `4c4d6a8` (testes dos canais), `13eb367` (telefone sem DDD no SMS), `83763e2` (ajuste de timeouts depois da instabilidade do Twilio).
- **Arquivos:** `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Telefone.php`, `config/lembretes.php`, `.env.example`.
- **Rastros:** `contexto/slack/arquitetura.md` (2020-03-10, 2020-03-11, 2020-03-16, 2024-03-12), `contexto/slack/geral.md` (2023-09-12).
