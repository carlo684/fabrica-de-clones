---
name: fabrica-de-clones
description: Monta, limpa e confere um clone, um departamento agêntico pronto para um ofício (produtora de vídeo, social media, SAC, webmaster etc.), no Padrão Múltiplo, pronto para compartilhar ou vender. Use quando a pessoa quiser criar um clone novo de um ofício, transformar uma pasta de trabalho que já existe num clone para compartilhar, conferir se um clone está pronto, ou digitar /fabrica-de-clones. Não use para trabalhar dentro de um clone (para isso existem os comandos do próprio clone, como /novo-trabalho).
argument-hint: "[novo | transformar | conferir] [ofício ou pasta]"
---

# Fábrica de clones

Um **clone** é um departamento agêntico pronto para um ofício. Ele é uma pasta, e cada papel com contrato dentro dela é um **agente**. Esta skill monta o clone no Padrão Múltiplo, tira dele tudo o que é pessoal e só o declara pronto depois de um laudo de conferência feito por quem não montou.

Antes de começar, leia `references/padrao.md`, que diz o que um clone tem e o que é proibido, e `references/conferencia.md`, com os 6 itens e o laudo. O ponto de partida de toda pasta é `assets/esqueleto/`. Todo papel nasce de `assets/modelo-de-papel/`.

Fale em português simples. Faça no máximo 3 perguntas por vez.

## Onde você está rodando
Esta skill segue o padrão aberto de skills (Agent Skills). Ela roda no Claude Code, no Claude pelo app ou pelo navegador, no ChatGPT e no Codex. O jeito de trabalhar muda um pouco em cada lugar:

- **Claude Code ou Codex (com pasta no computador e terminal):** é o caminho completo. Você monta direto na pasta e chama um subagente para conferir. Os 6 itens da conferência rodam de verdade.
- **Claude no app ou no navegador, e ChatGPT (sem pasta no computador):** monte o clone nos arquivos da conversa e entregue tudo num **ZIP**. A pasta do clone fica no topo do ZIP.
  - **Quem confere:** não há subagente. A conferência é feita numa **conversa nova**, que não viu a montagem. Diga à pessoa para abrir outra conversa, anexar o ZIP do clone e pedir: "/fabrica-de-clones conferir".
  - **Itens que não rodam:** sem o Claude Code, os itens 3 (carga real) e 6 (primeira conversa) ficam "não conferido", e o laudo sai **PARCIAL**.
  - **Avise a pessoa, sem esconder:** o clone já pode ser usado. Para compartilhar na Comunidade, a conferência completa precisa ser feita no Claude Code.

## 1. Entender o pedido
Pergunte só o que faltar no que a pessoa já disse:
1. **O modo:**
   - **novo:** um clone de um ofício, do zero;
   - **transformar:** uma pasta de trabalho que já existe vira clone;
   - **conferir:** só a conferência de um clone pronto, para isso vá direto ao passo 6.
2. **O ofício e o nome do clone**, por exemplo "SAC" ou "Social Media". O nome da pasta é `clone-<nome-em-minusculas-com-hifen>`.
3. **Onde montar.** O padrão é uma pasta nova `clone-<nome>` ao lado das outras pastas de trabalho da pessoa. Nunca monte dentro de uma pasta temporária nem dentro da pasta de origem.
4. **No modo transformar:** a pasta de origem. **Ela é só leitura**: não edite, não apague, não faça commit e não troque de ramo nela.
5. **A lista do que é pessoal**, para a varredura: o nome, os apelidos, o e-mail, a empresa, as marcas, os clientes, as pessoas da equipe ou do elenco, os ids de conta e os nomes de trabalhos reais. Ela é gravada no passo 2.

## 2. Copiar o esqueleto
Copie `assets/esqueleto/` inteiro para a pasta do clone. No esqueleto, duas peças estão guardadas com outro nome, para não virarem comandos de verdade dentro da skill. Ao copiar, renomeie:
- a pasta `_claude/` para `.claude/`;
- o arquivo `_mcp.json` para `.mcp.json`;
- o arquivo `_CLAUDE.md` para `CLAUDE.md`.

Depois, confira que o clone tem `.claude/` e `.mcp.json` e não tem `_claude/`, `_mcp.json` nem `_CLAUDE.md`. Sem terminal, copiar é ler cada arquivo e escrevê-lo igual no destino. Crie também `_conferencia/` e grave nela a lista do passo 1.5 em `termos.md`, um termo por linha. Esse arquivo sai do clone antes de publicar.

## 3. Definir a equipe
- **Modo novo:** proponha de 3 a 6 papéis, que é o trabalho real do ofício dividido do jeito que um bom profissional divide. Cada papel com o que recebe, o que faz e o que entrega. O primeiro é o papel nº 1, o que a pessoa usa primeiro. O `conferente` já vem no esqueleto e não entra nessa conta.
- **Modo transformar:** a equipe é a que já existe na origem. Leia `.claude/agents/`, `.claude/skills/`, o `AGENTS.md` e o `CLAUDE.md` dela.
  - Cada agente que existe vira um papel, com o **mesmo nome**, a mesma função e o mesmo travamento de ferramentas.
  - Não invente agente novo.
  - Se a origem tem um revisor ou conferente próprio, mantenha-o e mantenha também o `conferente` do esqueleto, explicando a diferença entre os dois no `00-sistema/como-funciona.md`.
  - Se a origem guarda a produção numa pasta própria, como uma subpasta por produção, mantenha isso e explique em `04-trabalhos/AGENTS.md`.

Mostre a equipe numa tabela, com papel, recebe, faz e entrega. Pergunte uma vez se está certa, e siga.

## 4. Montar
1. **Cada papel**, a partir de `assets/modelo-de-papel/`:
   - `02-papeis/<papel>/AGENTS.md`, que vem do modelo `AGENTS.md`;
   - `02-papeis/<papel>/CLAUDE.md`, que vem do modelo `_CLAUDE.md`, renomeado;
   - `02-papeis/<papel>/material/_sobre-esta-pasta.md`, que vem de `material-sobre-esta-pasta.md`;
   - `.claude/agents/<papel>.md`, que vem de `agente.md`;
   - `.claude/skills/<papel>/SKILL.md`, que vem de `habilidade.md`.

   Se o nome do papel for igual ao de um comando, use `<papel>-papel` na habilidade. No modo transformar, o subagente mantém o corpo e as ferramentas do original. Acrescente só as linhas que o ligam ao contrato e ao `04-trabalhos/`.
2. **Todos os `[[...]]`** do esqueleto e do modelo. Cada `[[...]]` diz o que pôr. Escreva o texto para encaixar na frase em que ele está, sem copiar a instrução. `[[DATA]]` é a data da montagem. No título do contrato do primeiro papel, acrescente " (papel nº 1)". Preencha os `[[...]]` nos arquivos `AGENTS.md`, `COMECE-AQUI.md`, `LEIA-ME.md`, `DIARIO.md`, `00-sistema/mapa.md`, `00-sistema/como-funciona.md`, `00-sistema/dependencias.md`, `01-regras/quem-confere.md` e `.claude/skills/novo-trabalho/SKILL.md`. As tabelas de papéis listam os mesmos papéis, na mesma ordem, em todos os arquivos.
3. **`01-regras/excecoes.md`:** as exceções do ofício.
4. **O material do ofício** em cada `material/`: guias, critérios de qualidade, checklists e exemplos bons e ruins. Tudo genérico e útil de verdade, porque é isso que faz o clone valer. No modo transformar, aproveite o conhecimento da origem, sempre reescrito sem nada pessoal.
   - **Uma fonte só para cada dado:** quem é a pessoa, onde atende, os dias e horários e como cobra ficam no `SOUL.md`, que o `/comecar` preenche. Não repita isso no material.
   - **Material de todos:** o que mais de um papel usa, como uma tabela de serviços, de preços ou de horários, mora em `00-sistema/material-comum/` e não no `material/` de um papel. O que chega a cada trabalho, como a lista do dia ou a mensagem do cliente, não é material: entra em `01-recebido/` de cada trabalho.
   - **Lacunas para a pessoa:** se um material é um modelo que a pessoa completa, como uma tabela de serviços, preços ou horários, marque cada lacuna com `PREENCHER (o que pôr)`.
   - **Números:** nunca ponha números que pareçam do negócio dela. Número de exemplo só no `_exemplo/`, marcado como fictício.
5. **O `04-trabalhos/_exemplo/` do ofício**, no formato do `_molde/`:
   - um `LEIA-ME.md` com `Estado: exemplo`;
   - em `01-recebido/`, o pedido;
   - em `02-preparo/`, o `v01.md` com a parte A e a parte B;
   - em `03-conferencia/`, o `laudo-v01.md` e o `decisao.md`;
   - em `04-pronto/`, o `aprovado.md`.

   Os dados são fictícios e plausíveis. Os dados do negócio que o exemplo usa, como preço, duração ou horário, ficam no `01-recebido/` do exemplo, com a linha "Dados fictícios, só deste exemplo". Não vão para o `material/`. O estado do exemplo é `exemplo`.
6. **`.claude/skills/comecar/testes.md`:** reescreva os 3 testes para o papel nº 1 do ofício, com o "Passou quando".
7. **Conectores e ferramentas.**
   - **Conectores:** use a tabela "Ferramentas conhecidas" do fim de `.claude/skills/novo-papel/SKILL.md` no clone. Um papel depende de um conector só quando o trabalho dele usa de fato aquela ferramenta.
   - **Com conector:** o subagente segue a variante "com conector" de `agente.md`, sem a linha `tools:`. A habilidade ganha o passo do conector.
   - **Atenção às palavras da tabela:** a palavra "agenda" liga o Google Calendar. Se o ofício usa uma dessas palavras no sentido comum, escreva no `00-sistema/como-funciona.md` que, ao criar um papel novo com o `/novo-papel`, a pessoa deve conferir os conectores que ele sugeriu.
   - **Terminal e internet:** o `.claude/settings.json` do esqueleto nega os dois. Se um papel não funciona sem um deles:
     - libere só essa ferramenta;
     - escreva no contrato do papel, logo depois de "Precisa de", um parágrafo "Ferramentas liberadas" com o porquê e o limite;
     - liste a ferramenta em `00-sistema/dependencias.md`;
     - acrescente a exceção na regra 7 do `AGENTS.md`.
8. **O `README.md`,** com 3 linhas: o que o clone faz, para quem é, e "Abra esta pasta no Claude Code e leia o COMECE-AQUI.md." O README só apresenta a pasta, por exemplo no GitHub. O painel é o `LEIA-ME.md`.

## 5. Sua própria checagem, antes de chamar o conferente
Faça a varredura como manda o item 2 de `references/conferencia.md`: com a ferramenta Grep, fora de `_conferencia/`. Nunca confie num zero do `grep` do terminal.
- Nenhum `[[` sobrou.
- Os termos da lista "Sempre" e os de `_conferencia/termos.md` não aparecem, ou aparecem só no sentido comum, com a justificativa anotada.
- Cada papel tem os 5 arquivos, e as tabelas de papéis batem entre si.

Corrija o que achar. Isto não substitui a conferência.

## 6. Conferência por quem não montou
Chame um subagente de uso geral, que não participou da montagem. Passe a ele:
- o caminho do clone;
- o caminho de `references/conferencia.md` e de `references/padrao.md`;
- `_conferencia/termos.md`.

Peça os 6 itens e o laudo pronto. Grave o laudo em `_conferencia/laudo.md`.
- **Reprovado:** corrija na montagem e chame a conferência de novo, inteira.
- **Aprovado:** só com os 6 itens aprovados.

Nunca escreva "aprovado" num item que você mesmo conferiu. Nunca diga que testou o que não testou.

## 7. Entregar
Antes de entregar:
- tire do clone o `_conferencia/termos.md`, e confira que nenhum trabalho de teste ficou em `04-trabalhos/`;
- confirme que só o `laudo.md` ficou em `_conferencia/`.

Depois, mostre à pessoa:
- a equipe;
- o resultado do laudo e o que não foi conferido;
- onde está a pasta.

**Publicar** é uma decisão da pessoa. Pergunte antes de criar qualquer repositório. Com o ok dela:
1. crie um repositório **privado** com o nome da pasta;
2. marque o repositório como template (no GitHub, em Settings → Template repository, ou `gh api -X PATCH repos/<dono>/<repo> -f is_template=true`);
3. envie os arquivos.

Para compartilhar na Comunidade, a pessoa usa a área de alunos, com o GitHub conectado.

Uma mudança depois de publicado vira uma versão nova, com laudo novo. Quem já recebeu o clone fica com a cópia dele.
