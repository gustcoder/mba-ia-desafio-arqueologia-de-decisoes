# 🚀 Desafio MBA Engenharia de Software com IA - Full Cycle

![Status](https://img.shields.io/badge/Status-Concluido-green?style=for-the-badge&logo=github)
![IA](https://img.shields.io/badge/Focus-AI%20Engineering-blueviolet?style=for-the-badge&logo=openai)
![FullCycle](https://img.shields.io/badge/School-FullCycle-yellow?style=for-the-badge)

# Arqueologia de Decisões: a Horalis reconstruída com IA

Este repositório é o meu fork do desafio **Arqueologia de Decisões** (módulo *Design Docs com IA*). Reconstruí as decisões arquiteturais da Horalis entre 2019 e 2025 e o retrato da arquitetura de hoje, a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`). A regra foi não inventar nada: o que as fontes não provam ficou marcado como **`Needs Input`**.

- Enunciado original: [`README.md` do commit `683762f`](https://github.com/gustcoder/mba-ia-desafio-arqueologia-de-decisoes/blob/683762f/README.md) (também no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes)).
- O código, a configuração, os testes e os rastros estão **intactos**. Todo o meu trabalho está em `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e neste `README.md`.

---

## 🗺️ Como navegar a entrega

Ordem de leitura sugerida:

| # | O quê | Onde | Para quê |
|:-:|---|---|---|
| 1 | **Índice das ADRs** | [`docs/adrs/README.md`](docs/adrs/README.md) | Linha do tempo, grafo Mermaid de relações e os 13 candidatos que avaliei e **não** viraram ADR (regra dos 3 Es) |
| 2 | **ADRs** (16) | [`docs/adrs/ADR-001…ADR-016`](docs/adrs/) | Uma decisão por arquivo, em MADR: status, data, relações, contexto, opções, decisão, consequências, `Needs Input` e evidências (commits, arquivos, rastros) |
| 3 | **HLD do estado atual** | [`docs/HLD.md`](docs/HLD.md) | A Horalis no HEAD: objetivo, arquitetura, componentes, fluxos, dados, interfaces, escalabilidade, segurança, observabilidade e **riscos** |
| 4 | **C4 níveis 1 a 3** | [`docs/c4/horalis-c1.puml`](docs/c4/horalis-c1.puml), [`horalis-c2.puml`](docs/c4/horalis-c2.puml), [`horalis-c3.puml`](docs/c4/horalis-c3.puml) | Contexto, containers (com a tecnologia de cada relação) e componentes da aplicação Laravel |
| 5 | **Relatório do plugin** (intermediário) | [`docs/adrs/analise/architectural-report-2026-12-02.md`](docs/adrs/analise/architectural-report-2026-12-02.md) | Segunda opinião gerada pelo `architectural-analyzer`, com uma nota no topo sobre o que conferiu e o que errou |

Para ler as decisões por tema:

- **Fundação (2019):** ADR-001 a 004.
- **Lembretes:** ADR-005 → 006 → 007 → 008 → 016.
- **API do app:** ADR-009 e 010.
- **Infraestrutura:** ADR-003 → 011 → 012 e 013.
- **Multi-tenancy e LGPD:** ADR-004 → 014 → 015.

---

## 🧰 Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|---|---|
| **Claude Code** (modelo Claude Opus 5.5) | Ferramenta principal. Leu o `git log` completo (163 commits), os diffs, os rastros e o código do HEAD. Conduziu o trabalho **em formato de entrevista**, perguntando antes de decidir qualquer ponto dúbio. Redigiu as ADRs, o índice, o HLD, o C4 e a estrutura principal deste README. Também desenvolveu os scripts de verificação. |
| **Plugin `project-analizer` do professor** ([devfullcycle/claude-mkt-place](https://github.com/devfullcycle/claude-mkt-place)), agente `architectural-analyzer` (modelo Sonnet, como define o plugin) | Segunda opinião independente sobre a arquitetura do HEAD, usada como contraprova para o HLD e o C4. Conferi cada afirmação dele contra o código. Ele acertou um ponto que corrigiu um erro da IA principal e errou outro (veja a seção de erros). |

Apoio sem IA: **Docker** (imagem `eclipse-temurin:21-jre`) para rodar o `plantuml.jar` **oficial** (release 1.2026.10) com o mesmo `-checkonly` do avaliador, já que a máquina não tem Java, e `git`/`bash`/`python3` para as verificações mecânicas.

---

## 🧭 Como orquestrei a investigação usando o Claude + Plugin `architectural-analyzer`

1. **Regras primeiro.** Li o enunciado inteiro e converti os critérios para uma Spec organizada em tópicos e com um checklist: faixa de 8 a 16 ADRs, numeração por data, `git cat-file -e`, `git log main -- <caminho>`, `-checkonly` e a restrição de arquivos. Nessa etapa rolou um problema: o `.gitignore` tinha uma alteração local (pasta `context/intent`) que violaria a restrição (eu costumo criar esta estrutura inicial para promptar de forma mais estruturada, usando o framework [ContextMesh](https://www.context-mesh.org/pt)). Daí fiz o revert e passei a ignorar a pasta só localmente, em `.git/info/exclude`.
2. **Rastros, na ordem que a TL pediu.** Li `contexto/LEIA-ME.md`, depois `docs/ARQUITETURA.md` (2019), o postmortem (onde eu trabalho também chamamos de "Incident Report") de 2022, as duas atas, o e-mail da DPO e os canais do Slack.
3. **Histórico completo.** `git log --reverse` com data e autor, os corpos de commit (quase todos vazios: o histórico diz o quê e quando, mas não o porquê) e `git show --stat` dos commits-chave. Para os arquivos que já não existem, usei `git show <hash>:<arquivo>`.
4. **Código do HEAD.** Rotas, middlewares, tenancy, lembretes, jobs, comandos, models, configuração, `docker-compose.yml`, `Dockerfile` e migrations, para separar o que **existe hoje** do que só existiu no passado.
5. **Mapa de candidatos.** Com ajuda do Claude, foi realizado o cruzamento de commit × rastro × código em uma tabela de decisões candidatas, cada uma com a data provável, a janela (do primeiro registro ao último commit que a implementa) e o tipo de evidência.
6. **Entrevista.** Antes de escrever, respondi às perguntas da IA sobre os pontos em que as fontes não decidiam sozinhas (tabela abaixo).
7. **ADRs.** Defini a escrita em ordem cronológica, para condizer com a "reconstrução do mistério". Cada ADR teve seus hashs verificados spor script (`git cat-file -e`) e todo caminho citado (`git log main -- <caminho>`).
8. **Contraprova com o plugin.** Optei por usar como complemento o agente `architectural-analyzer` do plugin `project-analizer` (sem instalar o plugin: o prompt do agente foi lido do repositório do professor e executado como subagente do Claude Code) para "confrontar" o relatório dele com o código e com as minhas ADRs.
9. **Índice.** Como recurso segui a sugestão do Clauade de montar a linha do tempo, o grafo Mermaid e os candidatos descartados. Um script confere que cada seta do Mermaid corresponde a uma relação declarada nos metadados e vice-versa (14 relações, 14 setas).
10. **HLD.** Foi construído a partir do HEAD, linkando só as ADRs **vigentes**. Os problemas que encontrei foram registrados na seção de riscos, sem mexer no código (restrição 3).
11. **C4.** Compilei com o `-checkonly` do avaliador (código de saída 0) e renderizei em PNG para conferir a legibilidade.
12. **README** (este arquivo), por último, a partir do log de erros e das decisões da entrevista.

### Decisões que tomei na entrevista

| Pergunta da IA | Minha decisão |
|---|---|
| O teste com Scout + Meilisearch (revertido em 2023) vira ADR `Rejected`? | **Não.** Vai para a lista "não pede ADR": era uma POC com prazo, revertida em três semanas, e não é **Estável**. |
| Como a ADR do WhatsApp se relaciona com a do SMS/Twilio? | **`amends`**. O SMS pelo Twilio continua valendo como fallback. |
| Que ADRs com `Needs Input` usam as 2 vagas restantes? | **PostgreSQL** (ADR-002) e **VPS única** (ADR-003, substituída pela da AWS). Sentry e anexos em disco foram para a lista de descartados. |
| Como o C4 mostra o app mobile, que não está no repositório? | Como **sistema externo** que consome a API. |
| Produção (AWS, só nos rastros de 2022) ou dev (compose)? | **Tecnologia neutra, conferida no código**, com uma nota de que a topologia AWS vem de rastros de 2022 e não é verificável. |
| Como compilar o PlantUML sem Java? | `plantuml.jar` oficial num contêiner Java, idêntico ao comando do avaliador. |
| Como usar o plugin do professor? | Só o agente `architectural-analyzer`, com o relatório versionado em `docs/adrs/analise/` como artefato intermediário. |

---

## 💬 Prompts

### 1. Prompt de abertura (escrito por mim, revisado para este README)

Com ele defini o método: o enunciado como spec, as restrições como prioridade e a entrevista como forma de trabalho, para a IA não preencher lacunas sozinha.

```text
Execute a spec `context/intent/spec.md` atentando-se para as regras e restrições apontadas.
Faça o processo em formato de entrevista. Quaisquer dúvidas ou informações dúbias perguntar e não decidir sozinho.
```

> O `context/intent/spec.md` eram instruções locais estruturadas (famigerado POPAF) dos objetivos do desafio, mantida fora do versionamento (em `.git/info/exclude`) para não alterar nada fora das pastas permitidas.

### 2. Pedido de uso do plugin (escrito por mim numa resposta da entrevista, revisado para este README)

```text
A ferramenta principal é o Claude Code, mas gostaria de usar também algum plugin do professor para enriquecer
a entrega do desafio. Vamos usar `project-analizer@devfullcycle` como complemento e cruzar os relatórios dele versus os achados do projeto.
```

### 3. Invocação do `architectural-analyzer` (prompt do plugin, adaptado)

O prompt do agente foi usado **sem alterações**, e só os parâmetros de chamada foram adaptados. A IA montou a chamada a partir das minhas decisões na entrevista, com três mudanças:

- saída em `docs/adrs/analise/`, porque o padrão do plugin, `/docs/agents`, violaria a restrição de arquivos;
- nome de arquivo sem `:` nem espaços;
- exclusão das minhas próprias entregas, para a análise não ser circular.

```text
You are acting as the `architectural-analyzer` agent from the `project-analizer` plugin
(devfullcycle/claude-mkt-place). Your complete instructions are in this file — read it
first and follow it exactly as your system instructions:
<…>/plugins/project-analizer/agents/architectural-analyzer.md

Execute architectural analysis with the following parameters:
Project scope: <raiz do repositório> (entire project root)
Output location: <raiz>/docs/adrs/analise
Folders to ignore: vendor, node_modules, .git, .specs, storage, docs/adrs, docs/HLD.md, docs/c4, README.md

CRITICAL REMINDERS:
- Do not modify any project files. The ONLY file you may create is the report itself.
- Identify ALL components in the Critical Components Analysis section
- Save report to: <raiz>/docs/adrs/analise/architectural-report-2026-12-02.md
  (use this exact filename: no spaces or colons, because the repository is also checked out on Windows)
- Write the report in Portuguese (pt-BR), since the project and its docs are in Portuguese.
```

### 4. Regra de verificação aplicada a toda afirmação

Esta não é um prompt solto, mas a regra que guiou a redação. Ela vem da dica final do enunciado, e eu a cobrei em cada ADR:

```text
Toda vez que a IA afirmar o porquê de uma decisão, pergunte de onde saiu.
Se a resposta for um palpite, você acabou de achar um `Needs Input`.
```

---

## 🐞 Erros da IA que peguei

Todos aconteceram nesta sessão e foram conferidos contra as fontes.

### 1. Datas fora da janela da decisão (ADR-001 e ADR-002)

- **O erro:** no primeiro mapeamento, a IA datou o "monólito Laravel + Blade" e o "PostgreSQL" em **2019-04-02**, a data da ata do kickoff, por ser o rastro com o porquê.
- **A evidência:** `git show 92b00f0` é de **2019-04-01**, com a mensagem "remove frontend do skeleton, vamos de blade puro". E `git show c5c258b:.env.example` já tem `DB_CONNECTION=pgsql` em 2019-04-01. As duas decisões começam um dia antes da ata. Como o commit que implementa o monólito também é de 04-01, uma data de 04-02 podia cair **fora da janela** "primeiro registro → último commit que implementa".
- **A correção:** as duas ADRs foram datadas em 2019-04-01, com uma nota explicando que a ata formalizou o que já estava em curso.

### 2. Plano tratado como fato (ADR-015)

- **O erro:** no rascunho da ADR-015, a IA escreveu que "os jobs carregam o tenant pelo próprio registro", misturando o plano da ata de 2022 ("os jobs carregam o `tenant_id` no payload") com uma suposição sobre o código.
- **A evidência:** em `app/Jobs/EnviarLembreteAgendamento.php`, o construtor recebe só `int $agendamentoId`. Não há `tenant_id` no payload, e o worker não ativa o `TenantContext`.
- **A correção:** a ADR agora registra a diferença entre o que a ata previa e o que o código faz. O efeito no isolamento (escopo "fail-open" fora das requisições) entrou como risco R1 no HLD.

### 3. Estado de 2021 apresentado como estado atual (ADR-011)

- **O erro:** a IA escreveu na ADR-011 que a aplicação roda com "`TrustProxies` com `'*'`", lendo o diff de `69b2887` (2021) como se fosse o HEAD.
- **A evidência:** o relatório do plugin dizia o contrário (`$proxies` sem valor). Fui conferir: `git show 40d1dc9 -- app/Http/Middleware/TrustProxies.php` mostra que o **upgrade para o Laravel 10 (2023-07-11) apagou o `'*'`**.
- **A correção:** a ADR-011 registra a reversão com `Needs Input`, já que nenhuma fonte diz se foi intencional, e o HLD lista o problema como risco R3. Aqui uma IA pegou o erro da outra, e o código desempatou.

### 4. "Arquivo inexistente" que existiu (relatório do plugin)

- **O erro:** o `architectural-analyzer` afirmou que o `scripts/deploy.sh`, citado no `docs/ARQUITETURA.md`, é um "arquivo inexistente no repositório". Isso sugere que o documento de 2019 cita algo que nunca existiu.
- **A evidência:** `git log main --oneline -- scripts/deploy.sh` mostra o arquivo criado em `48fa4b5` (2019-06-25) e removido em `cad4e26` (2021-06-08), junto com a saída da VPS. O plugin olhou só o HEAD.
- **A correção:** acrescentei uma nota de conferência no topo do relatório. A ADR-003 cita o arquivo com o histórico.

Além desses erros, houve pontos em que **as próprias fontes** não batem. Registrei a divergência nas ADRs, sem "consertar" a fonte:

- o motivo da unificação do banco: na ata de 2022, o motivo é o deploy; no Slack de 2023, é economia de RDS (ADR-015);
- o piloto de WhatsApp em "julho e agosto" de 2023, quando o código só chega à `main` em setembro (ADR-016);
- o worker de 2020 rodando "no container" segundo o Slack, mas configurado via supervisor direto na VPS segundo o arquivo (ADR-006).

---

## ✅ Como verifiquei a entrega

```bash
# hashes e caminhos citados em cada ADR
for h in $(grep -ohE '`[0-9a-f]{7,40}`' docs/adrs/ADR-*.md | tr -d '`' | sort -u); do git cat-file -e "$h" || echo "falta $h"; done
# (o mesmo para caminhos, com: git log main --oneline -- <caminho>)

# os diagramas compilam (plantuml.jar oficial, em contêiner Java)
docker run --rm -v "$PWD/tools":/tools:ro -v "$PWD":/repo -w /repo eclipse-temurin:21-jre \
  java -jar /tools/plantuml.jar -checkonly "docs/c4/*.puml"   # exit 0

# restrições
git merge-base --is-ancestor 683762f main
git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'   # vazio
```
