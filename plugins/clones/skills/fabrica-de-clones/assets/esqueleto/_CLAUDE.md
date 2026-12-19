@AGENTS.md
@SOUL.md

## Só no Claude Code
- Os comandos e as habilidades são skills: os comandos aparecem quando eu digito `/`, e a habilidade de cada papel já vem carregada no subagente do papel e não aparece no menu.
- Cada papel tem um subagente em `.claude/agents/`, com o mesmo nome da pasta do papel. Use o subagente do papel para os trabalhos daquele papel.
- O `.claude/settings.json` já tira o terminal e a internet desta pasta.

## Os agentes só existem se a conversa nascer nesta pasta
- O Claude Code carrega `.claude/agents/` e `.claude/skills/` da pasta onde a conversa começa (e das pastas acima dela), nunca das de dentro.
- No começo da conversa, confira se o `conferente` está na sua lista de agentes e se `/comecar` aparece entre os comandos. Se não estiverem, a conversa começou fora desta pasta: pare e diga à pessoa, em português simples, para abrir uma conversa nova escolhendo esta pasta (diga o caminho completo dela) e digitar `/comecar` lá. Não continue o trabalho sem os agentes.
