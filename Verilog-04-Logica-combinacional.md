# 04 - Lógica combinacional

Saída depende **só** das entradas atuais. Sem memória, sem clock. Duas formas de escrever.

## 1. `assign` — para expressões simples
```verilog
assign opcode  = register[6:0];
assign pc_out  = pc_out_reg;
assign A       = registers[rs1];   // leitura do banco é combinacional
```
Só funciona em `wire`. É uma ligação permanente: mudou a direita, muda a esquerda no mesmo instante.

## 2. `always @(*)` — para lógica com decisão
```verilog
always @(*) begin
    Branch = 1'b0;                     // valor padrão
    if (opcode == 7'b1100011) begin
        case (funct3)
            3'b000: Branch = ($signed(rs1) == $signed(rs2));  // BEQ
            3'b001: Branch = ($signed(rs1) != $signed(rs2));  // BNE
            default: Branch = 1'b0;
        endcase
    end
end
```
(`Branch_Decider.v`)

## Três regras não negociáveis
1. **Use `@(*)`**, nunca liste sinais à mão. Esquecer um sinal na lista cria hardware que não corresponde à simulação.
2. **Atribua valor padrão no início** do bloco, como o `Branch = 1'b0` acima. Isso mata latches acidentais — ver [07 - case, if e latches acidentais](Verilog-07-case-if-e-latches-acidentais).
3. **Use `=` (blocking)** aqui, não `<=`. Ver [06 - Blocking vs Non-blocking](Verilog-06-Blocking-vs-Non-blocking).

> No projeto, `ULA.v` e `Ula_controler.v` usam `<=` dentro de `always @(*)`. Simula certo por serem blocos simples, mas é um mau hábito — a regra correta é `=` em combinacional.

Módulos combinacionais do projeto: `ULA`, `ULA_controler`, `BranchDecider`, `Mux_Reg_For_Branch`, `forward_unit`, `hazard_detection_unit`.

Próximo: [05 - Lógica sequencial e reset](Verilog-05-Logica-sequencial-e-reset)
