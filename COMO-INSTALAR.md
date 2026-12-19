# Como instalar a Fábrica de Clones

A Fábrica de Clones chega pelo **marketplace Negócios Agênticos**. Um marketplace é uma prateleira de plugins que o Claude Code lê direto do GitHub. Você adiciona a prateleira uma vez e instala o plugin **clones**, que traz a Fábrica. Daí em diante, quando a Fábrica melhorar, você recebe a versão nova pela própria prateleira.

Endereço do marketplace: `carlo684/negocios-agenticos`

## No Claude Code (o recomendado)
### Jeito 1: pedir ao Claude
1. Abra o app do Claude, na aba **Code**, e comece uma sessão nova.
2. Cole este pedido:

   > Instale para mim o plugin "clones" do marketplace carlo684/negocios-agenticos (rode `claude plugin marketplace add carlo684/negocios-agenticos` e depois `claude plugin install clones@negocios-agenticos`).

3. Aprove quando o Claude pedir permissão para rodar os comandos.
4. Abra uma sessão nova e digite `/clones:fabrica-de-clones`. Você também pode só pedir: "quero montar um clone".

### Jeito 2: pela tela do app
1. Na aba Code, clique no **+** ao lado da caixa de mensagem e vá em **Plugins**.
2. Escolha **Adicionar marketplace** e cole `carlo684/negocios-agenticos`.
3. Clique em **Sincronizar**, ache o plugin **clones** e clique em **Adicionar**.

Os nomes dos botões mudam um pouco entre versões do app. Se não achar algum, use o jeito 1.

### Jeito 3: no terminal
```
claude plugin marketplace add carlo684/negocios-agenticos
claude plugin install clones@negocios-agenticos
```

### Receber as melhorias sozinho
No Claude Code, digite `/plugin`, abra a aba **Marketplaces**, escolha **negocios-agenticos** e ligue a atualização automática. Ela não vem ligada em marketplaces que não são da Anthropic. Sem isso, atualize quando quiser com `claude plugin update clones@negocios-agenticos`.

## No Claude pelo app ou pelo navegador (chat), no ChatGPT e no Codex
Esses três não leem marketplace, então instalam a skill por arquivo. Baixe o `fabrica-de-clones.zip` na página de versões do repositório (Releases).
- **Claude (chat), plano Pro ou acima:**
  1. Ligue Configurações → Recursos → "Execução de código e criação de arquivos".
  2. Abra Personalizar → Skills → **+** → Criar skill → Enviar uma skill, e envie o ZIP.
- **ChatGPT (Business, Enterprise, Edu e Healthcare):** abra Plugins → Skills → Adicionar → Enviar do computador, e envie o ZIP.
- **Codex:** descompacte o ZIP e copie a pasta `fabrica-de-clones` para `~/.codex/skills/`.

Fora do Claude Code, a conferência do clone fica parcial. Para compartilhar um clone na Comunidade, a conferência precisa ser completa, no Claude Code.
