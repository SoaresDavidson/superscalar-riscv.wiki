# 07 - case, if e latches acidentais

## `case`
Decodificador puro. É como a ULA escolhe a operação (`ULA.v`):
```verilog
case (ula_op)
    4'b0000: C = A + B;
    4'b0001: C = A - B;
    4'b0010: C = A ^ B;
    4'b0101: C = A << B[4:0];
    default: C = A + B;      // sempre tenha um default
endcase
```
Pode agrupar valores: 
```verilog
case () // só um exemplo
	7'b0010011, 7'b0000011: tipo = "I";
endcase
``` 

`case` aninhado é comum em controle — `Ula_controler.v` olha `ula_op`, depois `funct3`, depois `funct7`, reproduzindo a tabela de decodificação do RISC-V.

## O latch acidental
Se um `always @(*)` não atribui à saída em **todos** os caminhos, o sintetizador precisa "lembrar" o valor anterior — e insere um **latch**, um elemento de memória que você não pediu. Isso quebra timing e é difícil de depurar.

```verilog
// RUIM — se opcode não for branch, Branch fica indefinido
always @(*) begin
    if (opcode == 7'b1100011)
        Branch = 1'b1;
end
```

Duas curas, use as duas:
1. **Valor padrão no topo do bloco** (o que `BranchDecider` e `hazard_detection_unit` fazem):
```verilog
always @(*) begin
    PCWrite = 1'b1; IFIDWrite = 1'b1; Bolha = 1'b0; Flush = 1'b0;   // padrões
    if (...) begin PCWrite = 1'b0; ... end                          // exceções
end
```
2. **`default` em todo `case`** e `else` em todo `if` que atribui.

## Cuidado com `if` sem `else if`
Em `hazard_detection_unit.v` há um `if` seguido de outro `if` (não `else if`): os dois podem disparar no mesmo ciclo, e o **último que escreve vence**. Isso é aceitável quando os dois escrevem o mesmo valor, mas leia com atenção — é uma fonte clássica de bug de prioridade.

Próximo: [08 - Operadores](Verilog-08-Operadores)
