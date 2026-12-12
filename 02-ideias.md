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

## Teste de modelos (2026-12-12)

Chave é do plano Go. Em `/zen/v1` os modelos pagos devolvem 402 (saldo Zen vazio) e os gratuitos 429 (limite gratuito). Em `/zen/go/v1` funciona, desde que se envie `x-opencode-session`. Uma persona agressiva e um juiz de desconto, 1 amostra por modelo:

| Modelo | Persona | Juiz | Observação |
|---|---|---|---|
| glm-5.3-flash | 1,5 s | 1,6 s | Persona natural |
| gpt-6-luna | 1,5 s | 1,6 s | Persona curta |
| claude-haiku-5-5 | 2,0 s | 1,7 s | Laudo com motivo detalhado |
| deepseek-v4.1-flash | 3,7 s | 4,5 s | Mais lento |
| qwen3.8-flash | 4,3 s | 3,9 s | Mais lento |
| mimo-v2.6-flash | 4,0 s | 3,0 s | Persona fraca |
| deepseek-v4-pro | 4,7 s | 5,3 s | Lento |
| kimi-k3.1-pro | 5,8 s | 7,5 s | Lento demais para o pitch |

Todos acertaram o laudo do caso simples (Reprovado, infração crítica no turno 2). Limite: 1 amostra, não mede qualidade em conversa longa nem limites de uso do plano Go.
