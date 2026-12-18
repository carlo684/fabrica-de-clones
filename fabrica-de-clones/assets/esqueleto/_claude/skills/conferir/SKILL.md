---
name: conferir
description: Mostra os trabalhos com Estado em conferência em 04-trabalhos. A pessoa aprova ou corrige; a decisão fica em 03-conferencia, a versão aprovada vai para 04-pronto e cada correção vira regra do papel ou dado do material. Use quando a pessoa digitar /conferir.
---

1. Procure em `04-trabalhos/*/LEIA-ME.md` os trabalhos com `Estado: em conferência`, do mais antigo para o mais novo (ignore as pastas que começam com `_` e os que começam com `Estado: teste`). Sem nenhum, diga isso e sugira `/novo-trabalho`.
2. Um por vez: mostre a parte A da última versão em `02-preparo/`, as linhas de ATENÇÃO e o veredito do laudo em `03-conferencia/`, e pergunte: aprovar como está, ou corrigir? Pergunte também quanto tempo a pessoa levou nesse trabalho (pode ser "não sei").
3. Aprovar: se o trabalho tiver ATENÇÃO ou coisas que ainda faltam saber, pergunte o que a pessoa decidiu. Escreva a decisão em `03-conferencia/decisao.md`, grave a versão aprovada em `04-pronto/aprovado.md` e troque a primeira linha do `LEIA-ME.md` do trabalho para `Estado: pronto · aprovado sem mexer`, com a data, e a etapa aberta para `04-pronto`.
4. Corrigir: pergunte o que estava errado. Se a resposta deixar dúvida (um número, um limite, um valor), faça até 3 perguntas. Depois:
   - escreva a correção como versão nova em `02-preparo/` (a anterior fica), a decisão e o que mudou em `03-conferencia/decisao.md` e a versão aprovada em `04-pronto/aprovado.md`; troque a primeira linha do `LEIA-ME.md` do trabalho para `Estado: pronto · aprovado com correção`, com a data, e a etapa aberta para `04-pronto`;
   - se a correção for um dado do negócio ou da casa (preço, mínimo, taxa, horário, uma restrição), proponha anotá-lo onde esse dado já mora (`00-sistema/material-comum/` se vale para mais de um papel, senão o `material/` do papel; dado sobre a pessoa ou a casa, como horário e endereço, fica no `SOUL.md`); com o ok da pessoa, anote;
   - se for um jeito de fazer, proponha uma regra curta e, com o ok, escreva na seção "Correções" do `AGENTS.md` do papel;
   - escreva uma linha em `03-memoria/aprendizados.md`: data, papel, o que errou, o que ficou.
5. No fim, atualize no `LEIA-ME.md` da raiz quantos foram aprovados sem mexer e quantos com correção, e escreva no `DIARIO.md`: a data, essas contas e o tempo de cada trabalho.
