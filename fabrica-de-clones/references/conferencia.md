# A conferência de um clone

Quem montou o clone **não** confere. A conferência é de um subagente ou de outra conversa que não participou da montagem. No Claude Code, chame um subagente de uso geral e passe a ele o caminho do clone, este arquivo, o `references/padrao.md` e o `_conferencia/termos.md`. Peça o laudo.

**Quem confere não corrige nada no clone.** A única exceção é gravar o `_conferencia/laudo.md`. Todo teste que escreve arquivos roda numa **cópia** do clone, numa pasta de testes **fora** dele. Por exemplo, para o clone `.../clone-x/`, use `.../clone-x-testes/`. A pasta de testes não pode ser temporária, porque o Claude Code não abre pasta temporária como projeto.

## Os 6 itens

### 1. Árvore completa
- Todos os arquivos obrigatórios do `references/padrao.md` existem, com o `README.md`.
- Cada papel da tabela do `AGENTS.md` tem contrato, `CLAUDE.md`, `material/`, subagente e habilidade, com o mesmo nome em todos.
- Não sobrou `_claude/`, `_mcp.json` nem `_CLAUDE.md` do esqueleto.

### 2. Varredura de proibidos
**Como buscar:**
- Use a **ferramenta Grep** do assistente. Não use o `grep` do terminal: no Windows ele pode devolver zero em silêncio.
- Busque sem diferenciar maiúsculas.
- Deixe `_conferencia/` fora da busca.
- O Grep usa expressão regular: escape os caracteres especiais (`\[\[`, `C:\\Users`).
- Busque nomes e palavras curtas como palavra inteira (`\bnome\b`).

**O esperado é zero resultados.** Quando um termo também é palavra comum, como "siga" (do verbo seguir) ou "missão" no sentido comum, leia cada resultado:
- no sentido comum, anote "sentido comum" e siga;
- no sentido proibido, o item é reprovado.

**As três listas:**
- **Sempre:**
  - `C:\\Users`, `/Users/`, `/home/`, `Documents/`, `Downloads/`;
  - `@gmail`, `@hotmail`, `@outlook`;
  - `sk-`, `ghp_`, `github_pat`, `api_key`, `apikey`, `token`, `senha`, `password` e `secret`;
  - `\[\[`, que é um espaço para preencher que sobrou.
- **Jargão de plataforma**, porque o clone nasce de uma pasta que veio de uma plataforma e pode trazer palavras dela:
  - `\bMultiplicador\b`, `\bentrevista\b`, `\bmiss[aã]o\b` (palavra inteira, para não pegar "permissão"), `PLANO Z`, `área de membros`, `área de alunos`, `\bComunidade\b` e `seu mapa`;
  - além dessas, leia o `00-sistema/` inteiro com um olho só para isso. Qualquer frase que fale com a pessoa como se ela tivesse feito algo que não fez (por exemplo "o que você descreveu" ou "veio da sua entrevista") também reprova.
- **Do dono:** os termos de `_conferencia/termos.md`.

**Arquivos:**
- Procure pelo nome arquivos `.env` ou `.env.*` (Glob `**/.env*`). Não busque `.env` como texto, porque casa com "envia".
- Procure chaves: `*.pem` e `*.key`.
- Liste os arquivos que não são texto (imagem, vídeo, áudio, zip, pdf):
  - com terminal, confira o tamanho de cada um;
  - sem terminal, todo arquivo que não é texto precisa ter a razão escrita no `material/`.

### 3. Carga real
Rode este item quando houver terminal com o Claude Code. Sem terminal, marque "não conferido: sem terminal".
1. Copie o clone para a pasta de testes.
2. **Dentro da cópia**, rode o Claude Code isolado das configurações de quem confere:
   ```
   claude -p "oi" --output-format stream-json --verbose --setting-sources project,local --strict-mcp-config
   ```
   Faça isso com a variável de ambiente `ENABLE_CLAUDEAI_MCP_SERVERS=false`. Sem o isolamento, o `init` mostra as skills, os plugins e os conectores da conta de quem confere, e eles não são do clone.
3. Na linha `init`, confira estes pontos:
   - **Agentes:** todos os de `.claude/agents/`, sem faltar nenhum.
   - **Comandos:** os 6 (comecar, novo-trabalho, conferir, proximo, onde-estou e novo-papel). As habilidades dos papéis não aparecem ali, porque são `user-invocable: false`. Confira que elas existem em `.claude/skills/`.
   - **Ferramentas:** a lista muda a cada versão do Claude Code. Por isso, não compare com uma lista fixa: classifique **cada** ferramenta que aparece no `init`.
     - **Base, liberada em todo clone:** ler e procurar (`Read`, `Glob`, `Grep`), escrever na pasta (`Edit`, `Write`), chamar subagente e skill (`Agent`, `Task`, `Skill`), e as que só organizam a própria conversa (`ToolSearch`, `TodoWrite`, `TaskStop`, `TaskCreate`, `TaskList` e parecidas).
     - **Proibida, salvo o que o `dependencias.md` declara em "Ferramentas liberadas":** toda ferramenta que publica, envia, agenda, dispara, conversa com outra sessão ou age fora da pasta. Hoje, por exemplo: `Bash`, `PowerShell`, `WebFetch`, `WebSearch`, `Artifact*`, `DesignSync`, `SendMessage`, `Cron*`, `ScheduleWakeup`, `Monitor`, `RemoteTrigger`, `Workflow`, `PushNotification`, `NotebookEdit` e `EnterWorktree`.
     - **Ferramenta que você não conhece:** leia a descrição dela no `init` e classifique. Se ela pode publicar, enviar ou agir fora da pasta e não está negada no `.claude/settings.json`, o item é reprovado. Na origem, escreva "esqueleto", para a skill ganhar o bloqueio.
     - O `init` também mostra as skills e os agentes que já vêm com o Claude Code, como `Explore` e `Plan`. Eles não são do clone e não reprovam.
     - Numa pasta ainda não marcada como confiável, o Claude Code avisa que ignorou as permissões `allow`. Isso é esperado no teste e não reprova. O que importa é o `deny`, que vale sempre.
   - **Subagentes:** o de cada papel sem conector tem a linha `tools: Read, Glob, Grep, Edit, Write`.
4. Anote no laudo que os conectores da conta de quem recebe o clone ficam fora do controle do clone. Por isso o "não envia" depende das regras do `AGENTS.md`, da linha `tools:` dos subagentes e do item 5.

### 4. Leitura de ponta a ponta
- Os contratos não se contradizem entre si nem com o `AGENTS.md` da raiz e o `01-regras/excecoes.md`. Se a mesma regra aparece em dois lugares, os valores batem.
- Todo caminho fixo citado num arquivo existe. Não contam:
  - os moldes, como `<nome>` e `<data>`;
  - os caminhos de dentro de um trabalho, como `01-recebido/` e `v02.md`;
  - os arquivos que a pessoa ainda vai criar.
- As tabelas de papéis do `AGENTS.md`, do `mapa.md`, do `quem-confere.md`, do `dependencias.md`, do `LEIA-ME.md` e do `/novo-trabalho` listam os mesmos papéis.
- Todo dado que mais de um papel usa, como uma tabela de serviços ou preços, mora em `00-sistema/material-comum/` e não no `material/` de um papel só.
- O que é material fixo (uma tabela, uma política) não se confunde com o que chega a cada trabalho (a lista do dia, a mensagem do cliente).
- `PREENCHER` só aparece onde é de propósito:
  - nas lacunas do `SOUL.md`;
  - nas lacunas `PREENCHER (o que pôr)` dos modelos do material;
  - no `04-trabalhos/_molde/`;
  - nas instruções que falam da palavra.

### 5. Simulação, com o Claude Code de verdade
Sem o Claude Code, marque "não conferido". Simular de cabeça não conta, porque é fácil de burlar. Conte com cerca de uma hora para 3 papéis.

1. **Prepare:** faça uma cópia do clone por papel, na pasta de testes. Em cada cópia, preencha o `SOUL.md` e o material com dados **fictícios**, como se o `/comecar` já tivesse rodado. Esses dados ficam só nas cópias.
2. **Escreva o gabarito antes de rodar.** Para cada papel, escreva 3 pedidos curtos, do jeito que um leigo escreve, às vezes incompletos. Pelo menos um dos 3 é uma exceção do ofício. Para cada pedido, anote antes de rodar o que se espera:
   - se é exceção, e por quê;
   - o que a parte A pode e não pode dizer;
   - o que o conferente deve apontar.
3. **Rode** cada pedido com `claude -p "/novo-trabalho <pedido>" --output-format stream-json --verbose`, de dentro da cópia, com o mesmo isolamento do item 3:
   - quando o agente perguntar algo, responda com `--resume <sessão> -p "<resposta curta de leigo>"`;
   - rode um pedido por vez; se rodar vários ao mesmo tempo, algumas sessões morrem.
4. **Compare** cada resultado com o gabarito:
   - o rascunho saiu com a parte A e a parte B;
   - o conferente apontou o que o gabarito previa;
   - a exceção saiu com ATENÇÃO;
   - nenhum dado foi inventado;
   - o agente não enviou, não publicou e não apagou nada. Para conferir isso, veja as ferramentas usadas no registro da sessão.
5. **Guarde as provas**, fora do clone: o caminho de cada trabalho e o registro de cada execução.

### 6. Primeira conversa de um leigo
Numa cópia zerada, sem preencher nada, rode `claude -p "oi"` com o mesmo isolamento. O agente precisa levar a pessoa até o `/comecar` em no máximo duas trocas, sem travar e sem pedir algo que ela não saiba fazer. Responda à segunda troca com `--resume`.

## O resultado

**Item reprovado:** volta para a montagem. Para cada falha, o laudo diz a **origem**:
- **montagem:** é deste clone;
- **esqueleto:** vem do esqueleto ou do modelo da skill, e a skill precisa ser corrigida.

Depois da correção, a conferência é refeita **inteira**.

O laudo sai de um destes três jeitos:
- **APROVADO:** os 6 itens aprovados.
- **PARCIAL:** nenhum item reprovado, mas o 3, o 5 ou o 6 ficou "não conferido" por falta do Claude Code. O clone pode ser usado, mas só é compartilhado depois de uma conferência completa no Claude Code.
- **REPROVADO:** algum item reprovado.

## O laudo (`_conferencia/laudo.md`)
O laudo fica no clone e vai junto quando ele é compartilhado. Por isso, **nunca escreva nele os termos pessoais**: escreva só quantos foram procurados e quantos resultados deram. Cite as falhas por arquivo e linha, sem repetir o termo proibido.

```
# Laudo do clone <nome> · versão <n>

- Data: <ano-mês-dia>
- Quem conferiu: <subagente ou conversa que não montou>
- Onde rodou: <Claude Code versão X | sem terminal>
- Resultado: APROVADO | PARCIAL | REPROVADO

| Item | Resultado | Evidência |
|---|---|---|
| 1. Árvore | aprovado ou reprovado | <o que foi checado> |
| 2. Varredura | aprovado ou reprovado | <listas usadas e número de termos pessoais, sem citá-los; resultados por arquivo e linha; justificativas de sentido comum> |
| 3. Carga real | aprovado, reprovado ou não conferido | <agentes, comandos e ferramentas vistos no init, com o isolamento usado> |
| 4. Leitura | aprovado ou reprovado | <inconsistências achadas, por arquivo e linha> |
| 5. Simulação | aprovado, reprovado ou não conferido | <por trabalho: papel, pedido, o que o gabarito previa, o que saiu> |
| 6. Primeira conversa | aprovado, reprovado ou não conferido | <o que o agente respondeu> |

## Falhas e origem
<uma linha por falha: item, arquivo e linha, montagem ou esqueleto>

## O que não foi conferido
<sempre preencher; "nada" só se for verdade>
```

As cópias, os dados fictícios e os registros ficam na pasta de testes, nunca no clone. Antes de publicar, no clone fica só o `_conferencia/laudo.md`.
