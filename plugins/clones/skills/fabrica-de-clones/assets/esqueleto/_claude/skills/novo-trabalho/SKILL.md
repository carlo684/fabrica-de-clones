---
name: novo-trabalho
description: Abre um trabalho numa pasta de 04-trabalhos. Pergunta qual papel cuida, copia o molde, guarda o que chegou, prepara o rascunho com a habilidade do papel e chama o conferente. Use quando a pessoa digitar /novo-trabalho ou colar um pedido, uma mensagem ou um documento para resolver.
argument-hint: "[o que chegou, colado]"
---

O que chegou: $ARGUMENTS (se este texto aparecer vazio, o que chegou é o que a pessoa escreveu junto com o comando).

1. Se nada chegou, peça que a pessoa cole o pedido, a mensagem ou o documento.
2. Pergunte qual papel cuida deste trabalho. Mostre as opções e sugira uma pela linha "Recebe" de `00-sistema/mapa.md`; se a pessoa já disse o papel, use esse, e se o pedido deixa a escolha óbvia, diga qual vai usar e siga, sem esperar:
   - [[UMA LINHA POR PAPEL: `pasta`: Nome (habilidade `habilidade`)]]
3. Se o `SOUL.md` ainda tiver PREENCHER ou "não sei ainda", ou se o `material/` do papel só tiver o arquivo `_sobre-esta-pasta.md`, avise que o rascunho vai sair incompleto e pergunte se ela quer rodar `/comecar` antes. Siga se ela quiser.
4. Tire CPF, RG, matrícula, telefone, e-mail, rua e número e dados de saúde que não sejam necessários. Nome de pessoa vira "cliente". Mantenha o bairro ou a cidade, quando o trabalho precisar deles. Diga o que você tirou e lembre: da próxima vez, tire antes de colar, porque o que é colado fica na conversa.
5. Pergunte quando chegou (dia e hora), se não estiver claro.
6. Copie o `04-trabalhos/_molde/` para `04-trabalhos/<data de hoje>-<nome em 2 a 4 palavras>/` (data no formato ano-mês-dia, com números; nome em minúsculas, sem acento, com hífen). Copiar é ler cada arquivo do molde e escrever igual na pasta nova. Se o nome já existir, acrescente -2, -3.
7. Preencha o `LEIA-ME.md` do trabalho: o nome, quando chegou, o papel responsável, os quatro campos dele (Recebe, Faz, Entrega e Quem confere, copiados de `00-sistema/mapa.md`) e a habilidade dele. A primeira linha fica `Estado: novo`.
8. Guarde o que chegou, já sem os dados pessoais, em `01-recebido/` (por exemplo `pedido.md`).
9. Troque a primeira linha do painel para `Estado: em preparo` e a etapa aberta para `02-preparo`. Prepare o rascunho em `02-preparo/v01.md`, seguindo o `AGENTS.md` do papel e a habilidade dele. No Claude Code, passe o caminho da pasta do trabalho para o subagente do papel, e ele prepara.
10. Passe o mesmo caminho para o subagente `conferente`: ele lê o trabalho e devolve o laudo (em outro assistente, releia como quem não fez e escreva o laudo). Grave o laudo em `03-conferencia/laudo-v01.md`; o número é o da versão conferida. Se ele disser "corrigir antes", corrija numa versão nova (`v02.md`), peça outro laudo e grave em `laudo-v02.md`.
11. Troque a primeira linha do painel para `Estado: em conferência` e a etapa aberta para `03-conferencia`.
12. Mostre a parte A inteira e as linhas de ATENÇÃO. Lembre que nada foi enviado e que `/conferir` aprova ou corrige.
13. Feche como o `AGENTS.md` da raiz manda: no `LEIA-ME.md` da raiz, some o trabalho novo ao papel e ponha-o em "o que espera por mim"; no `DIARIO.md`, escreva a entrada com data e hora, o trabalho, o papel, o veredito do conferente e o próximo passo exato.
