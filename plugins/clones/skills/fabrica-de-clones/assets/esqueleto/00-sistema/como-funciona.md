# Como o seu sistema funciona

Esta pasta é uma pequena equipe de agentes de IA trabalhando para você. Cada peça tem um lugar e uma função, como num escritório.
Ela segue o Padrão Múltiplo: as sete camadas estão em `00-sistema/padrao-multiplo.md`.

| Peça | Onde fica | No escritório, seria | Para que serve | Para aprender |
| --- | --- | --- | --- | --- |
| Comece aqui | `COMECE-AQUI.md` | a recepção | Como abrir esta pasta no seu assistente de IA. Só se lê uma vez. | [aula](https://academy.claude.com/courses/claude-code-101/the-claude-md-file) |
| As instruções | `AGENTS.md` | o manual de quem chega | As regras que valem sempre e onde está cada coisa. É o primeiro arquivo que o agente lê. | [aula](https://academy.claude.com/courses/claude-code-101/the-claude-md-file) |
| A ponte | `CLAUDE.md` e `GEMINI.md` | o crachá de entrada | Fazem o Claude e o Gemini lerem o `AGENTS.md` e o `SOUL.md`. Não precisa mexer. | [aula](https://academy.claude.com/courses/claude-code-101/the-claude-md-file) |
| A alma | `SOUL.md` | o jeito da casa | Quem você é, como trabalha e como fala. Todo agente lê antes de escrever em seu nome. | [aula](https://academy.claude.com/courses/claude-code-101/the-claude-md-file) |
| O mapa | `00-sistema/mapa.md` | o organograma | Os papéis do seu trabalho: o que cada um recebe, faz e entrega. Veio pronto com o clone; você pode ajustar. | [aula](https://academy.claude.com/courses/claude-code-101/the-claude-md-file) |
| O padrão | `00-sistema/padrao-multiplo.md` | a planta do prédio | O Padrão Múltiplo: as sete camadas em que esta pasta se organiza, cada uma com a pergunta que ela responde. | [aula](https://academy.claude.com/courses/claude-code-101/the-claude-md-file) |
| As regras | `01-regras/` | as normas da casa | O que é exceção e quem confere cada entrega. | [aula](https://academy.claude.com/courses/claude-code-101/how-claude-code-works) |
| Os papéis | `02-papeis/` | a equipe, cada um com seu contrato | Um agente para cada papel do seu dia a dia. Em cada pasta: `AGENTS.md` é o contrato e `material/` é o que ele consulta. O trabalho feito fica em `04-trabalhos/`. | [aula](https://academy.claude.com/courses/introduction-to-agent-skills/what-are-skills) |
| As habilidades | `.claude/skills/`, uma pasta por papel | o ofício de cada um | O que cada papel sabe fazer, tirado do "Faz" de cada papel no mapa. Uma habilidade por papel, num lugar só, carregada no agente do papel. | [aula](https://academy.claude.com/courses/introduction-to-agent-skills/what-are-skills) |
| Os trabalhos | `04-trabalhos/` | a bancada | Uma pasta para cada trabalho, com o painel que mostra em que etapa ele está. | [aula](https://academy.claude.com/tutorials/using-claude-for-your-small-business) |
| O molde | `04-trabalhos/_molde/` | a linha de produção | As quatro etapas de todo trabalho: recebido, preparo, conferência e pronto. | [aula](https://academy.claude.com/tutorials/one-request-a-workflow-or-an-agent) |
| O exemplo | `04-trabalhos/_exemplo/` | a peça do mostruário | Um trabalho completo do seu papel nº 1, pelas quatro etapas. É fictício: serve só para mostrar o formato. | [aula](https://academy.claude.com/tutorials/using-claude-for-your-small-business) |
| O conferente | `.claude/agents/conferente.md` | o revisor | Lê a resposta sem ter escrito e aponta o que você reprovaria. Quem confere nunca é quem fez. | [aula](https://academy.claude.com/courses/building-with-the-claude-api/agents-and-workflows) |
| Os comandos | `.claude/skills/` | os procedimentos | `/comecar`, `/novo-trabalho`, `/conferir`, `/proximo`, `/onde-estou` e `/novo-papel`. Cada um é um passo a passo que o agente segue. | [aula](https://academy.claude.com/courses/introduction-to-agent-skills/what-are-skills) |
| O trabalho novo | `.claude/skills/novo-trabalho/` | a ordem de serviço | O `/novo-trabalho` abre a pasta do trabalho, guarda o que chegou, prepara o rascunho com a habilidade do papel e chama o conferente. | [aula](https://academy.claude.com/tutorials/using-claude-for-your-small-business) |
| O próximo passo | `.claude/skills/proximo/` | o encarregado do turno | O `/proximo` lê os painéis e diz, em uma frase, o que fazer agora e que arquivo abrir. | [aula](https://academy.claude.com/courses/building-with-the-claude-api/agents-and-workflows) |
| A memória | `03-memoria/` | o histórico da empresa | As suas decisões e o que o sistema aprendeu com cada correção sua. | [aula](https://academy.claude.com/courses/ai-native-sdlc-playbook/skills-as-institutional-knowledge) |
| O painel | `LEIA-ME.md` | o quadro na parede | O próximo marco, o estado de cada papel e o que espera por você. | [aula](https://academy.claude.com/courses/ai-native-sdlc-playbook/skills-as-institutional-knowledge) |
| O diário | `DIARIO.md` | o livro de ocorrências | Onde a última conversa parou. A próxima começa lendo aqui. | [aula](https://academy.claude.com/courses/ai-native-sdlc-playbook/skills-as-institutional-knowledge) |
| As dependências | `00-sistema/dependencias.md` | a lista de compras | O que a pasta precisa fora dela: conectores, contas e skills. | [aula](https://academy.claude.com/courses/claude-code-101/how-claude-code-works) |
| As ferramentas | `.mcp.json` | o telefone e o computador | Os conectores ligados só a esta pasta (agenda, planilha, e-mail). Vazio por enquanto. Os conectores da sua conta do Claude não aparecem aqui. | [aula](https://academy.claude.com/courses/claude-code-101/how-claude-code-works) |
| A proteção | `.claude/settings.json` | a chave do armário | Desliga a tela de comandos do computador e a busca na internet. Para mexer fora desta pasta, o agente pede a sua permissão. | [aula](https://academy.claude.com/courses/claude-code-101/how-claude-code-works) |

## Como um trabalho anda
1. Chega um pedido. Você abre com `/novo-trabalho` e diz qual papel cuida.
2. O que chegou fica em `01-recebido/`. O papel prepara o rascunho em `02-preparo/`, com a habilidade dele.
3. O conferente revisa, e o laudo fica em `03-conferencia/`.
4. Você aprova ou corrige com `/conferir`. A versão aprovada vai para `04-pronto/`, e cada correção vira regra do papel.

Na dúvida do que fazer agora, digite `/proximo`.

## Como o sistema cresce
- Um papel novo no seu dia a dia vira um papel novo na pasta: `/novo-papel`.
- Uma habilidade fica mais afinada a cada correção sua (a seção "Correções" do contrato do papel) e conversando com o seu assistente.
- Uma ferramenta nova entra em `.mcp.json`.
- Uma decisão sua fica em `03-memoria/decisoes.md`.

O seu papel nº 1 é [[NOME DO PAPEL Nº 1]], em `02-papeis/[[pasta-do-papel-1]]/`. Comece por ele.

As aulas são da Claude Academy, em inglês.
