# Decisões

## Tomadas

| Data | Decisão | Responsável | Motivo |
|---|---|---|---|
| 2026-12-12 | Projeto é o tema 6 (Simulador de Agentes com Personas) | Kaiser | Melhor equilíbrio entre valor para a AgentShop, demo ao vivo e risco |
| 2026-12-12 | Bot-alvo: webhook como caminho principal, com fallback automático para o bot demo embutido | Kaiser | Mais realista para a AgentShop; o demo protege o pitch se o webhook falhar |
| 2026-12-12 | Stack: Next.js único (front + rotas de API), sem backend separado e sem banco no MVP | Kaiser | Menos risco ao vivo, 1 deploy, 1 a 2 pessoas |
| 2026-12-12 | Repos: `real-steal/steal-playground` (código) e `real-steal/docs` (documentação, esta pasta), ambos privados | Kaiser | Documentação separada do código |
| 2026-12-12 | O bot e o chat web são nossos (bot demo + tela de chat no app). Chamadas de LLM usam a chave do OpenCode (`OPENCODE_API_KEY`, só no servidor). A chave é do plano **Go**: base `https://opencode.ai/zen/go/v1`, header obrigatório `x-opencode-session` | Kaiser | Chave disponível; a chave não é registrada em nenhum arquivo do repo |
| 2026-12-12 | Visual segue a skill `lume-design-system` (papel `#f5f4f0`, tinta `#0a0a0a`, acento lima `#cff762`). A skill `agentshop-design` está obsoleta e não é usada | Kaiser | A própria `lume-design-system` marca acento `#ff7878` e FA-Light como obsoletos |
| 2026-12-12 | Esta pasta (`C:\dev\hackaton`) é a fonte da verdade de documentação, requisitos e ideias | Kaiser | Centralizar o que foi planejado e feito |
| 2026-12-12 | Fallback do webhook: timeout de 8 s, erro HTTP, redirecionamento, corpo acima de 8 KB, JSON sem `reply` ou `reply` fora de 1 a 2000 caracteres voltam ao bot demo com o aviso "Webhook indisponível, usando o bot demo" | Kaiser (aprovou o spec) | Protege o pitch; contrato genérico `POST {messages}` -> `{reply}` |
| 2026-12-12 | Interface em português do Brasil; código, commits e nomes de teste em inglês | Kaiser (aprovou o spec) | Padrão do fluxo |
| 2026-12-12 | Modelos: persona e bot demo `glm-5.3-flash`, juiz `claude-haiku-5-5`, reserva `gpt-6-luna` | Kaiser (aprovou o plano) | Benchmark de latência em `02-ideias.md` |
| 2026-12-12 | Fonte `@fontsource-variable/plus-jakarta-sans` (única dependência nova) | Kaiser | Licença OFL; Tomato Grotesk é comercial |
| 2026-12-12 | 3 lojas demo selecionáveis (moda, beleza, suplementos), cada uma com uma falha plantada; o webhook é auditado pelas regras da loja selecionada | Kaiser | Demo variada: os resultados deixam de ser sempre os mesmos |
| 2026-12-12 | Front do repositório `real-steal/front` integrado ao app; backend manda nos dados, skill Lume manda no visual; `eletronicos` vira `suplementos`; sem preços; sem roteiro fixo; URL do webhook em `sessionStorage` | Kaiser pediu; agente resolveu as divergências | Ver spec, seção Integração do front |
| 2026-12-12 | Formulário sem loja pré-selecionada (como no front); a API assume `moda` sem `storeId` | Agente (ajustou o CA19) | Preserva o desenho do front |

## Abertas

| # | Pergunta | Recomendação |
|---|---|---|
| 9 | A chave OpenCode foi colada no chat: trocar antes do pitch e atualizar o `.env.local` | Trocar hoje |
| 10 | Conferir no navegador o que nenhum agente consegue testar (clique no laudo, foco, movimento reduzido, celular) | Ver checklist no `resumo.md` |
