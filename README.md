# Claude Wrapped em português 🇧🇷

Manual em português para fazer o seu **Claude Wrapped**: uma retrospectiva do seu ano com o Claude no estilo Spotify Wrapped, com até 23 telas, música, quiz, a sua "personalidade Claude" e um card final para postar.

Tudo roda no seu computador. Nada é enviado para a internet.

> Este repositório é só um guia traduzido e adaptado. A skill não é minha: ela foi criada por **Nate Herk**. Veja os [créditos](#créditos) no final.

## Antes de começar

Você precisa de:

- **Claude Code** instalado. É ele que roda a skill, mesmo que você use mais o app do Claude.
- **Node 18 ou mais novo.** Para conferir, rode `node --version` no terminal. Se não tiver, baixe a versão LTS em [nodejs.org](https://nodejs.org).

## 1. Instalar a skill

O jeito mais fácil é pedir para o próprio Claude. Abra o Claude Code e cole:

```
Install the skill from https://github.com/nateherkai/claude-wrapped into my ~/.claude/skills/claude-wrapped folder
```

Ou instale na mão pelo terminal:

**Mac ou Linux**

```bash
git clone https://github.com/nateherkai/claude-wrapped ~/.claude/skills/claude-wrapped
```

**Windows (PowerShell)**

```powershell
git clone https://github.com/nateherkai/claude-wrapped "$env:USERPROFILE\.claude\skills\claude-wrapped"
```

Depois de instalar, abra uma **conversa nova** no Claude Code para a skill aparecer.

## 2. Gerar o seu Wrapped

Numa conversa nova do Claude Code, digite:

```
/claude-wrapped
```

O Claude lê o seu histórico, monta a página e abre no navegador.

Opções úteis:

- **Seu nome no card:** `/claude-wrapped --name Ana`. Sem isso, ele usa o nome do seu Git, que às vezes sai estranho.
- **Outro ano:** `--year 2025`, se o seu histórico for tão longe.

## 3. Incluir as conversas do app do Claude (opcional)

O Claude Code só enxerga o que você fez nele. Para somar as suas conversas do claude.ai ou do Claude Desktop:

1. No claude.ai ou no Claude Desktop, vá em **Configurações > Privacidade > Exportar dados**. Não funciona pelo app do celular.
2. A Anthropic manda um e-mail com o link. Baixe logo, porque ele expira em 24 horas.
3. Rode a skill dizendo onde está o arquivo:

```
/claude-wrapped use my export at ~/Downloads/conversations-000.zip
```

> **⚠️ Pegadinha:** a exportação pode chegar como um arquivo `manifest-....json` com vários links dentro. Esse arquivo não serve sozinho. Abra-o, procure o item `conversations` e baixe o **`conversations-000.zip`**. É esse zip que você passa para a skill. Os outros (voz, memórias, frames) não são necessários.
>
> Se você baixou tudo num zip só, com vários zips dentro, a skill não consegue ler. Extraia o `conversations-000.zip` de dentro dele e use esse.

## 4. Assistir e salvar o card

A página fica salva em `~/claude-wrapped/claude-wrapped-2026.html`.

- **Abra no navegador, não no editor de código.** No Windows: botão direito no arquivo > **Abrir com > Google Chrome**. Ou, no Chrome, aperte `Ctrl+O` e escolha o arquivo.
- **Ligue o som** e toque para avançar. Lado direito avança, lado esquerdo volta, segurar pausa.
- **No final**, escolha a cor do card e clique em **Save image**. Ele salva um PNG de 1080x1920, no formato de Stories.

## 5. O que dá para postar sem se expor

O card final foi feito para ser postado: não mostra seus prompts, nomes de projetos nem títulos de conversas. Algumas telas da história mostram, então olhe antes de tirar print.

| Tela | Pode postar? | Por quê |
| --- | --- | --- |
| Card final | ✅ Sim | Feito para isso |
| Horas com o Claude | ✅ Sim | Só um número |
| Modelo favorito | ✅ Sim | Só o nome do modelo |
| Personalidade Claude | ✅ Sim | Só o tipo e as letras |
| Calendário de dias ativos | ✅ Sim | Só quadradinhos coloridos |
| Top % de usuários | ✅ Sim | Estimativa, sem dados pessoais |
| Primeiro prompt do ano | ⚠️ Cuidado | Mostra o texto exato do que você pediu |
| Projetos | ⚠️ Cuidado | Mostra nomes de pastas, que podem ser de clientes |
| App do Claude | ⚠️ Cuidado | Mostra o título da sua conversa mais longa |
| Recibos | ⚠️ Cuidado | "Por favor", palavrões, CAPS LOCK... pense em quem vai ver |

## 6. Dica para o ano que vem

Por padrão, o Claude Code apaga sessões com mais de 30 dias. Por isso o seu Wrapped pode começar só no mês passado.

Para guardar o ano inteiro, adicione isto ao arquivo `~/.claude/settings.json`:

```json
"cleanupPeriodDays": 400
```

Ou peça ao Claude Code: *"adicione cleanupPeriodDays 400 nas minhas configurações"*. O que já foi apagado não volta. As conversas do app do Claude não são afetadas, porque ficam salvas na sua conta.

## Problemas comuns

| Problema | Solução |
| --- | --- |
| `/claude-wrapped` não aparece | Abra uma conversa nova no Claude Code depois de instalar |
| "No history" / sem histórico | Você quase não usou o Claude Code neste computador. Use a exportação do app (passo 3) |
| A página abre como código | Abra o `.html` no Chrome, não no editor (passo 4) |
| Zero conversas do app | Confira se passou o `conversations-000.zip`, e não o `manifest` nem o zip com vários zips dentro |
| Node não encontrado | Instale o Node LTS em [nodejs.org](https://nodejs.org) e abra o terminal de novo |
| Nome errado no card | Rode de novo com `--name SeuNome` |

## Créditos

- **Skill original:** [Claude Wrapped](https://github.com/nateherkai/claude-wrapped), criada por **Nate Herk** e apresentada pela **AI Automation Society**. Todo o código, o design e a ideia são dele. Licença MIT.
- **Tradução e adaptação para português:** [Ana Júlia Bonfim](https://github.com/anajuliabonfim).

Projeto de fã, sem ligação oficial com a Anthropic ou o Spotify.
