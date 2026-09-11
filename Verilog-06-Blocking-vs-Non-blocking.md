# 06 - Blocking vs Non-blocking

Duas atribuições, dois significados. Errar aqui produz bugs que só aparecem em simulação de pipeline.

## `=` blocking
Executa na ordem, imediatamente. A próxima linha já enxerga o novo valor.
```verilog
always @(*) begin
    r_word = {memory[addr+3], memory[addr+2], memory[addr+1], memory[addr]};
    data   = r_word;   // já usa o r_word novo
end
```

## `<=` non-blocking
Todas as leituras acontecem primeiro; as escritas são aplicadas ao final do passo de tempo, juntas.
```verilog
always @(posedge clk) begin
    a <= b;
    b <= a;   // troca de verdade — ambos leem os valores antigos
end
```
Com `=` isso não trocaria nada: `a` receberia `b`, e `b` receberia o `a` já alterado.

## A regra
| Tipo de bloco | Use |
|---|---|
| `always @(*)` — combinacional | `=` |
| `always @(posedge clk)` — sequencial | `<=` |

## Por que importa no pipeline
Todos os registradores de estágio (`IF_ID`, `ID_EX`, `EX_MEM`, `MEM_WB`) atualizam na mesma borda de clock. Só o `<=` garante que cada estágio leia o valor do **ciclo anterior** do estágio de trás, e não o valor recém-escrito. Com `=`, um dado atravessaria vários estágios em um único ciclo e o pipeline deixaria de ser pipeline.

Próximo: [07 - case, if e latches acidentais](Verilog-07-case-if-e-latches-acidentais)
