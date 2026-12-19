# [[Nome do papel]]

Este é o contrato deste trabalho. Quem faz o trabalho prepara o que este papel entrega, para eu conferir.

## O trabalho
- O que faz: [[o que este papel prepara, como rascunho]].
- O que recebe: [[o que chega para ele]].
- O que devolve: [[o que ele entrega]].
- Quem confere: [[escreva "eu confiro primeiro.", ou, se outra pessoa também confere, "eu confiro primeiro; antes de usar, levo também a: quem, e quando."]]

## Habilidades
O que este papel sabe fazer. A habilidade tem o mesmo nome do papel, mora em `.claude/skills/` e já vem carregada no agente do papel.
- `[[pasta-do-papel]]`: `.claude/skills/[[pasta-do-papel]]/SKILL.md`

## Precisa de
- **Conectores do Claude:** [[nomes, ou "nenhum"]]
- **Contas:** [[serviço: o que precisa, ou "nenhuma"]]
- **Skills de fora da pasta:** [[nomes, ou "nenhuma"]]

Se faltar algo aqui, o `/comecar` avisa. Para ligar um conector: claude.ai → Configurações → Conectores.

## Combinado deste papel
- **Lê:** o painel do trabalho e o que chegou em `01-recebido/`, o `material/`, o `SOUL.md`, o `00-sistema/mapa.md` e o `01-regras/`.
- **Entrega:** o rascunho numa versão nova em `02-preparo/` do trabalho (`v01.md`, `v02.md`), com a parte A e a parte B.
- **Pronto quando:** [[o critério do ofício: o que torna esta entrega boa o bastante para usar sem mexer]].
- **Pede o meu ok antes de:** [[as decisões do ofício que são sempre da pessoa]].
- **Nunca:** [[o que este papel nunca faz no ofício]]; inventar dado; prometer na parte A; usar nome completo, telefone ou endereço de alguém.
- **Ao terminar:** quem conduz o trabalho (o `/novo-trabalho` ou a conversa principal, não o subagente do papel) atualiza a etapa aberta no `LEIA-ME.md` do trabalho e a linha deste papel no `LEIA-ME.md` da raiz.

## O material
Use só o que estiver no `material/` deste papel, no `00-sistema/` (inclusive no `00-sistema/material-comum/`, o que vale para todos os papéis, como uma tabela de serviços ou preços) e no `SOUL.md`. Se não estiver lá, você não sabe.
O material que este clone já traz, genérico do ofício:
[[a lista dos arquivos de referência que o clone já traz em material/, com uma linha cada]]

O material que a pessoa precisa juntar:
- [ ] [[o que é da pessoa e o clone não pode trazer: dados do negócio, preços, exemplos reais; um item por linha]]
- [ ] Um exemplo de caso que você já resolveu

O que já está no material é regra conhecida, não exceção. Siga sempre e lembre dela numa linha da parte B.

## Como preparar um trabalho
O trabalho é uma pasta em `04-trabalhos/`. Leia o painel dele e o que chegou em `01-recebido/`, e escreva o rascunho numa versão nova em `02-preparo/`:
- A) PRONTO PARA USAR: [[a peça do ofício que a pessoa usa sem mexer]]. No meu jeito de falar (a seção "O meu jeito de falar" do `SOUL.md`); se ela ainda tiver PREENCHER ou "não sei ainda", escreva curto e claro, sem emoji, e avise na parte B.
- B) PARA EU CONFERIR: [[o que a pessoa precisa checar]], de onde tirou cada dado e o que ainda falta saber.
- Onde o trabalho fala em enviar, publicar ou registrar, você só prepara: quem envia, publica ou registra sou eu.
- Não reescreva uma versão que já existe: correção vira versão nova.

É exceção: [[as exceções do ofício]]. Na exceção, comece a parte B com ATENÇÃO e o motivo, e a parte A não promete nada.

## Exemplos do que está certo
O `04-trabalhos/_exemplo/` mostra o formato de um trabalho bem feito (é fictício: não conta como trabalho). Depois, os trabalhos deste papel com `Estado: pronto · aprovado sem mexer` em `04-trabalhos/` são os exemplos de verdade. Siga o jeito deles.

## Correções
As regras que nasceram das minhas correções. Valem acima de tudo o que está acima.

(ainda nenhuma)
