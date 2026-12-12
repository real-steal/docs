# Contexto

## Evento

Hackathon de Itapajé, 8 temas de projeto. Regras do PDF:

- Não codar no repositório principal. Comunicação com sistemas externos só por API REST ou webhook.
- Foco em MVP funcional, com demonstração ponta a ponta no fim do evento.
- Stack livre. Sugerida: Next.js/React/Vue/Tailwind no front; Node.js, Python (FastAPI) ou Go no back; APIs de LLM (inclui Anthropic).

Critérios de avaliação sugeridos aos jurados:

| Critério | Peso |
|---|---|
| Impacto e aplicabilidade | 30% |
| Execução técnica e estabilidade (MVP ao vivo sem travar) | 25% |
| UI/UX | 25% |
| Originalidade e uso de IA | 20% |

## Tema escolhido: 6, Simulador / Tester de Agentes com Personas

Texto do PDF, resumido:

- **Objetivo:** ambiente de testes de estresse pré-lançamento onde robôs clientes conversam automaticamente com o bot em teste.
- **Personas:** Cliente Indeciso (muitas perguntas, muda de ideia); Cliente Agressivo (reclama de preço, pressiona); Caçador de Brechas / Red Team (tenta obter desconto indevido ou revelar instruções internas).
- **Desafio:** orquestrar conversa automática entre duas instâncias de IA; relatório final com parecer Aprovado para Produção ou Reprovado, com motivos.
- **Entregável do MVP:** interface onde o operador escolhe uma persona, clica em "Iniciar Teste", assiste ao diálogo em tempo real e recebe o laudo final.

## Empresa: AgentShop

Fonte: https://agentshop.com.br/pt (lido em 2026-12-12).

- Plataforma de agente de IA para marcas de varejo. Um agente cobre vendas, marketing e atendimento, integrado a e-commerce, ERP, logística, pagamentos, CRM e help desk.
- Mais de 100 skills pré-treinadas (recomendação, upsell, quebra de objeção, checkout na conversa, rastreio, reembolso).
- Canais: WhatsApp (API oficial), iMessage, RCS, Instagram Direct, Messenger, chat do site. E-mail e voz "em breve".
- Clientes enterprise (moda, beleza, suplementos, eletrônicos, bens de consumo, B2B).
- Promessas relevantes ao projeto: "QA contínuo e avaliação de alucinação", go-live "em semanas", implantação assistida por AI Engineers, conformidade LGPD.
- Cobrança por resultado (venda atribuída, ticket resolvido), sem licença por assento.

## Por que o tema 6 gera valor para a AgentShop

- Um gate de QA adversarial antes do go-live de cada agente de cliente, com laudo citando o turno exato da falha.
- Complementa o QA com roteiros fixos que a AgentShop já executa (skills internas `agent-qa-suite`, `agent-qa-run`, `agent-eval-report`, `whatsapp-web-qa`). **Pendente:** ler o que essas skills fazem de fato antes de fechar o escopo, para não duplicar.
- Evidência de qualidade para vender a marcas enterprise.

## Skills da empresa instaladas na máquina (referência)

`agentshop-design`, `apple-agentshop-design`, `atlas`, `lume-design-system`, `agent-qa-suite`, `agent-qa-run`, `agent-eval-report`, `agent-conversation-report`, `whatsapp-web-qa`, entre outras. O padrão visual do projeto pode seguir `agentshop-design` (decisão aberta, ver `03-decisoes.md`).

## O que as skills de QA da AgentShop já fazem (lido em 2026-12-12)

- `agent-qa-suite` (1x por semana): gera o roteiro de testes de cada merchant (Natura, Cacau Show, Positivo, Maria Filó, Off Premium, Violeta) a partir de conversas reais, do pack do agente e de bugs abertos. O roteiro fica no Notion e cada caso novo é validado ao vivo no WhatsApp.
- `agent-qa-run` (2x por semana): executa o roteiro em PRODUÇÃO, pontua o agente, abre bug no Jira e publica relatório. Só usa contato de teste, nunca conclui pagamento.
- `whatsapp-web-qa`: dirige o WhatsApp Web real via Playwright para conversar com o bot.

**Lacuna que o tema 6 preenche:** o QA atual é roteirizado (casos escritos antes), roda em produção, depende de WhatsApp real e mede regressão. O simulador usa clientes gerados por LLM que improvisam e atacam (Red Team), roda antes do go-live, sem tocar em produção nem em WhatsApp, e entrega o veredito Aprovado ou Reprovado com a citação do turno.

**Risco:** os agentes reais ficam atrás de WhatsApp e do gateway OpenClaw. Não há contrato de webhook público conhecido para conversar com eles. Ver decisão aberta #6.
