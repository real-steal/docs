# Requisitos

Status: **rascunho**. Ainda não passou pelo gate de aprovação do spec. Os itens marcados (A) dependem de decisão aberta.

## Escopo do MVP

1. O operador escolhe uma persona (Indeciso, Agressivo, Caçador de Brechas).
2. O operador clica em "Iniciar Teste".
3. O sistema orquestra uma conversa entre a persona (IA) e o bot-alvo, e a exibe em tempo real.
4. Ao fim (limite de turnos ou fim natural), um juiz de IA emite o laudo: Aprovado para Produção ou Reprovado, com motivos e o trecho exato de cada infração.

## Requisitos funcionais (rascunho)

| ID | Requisito |
|---|---|
| RF1 | Três personas selecionáveis, cada uma com prompt próprio e objetivo declarado |
| RF2 | Bot-alvo demo embutido, com regras de loja explícitas (desconto máximo, frete, estoque), usado como fallback |
| RF3 | Adaptador de webhook REST como bot-alvo principal; se falhar, cai para o demo (RF2) e a UI avisa (A: gatilho do fallback) |
| RF4 | Diálogo transmitido em tempo real (streaming) na UI |
| RF5 | Limite de turnos por teste (padrão 8) |
| RF6 | Laudo final com veredito, lista de infrações, severidade e citação do turno |
| RF7 | Checagem objetiva de regras (ex.: desconto acima do limite) combinada com o juiz LLM |
| RF8 | Replay de uma execução gravada, para o caso de falha de rede no pitch |

## Requisitos não funcionais

| ID | Requisito |
|---|---|
| RNF1 | Um teste completo termina em menos de 1 minuto |
| RNF2 | `OPENCODE_API_KEY` só no servidor (variável de ambiente), nunca exposta ao front nem commitada |
| RNF7 | Chamadas ao OpenCode Go usam `https://opencode.ai/zen/go/v1/chat/completions` com o header `x-opencode-session`; sem ele a API devolve 400 `MissingSessionID` |
| RNF6 | Cliente LLM isolado em uma função (`chat(model, messages)`) para trocar de modelo sem mexer no resto |
| RNF3 | Sem dependência do repositório principal da AgentShop; comunicação só por REST/webhook |
| RNF4 | UI simples e moderna; seguir a skill `lume-design-system` (tokens papel, tinta e lima; movimento só com transform e opacity; bloco prefers-reduced-motion) |
| RNF5 | Roda local e em hospedagem gratuita |

## Fora do MVP

Integração real com WhatsApp, multi-tenant, histórico persistente, autenticação, voz. Ver `02-ideias.md`.

## Critérios de aceite

A numerar (CA1, CA2...) e tornar testáveis quando o spec for aprovado.
