# Fetch (Busca)

Primeiro estágio do pipeline superescalar. Responsável por entregar um **grupo de instruções** (fetch bundle) por ciclo para o estágio de [[Decode]], mantendo a fila de instruções cheia mesmo diante de desvios e faltas de cache.

> **Decisão em aberto:** ainda não está definido se o núcleo executará as instruções **em ordem** ou **fora de ordem**. O Fetch é praticamente o mesmo nas duas alternativas — muda apenas o custo de uma predição errada. Ver [[Pipeline-Control]].

## Objetivo

Enquanto o pipeline escalar RV32I busca 1 instrução por ciclo, o núcleo superescalar precisa buscar `N` instruções por ciclo (largura de busca). A meta é sustentar uma taxa de busca maior que a taxa de retirada média, para que a janela de instruções nunca fique vazia.

## Entradas e saídas

| Sinal | Direção | Descrição |
|---|---|---|
| `pc` | interno | Program Counter do bundle atual |
| `predicted_target` / `taken` | entrada | Vindos da [[Branch-Prediction]] (BTB + preditor de direção) |
| `redirect_pc` / `redirect_valid` | entrada | Correção vinda de [[Execute]] ou [[Retirement]] em caso de misprediction |
| `stall` | entrada | Fila de instruções cheia ou bolha vinda de [[Pipeline-Control]] |
| `instr[0..N-1]` + `pc[0..N-1]` + `valid[0..N-1]` | saída | Bundle para a fila de instruções |

## Estruturas

- **Instruction Memory / I-Cache**: precisa de porta de leitura larga (`N * 32` bits por acesso). Ver [[Memory]].
- **Fetch Buffer (Instruction Queue)**: fila FIFO que desacopla a busca da decodificação. Absorve bolhas de I-cache miss e de flush parcial.
- **PC Generator**: seleciona o próximo PC entre `pc + 4*N`, alvo previsto pelo BTB e `redirect_pc`.

## Decisões de projeto

- **Largura de busca**: começar com `N = 2` (dual-issue), alinhado à experiência do pipeline escalar do projeto anterior. Expandir para 4 só depois que Rename/Issue estiverem estáveis.
- **Alinhamento**: buscar sempre um bloco alinhado de `N*4` bytes. Se o PC cair no meio do bloco, as instruções anteriores são marcadas inválidas (`valid = 0`). Simplifica a memória ao custo de perder slots.
- **Desvio dentro do bundle**: se uma instrução no meio do bundle for prevista como tomada, as instruções seguintes do mesmo bundle são invalidadas.

## Conflitos e casos de borda

- **I-cache miss**: o estágio congela e injeta bundle inválido (bolha) até o refill terminar.
- **Misprediction**: flush do fetch buffer e recarga com `redirect_pc`. Tratado junto com [[Pipeline-Control]].
- **Bundle parcialmente válido**: o Decode precisa lidar com `valid` por slot, e não assumir bundle cheio.

## Referências no projeto anterior

O estágio IF do [RV32I-pipeline](https://github.com/SoaresDavidson/RV32I-pipeline) já contém PC, memória de instruções e BTB — é o ponto de partida, mas a leitura precisa virar larga e o registrador IF/ID precisa virar fila.

## Em aberto

- Tamanho do fetch buffer (profundidade em bundles).
- Buscar por bloco de cache inteiro e fatiar, ou ler `N` palavras diretamente?
