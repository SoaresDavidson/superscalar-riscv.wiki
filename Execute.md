# Execute (Execução)

Executa as micro-operações emitidas pelo [[Issue]] nas unidades funcionais, e transmite resultado e tag de destino para o resto do núcleo.

> **Decisão em aberto:** ainda não está definido se o núcleo executará as instruções **em ordem** ou **fora de ordem**. As unidades funcionais são as mesmas nas duas alternativas; muda o que acontece no fim da operação — broadcast de tag (fora de ordem) ou write-back direto no banco arquitetural (em ordem). Ver [[Pipeline-Control]].

## Unidades funcionais

| Unidade | Latência | Pipelined | Operações |
|---|---|---|---|
| ALU | 1 ciclo | — | add, sub, lógicas, shifts, comparações, LUI/AUIPC |
| Branch Unit | 1 ciclo | — | resolução de desvios e jumps |
| MUL | múltiplos ciclos | sim | extensão M (mul, mulh, mulhu, mulhsu) |
| AGU + LSU | 1 ciclo + latência de cache | parcial | cálculo de endereço, load/store. Ver [[Memory]] |

O multiplicador pipelined de 32 bits do projeto escalar (`MulPipelined32Bits`) é reaproveitado aqui: já aceita uma nova operação por ciclo mesmo com latência maior que 1.

## Configuração inicial

Para largura 2: **2 ALUs** (uma delas com a branch unit acoplada), **1 MUL** e **1 AGU/LSU**. Mais ALUs que MULs porque a maioria das instruções é ALU.

## Bypass e broadcast

Ao terminar, a unidade coloca no barramento comum `{pd, valor, rob_idx, exceção}`:

- O [[Issue]] usa a tag `pd` para acordar dependentes.
- O PRF escreve o valor em `pd`.
- Operações já emitidas recebem o valor por bypass, sem esperar a escrita no banco.

Com `M` unidades produzindo resultado, são necessários `M` barramentos (ou arbitragem de porta de escrita do PRF).

## Resolução de desvios

A branch unit compara o resultado real com `br_pred` vindo da [[Branch-Prediction]]:

- **Acerto**: marca a entrada do ROB como concluída, sem mais nada.
- **Erro**: dispara `redirect_pc` e o flush de tudo que for mais novo que aquele `rob_idx`. Ver [[Pipeline-Control]].
- Em qualquer caso, atualiza as tabelas do preditor.

## Exceções

Unidades não tomam ação em exceção: registram o motivo na entrada do ROB. A exceção só se torna real quando a instrução chega ao topo do ROB em [[Retirement]]. Isso é o que mantém exceções precisas em um núcleo fora de ordem.

## Em aberto

- Divisão (extensão M completa) — não pipelined, exigiria unidade de latência variável e bloqueante.
- Número de barramentos de resultado x portas de escrita do PRF.
