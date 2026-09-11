# 14 - Erros comuns

Checklist rápido quando a simulação dá errado.

## Saída `x` (indefinido)
- Registrador nunca inicializado nem resetado. Em `IF_ID.v`, o `rst` zera `register` mas não `pc_out_reg` — na simulação isso aparece como `x` até a primeira escrita.
- Memória lida antes do `$readmemb`.
- Duas fontes dirigindo o mesmo `wire`.

## Saída `z` (alta impedância)
Fio declarado e nunca conectado. Quase sempre é erro de digitação em nome de porta — use `` `default_nettype none `` ([01 - Módulos e portas](Verilog-01-Modulos-e-portas)) e vira erro de compilação.

## Comparação com sinal errada
`-6 < 4` dá **falso** sem `$signed`. Causa clássica de `BLT` funcionando e `BGE` não. Ver [08 - Operadores](Verilog-08-Operadores).

## Latch onde devia ser combinacional
Falta de `default`/`else`. Cure com valores padrão no topo do `always @(*)` — ver [07 - case, if e latches acidentais](Verilog-07-case-if-e-latches-acidentais).

## Pipeline com dado "correndo" demais
Uso de `=` em bloco sequencial. Sempre `<=` no `posedge` — ver [06 - Blocking vs Non-blocking](Verilog-06-Blocking-vs-Non-blocking).

## Largura de sinal incompatível
Verilog trunca ou estende em silêncio. Confira a soma das partes em toda concatenação ([09 - Concatenação e extensão de sinal](Verilog-09-Concatenacao-e-extensao-de-sinal)).

## Módulo duplicado no iverilog
Compilar o RTL junto com a netlist sintetizada. É o motivo do `filter-out` no Makefile ([13 - Simulação com Icarus Verilog](Verilog-13-Simulacao-com-Icarus-Verilog)).

## Simulação não termina / não imprime nada
Falta `$finish`, ou o `forever` do clock roda sozinho sem estímulo. Confira se o reset foi liberado e se `enable` subiu.

## Boas práticas que evitam tudo isso
- Um módulo por arquivo, mesmo nome.
- `` `default_nettype none `` no topo de todo arquivo.
- `` `timescale `` só no testbench.
- Conexão por nome na instanciação.
- Valor padrão no início de todo `always @(*)`.
- `=` em combinacional, `<=` em sequencial. Sem exceção.
- Testbench por módulo antes de integrar.

Volta ao [índice da trilha](Verilog).
