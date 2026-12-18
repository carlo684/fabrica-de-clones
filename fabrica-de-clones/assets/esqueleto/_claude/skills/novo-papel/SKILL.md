---
name: novo-papel
description: Cria um papel novo no sistema da pessoa, com pasta, contrato, habilidade e subagente, no mesmo padrão dos papéis que já existem. Use quando a pessoa digitar /novo-papel ou disser que o sistema dela ganhou um papel.
---

1. Pergunte, no máximo 3 por vez: o nome do papel; o que ele recebe; o que ele faz; o que ele entrega; quem confere antes de usar.
2. Escolha um nome de pasta curto, em minúsculas, sem acento, com hífen (por exemplo `atendimento`), que ainda não exista em `02-papeis/`.
3. Copie o padrão da pasta do papel nº 1 em `02-papeis/`: crie `02-papeis/<nome>/AGENTS.md` com as mesmas seções, trocando só o trabalho, a habilidade, o "Precisa de" (passo 5) e a lista de material, com "Correções" vazia; crie `02-papeis/<nome>/CLAUDE.md` só com a linha `@AGENTS.md`; e crie `material/_sobre-esta-pasta.md` com o mesmo texto do de lá.
4. Veja do que o papel novo depende, pelas ferramentas DELE: leia o que ele recebe, faz e entrega e procure as palavras da tabela "Ferramentas conhecidas", no fim deste arquivo (sem ligar para acento nem maiúscula, e só a palavra inteira). Palavra que não está na tabela não vira dependência. Não copie as dependências do papel que serviu de modelo.
5. Escreva a seção "Precisa de" no contrato novo, logo depois de "Habilidades", igual à dos outros papéis: a linha `- **Conectores do Claude:**` com os conectores, ou "nenhum"; a linha `- **Contas:**` com uma linha da tabela para cada ferramenta, ou "nenhuma"; a linha `- **Skills de fora da pasta:** nenhuma`; e, no fim, a frase: "Se faltar algo aqui, o `/comecar` avisa. Para ligar um conector: claude.ai → Configurações → Conectores."
6. Crie a habilidade do papel em `.claude/skills/<nome>/SKILL.md`, no formato da habilidade do papel nº 1. A habilidade tem o mesmo nome do papel, o da pasta dele em `02-papeis/`; se esse nome for o de um comando, use `<nome>-papel`. No cabeçalho, `name`, `description` e a linha `user-invocable: false`. Aponte para ela na seção "Habilidades" do `AGENTS.md` do papel. Em "Como fazer", os passos que falam de conector são só os das ferramentas do papel novo: para cada ferramenta dele com conector, um passo depois do primeiro: "Se o trabalho pede <ferramenta>, use o conector <conector> para o que este papel faz; se o conector não estiver ligado, escreva na parte B o que ficou faltando." Sem conector, nenhum passo desses.
7. Crie `.claude/agents/<nome>.md` copiando o subagente do papel nº 1 em `.claude/agents/` e trocando o nome, a descrição, a habilidade em `skills:` e os caminhos. A linha `tools:` e a frase dos conectores não vêm do modelo, vêm do passo 4:
   - se o papel novo usa alguma ferramenta com conector do Claude, o agente dele fica SEM a linha `tools:` no cabeçalho, e o corpo leva esta frase, logo depois de "Você não envia, não publica, não compra e não apaga nada.":
     "Use os conectores só para o que o contrato do seu papel manda. Ler, pode. Criar ou mudar algo numa ferramenta de fora (um cartão, uma linha de planilha) só se o contrato manda. Enviar mensagem, publicar, pagar ou apagar: nunca."
   - se não usa, o cabeçalho leva a linha `tools: Read, Glob, Grep, Edit, Write`, e o corpo fica sem essa frase.
8. Acrescente o papel na tabela de papéis do `AGENTS.md` da raiz, em `00-sistema/mapa.md` e em `01-regras/quem-confere.md`.
9. Acrescente a linha do papel novo em `00-sistema/dependencias.md`, na tabela "Papel por papel" (conectores, contas e skills de fora, ou "nenhum" e "nenhuma"), e ponha em "Tudo o que a pasta precisa" o conector ou a conta que ainda não estiver lá, com como ligar: claude.ai → Configurações → Conectores. Se o arquivo só tiver a linha dizendo que nenhum papel precisa de nada e o papel novo precisar, troque essa linha pela tabela `| Papel | Conectores do Claude | Contas | Skills de fora |`, com uma linha para cada papel da pasta, e pelas listas "Conectores do Claude", "Contas" e "Skills de fora da pasta" embaixo. Se o papel novo não precisar de nada e o arquivo só tiver aquela linha, não mexa.
10. Diga que, no Claude Code, o subagente e a habilidade novos aparecem numa conversa nova (feche e abra uma sessão), e sugira juntar o material dele. Se o papel novo precisa de conector, diga qual e como ligar; não ligue nada sozinho.
11. Feche como o `AGENTS.md` da raiz manda: acrescente o papel novo no `LEIA-ME.md` e escreva no `DIARIO.md` a entrada com data e hora, o papel criado e o próximo passo exato.

## Ferramentas conhecidas
Os conectores aparecem na conta com o nome que a pessoa deu a eles: escreva o nome da ferramenta, nunca o nome exato de uma ferramenta de conector.
- WhatsApp (palavras: whatsapp, whats app): sem conector. Em "Contas", escreva: WhatsApp: sem conector do Claude. Cole a conversa em `01-recebido/` do trabalho.
- Instagram (palavras: instagram): sem conector. Em "Contas", escreva: Instagram: sem conector do Claude. Cole a mensagem ou o comentário em `01-recebido/` do trabalho.
- Trello (palavras: trello): conector Trello. Em "Contas", escreva: Trello: conta no Trello.
- Google Planilhas (palavras: google planilhas, google planilha, google sheets, sheets, planilha, planilhas): conector Google Drive. Em "Contas", escreva: Google Planilhas: conta no Google.
- Excel (palavras: excel): sem conector. Em "Contas", escreva: Excel: sem conector do Claude. Salve o arquivo em `material/` do papel ou em `01-recebido/` do trabalho.
- E-mail (Gmail) (palavras: e mail, e mails, email, emails, gmail): conector Gmail. Em "Contas", escreva: E-mail (Gmail): conta no Gmail.
- Google Agenda (palavras: agenda, agendas, google agenda, google calendar): conector Google Calendar. Em "Contas", escreva: Google Agenda: conta no Google.
- Google Drive (palavras: google drive, drive): conector Google Drive. Em "Contas", escreva: Google Drive: conta no Google.
- Notion (palavras: notion): conector Notion. Em "Contas", escreva: Notion: conta no Notion.
- Slack (palavras: slack): conector Slack. Em "Contas", escreva: Slack: conta no Slack.
- Canva (palavras: canva): conector Canva. Em "Contas", escreva: Canva: conta no Canva.
- Google Flow (palavras: google flow): sem conector. Em "Contas", escreva: Google Flow: sem conector do Claude. Conta no Google Flow; o trabalho é feito no site.
- iFood (palavras: ifood, i food): sem conector. Em "Contas", escreva: iFood: sem conector do Claude. Conta no site do iFood.
- Mercado Livre (palavras: mercado livre, mercadolivre): sem conector. Em "Contas", escreva: Mercado Livre: sem conector do Claude. Conta no site do Mercado Livre.
- Shopee (palavras: shopee): sem conector. Em "Contas", escreva: Shopee: sem conector do Claude. Conta no site da Shopee.
