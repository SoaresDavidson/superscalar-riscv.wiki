# Completion (Conclusão / Write-back)

Momento em que a unidade funcional termina a operação, o valor é escrito no registrador físico e a entrada do ROB é marcada como concluída. **Conclusão não é retirada**: a instrução ainda é especulativa até chegar ao topo do ROB. Ver [[Retirement]].

> **Decisão em aberto:** esta página descreve a conclusão **fora de ordem**, que ainda não foi decidida. Em um núcleo em ordem não há distinção entre concluir e retirar: o write-back é o próprio commit, feito na ordem do programa, e não existem PRF nem ROB. Ver [[Pipeline-Control]].

## O que acontece

1. A unidade de [[Execute]] apresenta `{pd, valor, rob_idx, exceção}`.
2. O valor é escrito no PRF em `pd` e o bit `ready` daquele físico é setado.
3. O barramento acorda dependentes na fila de [[Issue]].
4. `ROB[rob_idx].done = 1` e o motivo de exceção, se houver, é gravado ali.

## Fora de ordem

Conclusões acontecem em qualquer ordem: uma ALU de 1 ciclo termina antes de um load emitido ciclos atrás. Por isso o ROB é indexado por posição de programa, e não por ordem de chegada.

## Conflito de porta de escrita

Se mais unidades terminarem no mesmo ciclo do que o PRF tem portas de escrita, é preciso arbitrar. Alternativas:

- Uma porta de escrita por unidade funcional (sem conflito, custo em área).
- Arbitragem com prioridade fixa e stall da unidade perdedora (só funciona para unidades que conseguem segurar o resultado).

Decisão inicial: **uma porta por unidade**, enquanto o número de unidades for pequeno.

## Conclusão x especulação

Uma instrução concluída ainda pode ser descartada:

- Se está depois de um desvio mal previsto, é anulada no flush.
- Se está depois de uma instrução que gera exceção, idem.

Como a escrita foi feita no registrador **físico** e não no estado arquitetural, descartar é barato: basta restaurar a RAT e devolver os físicos à free list. Ver [[Rename-Dispatch]] e [[Pipeline-Control]].

## Stores

Um store "concluído" apenas teve endereço e dado calculados e guardados na store queue. A escrita na memória acontece na retirada, nunca antes. Ver [[Memory]].
