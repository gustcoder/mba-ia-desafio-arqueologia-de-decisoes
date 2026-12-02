# ADR-005: Envio síncrono de lembretes por um comando agendado no cron

- **Status:** Superseded
- **Data:** 2019-06-03
- **Decisores:** Juliana Prado (implementação) e Rafael Lima (aprovação)
- **Relações:**
  - superseded by [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)

## Contexto

O escopo do MVP incluía o "lembrete do atendimento para o paciente por e-mail". O kickoff já apontava o mecanismo em linhas gerais: "Lembretes: comando agendado no cron (detalhes com a Juliana)". Em produção eram três clínicas.

## Opções consideradas

1. **Enviar os e-mails na hora, dentro do próprio comando agendado (síncrono).**
2. **Envio assíncrono.** Fica implícito na ressalva "por enquanto síncrono mesmo", mas **Needs Input:** nenhuma fonte de 2019 registra se uma fila chegou a ser avaliada ou com qual tecnologia.

## Decisão

Opção 1. O comando `php artisan lembretes:enviar`, agendado no `app/Console/Kernel.php` a cada 10 minutos (com o cron do servidor chamando `schedule:run` a cada minuto), passa por todas as clínicas e busca os agendamentos das próximas 24 horas sem lembrete. Ele envia o e-mail na hora pelo SMTP configurado e grava `lembrete_enviado_em`.

Motivo registrado, de Rafael, em 2019-06-03: "por enquanto síncrono mesmo, são 3 clínicas".

## Consequências

### Positivas

- Implementação simples, sem componente extra além do cron que já existia na VPS ([ADR-003](ADR-003-hospedagem-em-vps-unica.md)).

### Negativas

- O tempo de execução cresce com o número de lembretes e com a lentidão do SMTP: "uma conexão smtp por e-mail". Em 2020-02-10 uma execução levou 14 minutos. Como o cron dispara a cada 10, execuções se sobrepuseram e pegaram os mesmos agendamentos: pacientes receberam o lembrete duas ou três vezes (Slack #arquitetura, 2020-02-11).
- Foi substituída em 2020 pela fila no Redis com worker dedicado ([ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)). O comando `lembretes:enviar` virou `lembretes:enfileirar` em `d79772d`.

## Evidências

- **Commits:** `2187466` (lembrete de consulta por e-mail), `4115d91` (não mandar lembrete para agendamento cancelado), `136dc02` (testes do comando de lembrete), `d79772d` (o comando é substituído pelo `lembretes:enfileirar`).
- **Arquivos:** `app/Console/Commands/EnviarLembretes.php` (removido em `d79772d`), `app/Mail/LembreteConsulta.php`, `app/Console/Kernel.php`, `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`.
- **Rastros:** `contexto/slack/arquitetura.md` (2019-06-03, 2020-02-11), `docs/ARQUITETURA.md` (seção "Lembretes"), `contexto/atas/2019-04-02-kickoff-tecnico.md` (seções 1 e 2).
