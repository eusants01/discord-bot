![Bot da Família Royal: atendimento e gestão no Discord](assets/royal-readme-banner.png)

# Bot da Família Royal

Bot oficial da **Família Royal**, feito em Python para organizar o atendimento, a moderação e as interações da comunidade no Discord. A equipe acompanha cada ticket da abertura até a avaliação, e os membros podem votar, entrar em sorteios e escolher quais avisos querem receber.

**Python · discord.py · PostgreSQL**

## Funcionalidades

| Módulo | O que você pode fazer |
| --- | --- |
| [Tickets](cogs/tickets.py) | Abrir chamados por categoria, encaminhar para a equipe e consultar o histórico. Ao fechar, a equipe pode gerar a transcrição, e o membro pode avaliar o atendimento. As avaliações alimentam o ranking dos atendentes. |
| [Sorteios](cogs/sorteios.py) | Participar por botão e consultar as próprias entradas. A equipe pode ver participantes e estatísticas, encerrar antes do prazo ou sortear novos ganhadores. |
| [Enquetes](cogs/enquetes.py) | Votar por botões em enquetes com duração definida. Quem tem permissão também pode encerrar a votação antes do prazo. |
| [Notificações](cogs/notificacoes.py) | Escolher quais avisos receber pelo painel de cargos de notificação. |
| [Moderação](cogs/moderacao.py) | Aplicar e consultar advertências, remover registros e gerenciar banimentos. |

## Prévia dos painéis

As imagens abaixo ilustram os fluxos do bot. Os dados são fictícios e não incluem mensagens ou informações de membros.

### Atendimento

![Prévia ilustrativa do painel de tickets, com as categorias Dúvidas, Denúncias, Patrocínios e Outros](assets/royal-preview-tickets.svg)

### Sorteios

![Prévia ilustrativa do painel de sorteios, com botões de participação, consulta de entradas e administração](assets/royal-preview-sorteios.svg)

## Comandos de referência

| Ação | Comando |
| --- | --- |
| Publicar o painel de tickets | `/ticket` |
| Criar ou consultar sorteios | `/sorteio`, `/sorteios-ativos` |
| Criar ou encerrar uma enquete | `/enquete`, `/enquete-encerrar` |
| Publicar o painel de notificações | `!painel_notificacoes` ou `/painel_notificacoes` |
| Aplicar ou consultar advertências | `/warn`, `/warnings` |

O prefixo configurado é `!`. Esta versão também registra comandos slash; a disponibilidade de cada comando depende das permissões no servidor.

## Executar em outro servidor

Tenha Python, um banco PostgreSQL e um aplicativo de bot no Discord.

1. Clone o repositório e instale as dependências:

   ```bash
   git clone https://github.com/eusants01/discord-bot.git
   cd discord-bot
   python -m venv .venv
   # Ative o ambiente virtual antes de instalar:
   python -m pip install -r requirements.txt
   ```

2. Crie um arquivo `.env` local com estas variáveis:

   ```dotenv
   DISCORD_TOKEN=seu_token_do_bot
   DATABASE_URL=postgresql://usuario:senha@host:5432/banco
   ```

   Não envie o `.env` nem credenciais para o GitHub.

3. Ajuste os IDs de servidor, canais e cargos em [`main.py`](main.py) e nos [módulos](cogs/) que você pretende usar. No Portal de Desenvolvedores do Discord, habilite **Server Members Intent** e **Message Content Intent**, que o código solicita. Dê ao bot apenas as permissões necessárias para os módulos que você ativar.

4. Inicie o bot:

   ```bash
   python main.py
   ```

## Desenvolvimento

Desenvolvido por **Daniel (Sants)**, estudante de Engenharia de Software. [GitHub](https://github.com/eusants01) · [LinkedIn](https://linkedin.com/in/daniel-candido-a74822264)
