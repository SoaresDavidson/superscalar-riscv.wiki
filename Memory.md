# Memory (Subsistema de Memória)

Trata loads e stores. É o estágio mais difícil de um núcleo fora de ordem: diferente dos registradores, os endereços só são conhecidos em tempo de execução, então as dependências entre acessos não podem ser resolvidas no [[Rename-Dispatch]].

> **Decisão em aberto:** ainda não está definido se o núcleo executará as instruções **em ordem** ou **fora de ordem**. Load/store queues, store-to-load forwarding e ambiguidade de memória descritos aqui pressupõem o núcleo fora de ordem; em ordem, os acessos já saem na ordem do programa e o problema quase desaparece. Ver [[Pipeline-Control]].

## Estruturas

- **Load Queue (LQ)**: loads em voo, em ordem de programa.
- **Store Queue (SQ)**: stores com endereço e dado calculados, ainda não escritos na memória.
- **AGU**: calcula `endereço = rs1 + imm`, no [[Execute]].
- **D-Cache**: cache de dados. Precisa suportar, no mínimo, o número de acessos por ciclo do núcleo.

## Regra fundamental

Store **nunca** escreve na memória antes de retirar. Enquanto especulativo, o dado vive na store queue. Isso é o que permite descartar trabalho especulativo sem corromper a memória. Ver [[Retirement]].

## Dependências de memória

| Caso | Tratamento |
|---|---|
| Load depois de store, **mesmo** endereço | Store-to-load forwarding: o dado vem da SQ, não da cache |
| Load depois de store, endereços **diferentes** | Load pode passar na frente |
| Load depois de store com endereço **desconhecido** | Ambiguidade — precisa decidir |

## Ambiguidade de memória

Quando um load está pronto mas existe um store mais antigo cujo endereço ainda não foi calculado, há duas políticas:

- **Conservadora**: o load espera todos os stores anteriores terem endereço. Correta, simples, custa desempenho.
- **Especulativa**: o load prossegue assumindo que não há conflito. Quando o store calcula o endereço, compara com os loads mais novos já executados; se algum bateu, dispara **replay** daquele load e de suas dependentes.

Decisão inicial: **conservadora**, para validar o núcleo. A versão especulativa entra depois, junto com o mecanismo de replay do [[Issue]].

## Store-to-load forwarding

Um load pesquisa a SQ pelo store **mais novo entre os mais antigos que ele** com endereço coincidente. Cuidados:

- Coincidência parcial (store de byte, load de word) — caso mais simples é tratar como conflito e fazer o load esperar o store retirar.
- A busca associativa na SQ é cara e cresce com a profundidade da fila.

## Cache miss

Um miss não pode bloquear o núcleo inteiro: a instrução fica na LQ, o ROB continua, e apenas as dependentes esperam. Um pipeline superescalar com cache bloqueante desperdiça boa parte do ganho, mas cache não-bloqueante (com MSHRs) é um passo posterior.

## Em aberto

- Profundidade de LQ e SQ.
- Cache bloqueante x não-bloqueante na primeira versão.
- Suporte a acessos desalinhados.
