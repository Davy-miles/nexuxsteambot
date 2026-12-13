# NEXUX — radar gamer

Assistente em português para consultar a Steam Brasil e organizar ofertas e novidades no WhatsApp. O projeto inclui um painel para Linux, API HTTP e conector para a WhatsApp Business Cloud API oficial.

## Linux

Baixe o AppImage na [última versão](https://github.com/Davy-miles/nexuxsteambot/releases/latest):

```bash
chmod +x NEXUX-x86_64.AppImage
./NEXUX-x86_64.AppImage
```

O AppImage inclui o runtime Python. É necessário internet para consultar as fontes de jogos.

## Recursos Steam

- Promoções, ofertas temporárias grátis, lançamentos e jogos em breve da vitrine Steam Brasil.
- Pesquisa por nome no catálogo Steam e em lojas participantes.
- Notícias públicas de jogos por AppID.
- Preços da Steam Brasil em BRL; ofertas externas exibem a moeda informada pela fonte.
- Sincronização periódica do catálogo completo com uma chave Steam Web API.

As vitrines são seleções da Steam; não representam todos os jogos, preços ou lançamentos. A sincronização não é push em tempo real.

## WhatsApp

Os comandos do bot são:

- `/ajuda` ou `/menu` — menu visual clicável em conversa privada.
- `/precos`, `/gratis`, `/lancamentos`, `/em-breve`.
- `/buscar Hades` — pesquisa Steam e ofertas externas.
- `/noticias 440` — notícias por AppID.
- `/status` — estado do bot.

Cada categoria tem uma arte PNG e uma resposta organizada. Nos grupos, use comandos por texto; o envio a grupos depende da elegibilidade e dos recursos liberados pela Meta.

### Configuração

O NEXUX usa a WhatsApp Business Cloud API, não pareamento não oficial por QR. Para ativar o webhook, você precisa configurar uma aplicação WhatsApp na Meta, credenciais de acesso e uma URL HTTPS pública apontando para `/webhook`.

1. Copie `.env.example` para `.env` e restrinja a leitura: `chmod 600 .env`.
2. Preencha `STEAM_API_KEY`, `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_APP_SECRET` e `WHATSAPP_VERIFY_TOKEN` localmente. Não envie chaves por chat e não faça commit do arquivo `.env`.
3. Configure o callback Meta em `https://seu-dominio/webhook`, com o mesmo verify token, e assine o campo `messages`.
4. Use `WHATSAPP_IMAGE_BASE_URL` para apontar às imagens públicas HTTPS. O exemplo do arquivo usa os PNGs da release mais recente.

As instruções detalhadas estão em [README.md no pacote-fonte](https://github.com/Davy-miles/nexuxsteambot/releases/latest).

### Seu número pessoal

A Meta informa que usar um número já cadastrado no WhatsApp pessoal diretamente na Cloud API exige apagar a conta existente, o que pode remover o histórico e tirar o número do aplicativo. Coexistência oficial se aplica a contas do WhatsApp Business App integradas por um Solution Partner ou Tech Provider elegível. Para testar, prefira o número de teste da Meta ou um número separado. Consulte a [migração oficial](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/migrate-existing-whatsapp-number-to-a-business-account) antes de alterar qualquer número.

## Desenvolver

```bash
python3 -m venv .venv
source .venv/bin/activate
cp .env.example .env
python main.py ajuda
python -m unittest discover -s tests -v
```

Para executar em servidor Linux sem navegador:

```bash
./NEXUX-x86_64.AppImage --server --host 127.0.0.1 --port 8765
```

Coloque o servidor atrás de proxy HTTPS; não exponha a porta HTTP diretamente. Consulte o arquivo-fonte README para configuração detalhada.
