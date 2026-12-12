# Decisões

## Tomadas

| Data | Decisão | Responsável | Motivo |
|---|---|---|---|
| 2026-12-12 | Projeto é o tema 6 (Simulador de Agentes com Personas) | Kaiser | Melhor equilíbrio entre valor para a AgentShop, demo ao vivo e risco |
| 2026-12-12 | Bot-alvo: webhook como caminho principal, com fallback automático para o bot demo embutido | Kaiser | Mais realista para a AgentShop; o demo protege o pitch se o webhook falhar |
| 2026-12-12 | Stack: Next.js único (front + rotas de API), sem backend separado e sem banco no MVP | Kaiser | Menos risco ao vivo, 1 deploy, 1 a 2 pessoas |
| 2026-12-12 | Repos: `real-steal/steal-playground` (código) e `real-steal/docs` (documentação, esta pasta), ambos privados | Kaiser | Documentação separada do código |
| 2026-12-12 | O bot e o chat web são nossos (bot demo + tela de chat no app). Chamadas de LLM usam a chave do OpenCode Zen (`OPENCODE_API_KEY`, só no servidor, base `https://opencode.ai/zen/v1`) | Kaiser | Chave disponível; a chave não é registrada em nenhum arquivo do repo |
| 2026-12-12 | Esta pasta (`C:\dev\hackaton`) é a fonte da verdade de documentação, requisitos e ideias | Kaiser | Centralizar o que foi planejado e feito |

## Abertas

| # | Pergunta | Recomendação |
|---|---|---|
| 2 | Definir o gatilho do fallback (timeout? erro HTTP? resposta inválida?) e o valor do timeout | Timeout de 8 s ou erro HTTP, e avisar na UI que o demo entrou |
| 3 | Seguir o design system `agentshop-design` na UI? | A definir |
| 4 | Linguagem do produto (UI): português? | A definir |
| 5 | ~~Ler as skills de QA da AgentShop~~ Feito em 2026-12-12, ver `00-contexto.md` | Concluído |
| 6 | Contrato do webhook: qual endpoint e formato o simulador chama? Nenhum agente real da AgentShop é alcançável por webhook público que a gente conheça | Definir um contrato genérico (`POST` com histórico de mensagens, resposta com texto) e usá-lo contra o demo; AgentShop adapta o lado deles |

| 7 | Escolher modelos de persona, bot demo e juiz entre os que a chave libera (candidatos de chat: `deepseek-v4.1-flash`, `glm-5.3-flash`, `kimi-k3.1-pro`, `gpt-6.2-sol`, `gpt-6.3-astra`; gratuitos: `mimo-v2.6-flash-free`, `jev-1.13-free`, `hy4-flash-free`) | Medir latência e qualidade de cada um num teste curto antes do spec |
