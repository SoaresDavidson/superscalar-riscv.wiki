# 03 - Vetores, literais e bits

## Declaração de vetor
```verilog
wire [31:0] instruction;  // 32 bits, MSB é o 31
wire [4:0]  rs1;          // 5 bits — endereço de registrador
```
O intervalo `[31:0]` (big-endian, decrescente) é a convenção universal. Use sempre ela.

## Fatiamento (slicing)
Decodificar uma instrução RISC-V é puro fatiamento — `IF_ID.v`:
```verilog
assign opcode = register[6:0];
assign rd     = register[11:7];
assign rs1    = register[19:15];
assign funct3 = register[14:12];
```
Selecionar um bit só: `opcode[3]` (usado em `RV32i.v` para distinguir `jal` de `jalr`).

## Literais
Formato: `<largura>'<base><valor>`
```verilog
32'b0            // 32 bits, binário, zero
5'b00000         // registrador x0
7'b0110011       // opcode tipo R
32'hFFFFFFFA     // -6 em complemento de 2
4'b1001          // código de operação da ULA
```
Bases: `b` binário, `h` hexa, `d` decimal, `o` octal.

**Sempre dimensione o literal.** Escrever `0` em vez de `32'b0` funciona, mas comparações e concatenações com literais sem largura produzem surpresas.

## Largura importa
Verilog não reclama se você conectar um sinal de 4 bits a uma porta de 8 bits — ele estende ou trunca em silêncio. Conferir larguras é responsabilidade sua. Veja [14 - Erros comuns](Verilog-14-Erros-comuns).

Próximo: [04 - Lógica combinacional](Verilog-04-Logica-combinacional)
