# Os trabalhos

Cada trabalho é uma pasta aqui dentro, com o nome `AAAA-MM-DD-nome-curto/`. O trabalho não mora dentro de um papel: ele passa por etapas, e os papéis entram nelas.

## As quatro etapas
| Etapa | Vem do campo do papel | O que fica nela |
| --- | --- | --- |
| `01-recebido/` | Recebe | O que chegou para este trabalho. Só o que muda a cada vez: o que é fixo fica no `material/` do papel, ou em `00-sistema/material-comum/` quando vale para mais de um papel. |
| `02-preparo/` | Faz | O rascunho, em versões `v01.md`, `v02.md`, que nunca se apagam. |
| `03-conferencia/` | Quem confere | O laudo do conferente e a decisão de quem confere. Pode haver mais de uma conferência. |
| `04-pronto/` | Entrega | A versão aprovada. O agente prepara; quem envia é a pessoa. |

## O painel de cada trabalho
O `LEIA-ME.md` do trabalho é o painel dele. A primeira linha é sempre `Estado: ...`. Depois vêm o papel responsável, os quatro campos dele e a etapa aberta.

- `novo`: a pasta foi criada e o que chegou está guardado.
- `em preparo`: o papel está fazendo o rascunho.
- `em conferência`: o conferente já deu o laudo, e o trabalho espera por mim.
- `pronto · aprovado sem mexer`: eu aprovei como veio.
- `pronto · aprovado com correção`: eu aprovei depois de corrigir.
- `teste aprovado` e `teste reprovado`: os 3 testes do `/comecar`.
- `arquivado`: saiu de uso. Nada se apaga.
- `exemplo`: só o trabalho fictício de `_exemplo/`, que mostra o formato. Não conta como trabalho.

## Como um trabalho anda
1. O `/novo-trabalho` copia o `_molde/` para uma pasta nova, preenche o painel e guarda o que chegou em `01-recebido/`.
2. O papel responsável prepara o rascunho em `02-preparo/v01.md`, com a habilidade dele.
3. O `conferente` lê o trabalho e devolve o laudo, que fica guardado em `03-conferencia/`.
4. Eu aprovo ou corrijo com o `/conferir`. A versão aprovada vai para `04-pronto/`.

Na dúvida do que fazer agora, o `/proximo` diz o passo seguinte.

## O que não é trabalho
- `_molde/`: o molde que todo trabalho novo copia. Não mexa nele sem eu pedir.
- `_exemplo/`: um trabalho de exemplo, fictício, só para mostrar o formato.

As pastas que começam com `_` não contam nos marcos.
