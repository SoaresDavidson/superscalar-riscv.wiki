# Pipeline / Control (Controle do Pipeline)

Lógica transversal que costura os estágios: stalls, flushes, recuperação de especulação e contabilidade de recursos. Não é um estágio — é o que garante que os estágios funcionem juntos.

## Visão geral do fluxo

```text
[Fetch] -> fetch buffer -> [Decode] -> [Rename/Dispatch] -+-> issue queue -> [Issue] -> [Execute] -> [Completion]
                                                          |                                              |
                                                          +-> ROB ----------------------------------[Retirement]
```

- **Em ordem**: Fetch, Decode, Rename/Dispatch, Retirement.
- **Fora de ordem**: Issue, Execute, Completion.

O núcleo é in-order nas pontas e out-of-order no meio. As pontas em ordem são o que torna o rastreamento de estado tratável.

## Stall (backpressure)

Stall se propaga **para trás**, dos estágios finais para o Fetch. Um estágio para quando o seguinte não aceita o que ele produz:

| Recurso esgotado | Quem para |
|---|---|
| ROB cheio | Rename/Dispatch, e por consequência Decode e Fetch |
| Free list vazia | Rename/Dispatch |
| Issue queue cheia | Dispatch |
| LQ/SQ cheia | Dispatch de loads/stores |
| Fetch buffer cheio | Fetch |

Regra: **stall é por bundle inteiro**, para preservar a ordem de programa nos estágios in-order. Não se despacha o slot 1 deixando o slot 0 parado.

## Flush

Flush se propaga **para frente**, e é sempre por `rob_idx`: descartar tudo estritamente mais novo que um ponto. Causas:

- Misprediction de desvio, detectada em [[Execute]].
- Exceção, detectada na [[Retirement]].

Ações do flush:

1. Invalidar entradas da issue queue, LQ, SQ e ROB mais novas que o `rob_idx` de referência.
2. Restaurar a RAT e devolver os físicos alocados à free list.
3. Restaurar histórico global e ponteiro da RAS — ver [[Branch-Prediction]].
4. Limpar o fetch buffer e redirecionar o [[Fetch]] para `redirect_pc`.

## Recuperação da RAT

Duas estratégias, com o mesmo resultado e custos opostos:

| Estratégia | Custo | Velocidade |
|---|---|---|
| Snapshot da RAT por branch especulativo | Área (uma cópia da RAT por branch em voo) | Restaura em 1 ciclo |
| Walk reverso do ROB, desfazendo mapeamentos | Quase zero | Vários ciclos |
| RAT arquitetural + flush só na retirada | Zero extra | Mais lento, mas trivialmente correto |

Decisão inicial: a terceira. Flush na retirada, com a RAT arquitetural mantida pelo commit servindo de estado de recuperação. É a versão que dá para verificar com confiança antes de otimizar.

## Contadores de recurso

Cada estrutura com capacidade finita precisa de um contador de ocupação consultado **antes** do dispatch do bundle, não durante. Alocação parcial de bundle é fonte clássica de bug: ou o bundle inteiro cabe, ou nenhum slot é alocado.

## Verificação

- Testbenches por estágio, no mesmo estilo dos `tb_IF_ID`, `tb_ID_EX` etc. do projeto escalar.
- **Comparação com modelo de referência**: rodar os mesmos binários no pipeline escalar RV32I e comparar o estado arquitetural final (banco de registradores e memória). O superescalar precisa produzir resultado idêntico — é o teste que pega erro de ordenação.
- Testes dirigidos para os casos difíceis: WAW/WAR seguidos, store-to-load forwarding, misprediction com ROB cheio, exceção depois de instrução especulativa concluída.
- Reaproveitar os binários de `testBenchs/binarios/` do projeto escalar.

## Em aberto

- Parâmetros globais: largura de busca/emissão/retirada, tamanho de ROB, PRF, filas.
- Se o núcleo terá modo in-order para depuração (facilita muito o bring-up).
