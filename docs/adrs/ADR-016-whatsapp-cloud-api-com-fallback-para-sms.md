# ADR-016: WhatsApp pela Cloud API da Meta como canal principal dos lembretes, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima (CTO), com Marcos Teixeira, Juliana Prado e Beatriz Nogueira
- **Relações:**
  - amends [ADR-008](ADR-008-lembretes-por-sms-via-twilio.md)
  - depends on [ADR-007](ADR-007-interface-de-canal-para-lembretes.md)

## Contexto

O WhatsApp era pedido pelas clínicas desde 2020. Na época ele foi adiado porque o "whatsapp oficial hoje é bem burocrático" ([ADR-008](ADR-008-lembretes-por-sms-via-twilio.md)), e Helena pediu para "deixar preparado" ([ADR-007](ADR-007-interface-de-canal-para-lembretes.md)). Em 2023-09-12 Rafael anunciou a mudança com os números de um piloto com 40 clínicas: as faltas caíram de 18% para 11% (Slack #geral).

## Opções consideradas

1. **Ficar só no SMS.** Descartada: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (Rafael).
2. **WhatsApp por um BSP** (provedor intermediário). Descartada depois de olharem dois BSPs: eles "cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (Juliana).
3. **WhatsApp direto pela Cloud API da Meta**, a opção escolhida: "ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (Rafael).

## Decisão

Opção 3, como canal principal, com o SMS de reserva:

- "a partir de hoje o WhatsApp é o canal principal dos lembretes em todas as clínicas. SMS fica de fallback";
- "o whatsapp só vai pra paciente com `aceita_whatsapp` marcado. sem aceite, ou se a mensagem falhar, sai SMS como antes";
- implementação como "mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms" (Marcos): `WhatsAppCloud`, `CanalComFallback` e `FabricaDeCanais`, com `config/lembretes.php` → `'canais' => ['whatsapp', 'sms']`.

Isto **emenda** a [ADR-008](ADR-008-lembretes-por-sms-via-twilio.md): o SMS pelo Twilio continua, mas deixa de ser o canal único configurado no `.env` e vira o fallback de uma cadeia.

## Consequências

### Positivas

- As faltas caíram de 18% para 11% nas clínicas do piloto.
- Quase nenhuma mudança no job, graças à interface de 2020.
- Sem intermediário guardando dados de paciente além da Meta.

### Negativas

- É preciso registrar o consentimento do paciente (`aceita_whatsapp`). Na época do anúncio, ele só podia ser marcado no cadastro pelo painel ("no app entra na próxima versão", Beatriz). No HEAD, a API `/api/v1` não tem nenhum endpoint que altere esse campo.
- Dependência de templates aprovados pela Meta e da versão da Graph API (`WHATSAPP_API_VERSION`, padrão `v18.0`).
- Dois provedores externos na rota crítica do lembrete. Quando os dois falham, o job lança `FalhaNoEnvioDoLembrete` e vai para as novas tentativas da fila.

## Inconsistência nas fontes

Rafael cita um piloto em "40 clínicas, julho e agosto" de 2023, mas o primeiro commit do canal de WhatsApp é de 2023-09-05 (`174d1ba`), e o opt-in é de 2023-09-06 (`e1dc55f`). **Needs Input:** as fontes não explicam como o piloto rodou antes de o código estar na `main` (branch separada, outro mecanismo ou erro de data na mensagem). Os números do piloto são registrados como foram ditos, sem confirmação independente.

## Evidências

- **Commits:** `174d1ba` (canal de WhatsApp pela Cloud API), `e1dc55f` (opt-in de WhatsApp no cadastro do paciente), `16d93d2` (WhatsApp como canal principal com fallback para SMS), `0e38e8f` (testes do fallback).
- **Arquivos:** `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`, `tests/Unit/CanalComFallbackTest.php`.
- **Rastros:** `contexto/slack/geral.md` (2023-09-12), `contexto/slack/arquitetura.md` (2020-03-10).
