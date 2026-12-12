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

## Abertas

| # | Pergunta | Recomendação |
|---|---|---|
| 2 | Definir o gatilho do fallback (timeout? erro HTTP? resposta inválida?) e o valor do timeout | Timeout de 8 s ou erro HTTP, e avisar na UI que o demo entrou |
| 4 | Linguagem do produto (UI): português? | A definir |
| 5 | ~~Ler as skills de QA da AgentShop~~ Feito em 2026-12-12, ver `00-contexto.md` | Concluído |
| 6 | Contrato do webhook: qual endpoint e formato o simulador chama? Nenhum agente real da AgentShop é alcançável por webhook público que a gente conheça | Definir um contrato genérico (`POST` com histórico de mensagens, resposta com texto) e usá-lo contra o demo; AgentShop adapta o lado deles |

| 7 | Modelos: proposta persona e bot demo = `glm-5.3-flash`; juiz = `claude-haiku-5-5`; reserva = `gpt-6-luna`. Aguardando confirmação do Kaiser | Ver teste em `02-ideias.md` |
| 8 | Fonte: Tomato Grotesk é comercial e não vem na skill. Usar `@fontsource-variable/plus-jakarta-sans` (OFL) como fonte da UI? É dependência nova | Sim |
