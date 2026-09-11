# 13 - Simulação com Icarus Verilog

Fluxo em dois passos: **compilar** com `iverilog`, **rodar** com `vvp`.

```bash
iverilog -g2012 -o sim.vvp -s tb_RV32i verilog_code/*.v testBenchs/tb_RV32i.v
vvp sim.vvp +prog=testBenchs/binarios/Branchs/blt.bin
```

- `-g2012` — habilita SystemVerilog 2012 (necessário para os arquivos `.sv`).
- `-s <topo>` — define o módulo topo, aqui o testbench.
- `-o` — nome do executável de simulação.
- `+prog=...` — plusarg lido pelo testbench, ver [12 - Testbench](Verilog-12-Testbench).

## Makefile do projeto
```makefile
TB   ?= tb_RV32i
PROG ?= testBenchs/binarios/mul/mul_big.bin

SRCS := $(filter-out verilog_code/convertido.v verilog_code/netlist_mapeada.v, \
          $(wildcard verilog_code/*.v) $(wildcard verilog_code/*.sv))
SRCS += testBenchs/$(TB).v

$(VVP): $(SRCS)
	iverilog $(IVFLAGS) -o $@ -s $(TB) $(SRCS)
run: $(VVP)
	vvp $(VVP) +prog=$(PROG) +mem=$(MEM)
```
Uso:
```bash
make                                        # roda o testbench completo
make PROG=testBenchs/binarios/Branchs/beq.bin
make TB=tb_ID_EX                            # testa um módulo isolado
make wave                                   # abre as ondas no GTKWave
make clean
```
O `filter-out` existe porque as netlists sintetizadas (`convertido.v`, `netlist_mapeada.v`) redefinem os mesmos módulos — compilar as duas versões juntas dá erro de módulo duplicado.

## Formas de onda
No testbench:
```verilog
initial begin
    $dumpfile("sim.vcd");
    $dumpvars(0, tb_RV32i);   // 0 = todos os níveis da hierarquia
end
```
Depois: `gtkwave sim.vcd`. É a ferramenta certa para depurar pipeline — dá para ver a bolha e o flush acontecendo ciclo a ciclo.

## Testbench por módulo
O projeto tem um por registrador de estágio (`tb_IF_ID.v`, `tb_ID_EX.v`, ...). Testar o módulo isolado antes de integrar economiza horas: se o `IF_ID` decodifica errado, o processador inteiro erra e você procura no lugar errado.

Próximo: [14 - Erros comuns](Verilog-14-Erros-comuns)
