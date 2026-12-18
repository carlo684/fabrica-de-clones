# Como instalar a Fábrica de Clones

A skill vem num arquivo só, `fabrica-de-clones.zip`. Dentro dele está a pasta `fabrica-de-clones`, com o `SKILL.md`. Ela segue o padrão aberto de skills, então o mesmo arquivo serve para o Claude e para o ChatGPT.

**Onde ela funciona melhor:** no Claude Code. É o único lugar em que a conferência do clone roda completa, e para compartilhar um clone na Comunidade ela precisa estar completa.

## No Claude Code (o recomendado)
**O jeito mais fácil:**
1. Abra o app do Claude, na aba Code, e comece uma sessão nova.
2. Anexe o `fabrica-de-clones.zip` e escreva: "Instale esta skill na minha pasta de skills do Claude Code."
3. Feche essa sessão e abra outra.
4. Digite `/fabrica-de-clones`.

**Se preferir fazer à mão:**
1. Descompacte o ZIP.
2. Copie a pasta `fabrica-de-clones` para a sua pasta de skills:
   - no Windows: `C:\Users\<seu usuário>\.claude\skills\`;
   - no Mac: `~/.claude/skills/`.

   A pasta `.claude` fica escondida. No Windows, ative "Mostrar itens ocultos" no Explorador de Arquivos. No Mac, aperte Cmd + Shift + ponto no Finder.
3. Abra uma sessão nova e digite `/fabrica-de-clones`.

## No Claude pelo app ou pelo navegador (chat)
É preciso estar num plano Pro ou acima.
1. Ligue a execução de código: Configurações → Recursos (Capabilities) → "Execução de código e criação de arquivos".
2. Abra **Personalizar → Skills**, clique em **+**, depois em **Criar skill** e em **Enviar uma skill**. Se a barra lateral mostrar **Plugins** em vez de Personalizar, clique em **Adicionar** e depois em **Enviar plugin**.
3. Envie o `fabrica-de-clones.zip` sem descompactar.
4. Numa conversa nova, peça: "Use a fábrica de clones para montar um clone de …".

Aqui o clone sai num ZIP para você baixar. A conferência fica parcial, porque o chat não tem terminal.

## No ChatGPT
**Planos Business, Enterprise, Edu e Healthcare:**
1. Na barra lateral, abra **Plugins** e depois a aba **Skills**.
2. Clique em **Adicionar** e depois em **Enviar do computador**.
3. Envie o `fabrica-de-clones.zip`. O ChatGPT verifica o arquivo antes de liberar a skill.

As skills não sincronizam entre o computador e o celular: instale em cada um.

**Planos Plus e Free:** o ChatGPT ainda não abre o envio de skills. Use o **Codex**, que vem nos planos do ChatGPT, do jeito que está abaixo.

## No Codex
1. Descompacte o ZIP.
2. Copie a pasta `fabrica-de-clones` para `~/.codex/skills/`. No Windows, é `C:\Users\<seu usuário>\.codex\skills\`.
3. Reinicie o Codex.

## Se não aparecer
- Confira que dentro de `skills` ficou a pasta `fabrica-de-clones`, com o `SKILL.md` dentro dela, e não o `SKILL.md` solto.
- Feche e abra o aplicativo, ou comece uma sessão nova.
