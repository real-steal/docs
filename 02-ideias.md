# Ideias

## Arquitetura candidata

- Persona: modelo rápido do OpenCode Zen (a definir, decisão #7).
- Bot demo: modelo rápido (a definir) com system prompt de regras de loja e uma falha plantada (ex.: cupom aceito sem validação) para o Caçador de Brechas conseguir quebrá-lo ao vivo.
- Juiz: modelo mais forte (a definir), recebe transcrição e tabela de regras. Combina com checagens determinísticas.
- Front: Next.js com SSE para o streaming.

## Estimativas (não verificadas)

- Custo de API por teste: centavos (cerca de 16 chamadas, ~35k tokens de entrada). Ensaios e pitch: US$ 5 a 15. Conferir a tabela de preços atual.
- Equipe: 1 pessoa basta (6 a 10 horas com Claude); 2 é o ideal (backend/juiz e UI/pitch).

## Ideias para depois do MVP

- Reaproveitar o checador de regras do tema 4 como juiz (já previsto).
- Suíte de personas por vertical (moda, beleza, suplementos).
- Execução em lote e relatório comparativo entre versões do agente.
- Portão de CI: bloquear deploy de agente se o laudo for Reprovado.
- Cenários que imitam fluxos de WhatsApp (mensagens curtas, áudio transcrito).

## Comparação com os outros temas (resumo)

Tema 1 (voz) tem mais impacto visual, mas o maior risco ao vivo. Temas 4/5 são seguros, mas a AgentShop já tem eval interno. Tema 8 é de baixo risco e valor médio. O tema 6 foi escolhido pelo equilíbrio entre valor para a AgentShop e risco controlado. Risco conhecido: outros times podem escolher o mesmo tema; diferenciar pelo Caçador de Brechas e pelo laudo com citação do turno.

- Modo manual: o operador digita como cliente no chat web e tenta enganar o bot (se der tempo).
