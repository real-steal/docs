# Log

## 2026-12-12

- Lido o PDF de temas e o site da AgentShop.
- Análise de viabilidade do tema 6: viável, risco baixo; estimativas de custo e equipe em `02-ideias.md`.
- Comparado o tema 6 com os outros 7; recomendado o tema 6.
- Criada esta pasta de documentação (`C:\dev\hackaton`) com README, contexto, requisitos (rascunho), ideias, decisões e log.

- Decisões de Kaiser: bot-alvo via webhook com fallback para o demo; stack Next.js único; repos `steal-playground` e `docs` criados e conectados.
- Commit inicial da documentação enviado para `real-steal/docs` (`1914854`).
- Lidas as skills `agent-qa-suite`, `agent-qa-run` e `whatsapp-web-qa`; lacuna do tema 6 registrada em `00-contexto.md`. Aberta a decisão #6 (contrato do webhook).
- Chave do OpenCode Zen validada contra `/zen/v1/models` (lista de modelos obtida). Chave não registrada na documentação. Aberta a decisão #7 (escolha de modelos).
- Teste de modelos no plano Go; achados em `02-ideias.md`. Descoberto: endpoint `/zen/go/v1` e header `x-opencode-session`.
- Grilling rodada 1 respondida (Q1 a Q9 aceitas): spec em `C:\dev\hackaton\spec`, UI em pt-BR, visual `agentshop-design`, 3 personas fixas, loja de moda demo com falha plantada, máx. 8 trocas, laudo em duas camadas, webhook com fallback e bloqueio de rede interna, replay JSON e execução local no pitch.
- Q13 respondida: design system é `lume-design-system`. Fonte pendente (decisão #8).
- Spec escrito em spec/spec.md, revisado por um revisor independente e ajustado. Kaiser decidiu manter todo o escopo (webhook incluso) com regra de corte da fatia 3. Demo: 2026-12-12 15:30.
- Fatia 1 concluída (11:58): engine, juiz, API com SSE e chat mínimo em steal-playground (branch feat/agent-simulator, 79 testes). Duelos reais: Caçador 5/5 Reprovado (média 22 s). Detalhes em spec/smoke.md.
- Escopo alterado por Kaiser (2026-12-12, após a fatia 1): 3 lojas demo selecionáveis (moda, beleza, suplementos), webhook usa a loja selecionada. Spec: CA19 a CA21; plano: Task 8b.
- Kaiser pediu para integrar o front de real-steal/front na fase final (2026-12-12). Fatia 5: Task 15 (UI real) e Task 16 (gráficos). Divergência resolvida: eletronicos vira suplementos; backend manda nos dados.
- Fatias 1 a 5 implementadas e revisadas por tarefa (Tasks 1 a 17); fase final em andamento: revisão geral, fumaça de produção, resumo.
- Kaiser pediu histórico de casos em cards com modal e chat limpo a cada nova execução (2026-12-12 13:40). Fatia 6: Task 18.
- Escopo: uma IA conversa com o bot real de um cliente da AgentShop; a conversa é salva e avaliada depois pelo Steal. Primeira coleta: 9 conversas com o bot da Chilli Beans (3 casos por persona), em testes/chilli-beans/.
- Kaiser pediu: remover replay, espaçar botões, 3D, seção de exemplo estilo Lume, ajustar textos (2026-12-12 14:00). Fatia 7: Task 19.
- Capturado o chat web real de clientes AgentShop (2026-12-12): widget `web.agentshop.com.br` em Chilli Beans e Larroudé, protocolo WebSocket ActionCable mapeado, runner das 3 personas na Chilli Beans. Docs em `captura-widget/`.
- Kaiser pediu chat real das lojas (Chilli Beans e Larroudé), leitura de regras e parada para o juiz (2026-12-12 14:40). Fatia 8: Task 20.
- Apresentação de pitch atualizada em `Steal — pitch.pdf` (2026-12-12): linguagem técnica, logs dos casos com falha da Chilli Beans e QR code para realsteal.vercel.app. Fonte editável no artefato Slides "Steal — pitch".
