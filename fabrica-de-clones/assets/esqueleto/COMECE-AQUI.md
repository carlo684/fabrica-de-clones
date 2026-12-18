# Comece aqui

Esta pasta é um clone: um departamento pronto para [[O OFÍCIO, completando "um departamento pronto para"]]. Cada agente dele mora numa pasta em `02-papeis/`, com o seu contrato.

**Abra o assistente sempre dentro desta pasta** (ou numa subpasta dela). Fora dela, os agentes não carregam.

Para entender o que você está construindo, leia `00-sistema/como-funciona.md`: uma página com cada peça e para que ela serve.

## Para abrir no Claude (o caminho recomendado)
1. Instale o aplicativo do Claude (claude.com/download) e entre na sua conta. O Claude Code vem nos planos pagos (Pro ou acima).
2. Deixe esta pasta dentro de Documentos (se veio do GitHub, baixe ou clone o repositório para lá). Não deixe em Downloads nem no Google Drive.
3. No Claude, abra a aba Code e comece uma sessão nova. Em ambiente, escolha Local. Em pasta, escolha esta pasta.
4. Se o Claude perguntar se você confia na pasta, confirme.
5. Digite `/comecar` e responda às perguntas.

## Em outro assistente de IA
A pasta segue o padrão aberto AGENTS.md, que os assistentes de código leem ao abrir uma pasta (por exemplo, o Codex, o Cursor e o GitHub Copilot). O Gemini CLI lê pelo GEMINI.md, que aponta para o mesmo texto.
1. Abra esta pasta no assistente.
2. Escreva "comecar" e ele segue o mesmo passo a passo.
3. A proteção sem terminal e sem internet do `.claude/settings.json` vale só no Claude. Nos outros, deixe o assistente pedindo a sua aprovação antes de cada ação.

## No dia a dia
- `/novo-trabalho` e cole o que chegou. Antes de colar, tire nome completo, telefone e endereço: o que você cola fica na conversa.
- `/conferir`: você aprova ou corrige. Cada correção vira regra, e o agente erra menos na próxima.
- `/proximo`: o passo seguinte, em uma frase.
- `/onde-estou`: o próximo marco e o próximo passo.
- `/novo-papel`: quando o seu sistema ganhar um papel novo.

## O que nunca acontece sozinho
Os agentes não enviam mensagens, não publicam, não compram e não apagam nada. Tudo sai como rascunho para você conferir.

## Como trabalhar com esta pasta
- A pasta é a fábrica: regras, agentes e memória ficam aqui para sempre.
- Cada trabalho ganha a sua pasta em `04-trabalhos/`, com o painel dele. Ele dura até a entrega.
- A conversa com o assistente é só o expediente: use uma conversa por trabalho. Pode fechar quando quiser; a próxima lê o painel e continua de onde parou.
- Ideia ainda não é trabalho: pense numa conversa à parte e só abra o trabalho quando decidir fazer.
- Toda correção sua vira regra aqui na pasta (a seção "Correções" do papel), nunca só na conversa.

Papel nº 1: **[[NOME DO PAPEL Nº 1]]**.
