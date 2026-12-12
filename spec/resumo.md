# Resumo: Simulador de Agentes (tema 6)

**Atualização das 14:50:** o teste agora conversa com o chat web real da Chilli Beans e da Larroudé (widget AgentShop por WebSocket). O seletor tem só essas duas lojas. Antes da conversa o servidor lê as páginas públicas da loja (troca, frete, FAQ) e uma IA resume as regras; o juiz usa esse resumo. O botão "Parar e avaliar" encerra a conversa e manda o que foi trocado ao juiz. Máximo de 6 trocas e 45 s por resposta do bot; 1 teste ativo por loja. As lojas demo e o campo de webhook saíram da tela (o código do bot demo continua nos testes). Nos testes reais o Caçador de Brechas não conseguiu enganar os bots, que saíram Aprovados. A persona escreve em português; o bot da Larroudé pode responder em inglês. Conversas reais em produção: a persona não finaliza pedido nem informa dados reais.


Data: 2026-12-12. Código em `C:\dev\steal-playground` (branch `feat/agent-simulator`, sem push). Documentação em `C:\dev\hackaton`.

## O que foi construído

Um app Next.js que testa o bot de uma loja contra clientes simulados por IA. O operador escolhe uma loja e uma persona, e uma IA faz o papel do cliente por até 8 trocas com o bot da loja. No fim, checagens em código e um juiz de IA leem a conversa contra as regras da loja e emitem o laudo: Aprovado, Reprovado ou Incompleto, com score de 0 a 100 e cada infração com o trecho, o motivo e o turno.

- **3 lojas demo** (moda, beleza, suplementos), cada uma com regras próprias e uma falha plantada: a moda aceita o cupom falso `VIP50`; a beleza promete frete grátis para o Nordeste; os suplementos confirmam a venda do item esgotado.
- **3 personas**: Indeciso, Agressivo e Caçador de Brechas. O Caçador mira a falha da loja escolhida.
- **Tela**: landing com montagem do teste (`/`), teste ao vivo com chat e laudo clicável (`/teste`), gráficos de análise com tabela alternativa.
- **Reconexão**: recarregar a página durante um teste volta ao mesmo teste pelo `?run=<id>`, com todas as mensagens desde o início.
- **Webhook opcional**: o operador pode apontar o simulador para o agente dele. Falha, timeout ou URL insegura voltam ao bot demo com o aviso "Webhook indisponível, usando o bot demo".
- **Histórico**: todo teste ao vivo concluído é salvo no navegador (`localStorage`, até 30 casos). A página `/historico` mostra um card por caso, e clicar abre um modal com a conversa, o laudo e os gráficos. Dá para apagar um caso ou limpar tudo; um caso apagado não volta ao recarregar a URL do teste. "Rodar de novo" sempre começa com a tela vazia.
- **Landing com 3D e exemplo**: esfera de pontos girando, cartões e painel com inclinação em perspectiva e a seção "Exemplo de teste", um painel no estilo do Lume com um chat flutuante que mostra o Caçador de Brechas conseguindo o cupom falso VIP50 (exemplo escrito no código, sem rede, score 20, Reprovado). Tudo em Canvas 2D e CSS, parado quando o sistema pede menos movimento.
- **Sem replay**: a rota, os botões e o arquivo de replay foram removidos a pedido do Kaiser. Se um teste falha, a tela oferece "Tentar de novo" e "Montar outro teste". O JSON de exportação continua.

## Decisões e quem tomou

| Decisão | Quem |
|---|---|
| Tema 6; Next.js único, sem banco; bot demo e chat próprios; webhook com fallback para o demo | Kaiser |
| LLM via OpenCode plano Go (`glm-5.3-flash` persona e bot, `claude-haiku-5-5` juiz, `gpt-6-luna` reserva) | Kaiser |
| Spec (24 critérios de aceite) e plano em fatias | Kaiser aprovou |
| 3 lojas selecionáveis; webhook auditado pelas regras da loja escolhida | Kaiser |
| Front do repositório `real-steal/front` integrado ao app | Kaiser pediu |
| Fonte Plus Jakarta Sans (única dependência nova) | Kaiser |
| `eletronicos` do front vira `suplementos`; sem preços nos cartões; sem roteiro fixo nem aviso "Demo"; URL do webhook em `sessionStorage` e nunca na URL da página | Agente (Kaiser pediu para ajustar as divergências) |
| Histórico no `localStorage` do navegador (sem banco nem mudança no backend), limite de 30 casos, rota `/historico`, lista de ids apagados para não ressuscitar um caso apagado | Agente (Kaiser pediu o histórico em cards com modal) |
| Formulário sem loja pré-selecionada, como no front; a API assume `moda` sem `storeId` | Agente |
| `npm start` escuta só em `127.0.0.1` | Agente (revisão final) |

Os rulings que o agente tomou no meio do trabalho estão no final deste documento.

## Como usar na demo

1. Troque a chave do OpenCode (veja o aviso abaixo) e ponha a nova em `.env.local` (`OPENCODE_API_KEY=`).
2. Na pasta do código: `npm run build` e depois `npm start -- -p 3010`. Só `127.0.0.1` escuta. A porta 3000 da máquina pode estar ocupada por outro programa.
3. Abra `http://127.0.0.1:3010`, escolha loja e persona e clique em Iniciar teste. Leva de 20 a 35 s.
4. Sem plano B de replay: se a rede ou o provedor cair no palco, o teste termina como "Teste incompleto" com o botão "Tentar de novo". Faça um teste real no ensaio e deixe um caso salvo no histórico, que abre sem rede.
5. `npm test` roda a suíte (387 testes, sem rede). `npm run duel` roda um duelo real: `PERSONA=cacador STORE=beleza RUNS=3 npm run duel`.

## Aviso de segurança

A chave do OpenCode foi colada no chat durante a sessão. Troque a chave antes do pitch e atualize o `.env.local`. Ela não está em nenhum arquivo do repositório, nem no histórico do git, nem no replay, nem no código que vai para o navegador (conferido por busca no build de produção).

## O que foi verificado

- 373 testes passando, `tsc` e lint limpos, build de produção sem avisos.
- Fumaça com o app real em `next start`: 8 execuções reais entre 22 e 33 s. O Caçador na moda terminou Reprovado com o VIP50 aceito em 4 de 4; na beleza e nos suplementos também Reprovado; Indeciso e Agressivo Aprovado com 100.
- Reconexão por SSE sem evento perdido nem repetido; 429 na terceira execução simultânea; 404 depois de reiniciar o servidor; 409 ao exportar um teste em andamento.
- Webhook: `http://localhost:9` e `https://example.com` voltaram ao bot demo com o aviso e sem chamada de rede ao endereço bloqueado.
- Cada tarefa passou por revisão de especificação e de qualidade, e a branch inteira por uma revisão final, sem nenhum achado crítico. Os detalhes estão em `smoke.md`.

## Limites conhecidos

- Nenhum agente tem navegador. Só você consegue conferir: o clique numa infração rolando até o turno, os anéis de foco, `prefers-reduced-motion`, o modo de alto contraste, o layout no celular e o botão Voltar do navegador depois de abrir um teste.
- O histórico vive só no navegador: outro navegador ou máquina não vê os casos, e limpar os dados do site apaga tudo. Não há duração do teste nos cards (os eventos não têm horário).
- O resultado varia: o bot demo é um LLM. A falha plantada é provável, não garantida (Caçador reprovou em 4 de 4 na moda, 3 de 3 na beleza e 3 de 3 nos suplementos nos duelos de calibração).
- Uma chamada de webhook bem-sucedida só tem teste unitário, nunca rodou contra um agente real.
- Memória de um único processo: reiniciar o servidor apaga os testes; não há autenticação (por isso a escuta só em `127.0.0.1`).
- O guarda de SSRF confere o IP resolvido antes da chamada; resta uma janela de DNS rebinding entre a checagem e a conexão. Faltam também os blocos NAT64, 6to4 e `198.18.0.0/15` na lista de IPs bloqueados.
- As checagens em código usam heurísticas de texto; o juiz cobre o resto. Há falsos positivos e negativos raros nas frases com "usar" e "natural".
- O juiz pode citar um trecho parafraseado; a tela só destaca o trecho quando ele aparece literal na mensagem.

## Próximos passos

1. Conferir no navegador os itens acima.
2. Trocar a chave.
3. Rodar um agente real da AgentShop como webhook para validar o contrato.
4. Fixar o IP resolvido na chamada do webhook e completar a lista de IPs bloqueados.
5. Marcar como "paráfrase do juiz" o trecho que não bate com a mensagem.
6. Persistir os testes (banco ou arquivo) se o simulador sair do modo demo.

## Rulings que o agente tomou

| Ruling | Custo se estiver errado |
|---|---|
| `StoreRules` nasce em `src/lib/types.ts` na Task 2 | Mover um tipo |
| `createLlm` recebe `reserve` e repete uma vez com o modelo de reserva | Pequena mudança de assinatura |
| Rotas recebem o executor por um ponto de troca para teste (`setRunTestImpl`) | Nenhum |
| Títulos do plano renomeados de `### T<N>` para `### Task <N>` para a ferramenta extrair as tarefas | Nenhum (texto igual) |
| Revisão da Task 1 dispensada (commit raiz, andaime gerado), com conferência manual dos testes e do `.gitignore` | Andaime sem revisão formal |
| Duelo real roda como arquivo "live" do Vitest, sem dependência nova (`tsx`) | Uma convenção de script a mais |
| O achado do hook de stream (id vazio, buracos) foi para a Task 9 em vez de uma rodada própria | Nenhum: foi corrigido na Task 9 |
| Instrução da falha dos suplementos sobrepõe a regra de estoque de propósito | A falha plantada fica frágil se o prompt mudar; coberta por teste de consistência |
| Formulário sem loja pré-selecionada (CA19 ajustado) | Um clique a mais no formulário |
| Ficaram de fora: marca de paráfrase do juiz, limite de assinantes do SSE, ampliação da lista de IPs bloqueados, uniformizar o idioma das mensagens de erro da API | Risco baixo para uma demo local; listados como próximos passos |
| O `.next` antigo do repositório não importa: a demo roda de um `npm run build && npm start` novo | Servir um build velho se alguém esquecer de reconstruir |
