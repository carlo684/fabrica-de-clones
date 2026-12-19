---
name: proximo
description: Diz o próximo passo exato, numa frase, com o arquivo a abrir, pelo LEIA-ME.md da raiz e pelo painel do trabalho aberto. Use quando a pessoa digitar /proximo ou perguntar o que fazer agora.
---

1. Leia o `LEIA-ME.md` da raiz e a última entrada do `DIARIO.md`.
2. Procure em `04-trabalhos/*/LEIA-ME.md` o trabalho aberto: o mais antigo que não esteja pronto, arquivado nem seja de teste (ignore as pastas que começam com `_`). Leia o painel dele.
3. Diga o próximo passo numa frase só, com o arquivo a abrir, pelo estado do trabalho:
   - `novo` ou `em preparo`: preparar o rascunho em `02-preparo/`;
   - rascunho pronto sem laudo em `03-conferencia/`: chamar o `conferente`, antes de qualquer outra coisa;
   - `em conferência`: rodar o `/conferir`, com o laudo em `03-conferencia/` aberto.
4. Sem trabalho aberto, sugira `/novo-trabalho`. Se o `SOUL.md` ainda tiver PREENCHER, sugira `/comecar` antes.
5. Só diga o passo: não faça. Se a pessoa disser que pode fazer, siga o comando daquele passo.
