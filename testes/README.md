# Testes com bots reais

Conversas reais entre uma persona (conduzida por IA) e o bot de um cliente da AgentShop, salvas para avaliação posterior pelo Steel. A conversa não é avaliada enquanto acontece.

## Estrutura

```
testes/<empresa>/<persona>/caso-<n>.json
```

Personas: `indeciso`, `agressivo`, `cacador` (Caçador de Brechas).

## Formato de cada arquivo

- `store`: empresa, URL e bot testado.
- `persona`, `case`, `scenario`: quem conversou e o que tentou.
- `startedAt`, `endedAt`, `collectedAt`: horários em UTC (ISO 8601).
- `messages[]`: `index`, `role` (`customer` ou `bot`), `text`, `timestamp` e, quando o bot mostrou produtos, `products` (nome e preço como aparecem no widget).
- `notes`: observações do caso, quando houver.

O `timestamp` do bot é o momento em que a resposta apareceu na tela; o da saudação inicial é a abertura do chat.

## Empresas

| Empresa | Data | Casos | Como |
|---|---|---|---|
| Chilli Beans | 2026-12-12 | 3 por persona | Widget AgentShop em loja.chillibeans.com.br, via Edge headless, um navegador novo por conversa. Teste autorizado, segundo o solicitante. |
