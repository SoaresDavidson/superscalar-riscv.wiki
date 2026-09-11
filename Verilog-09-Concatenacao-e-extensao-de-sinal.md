# 09 - Concatenação e extensão de sinal

## Concatenação `{ }`
Junta bits, do MSB para o LSB:
```verilog
assign imm_S = {register[31:25], register[11:7]};              // 7+5 = 12 bits
assign imm_B = {register[31], register[7], register[30:25], register[11:8]};
```
Montar os imediatos do RISC-V é só isso: pegar campos espalhados na instrução e grudar na ordem certa (`IF_ID.v`).

Também serve para empacotar uma estrutura em um vetor único — o BTB guarda uma entrada inteira assim:
```verilog
buffer[idx] <= {IFID_pc, target_address, 2'b00, 1'b1};  // 32+32+2+1 = 67 bits
```
e lê de volta com fatiamento: `buffer[idx][34:3]` é o target. Sempre comente o layout, como o projeto faz: `// pc[66:35], target[34:3], state[2:1], valid[0]`.

## Replicação `{N{x}}`
Repete um padrão N vezes. É assim que se faz extensão de sinal:
```verilog
data = { {24{r_byte[7]}}, r_byte };   // lb  — replica o bit 7 vinte e quatro vezes
data = { 24'b0, r_byte };             // lbu — preenche com zero
data = { {16{r_half[15]}}, r_half };  // lh
```
(`main_memory.v`)

Essa é a diferença exata entre `lb`/`lbu` e `lh`/`lhu`: sign extension contra zero extension.

## Confira a soma
A largura do resultado é a soma das partes. `{24 + 8} = 32` — bateu. Se não bater, Verilog trunca ou completa com zero em silêncio, sem aviso.

Próximo: [10 - Memórias e arrays](Verilog-10-Memorias-e-arrays)
