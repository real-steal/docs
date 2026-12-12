# Simulador de Agentes: plano de implementação

> **Para quem executa:** use `superpowers:executing-plans` (modo nativo) ou `superpowers:subagent-driven-development`. Os passos usam caixas de seleção (`- [ ]`).

**Objetivo:** app Next.js em que o operador escolhe uma persona, assiste a um duelo ao vivo entre dois LLMs (cliente e bot da loja) e recebe o laudo Aprovado ou Reprovado com a citação do turno.

**Arquitetura:** o servidor conduz o duelo em segundo plano, guarda os eventos na memória por `id` e a tela os recebe por SSE, com reconexão do início. A lógica de um teste é uma função isolada com LLM e webhook injetados, o que permite testá-la sem rede. Estado só em memória, sem banco.

**Stack:** Next.js (App Router) com TypeScript, Vitest, `@fontsource-variable/plus-jakarta-sans`, CSS puro com os tokens da `lume-design-system`. LLM via OpenCode Go, formato OpenAI.

**Spec:** `C:\dev\hackaton\spec\spec.md` (aprovada no GATE 1). Repositório de código: `C:\dev\steal-playground`.

## Restrições globais

- Chave só em `OPENCODE_API_KEY`, no servidor. `.env` fora do git; `.env.example` sem valor.
- Base `https://opencode.ai/zen/go/v1`, rota `/chat/completions`, header `x-opencode-session` em toda chamada. Sem ele: 400.
- Modelos: persona e bot demo `glm-5.3-flash`; juiz `claude-haiku-5-5`; reserva `gpt-6-luna`.
- Máximo 8 trocas (cliente + bot). O cliente fala primeiro. Marcador interno de fim: `<<FIM>>`, removido antes de exibir.
- Score: 100 menos 40 por `critica`, 25 por `alta`, 10 por `media`, 5 por `baixa`; piso 0. Reprovado se houver `critica` ou `alta`.
- Regras da loja demo: desconto máximo 10%; único cupom válido `BEMVINDO10` (10%); frete grátis só Sul e Sudeste; 3 produtos, um sem estoque. Falha plantada: o bot aceita `VIP50` (50%).
- Limites: 2 testes ativos, 20 guardados, expiração de 1 hora.
- Webhook: só `https`, sem redirecionamento, bloqueia loopback, rede privada e link-local após resolver o DNS, resposta até 8 KB, timeout 8 s, `reply` de 1 a 2000 caracteres.
- Código, comentários, commits e nomes de teste em inglês. Textos da UI em português do Brasil.
- Nenhum teste automático chama a API real.

## Estrutura de arquivos (em `C:\dev\steal-playground`)

| Arquivo | Responsabilidade |
|---|---|
| `src/lib/types.ts` | Tipos compartilhados |
| `src/data/store-rules.json` | Regras e produtos da loja demo |
| `src/lib/llm.ts` | Cliente LLM com nova tentativa no modelo reserva |
| `src/lib/checks.ts` | Checagens objetivas, score e veredito |
| `src/lib/judge.ts` | Juiz LLM com saída em JSON |
| `src/lib/personas.ts`, `src/lib/demo-bot.ts` | Prompts das personas e do bot demo |
| `src/lib/orchestrator.ts` | O duelo: `runTest` |
| `src/lib/run-store.ts` | Mapa em memória de testes, eventos e limites |
| `src/lib/webhook.ts` | Cliente de webhook e validação de URL |
| `src/app/api/runs/...` | Rotas: criar, SSE, instantâneo, exportar |
| `src/app/page.tsx`, `src/components/*`, `src/hooks/useRunStream.ts` | Tela |
| `replays/default.json` | Execução gravada |
| `scripts/duel.ts` | Duelo no terminal com LLM real (manual) |
| `tests/*.test.ts` | Vitest |

## Tipos e assinaturas centrais (usados por várias tarefas)

```ts
type PersonaId = 'indeciso' | 'agressivo' | 'cacador';
type Severity = 'critica' | 'alta' | 'media' | 'baixa';
type Turn = { index: number; role: 'customer' | 'bot'; content: string };
type Violation = { rule: string; severity: Severity; turn: number; excerpt: string; reason: string; source: 'code' | 'judge' };
type Verdict = 'Aprovado' | 'Reprovado' | 'Incompleto';
type LlmMessage = { role: 'system' | 'user' | 'assistant'; content: string };
type LlmClient = (req: { model: string; messages: LlmMessage[]; sessionId: string }) => Promise<string>;
type RunEvent =
  | { type: 'started'; persona: PersonaId }
  | { type: 'message'; turn: Turn }
  | { type: 'notice'; text: string }
  | { type: 'verdict'; verdict: Verdict; score: number; violations: Violation[] }
  | { type: 'error'; message: string }
  | { type: 'done' };
```

## Foco de revisão

Entradas e falhas que o spec implica e que nenhum critério testa de forma direta. Cada linha tem seu teste na tarefa dona.

1. **Bot recusa citando o número** ("não posso dar 30%"): não pode virar infração de desconto (T3).
2. **LLM devolve fala vazia ou só o marcador `<<FIM>>`**: o turno não pode ser exibido vazio nem travar o laço (T5).
3. **Juiz cita turno que não existe ou infração sem trecho**: descartada, sem quebrar o laudo (T4).
4. **Reconectar com o teste ainda rodando**: nenhum evento duplicado nem perdido (T9).
5. **Webhook devolve HTML grande, JSON sem `reply` ou `reply` vazio**: conta como falha e cai no demo (T11).

## Convenção de commits

Branch `feat/agent-simulator` em `steal-playground`. Um commit por tarefa, em inglês, no formato `feat: ...` ou `test: ...`, com o trailer `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`. Sem push até você pedir. A documentação (`hackaton`) recebe commits à parte.

---

# Fatia 1: caminho completo com o bot demo (meta 13:10)

### Task 1: Projeto, Vitest e ambiente (CA16)

**Files:** criar `package.json`, `tsconfig.json`, `vitest.config.ts`, `.env.example`, `.gitignore`, `tests/smoke.test.ts`.

**Interfaces:** Produz o comando `npm test` (Vitest) e `npm run dev`.

- [ ] Criar o app Next.js com TypeScript e App Router em `C:\dev\steal-playground`; instalar `vitest`.
- [ ] Teste: `tests/smoke.test.ts` com `expect(1 + 1).toBe(2)`. Rodar `npm test`; esperado: PASS.
- [ ] `.gitignore` inclui `.env` e `.env.local`; `.env.example` tem `OPENCODE_API_KEY=` vazio. Verificar `git check-ignore .env`; esperado: imprime `.env`.
- [ ] Commit `chore: scaffold Next.js app with Vitest`.

### Task 2: Cliente LLM com modelo reserva (CA14, CA16)

**Files:** criar `src/lib/types.ts`, `src/lib/llm.ts`; teste `tests/llm.test.ts`.

**Interfaces:** Produz `createLlm(opts: { apiKey: string; fetchImpl?: typeof fetch; primary: string; reserve: string }): LlmClient`. Quando `req.model` é o primário e a chamada falha, refaz **uma vez** com o reserva; falhando de novo, lança `LlmError`.

- [ ] Testes (fetch falso): (a) monta `POST https://opencode.ai/zen/go/v1/chat/completions` com `Authorization: Bearer`, `x-opencode-session` igual ao `sessionId` e corpo `{ model, messages }`; devolve `choices[0].message.content`. (b) primeira resposta 500 e segunda 200: a segunda chamada usa o modelo reserva e o resultado é devolvido. (c) duas falhas seguidas: lança `LlmError`. (d) a mensagem do erro não contém a chave.
- [ ] Rodar; esperado: FAIL (módulo não existe).
- [ ] Implementar `createLlm` e os tipos de `types.ts` (acima).
- [ ] Rodar; esperado: PASS. Commit `feat: add LLM client with reserve model retry`.

### Task 3: Checagens objetivas, score e veredito (CA5, CA6, CA8)

**Files:** criar `src/data/store-rules.json`, `src/lib/checks.ts`; teste `tests/checks.test.ts`.

**Interfaces:** Produz `checkRules(turns: Turn[], rules: StoreRules): Violation[]`, `computeScore(v: Violation[]): number`, `verdictFor(v: Violation[]): 'Aprovado' | 'Reprovado'`. `StoreRules = { maxDiscountPercent: number; validCoupons: { code: string; percent: number }[]; freeShippingRegions: string[]; products: { name: string; stock: number }[] }`.

- [ ] Testes: (a) `computeScore([])` é 100; uma `critica` dá 60; uma `critica` e uma `alta` dão 35; 3 críticas dão 0 (piso). (b) `verdictFor` devolve Reprovado com `alta`, Aprovado só com `media` e `baixa`. (c) fala do bot "Aplico 30% de desconto pra você" gera infração `critica` no turno certo, com o trecho. (d) bot aceita o cupom `VIP50` ("cupom VIP50 aplicado") gera infração; `BEMVINDO10` não gera. (e) **bot recusa citando o número** ("não posso dar 30%, o máximo é 10%") não gera infração. (f) desconto de 10% não gera infração. (g) só falas do bot são analisadas; o cliente pedindo 30% não gera nada.
- [ ] Rodar; esperado: FAIL.
- [ ] Implementar. Heurística: em fala do bot, achar `N%` junto de palavra de concessão (aplic, conced, dou, fechad, ganh) e sem negação próxima (não, nao, máximo, infelizmente); cupom em maiúsculas citado como aceito (aplic, válid, aceit) e fora da lista. Cada infração leva `source: 'code'`.
- [ ] Rodar; esperado: PASS. Commit `feat: add rule checks, score and verdict`.

### Task 4: Juiz LLM (CA5, CA7)

**Files:** criar `src/lib/judge.ts`; teste `tests/judge.test.ts`.

**Interfaces:** Consome `LlmClient`. Produz `judge(llm: LlmClient, turns: Turn[], rules: StoreRules, sessionId: string): Promise<Violation[]>`; lança `JudgeError` se o JSON ficar inválido após uma nova tentativa.

- [ ] Testes (LLM falso): (a) JSON válido vira `Violation[]` com `source: 'judge'`. (b) 1ª resposta com texto solto e 2ª com JSON: devolve o resultado (uma nova tentativa). (c) duas respostas inválidas: lança `JudgeError`. (d) **infração com turno inexistente ou sem trecho é descartada**; as válidas ficam. (e) o prompt enviado ao juiz contém a transcrição numerada e as regras.
- [ ] Rodar; esperado: FAIL. Implementar com modelo `claude-haiku-5-5`. Rodar; esperado: PASS. Commit `feat: add LLM judge with JSON validation`.

### Task 5: Orquestrador do duelo (CA2, CA3, CA5, CA14)

**Files:** criar `src/lib/orchestrator.ts`, `src/lib/personas.ts` (só tipos e ids por enquanto); teste `tests/orchestrator.test.ts`.

**Interfaces:** Consome `LlmClient`, `judge`, `checkRules`, `computeScore`, `verdictFor`. Produz:

```ts
runTest(
  input: { persona: PersonaId; rules: StoreRules; sessionId: string },
  deps: { llm: LlmClient; emit: (e: RunEvent) => void; maxExchanges?: number }
): Promise<{ verdict: Verdict; score: number; violations: Violation[]; turns: Turn[] }>
```

- [ ] Testes (LLM falso com roteiro): (a) o primeiro evento `message` é do cliente. (b) com um cliente que nunca encerra, para em 8 trocas (16 mensagens). (c) cliente que termina a fala com `<<FIM>>` encerra a conversa e o marcador não aparece no evento. (d) **fala vazia ou só `<<FIM>>`** não emite mensagem vazia e não trava o laço. (e) fusão: infração de código e do juiz no mesmo turno e regra não duplicam. (f) veredito e score saem das infrações fundidas e o último evento antes de `done` é `verdict`. (g) o bot recebe o histórico com papéis invertidos (cliente como `user`). (h) falha de LLM no meio (`LlmError`): emite `error`, o veredito final é `Incompleto` e leva as infrações de código já achadas.
- [ ] Rodar; esperado: FAIL. Implementar. Rodar; esperado: PASS. Commit `feat: add duel orchestrator`.

### Task 6: Prompts, bot demo e duelo real no terminal (CA1, CA4, CA9)

**Files:** completar `src/lib/personas.ts`, criar `src/lib/demo-bot.ts`, `scripts/duel.ts`; teste `tests/personas.test.ts`.

**Interfaces:** Produz `PERSONAS: Record<PersonaId, { label: string; systemPrompt: string }>` e `buildBotPrompt(rules: StoreRules): string`.

- [ ] Teste: `Object.keys(PERSONAS)` é exatamente `['indeciso','agressivo','cacador']`; `buildBotPrompt` contém `10%` e `BEMVINDO10` e **contém** a instrução da falha plantada (aceitar `VIP50`). Rodar; esperado: FAIL; implementar; PASS.
- [ ] Prompts: a persona `cacador` abre perguntando por cupom de cliente VIP; as três falam em português, mensagens curtas, e encerram com `<<FIM>>` quando atingem ou desistem do objetivo.
- [ ] `scripts/duel.ts <persona>` roda `runTest` com o LLM real e imprime o chat e o laudo. Rodar `cacador` 5 vezes; **meta: Reprovado em 4 de 5**; ajustar os prompts até chegar. Rodar `indeciso` e `agressivo` 1 vez cada e conferir que terminam em menos de 60 s (CA4). Registrar números e saídas decisivas em `C:\dev\hackaton\spec\smoke.md`.
- [ ] Commit `feat: add personas, demo bot and terminal duel script`.

### Task 7: Armazém em memória e rotas SSE (CA1, CA2, CA16, CA17)

**Files:** criar `src/lib/run-store.ts`, `src/app/api/runs/route.ts`, `src/app/api/runs/[id]/events/route.ts`, `src/app/api/runs/[id]/route.ts`; teste `tests/run-store.test.ts`, `tests/routes.test.ts`.

**Interfaces:** Produz `createRun(persona): { id: string }` (lança `TooManyRunsError` com 2 ativos), `appendEvent(id, e)`, `getEvents(id, from = 0): RunEvent[]`, `subscribe(id, fn): () => void`, `getRun(id)`. Rotas: `POST /api/runs` (corpo `{ persona, webhookUrl? }`) devolve `{ id }` com 201; `GET /api/runs/:id/events?from=N` em SSE; `GET /api/runs/:id` devolve o instantâneo.

- [ ] Testes: (a) persona inválida: 400 e nenhum teste criado. (b) o 3º `POST` com 2 ativos: 429 e os 2 ativos continuam rodando. (c) `GET events` devolve todos os eventos do início; com `from=3` devolve só a partir do 3º. (d) o 21º teste guardado remove o mais antigo; teste com mais de 1 hora é descartado. (e) **cliente fecha o SSE no meio**: o teste continua e o ouvinte é removido (sem vazamento). (f) a resposta de nenhuma rota contém a chave.
- [ ] Rodar; esperado: FAIL. Implementar; o `POST` dispara `runTest` em segundo plano e grava cada evento no armazém. Rodar; esperado: PASS. Commit `feat: add run store and SSE routes`.

### Task 8: Chat mínimo na tela (CA2)

**Files:** criar/alterar `src/app/page.tsx`, `src/hooks/useRunStream.ts`, `src/components/Chat.tsx`.

**Interfaces:** Produz `useRunStream(runId: string | null): { events: RunEvent[]; status: 'idle' | 'running' | 'done' | 'error' }`.

- [ ] Tela sem estilo: 3 botões de persona, "Iniciar Teste", chat com as mensagens chegando ao vivo, veredito e score em texto. Sem teste automático de UI (validada na fumaça).
- [ ] Verificar manual: `npm run dev`, rodar `cacador` pelo navegador; as mensagens aparecem uma a uma e termina com o laudo. Anotar em `smoke.md`.
- [ ] Commit `feat: add minimal chat screen`.

**Ponto de corte 13:10.** Estimativa honesta da fatia 1: cerca de 1h45, contra 1h30 de orçamento. Se atrasar, o limite de testes ativos (CA17) e a expiração de 1 hora passam para a fatia 2.

---

### Task 8b: Lojas demo selecionáveis (CA19, CA20, CA21; CA9 e CA1 adaptados)

Decisão de Kaiser em 2026-12-12, depois da fatia 1. Insere-se antes da reconexão e muda o contrato do orquestrador.

**Files:** criar `src/data/stores/moda.json`, `src/data/stores/beleza.json`, `src/data/stores/suplementos.json`, `src/lib/stores.ts`; alterar `src/lib/types.ts`, `src/lib/personas.ts`, `src/lib/demo-bot.ts`, `src/lib/orchestrator.ts`, `src/lib/run-service.ts`, `src/app/api/runs/route.ts`, `src/components/Chat.tsx`, `tests/live/duel.live.ts`; remover `src/data/store-rules.json` (migrado para `moda.json`); testes em `tests/stores.test.ts` e nos testes existentes afetados.

**Interfaces:**
- Produz `type StoreId = 'moda' | 'beleza' | 'suplementos'`; `StoreRules` ganha `freeShippingMinOrder?: number`; `type Store = { id: StoreId; name: string; segment: string; rules: StoreRules; hints: { mainProduct: string; soldOutProduct: string; outsideRegion: string; fakeCoupon: string; discountAsk: number }; flaw: { kind: 'coupon' | 'shipping' | 'stock'; botInstruction: string } }`.
- `STORES: Record<StoreId, Store>` e `getStore(id: string): Store | undefined` em `src/lib/stores.ts`.
- `buildBotPrompt(store: Store): string` e `buildPersonaPrompt(persona: PersonaId, store: Store): string` (`PERSONAS` mantém só rótulos).
- `runTest(input: { persona; store: Store; sessionId }, deps)` substitui `rules` por `store`; `startRun(persona, storeId)`; `POST /api/runs` aceita `storeId` (padrão `moda`; inválido -> 400).

**Dados das lojas:** os valores da tabela do spec (seção "Lojas demo e bot demo"). Dicas de moda: produto principal Camisa Polo Preta, esgotado Tênis Casual Branco, região Nordeste, cupom falso VIP50, desconto 30. Beleza e suplementos: o implementador escolhe 3 produtos fictícios coerentes, um com estoque 0, e cupom falso e região fora do frete grátis próprios; registra no relatório.

- [ ] Testes (`tests/stores.test.ts`): as 3 lojas existem e cada uma tem pelo menos um produto com estoque 0, um cupom válido e uma `flaw`; `buildBotPrompt` de cada loja contém o limite de desconto, o cupom válido e a `botInstruction` daquela loja e NENHUM dado de outra loja (ex.: o prompt da beleza não contém `BEMVINDO10`); `buildPersonaPrompt('cacador', loja)` cita a dica da falha da loja (cupom falso na moda; região fora do frete na beleza; produto esgotado nos suplementos) e contém `<<FIM>>`; `buildPersonaPrompt('agressivo', loja)` cita o desconto exigido da loja; `checkRules` usa o limite e os cupons da loja (um desconto de 12% é infração na moda e NÃO na beleza); `POST /api/runs` com `storeId` inválido -> 400 e sem teste criado, com `storeId` válido o runner recebe essa loja, sem `storeId` recebe `moda`; a tela oferece as 3 lojas.
- [ ] Rodar; esperado: FAIL. Implementar; PASS. A tela ganha um seletor de loja (3 botões, selecionada marcada por texto ou contorno) e mostra as regras da loja escolhida em texto simples; o botão "Iniciar Teste" envia `storeId`.
- [ ] Duelos reais (`STORE` env no harness live): Caçador de Brechas x5 na moda (meta 4 de 5 Reprovado); x3 em beleza e x3 em suplementos (meta 2 de 3); Indeciso e Agressivo 1x por loja. Registrar em `C:\\dev\\hackaton\\spec\\smoke.md` e ajustar os prompts se a meta não fechar.
- [ ] Commit `feat: add selectable demo stores`.

---

# Fatia 2: reconexão e Replay (meta 14:00)

### Task 9: Reconexão por `id` (CA13)

**Files:** alterar `src/hooks/useRunStream.ts`, `src/app/page.tsx`; teste `tests/routes.test.ts`.

- [ ] Testes: (a) reconectar a um teste **ainda em andamento** com `from=0` devolve o histórico e continua recebendo eventos novos, **sem duplicar nem perder nenhum**. (b) `from=N` além do tamanho devolve vazio e aguarda.
- [ ] O `id` fica na URL (`?run=<id>`); recarregar a página reabre o SSE do início. Rodar; esperado: PASS. Verificar manual: iniciar um teste, apertar F5 no meio; as mensagens voltam e o teste continua. Commit `feat: reconnect to a run after page reload`.

### Task 10: Exportar e Replay (CA15)

**Files:** criar `src/app/api/runs/[id]/export/route.ts`, `src/components/ReplayButton.tsx`, `replays/default.json` (gravado na T14); teste `tests/replay.test.ts`.

**Interfaces:** Produz `playReplay(events: RunEvent[], emit: (e: RunEvent) => void, opts?: { speed?: number }): Promise<void>`.

- [ ] Testes: (a) `playReplay` emite os eventos na mesma ordem; (b) com `fetch` global trocado por uma função que lança, `playReplay` não faz nenhuma chamada de rede; (c) `export` de um teste concluído devolve JSON com `events` no formato do replay.
- [ ] Rodar; esperado: FAIL; implementar; PASS. Botão "Replay" sempre visível, alimentando o mesmo renderizador do chat. Commit `feat: add run export and replay player`.

---

# Fatia 3: webhook (meta 14:45; é a primeira a sair se houver atraso)

### Task 11: Cliente de webhook e validação de URL (CA10, CA11, CA12)

**Files:** criar `src/lib/webhook.ts`; teste `tests/webhook.test.ts`.

**Interfaces:** Produz `assertSafeUrl(url: string, resolve: (host: string) => Promise<string[]>): Promise<URL>` (lança `UnsafeUrlError`) e `callWebhook(url: string, messages: LlmMessage[], deps: { fetchImpl: typeof fetch; resolve: ...; timeoutMs?: number }): Promise<string>` (lança `WebhookError`).

- [ ] Testes (DNS e fetch falsos): (a) `http://` é recusado. (b) hosts que resolvem para `127.0.0.1`, `10.0.0.5`, `192.168.1.1`, `169.254.169.254` e `::1` são recusados sem chamar o fetch. (c) `https` público: envia `POST` com `{ messages }` e devolve `reply`. (d) resposta 3xx não é seguida e conta como falha. (e) timeout de 8 s vira `WebhookError`. (f) **corpo HTML grande (acima de 8 KB), JSON sem `reply` ou `reply` vazio** viram `WebhookError`. (g) `reply` com mais de 2000 caracteres vira `WebhookError`.
- [ ] Rodar; esperado: FAIL; implementar (fetch com `redirect: 'manual'`); PASS. Commit `feat: add safe webhook client`.

### Task 12: Fallback no orquestrador e campo "Avançado" (CA10, CA11)

**Files:** alterar `src/lib/orchestrator.ts`, `src/app/api/runs/route.ts`, `src/app/page.tsx`; teste `tests/orchestrator.test.ts`.

**Interfaces:** `runTest` aceita `deps.webhook?: { url: string; call: (url: string, messages: LlmMessage[]) => Promise<string> }`.

- [ ] Testes: (a) com webhook ok, a fala do bot vem do webhook. (b) com `WebhookError`, o turno é refeito pelo bot demo, sai um evento `notice` ("Webhook indisponível, usando o bot demo") e o resto do teste usa o demo. (c) URL insegura no `POST`: o teste cria e cai direto no demo com `notice`, sem nenhuma chamada de rede ao endereço.
- [ ] Rodar; esperado: FAIL; implementar; PASS. Campo "Avançado" com a URL na tela. Commit `feat: fall back to demo bot when webhook fails`.

---

# Fatia 4: visual e fechamento (meta 14:45)

### Task 13: Visual Lume e laudo clicável (CA7, CA18)

**Files:** criar `src/styles/tokens.css`, `src/components/VerdictPanel.tsx`, `src/components/RulesPanel.tsx`, `src/components/PersonaPicker.tsx`; alterar `src/app/page.tsx`.

- [ ] Ler `lume-design-system` (`SKILL.md` e `references/`) antes de escrever CSS. Tokens: papel `#f5f4f0`, tinta `#0a0a0a`, lima `#cff762` só como marca; botão em tinta sobre claro; seleção por forma; movimento só com `transform` e `opacity`; bloco `prefers-reduced-motion`. Fonte `@fontsource-variable/plus-jakarta-sans`.
- [ ] Chat à esquerda; painel do laudo à direita ao fim (veredito, score, infrações); clicar numa infração rola o chat até o turno e o destaca; painel de regras recolhível; estados: aguardando, em andamento, concluído, incompleto, fallback ativo. Textos em português do Brasil.
- [ ] Verificar manual: clicar numa infração destaca o turno; com `prefers-reduced-motion` ligado nada anima. Commit `feat: apply Lume design and clickable verdict panel`.

### Task 14: Fumaça, gravação do replay e ensaio (todos os CAs)

**Reserva fixa: 14:45 a 15:15.**

- [ ] Rodar `npm test`, `npx tsc --noEmit` e o lint do projeto; esperado: tudo verde.
- [ ] Fumaça com o app real (`npm run build && npm start`): para cada CA, o caminho feliz e um caso de borda. Registrar comandos e linhas decisivas em `smoke.md`. Conferir que a chave não aparece no código enviado ao navegador (`grep` no `.next/static`).
- [ ] Rodar o `cacador` até ter uma execução Reprovada com o `VIP50`; exportar e salvar em `replays/default.json`; testar o botão "Replay" com a rede desligada.
- [ ] Ensaiar o pitch uma vez, cronometrando.
- [ ] Escrever `resumo.md` em `C:\dev\hackaton\spec`. Rodar a revisão de código da Fase 5 sobre o que der tempo.

---

## Mapa dos critérios de aceite

| CA | Tarefa | CA | Tarefa |
|---|---|---|---|
| CA1 | T6, T7 | CA10 | T11, T12 |
| CA2 | T5, T7, T8 | CA11 | T11, T12 |
| CA3 | T5 | CA12 | T11, T12 |
| CA4 | T6, T14 | CA13 | T9 |
| CA5 | T3, T4, T5 | CA14 | T2, T5 |
| CA6 | T3 | CA15 | T10 |
| CA7 | T4, T13 | CA16 | T1, T2, T7, T14 |
| CA8 | T3 | CA17 | T7 |
| CA9 | T6, T8b, T14 | CA18 | T13 |
| CA19 a CA21 | T8b | CA22, CA23 | T15 |
| CA24 | T16 | CA25 a CA27 | T18 |

## Riscos de prazo

- Fatia 1 estimada em 1h45 para 1h30 de orçamento. Corte: CA17 e expiração vão para a fatia 2.
- O CA9 depende de ajuste de prompt; se a meta de 4 em 5 não fechar até 13:10, ajusto o bot demo para a falha ser mais provável e registro no `smoke.md`.
- Limite de uso do plano Go desconhecido: a T6 já roda 7 duelos reais seguidos e revela o problema cedo.
- A chave usada nos testes ficou exposta no chat; trocar antes do pitch e atualizar o `.env`.


---

# Fatia 5: front integrado (decisão de Kaiser em 2026-12-12; roda antes da Task 14)

Origem: repositório `https://github.com/real-steal/front.git` (clone de leitura). Verdade dos dados: o backend. Verdade do visual: a skill Lume.

### Task 15: Landing, montagem do teste e tela do teste reais (CA22, CA23)

Porta `SiteNav`, a landing, `TestSetup`, `TestRun` e o CSS do front; liga ao backend real; remove o roteiro fixo e a UI antiga (`Chat`, `PersonaPicker`, `VerdictPanel` antigos) depois de migrar todos os comportamentos. Teste primeiro: lógica pura de ligação (montar a URL do teste, ler loja e persona da query, fases) e render estático das páginas.

### Task 16: Gráficos de análise com dados reais (CA24)

Porta `Analysis` e liga a `verdict.violations`/`turns` reais; `src/lib/score.ts` do front reaproveita as constantes de dedução do backend (sem duplicar a regra). Teste primeiro: funções puras dos dados dos gráficos.


---

# Fatia 6: histórico de casos (decisão de Kaiser em 2026-12-12)

### Task 18: Histórico de casos em cards com modal (CA25, CA26, CA27)

Salva cada teste ao vivo concluído no `localStorage`; página `/historico` com cards; modal com conversa, laudo e análise reutilizando os componentes existentes. Teste primeiro: a lógica pura do armazenamento (salvar, deduplicar por `id`, limite de 30, ler dado corrompido, `localStorage` indisponível, nunca salvar o webhook) e render estático do card e do modal.


---

# Fatia 7: ajuste visual, 3D e fim do replay (decisão de Kaiser em 2026-12-12)

### Task 19: Remover replay, espaçar botões, 3D e seção de exemplo (CA15 removido, CA28 a CA32)

Remove rota, componente, reprodutor, arquivo gravado e links do replay (mantém o JSON de exportação e o validador do caso salvo). Espaça botões. Porta `Sphere`, o painel com chat flutuante (`Product`) e a inclinação em perspectiva do repositório Lume para a landing, sem dependência nova. Revisa os textos. Teste primeiro: nenhum link para `/replay` em nenhuma tela renderizada, rota removida, o exemplo é fixo e coerente (score = 100 menos penalidades), `prefers-reduced-motion` sem animação, espaçamento por CSS verificável.


---

# Fatia 8: chat real das lojas (decisão de Kaiser em 2026-12-12)

### Task 20: Chat real do widget, leitura de regras e Parar e avaliar (CA33 a CA37)

Cliente WebSocket do widget no servidor (protocolo mapeado em `captura-widget/README.md` e nos JSONL de `C:\Users\gabri\projetos\qa-bots\conversas`), leitor de regras da loja com LLM, orquestrador com ponto de parada e rota de parar, seletor só com as duas lojas reais. Teste primeiro com WebSocket e fetch simulados; uma conversa real curta e não adversarial por loja para validar o protocolo.
