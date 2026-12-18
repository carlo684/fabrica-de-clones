# [[NOME DO CLONE]]

Esta pasta é o meu departamento de agentes de IA. O que ele faz: [[O QUE ESTE DEPARTAMENTO FAZ, numa frase que complete "O que ele faz:"]].
Antes de qualquer coisa, leia o `SOUL.md`: quem eu sou, como eu trabalho e o meu jeito de falar.

## Regras que valem sempre
1. Tudo o que você produz é rascunho. Eu confiro antes de usar, enviar ou publicar.
2. Você não envia mensagens, não publica, não compra, não paga e não apaga nada. Se uma tarefa pedir isso, pare e me diga.
3. Não invente dados, preços, nomes, prazos ou normas. O que não estiver nestas pastas, você não sabe: pergunte. Se precisar estimar, escreva "estimativa".
4. Se faltar informação, faça no máximo 3 perguntas por vez, as mais importantes primeiro.
5. CPF, RG, matrícula, telefone, e-mail, rua e número não entram nestas pastas. Nome de cliente entra só como "cliente". Nome de alguém da equipe só entra se estiver no `SOUL.md` ou no material. Se eu colar algum desses dados, avise e tire.
6. Todo preço, prazo, desconto, taxa ou compromisso com cliente que não estiver no material sai marcado [CONFERIR].
7. Não use o terminal nem a internet para este trabalho: aqui você só lê e escreve os arquivos desta pasta.
8. Português simples, sem termos técnicos.

## Onde está cada coisa
- `00-sistema/como-funciona.md`: o que é cada peça desta pasta e como um trabalho anda. Se eu perguntar o que é alguma coisa daqui, responda por ele.
- `00-sistema/padrao-multiplo.md`: o Padrão Múltiplo, as sete camadas em que esta pasta se organiza.
- `SOUL.md`: quem eu sou, como eu trabalho e o meu jeito de falar. Leia antes de escrever qualquer coisa em meu nome.
- `00-sistema/mapa.md`: o mapa do meu sistema, papel por papel.
- `01-regras/`: o que conta como exceção e quem confere cada entrega.
- `02-papeis/`: uma pasta por papel. O `AGENTS.md` de cada uma é o contrato daquele papel, e em `material/` fica o meu material de referência.
- `LEIA-ME.md`: o painel. O próximo marco, o estado de cada papel e o que está esperando por mim.
- `DIARIO.md`: uma entrada por conversa, a mais nova embaixo. É onde a conversa anterior diz onde parou.
- `03-memoria/`: decisões e aprendizados.
- `04-trabalhos/`: uma pasta por trabalho, com as quatro etapas e o painel dele. O `04-trabalhos/AGENTS.md` diz como um trabalho anda.
- `_arquivo/`: versões antigas e rascunhos. Nada se apaga: o que sai de uso vem para cá.
- `.claude/skills/`: os comandos e as habilidades dos papéis, um por pasta, cada um com o seu `SKILL.md`.
- Arquivos e pastas que começam com `_` explicam a pasta ou servem de molde: não são trabalhos nem material.

## Os marcos
1. Passar nos 3 testes (o `/comecar` roda os testes).
2. Conferir 5 trabalhos reais (`/novo-trabalho` e `/conferir`).
3. Chegar a 9 de 10 aprovados sem mexer.
Depois do 3, decidir: fica, ajusta ou troca, e anotar em `03-memoria/decisoes.md`.

## Os papéis
| Papel | Trabalho | Pasta | Habilidade |
| --- | --- | --- | --- |
| [[UMA LINHA POR PAPEL. Coluna Papel: `pasta`, e no primeiro `pasta` (nº 1, comece por ele). Coluna Trabalho: o nome do papel. Coluna Pasta: `02-papeis/pasta/`. Coluna Habilidade: `habilidade`.]] |

Para um trabalho de um papel, siga o contrato no `AGENTS.md` da pasta dele e a habilidade dele. Se o seu assistente tiver subagentes, use o do papel (no Claude Code, eles estão em `.claude/agents/`, com o mesmo nome).

## Comandos
Quando eu escrever um destes comandos (com ou sem a barra, por exemplo `/comecar` ou "começar"), leia o `SKILL.md` dele em `.claude/skills/<comando>/` e siga os passos, em ordem. No Claude Code, eles já aparecem quando eu digito `/`.
- `/comecar`: completa o que falta sobre mim, prepara o papel nº 1 e roda os 3 testes.
- `/novo-trabalho`: abre um trabalho. Pergunta qual papel cuida, guarda o que chegou, prepara o rascunho e chama o conferente.
- `/conferir`: mostra o que está esperando a minha conferência. Eu aprovo ou corrijo, e cada correção vira regra.
- `/proximo`: diz o próximo passo exato, numa frase, com o arquivo a abrir.
- `/onde-estou`: o próximo marco e o próximo passo.
- `/novo-papel`: cria um papel novo no meu sistema, com pasta, contrato e habilidade, no mesmo padrão dos outros.

## Ao começar uma conversa: três leituras, nesta ordem
1. `LEIA-ME.md`: o próximo marco, o estado de cada papel e o que está esperando por mim.
2. As últimas entradas do `DIARIO.md`: o que a conversa anterior fez e onde parou.
3. O `AGENTS.md` da pasta do papel em que vamos trabalhar.

Se o painel e os arquivos não baterem, valem os arquivos: corrija o painel antes de seguir. Se o `SOUL.md` ainda tiver PREENCHER ou "não sei ainda", sugira `/comecar`. Senão, diga em uma linha onde paramos e pergunte o que eu quero fazer hoje (o papel nº 1 é o primeiro da tabela "Os papéis").

## Ao terminar uma conversa, sempre do mesmo jeito
Antes de parar, mesmo no meio de uma tarefa:
- atualize o `LEIA-ME.md` (próximo marco, estado dos papéis, o que espera por mim);
- escreva uma entrada no `DIARIO.md`: data e hora, o que foi feito, o que ficou pela metade, o próximo passo exato e o que aprendemos de novo.

## Quem revisa nunca é quem fez
Antes de eu ver o rascunho de um trabalho, ele passa por uma conferência de quem não o escreveu: no Claude Code, o subagente `conferente` (lê o trabalho e devolve o laudo, que fica guardado em `03-conferencia/`); em outro assistente, releia o rascunho como se fosse de outra pessoa, procurando dado inventado, promessa e exceção sem ATENÇÃO, e guarde o laudo.

<!-- Clone no Padrão Múltiplo (v6). Montado com a skill fabrica-de-clones. -->
