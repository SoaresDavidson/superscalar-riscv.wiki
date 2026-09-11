# 11 - Instanciação de módulos

Instanciar é **colocar uma cópia física** do componente no circuito, não chamar uma função. Duas instâncias = dois circuitos.

```verilog
ULA alu (
    .A(ULA_A),           // .porta_do_modulo(sinal_local)
    .B(ULA_B),
    .ula_op(operation),
    .C(ULA_C),
    .ULA_zero(ULA_zero)
);
```
Sintaxe: `NomeDoModulo nome_da_instancia ( conexões );`

## Sempre conecte por nome
Existe conexão posicional (`ULA alu (A, B, op, C, z);`), mas **não use**. Por nome é imune a reordenação de portas e legível em módulos com 20 portas, como os registradores de estágio do pipeline.

## Expressões nas portas
Portas de entrada aceitam expressão direta — `RV32i.v` faz isso bastante:
```verilog
.Jump((branch_tomado && branch) || jump),
.Target($signed(imm_gen_output) + ((jump && ~opcode[3]) ? forwarding_rs1 : IFID_pc)),
```
Funciona, e evita declarar fios intermediários. Em compensação esconde lógica dentro da lista de conexões — use com moderação e comente o porquê.

Portas de **saída** só podem ser conectadas a `wire`, nunca a uma expressão.

## O topo é só fiação
`RV32i.v` segue a receita: declara todos os `wire` no início agrupados por estágio (`//IF/ID`, `//ID/EX`, ...) e depois instancia os módulos na ordem do datapath. Ler o topo de cima para baixo é percorrer o pipeline.

## Caminho hierárquico
Do testbench dá para alcançar o interior da hierarquia com ponto:
```verilog
dut.im.instruction_memory      // memória dentro da instância im dentro de dut
dut.reg_bank.registers[1]
dut.IF_ID.opcode
```
Ótimo para teste, proibido em código sintetizável.

Próximo: [12 - Testbench](Verilog-12-Testbench)
