# O padrão de um clone

## O que é um clone
Um **clone** é um departamento agêntico pronto para um ofício: uma produtora de vídeo, um social media, um SAC, um webmaster. Ele é uma pasta. Dentro dela, cada papel com contrato é um **agente**. "Clone" nunca quer dizer um agente só.

Quem recebe um clone recebe uma cópia da pasta, de solução pronta: abre no assistente, digita `/comecar` e trabalha. Por isso o clone tem que funcionar para um leigo, sem a pessoa que o montou por perto. **Nenhuma falha passa:** o clone só é compartilhado com um laudo de conferência aprovado, em `_conferencia/laudo.md`.

## A forma: o Padrão Múltiplo (v6)
O clone tem a mesma árvore da pasta que a plataforma gera para um negócio agêntico. O ponto de partida é `assets/esqueleto/` desta skill. Ele tem sete camadas, cada uma no seu lugar:

| Camada | Arquivos obrigatórios |
|---|---|
| 1. Quem somos | `AGENTS.md` (a fonte de tudo), `SOUL.md`, `COMECE-AQUI.md`, `00-sistema/como-funciona.md`, `00-sistema/padrao-multiplo.md`, `00-sistema/mapa.md`, `00-sistema/dependencias.md` |
| 2. Regras | `01-regras/excecoes.md`, `01-regras/quem-confere.md`, `.claude/settings.json` |
| 3. Equipe e habilidades | por papel: `02-papeis/<papel>/AGENTS.md` (o contrato), `02-papeis/<papel>/CLAUDE.md` (só `@AGENTS.md`), `02-papeis/<papel>/material/`, `.claude/agents/<papel>.md`, `.claude/skills/<papel>/SKILL.md`; e uma vez: `.claude/agents/conferente.md` |
| 4. Linha de produção | `04-trabalhos/AGENTS.md`, `04-trabalhos/_molde/` com as 4 etapas: `01-recebido`, `02-preparo`, `03-conferencia`, `04-pronto` |
| 5. Próximo passo | `.claude/skills/proximo/`, mais o conferente |
| 6. Trabalhos | `04-trabalhos/_exemplo/`: um trabalho fictício completo **do ofício do clone** |
| 7. Memória | `03-memoria/decisoes.md`, `03-memoria/aprendizados.md`, `LEIA-ME.md` (o painel), `DIARIO.md` (só com o modelo de entrada e a entrada "a pasta nasceu") |

O clone tem ainda:
- **As pontes:** `CLAUDE.md` e `GEMINI.md`, só com `@AGENTS.md` e `@SOUL.md`, mais o bloco "Só no Claude Code" no `CLAUDE.md`.
- **Os comandos:** `/comecar` (com `testes.md`), `/novo-trabalho`, `/conferir`, `/proximo`, `/onde-estou` e `/novo-papel`.
- **Os arquivos da raiz:** `.mcp.json`, `_arquivo/_sobre-esta-pasta.md` e o `README.md`, com 3 linhas que apresentam a pasta. O painel continua sendo o `LEIA-ME.md`.

**Se a pasta de origem já tem agentes com nome e função** (por exemplo `diretor` e `revisor`), o clone mantém esses agentes, com o mesmo nome e o mesmo travamento de ferramentas. O padrão dá a forma e não inventa equipe nova. Cada agente que já existe ganha o contrato em `02-papeis/<nome>/AGENTS.md`. Se a ordem de serviço do ofício mora em outra pasta, por exemplo uma subpasta por produção, explique isso no `00-sistema/como-funciona.md` e no `04-trabalhos/AGENTS.md`, sem quebrar o que já funciona.

## O método que todo clone ensina
O que é permanente mora na pasta. A sessão do assistente é temporária.

| Conceito | No clone | Dura |
|---|---|---|
| A fábrica (o departamento) | A pasta inteira: regras, papéis, material e memória | Para sempre |
| Os agentes | Os papéis com contrato | Para sempre, e melhoram a cada correção |
| A ordem de serviço | Um trabalho em `04-trabalhos/<data>-<nome>/`, com painel e etapas | Até a entrega |
| O expediente | Uma conversa com o assistente | Descartável |
| O painel | O `LEIA-ME.md` da raiz | Para sempre |

O `COMECE-AQUI.md` do esqueleto já traz as quatro regras:
1. Abrir o assistente dentro da pasta.
2. Usar uma conversa por trabalho.
3. Ideia ainda não é trabalho.
4. Toda correção vira regra na pasta.

## O que o clone traz de próprio
1. **Papéis do ofício, prontos.** Cada papel tem o contrato completo, a partir de `assets/modelo-de-papel/`:
   - o que faz, o que recebe, o que devolve e quem confere;
   - "Pede o meu ok antes de" e "Nunca";
   - o pronto-quando e as exceções do ofício.

   Nenhum papel diz só "preencher depois".
2. **Material de referência do ofício** em `material/`, e em `00-sistema/material-comum/` o que vale para mais de um papel: guias, critérios de qualidade, checklists e exemplos bons e ruins. Tudo genérico, sem dados de nenhum negócio real.
3. **Um `_exemplo/` do ofício:** um pedido realista, o rascunho `v01` com a parte A e a parte B, o laudo do conferente e a decisão.
4. **O `SOUL.md` com lacunas `PREENCHER`.** Quem recebe completa pelo `/comecar`. O clone nunca vem com a identidade de outra pessoa.
5. **Os testes do `/comecar`:** o `testes.md` reescrito para o ofício, com 3 casos e o "passou quando".

## Regras de todo clone
- Tudo o que o clone produz é rascunho. O agente não envia, não publica, não compra, não paga e não apaga.
- Ninguém confere o próprio trabalho: o subagente `conferente` confere antes de a pessoa ver.
- Dado que não está no material, o agente não sabe e pergunta, com no máximo 3 perguntas por vez. O que não está no material sai marcado `[CONFERIR]`.
- **O que o `.claude/settings.json` nega:** terminal e internet (`Bash`, `PowerShell`, `WebFetch` e `WebSearch`) e as ferramentas que agem sozinhas ou fora da pasta (`CronCreate`, `CronDelete`, `RemoteTrigger`, `Workflow`, `PushNotification`, `NotebookEdit`, `EnterWorktree`, `ScheduleWakeup` e `Monitor`), além das que publicam ou falam com outra sessão (`Artifact`, `ArtifactComments`, `ArtifactData`, `DesignSync` e `SendMessage`). O esqueleto já vem assim. Uma versão nova do Claude Code pode trazer ferramentas novas: a conferência classifica cada uma (item 3).
- **Terminal e internet negados por padrão.** Um papel só ganha uma ferramenta se não funciona sem ela. Nesse caso:
  - o contrato diz qual ferramenta, para quê e o limite;
  - o `00-sistema/dependencias.md` lista a ferramenta;
  - o `.claude/settings.json` libera só essa ferramenta;
  - a regra 7 do `AGENTS.md` ganha a exceção escrita.
- Conectores e contas ficam em "Precisa de" e no `dependencias.md`, sem chave nenhuma.
- Português simples. Termo técnico só quando o ofício exige, e explicado no `00-sistema/como-funciona.md`.
- Nenhum `[[...]]` do esqueleto ou do modelo pode sobrar no clone pronto.

## Proibido em qualquer clone
- Dado de qualquer pessoa: nome, e-mail, telefone, documento, endereço, rosto, voz, foto ou áudio de pessoa real. Isso vale também para quem montou o clone.
- Segredo: chave de API, token, senha, `.env` ou id de conta de qualquer serviço.
- Caminho do computador de alguém, como `C:\Users\...`, `/Users/...` ou `/home/...`.
- Nome de cliente, de empresa ou de marca de quem montou, salvo se o dono do clone pedir de propósito para assinar.
- Jargão interno, apelidos e histórico de trabalho real, como casos, diário, produções e painéis antigos. O clone nasce zerado.
- Arquivo pesado (vídeo, imagem ou binário acima de 1 MB), salvo quando faz parte do ofício, com a razão escrita no `material/`.
