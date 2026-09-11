# 12 - Testbench

Módulo **sem portas** que instancia o projeto (o DUT — *device under test*), gera estímulo e observa saídas. Não é sintetizável: aqui vale tudo.

```verilog
`timescale 1ns/1ps     // unidade de tempo / precisão

module tb_RV32i;
    reg clk, rst, enable;
    wire [31:0] pc_out, out_instruction;

    RV32i dut (.clk(clk), .rst(rst), .enable(enable),
               .pc_out(pc_out), .out_instruction(out_instruction));
```
Entradas do DUT são `reg` (você as dirige); saídas são `wire`.

## Clock
```verilog
initial begin
    clk = 0;
    forever #5 clk = ~clk;   // meio período = 5ns → clock de 10ns / 100MHz
end
```
`#5` é atraso de 5 unidades de tempo (`timescale`). `forever` roda até o `$finish`.

## Estímulo
`initial` executa uma vez, do tempo zero:
```verilog
initial begin
    $readmemb(prog_file, dut.im.instruction_memory);
    dut.reg_bank.registers[1] = 32'hFFFFFFFA;   // -6, para testar comparação com sinal
    rst = 1; enable = 0;
    #20;
    rst = 0; enable = 1;
    #1000;
    $finish;
end
```
Pulso de reset de 20ns antes de liberar o processador. `$finish` encerra a simulação.

## Tarefas de sistema úteis
- `$display("PC=%h inst=%b", pc, instr)` — imprime uma vez. Formatos: `%h` hexa, `%b` binário, `%d` decimal, `%0t` tempo, `%0s` string.
- `$monitor(...)` — reimprime automaticamente sempre que um dos argumentos muda.
- `$time` — tempo atual da simulação.
- `$readmemb` / `$readmemh` — carrega arquivo na memória, ver [10 - Memórias e arrays](Verilog-10-Memorias-e-arrays).
- `$dumpfile("sim.vcd"); $dumpvars(0, tb_RV32i);` — grava as formas de onda para o GTKWave.

## Plusargs — trocar o programa sem recompilar
```verilog
reg [1023:0] prog_file;
if (!$value$plusargs("prog=%s", prog_file))
    prog_file = "testBenchs/binarios/mul/mul_big.bin";   // padrão
```
Na linha de comando: `vvp sim.vvp +prog=outro.bin`. Muito melhor que editar o testbench a cada teste.

## Observador contínuo
Um `always @(posedge clk)` no testbench pode decodificar e imprimir o que está passando no pipeline:
```verilog
always @(posedge clk) begin
    case (dut.IF_ID.opcode)
        7'b0110011: tipo = "R";
        7'b1100011: tipo = "B";
        default:    tipo = "?";
    endcase
    if (!rst && enable) $display("t=%0t tipo=%0s pc=%h", $time, tipo, pc_out);
end
```

Próximo: [13 - Simulação com Icarus Verilog](Verilog-13-Simulacao-com-Icarus-Verilog)
