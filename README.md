# Claude Wrapped em português 🇧🇷

O seu ano com o Claude no estilo Spotify Wrapped: telas com música, um quiz, a sua personalidade Claude e um card no final para postar.

Roda no seu computador, a partir do histórico que já está nele. Nada é enviado para lugar nenhum.

| | | |
|:---:|:---:|:---:|
| <img src="docs/cover.jpg" width="220" alt="Capa"> | <img src="docs/hours.jpg" width="220" alt="Horas com o Claude"> | <img src="docs/days.jpg" width="220" alt="Dias ativos"> |
| <img src="docs/model.jpg" width="220" alt="Modelo favorito"> | <img src="docs/persona.jpg" width="220" alt="Personalidade Claude"> | <img src="docs/summary.jpg" width="220" alt="Card final"> |

*O meu, de 2026.*

## 1. Instale

Você precisa do [Claude Code](https://claude.com/claude-code) e do [Node](https://nodejs.org) (versão 18 ou mais nova). Abra o Claude Code e cole:

```
Install the skill from https://github.com/anajuliabonfim/claude-wrapped into my ~/.claude/skills/claude-wrapped folder
```

Depois, abra uma conversa nova para a skill aparecer.

## 2. Gere o seu

```
/claude-wrapped em português, meu nome é Ana, feminino
```

Troque pelo seu nome. O "feminino" ou "masculino" serve para a personalidade sair certa: "A Ferramenteira" ou "O Ferramenteiro".

A página abre no navegador. Ligue o som e toque para avançar. No final, escolha uma cor e clique em **Salvar imagem**.

## Usa mais o app do Claude?

O Claude Code só enxerga o que você fez nele. Para incluir as conversas do claude.ai:

1. No claude.ai, vá em **Configurações > Privacidade > Exportar dados**.
2. Chega um e-mail com vários arquivos. Baixe só o **`conversations-000.zip`**. O link expira em 24 horas.
3. Rode: `/claude-wrapped em português, use my export at ~/Downloads/conversations-000.zip`

## Onde eu travei (pra você não travar)

- **O arquivo da exportação era só uma lista de links.** O `manifest-....json` não tem as conversas. É dele que você tira o link do `conversations-000.zip`.
- **Baixei tudo num zip só.** Veio um zip com vários zips dentro, e a skill não lê isso. Use o `conversations-000.zip` direto.
- **A página abria como código.** Ela tinha aberto no VS Code. Clique com o botão direito no `.html` e escolha **Abrir com > Chrome**.
- **Meu histórico começava em outubro.** O Claude Code apaga sessões depois de 30 dias. Para o ano que vem, peça a ele: *"coloque cleanupPeriodDays 400 nas minhas configurações"*.
- **Meus números estavam errados.** A versão original só entendia inglês e jogava 40% do meu uso em "Everything else". Foi por isso que fiz esta versão: agora prompts em português contam.

## O que dá para postar

- **Pode:** o card final, horas, modelo, personalidade, calendário.
- **Cuidado:** o primeiro prompt, os projetos e os recibos mostram coisas suas.

---

Criado por **[Nate Herk](https://github.com/nateherkai/claude-wrapped)**, apresentado pela AI Automation Society.
Versão em português por **[Ana Júlia Bonfim](https://github.com/anajuliabonfim)**.
