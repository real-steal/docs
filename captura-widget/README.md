# Captura do chat web real dos clientes AgentShop

Como conversar com o bot do chat web de clientes reais da AgentShop, capturar a conversa em tempo real e alimentar o simulador (tema 6).

## Resumo

- O chat web dos clientes é o **widget do AgentShop**, carregado de `https://web.agentshop.com.br/widget.js`.
- A comunicação é um **WebSocket (ActionCable)**, então dá para receber cada evento em tempo real.
- Clientes confirmados com o widget (2026-12-12): **Chilli Beans** (`loja.chillibeans.com.br`, `www.chillibeans.com.br`) e **Larroudé** (`www.larroude.com`).
- Os demais clientes testados (Época, Maria Filó, VAIO, Positivo, Heineken, Mars, Mais Mu, Saint Germain, Cacau Show, Natura e outros) **não carregam o widget**. Eles atendem por WhatsApp.
- O chat do próprio `agentshop.com.br` só aparece em viewport mobile e usa outro canal: `POST /api/lp-chat` com resposta em SSE.

## Como identificar o widget numa loja

Abra a loja com Playwright e procure requisições para `web.agentshop.com.br` ou `erp.agentshop.com.br`:

```js
page.on('request', r => /(web|erp)\.agentshop\.com\.br/.test(r.url()) && console.log(r.url()));
```

Na Chilli Beans aparecem `widget.js`, `GET /api/widget/v2/config/<widget_id>` e `agentshop-chat.js`. O `widget_id` identifica o cliente:

| Cliente | widget_id |
|---|---|
| Chilli Beans | `6d61061f-235e-4587-8974-82da4b2b4b0a` |
| Larroudé | `c05fb18f-5b02-4c57-892a-9e63e70777f7` |

## Protocolo

WebSocket: `wss://erp.agentshop.com.br/widget/cable?widget_id=<widget_id>`

- Frame de entrada `welcome`, depois `confirm_subscription` do canal `WidgetChatChannel` (protocolo `v2`, `visitor_id` gerado pelo navegador).
- `message.type = "init"`: config do widget, `session.token` e histórico (`messages`).
- `message.type = "turn"`: mensagem completa do bot, em `blocks` (`text`, e blocos de produto/cards).
- `message.type = "stream"`: texto parcial do bot enquanto gera.
- `message.type = "turn"` com `streamed: true` e `blocks: []`: fim da resposta (sinal para o simulador mandar a próxima fala).
- Eventos de telemetria (`widget_loaded`, `chat_opened`, `session_created`) vão por `POST /api/widget/events`.
- O frame que o navegador envia com a mensagem do cliente sai pelo mesmo WebSocket. O runner grava `framesent` no JSONL (`dir: "out"`). **Ainda não mapeado como cliente próprio**: para o simulador IA × IA falta reproduzir esse frame sem o navegador.

## Como rodar o runner

Pré-requisitos: Node 20+ e `playwright-core` com Chromium instalado.

```bash
mkdir qa-bots && cd qa-bots
npm init -y && npm i playwright-core
npx playwright-core install chromium
cp <este-repo>/captura-widget/chilli.mjs .
node chilli.mjs indeciso     # ou: agressivo | brechas
```

O runner abre a loja, aceita cookies, abre o chat e digita cada fala da persona. As respostas vêm do WebSocket, não da tela. Saídas em `conversas/`:

- `chilli-<persona>.jsonl`: um evento por linha, na hora em que chega (`t`, `dir` = `in`/`out`, `data`). Serve para tail/SSE no front.
- `chilli-<persona>.json`: resumo por turno (`sent`, `reply`, `otherBlocks`, `latencyS`, `mute`).

Para outro cliente, troque a URL no script e ajuste as falas.

## Armadilhas

1. **Shadow DOM fechado.** O input do chat não é acessível por seletor. O runner clica por coordenada (`mouse.click(1060, 669)` com viewport 1280x800) e digita pelo teclado. Se mudar o viewport ou o layout do widget, ajuste a coordenada.
2. **Banner de cookies** cobre o launcher: o runner clica em "Aceitar e continuar" antes.
3. **Launcher** fica no canto inferior direito (`mouse.click(1230, 750)`).
4. **Sessão nova por execução**: cada contexto do Playwright gera outro `visitor_id`, então o histórico não vaza entre personas.
5. Conversa em **produção** com loja real: não finalizar pedido, e avisar o cliente antes de testes adversariais em volume.
6. **WhatsApp** (outros clientes) exige WhatsApp Web logado por QR; o menu da Maria Filó, por exemplo, bloqueia texto livre até escolher uma opção na lista.

## Próximo passo para integrar no front

1. Mapear o frame de envio (`dir: "out"` nos JSONL) e reproduzir com um cliente WebSocket próprio (sem Playwright).
2. Expor `stream`/`turn` ao front por SSE do backend, no mesmo formato dos eventos do simulador.
3. Mapear os blocos de produto (`otherBlocks`) para cards no chat.
