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

Quer postar uma tela específica? Toque no botão de download no topo, ao lado de pausar. Ele salva a tela que você está vendo em 1080×1920, como um print, pronta para o story. No celular abre o menu de compartilhar.

## Usa mais o app do Claude?

O Claude Code só enxerga o que você fez nele. Para incluir as conversas do claude.ai:

1. No claude.ai, vá em **Configurações > Privacidade > Exportar dados**.
2. Chega um e-mail com vários arquivos. Baixe só o **`conversations-000.zip`**. O link expira em 24 horas.
3. Rode: `/claude-wrapped em português, use my export at ~/Downloads/conversations-000.zip`

## O que eu mudei na versão original

- **Tradução completa:** todas as telas, as 12 personalidades, datas, números e o card final. Também escolhe feminino ou masculino.
- **Prompts em português contam:** gêneros e recibos só entendiam inglês. No meu histórico, "Everything else" caiu de 40% para 5%.
- **Funciona no celular:** o slide agora é um quadro fixo de story (9:16) que se ajusta à tela. Antes, textos transbordavam no iPhone, e uma versão intermediária minha nem abria nele.
- **Baixar cada tela:** o botão de download no topo de cada slide, como no Spotify Wrapped.

Mandei tudo para o Nate num [pull request](https://github.com/nateherkai/claude-wrapped/pull/2).

## Onde eu travei (pra você não travar)

- **O arquivo da exportação era só uma lista de links.** O `manifest-....json` não tem as conversas. É dele que você tira o link do `conversations-000.zip`.
- **Baixei tudo num zip só.** Veio um zip com vários zips dentro, e a skill não lê isso. Use o `conversations-000.zip` direto.
- **Em vez das telas, apareceu um monte de código.** O Wrapped é um arquivo `claude-wrapped-2026.html`, salvo na pasta `claude-wrapped` dentro da sua pasta de usuário (no Windows, `C:\Users\seu-nome\claude-wrapped`). No fim, a skill abre esse arquivo no programa que o seu computador usa para `.html`. No meu era o VS Code, um editor de código, que mostra o arquivo por dentro em vez de mostrar as telas. Para ver as telas, abra a pasta, clique com o botão direito no arquivo, escolha **Abrir com** e depois **Google Chrome** (ou outro navegador). Também dá para arrastar o arquivo para uma janela do Chrome.
- **Meu histórico começava em outubro.** Veja a seção abaixo.

## Para o Wrapped do ano que vem pegar o ano inteiro

Por padrão, o Claude Code apaga as conversas com mais de 30 dias. Por isso o meu Wrapped de 2026 só pegou de outubro para cá: o resto do ano já tinha sido apagado.

Dá para mandar ele guardar por mais tempo. Abra o Claude Code e peça:

```
coloque "cleanupPeriodDays": 400 no meu ~/.claude/settings.json
```

São 400 dias, um pouco mais de um ano, para o próximo Wrapped pegar de janeiro a dezembro com folga. Só vale daqui para a frente: o que já foi apagado não volta. Faça agora, e no fim do ano que vem a sua retrospectiva sai completa.

## O que dá para postar

- **Pode:** o card final, horas, modelo, personalidade, calendário.
- **Cuidado:** o primeiro prompt, os projetos e os recibos mostram coisas suas.

---

Criado por **[Nate Herk](https://github.com/nateherkai/claude-wrapped)**, apresentado pela AI Automation Society.
Versão em português por **[Ana Júlia Bonfim](https://github.com/anajuliabonfim)**.

Thank you, Nate, for creating Claude Wrapped. I had a lot of fun making the Portuguese version! 💛
