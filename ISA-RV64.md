# ISA RV64IM — referência de instruções

Tabela das instruções que o núcleo implementa, extraída do **RISC-V Reference Card** ("Green Card") de Patterson & Hennessy, *Computer Organization and Design: RISC-V Edition* ([PDF, 2018-12-13](http://www.riscbook.com/greencard-20181213.pdf)). O núcleo é **RV64IM** (sem C, sem A/F/D/V, sem privilegiadas além do necessário para exceções).

> A subseção [O que muda de RV32 para RV64](#o-que-muda-de-rv32-para-rv64) responde à dúvida principal: **o formato continua de 32 bits e os 6 formatos não mudam**.

---

## Formatos de instrução (32 bits)

Idênticos em RV32 e RV64. Os campos ficam sempre nos mesmos bits (ver decisão 3 em [[Decisoes-de-Projeto]]).

| Formato | 31:25 | 24:20 | 19:15 | 14:12 | 11:7 | 6:0 |
|---|---|---|---|---|---|---|
| **R** | `funct7` | `rs2` | `rs1` | `funct3` | `rd` | `opcode` |
| **I** | `imm[11:0]` | | `rs1` | `funct3` | `rd` | `opcode` |
| **S** | `imm[11:5]` | `rs2` | `rs1` | `funct3` | `imm[4:0]` | `opcode` |
| **B** | `imm[12\|10:5]` | `rs2` | `rs1` | `funct3` | `imm[4:1\|11]` | `opcode` |
| **U** | `imm[31:12]` | | | | `rd` | `opcode` |
| **J** | `imm[20\|10:1\|11\|19:12]` | | | | `rd` | `opcode` |

Imediatos têm extensão de sinal até `XLEN` bits (64 no RV64).

## Opcodes principais (`instr[6:0]`)

| Opcode | Nome | Instruções |
|---|---|---|
| `0110111` | LUI | `LUI` |
| `0010111` | AUIPC | `AUIPC` |
| `1101111` | JAL | `JAL` |
| `1100111` | JALR | `JALR` |
| `1100011` | BRANCH | `BEQ` … `BGEU` |
| `0000011` | LOAD | `LB` … `LWU`, `LD` |
| `0100011` | STORE | `SB` … `SW`, `SD` |
| `0010011` | OP-IMM | `ADDI` … `SRAI` |
| `0110011` | OP | `ADD` … `AND`, e M (`MUL` … `REMU`) |
| **`0011011`** | **OP-IMM-32** | **`ADDIW`, `SLLIW`, `SRLIW`, `SRAIW`** (só RV64) |
| **`0111011`** | **OP-32** | **`ADDW`, `SUBW`, `SLLW`, `SRLW`, `SRAW`**, e M (`MULW`, `DIVW`, `DIVUW`, `REMW`, `REMUW`) (só RV64) |
| `0001111` | MISC-MEM | `FENCE`, `FENCE.I` |
| `1110011` | SYSTEM | `ECALL`, `EBREAK`, CSRs |

---

## RV64I — inteiro base

Coluna **RV64I** = presente em RV32I e RV64I com a mesma codificação (opera em 64 bits no RV64). Coluna **+RV64I** = instrução nova, só no RV64.

### Shifts

| Instrução | Fmt | RV64I | +RV64I (palavra de 32 bits) |
|---|---|---|---|
| Shift Left Logical | R | `SLL rd,rs1,rs2` | `SLLW rd,rs1,rs2` |
| Shift Left Logical Imm | I | `SLLI rd,rs1,shamt` | `SLLIW rd,rs1,shamt` |
| Shift Right Logical | R | `SRL rd,rs1,rs2` | `SRLW rd,rs1,rs2` |
| Shift Right Logical Imm | I | `SRLI rd,rs1,shamt` | `SRLIW rd,rs1,shamt` |
| Shift Right Arithmetic | R | `SRA rd,rs1,rs2` | `SRAW rd,rs1,rs2` |
| Shift Right Arithmetic Imm | I | `SRAI rd,rs1,shamt` | `SRAIW rd,rs1,shamt` |

### Aritméticas

| Instrução | Fmt | RV64I | +RV64I |
|---|---|---|---|
| ADD | R | `ADD rd,rs1,rs2` | `ADDW rd,rs1,rs2` |
| ADD Immediate | I | `ADDI rd,rs1,imm` | `ADDIW rd,rs1,imm` |
| SUBtract | R | `SUB rd,rs1,rs2` | `SUBW rd,rs1,rs2` |
| Load Upper Imm | U | `LUI rd,imm` | |
| Add Upper Imm to PC | U | `AUIPC rd,imm` | |

### Lógicas e comparação

| Instrução | Fmt | Mnemônico |
|---|---|---|
| XOR / XOR Imm | R / I | `XOR rd,rs1,rs2` / `XORI rd,rs1,imm` |
| OR / OR Imm | R / I | `OR rd,rs1,rs2` / `ORI rd,rs1,imm` |
| AND / AND Imm | R / I | `AND rd,rs1,rs2` / `ANDI rd,rs1,imm` |
| Set < / Set < Imm | R / I | `SLT rd,rs1,rs2` / `SLTI rd,rs1,imm` |
| Set < Unsigned / Imm | R / I | `SLTU rd,rs1,rs2` / `SLTIU rd,rs1,imm` |

### Desvios e saltos

| Instrução | Fmt | Mnemônico |
|---|---|---|
| Branch = / ≠ | B | `BEQ rs1,rs2,imm` / `BNE rs1,rs2,imm` |
| Branch < / ≥ | B | `BLT rs1,rs2,imm` / `BGE rs1,rs2,imm` |
| Branch < / ≥ Unsigned | B | `BLTU rs1,rs2,imm` / `BGEU rs1,rs2,imm` |
| Jump & Link | J | `JAL rd,imm` |
| Jump & Link Register | I | `JALR rd,rs1,imm` |

### Loads e stores

| Instrução | Fmt | RV64I | +RV64I |
|---|---|---|---|
| Load Byte / Byte Unsigned | I | `LB` / `LBU rd,rs1,imm` | |
| Load Halfword / Half Unsigned | I | `LH` / `LHU rd,rs1,imm` | |
| Load Word | I | `LW rd,rs1,imm` (estende sinal até 64 bits) | `LWU rd,rs1,imm` (estende com zero) |
| Load Doubleword | I | | `LD rd,rs1,imm` |
| Store Byte / Halfword | S | `SB` / `SH rs1,rs2,imm` | |
| Store Word | S | `SW rs1,rs2,imm` | |
| Store Doubleword | S | | `SD rs1,rs2,imm` |

### Sincronização e ambiente

| Instrução | Fmt | Mnemônico |
|---|---|---|
| Synch thread | I | `FENCE` |
| Synch Instr & Data | I | `FENCE.I` |
| Environment CALL / BREAK | I | `ECALL` / `EBREAK` |

### CSR (Zicsr)

`CSRRW`, `CSRRS`, `CSRRC` (`rd,csr,rs1`) e `CSRRWI`, `CSRRSI`, `CSRRCI` (`rd,csr,imm`), todas formato I. Retorno de trap: `MRET` (R), `SRET` (R); `WFI` (R); `SFENCE.VMA rs1,rs2` (R).

> As instruções de CSR e privilegiadas só entram quando as exceções forem especificadas (ver [[Pipeline-Control]]).

---

## RV64M — multiplicação e divisão

Todas formato R, `funct7 = 0000001`.

| Instrução | RV32M (opcode OP `0110011`) | +RV64M (opcode OP-32 `0111011`) |
|---|---|---|
| MULtiply | `MUL rd,rs1,rs2` (`funct3=000`) | `MULW rd,rs1,rs2` (`000`) |
| MULtiply High | `MULH rd,rs1,rs2` (`001`) | |
| MULtiply High Sign/Uns | `MULHSU rd,rs1,rs2` (`010`) | |
| MULtiply High Uns | `MULHU rd,rs1,rs2` (`011`) | |
| DIVide | `DIV rd,rs1,rs2` (`100`) | `DIVW rd,rs1,rs2` (`100`) |
| DIVide Unsigned | `DIVU rd,rs1,rs2` (`101`) | `DIVUW rd,rs1,rs2` (`101`) |
| REMainder | `REM rd,rs1,rs2` (`110`) | `REMW rd,rs1,rs2` (`110`) |
| REMainder Unsigned | `REMU rd,rs1,rs2` (`111`) | `REMUW rd,rs1,rs2` (`111`) |

> O card omite `DIVUW` na coluna +RV64M e diz que o RVM ganha 4 instruções; a especificação define 5 (`MULW`, `DIVW`, `DIVUW`, `REMW`, `REMUW`). A tabela acima segue a especificação.

Divisão continua **fora do escopo inicial** (decisão 1), embora a codificação esteja listada aqui.

---

## O que muda de RV32 para RV64

1. **Largura:** `x0`–`x31` e o PC passam a 64 bits (`XLEN = 64`). `x0` continua constante zero. A instrução continua com 32 bits, então o bundle de `N` instruções continua sendo um bloco alinhado de `4N` bytes.
2. **Shifts:** `shamt` tem **6 bits** (`instr[25:20]`). Nos shifts imediatos do OP-IMM, `funct7` (7 bits) vira `funct6` (`instr[31:26]`): `SLLI` e `SRLI` usam `000000`, `SRAI` usa `010000`. Nos shifts por registrador, só `rs2[5:0]` conta.
3. **Instruções `W`:** operam nos 32 bits baixos de `rs1`/`rs2` e **estendem o sinal** do resultado de 32 bits até 64. Nos shifts imediatos `W`, `shamt` volta a ter 5 bits (`instr[24:20]`) e `funct7` é usado como no RV32.
4. **Loads/stores:** `LD` e `SD` acessam 8 bytes, `LWU` carrega 4 bytes com extensão de zero, `LW` passa a estender sinal até 64 bits. Acesso desalinhado continua gerando exceção (decisão 8).
5. **Sem mudança:** `AND`/`OR`/`XOR`/`SLT*`, `BEQ`…`BGEU`, `LUI`, `AUIPC`, `JAL`, `JALR`. Mesma codificação, operando em 64 bits. `LUI` e `AUIPC` estendem o sinal do imediato de 32 bits até 64.

### Efeito sobre o hardware

| Bloco | Efeito |
|---|---|
| ALU | 64 bits, mais as variantes `W` (truncar a 32 e estender o sinal) |
| Deslocador | `shamt` de 6 bits (ou 5 nas variantes `W`) |
| Comparador de desvio | 64 bits |
| AGU | somador de 64 bits (`rs1 + imm12`) |
| PC / BTB / RAS | alvos de 64 bits |
| Multiplicador | produto de 128 bits para `MULH*`; o `MulPipelined32Bits` do pipeline escalar **não serve** como está (afeta a decisão 11) |
| Banco de registradores, ROB, estações de reserva | `data[XLEN-1:0]` com `XLEN = 64`, sem estrutura nova |

---

## Convenção de chamada (ABI)

| Registrador | Nome ABI | Salvo por |
|---|---|---|
| `x0` | `zero` | — |
| `x1` | `ra` | chamador |
| `x2` | `sp` | chamado |
| `x3` | `gp` | — |
| `x4` | `tp` | — |
| `x5`–`x7` | `t0`–`t2` | chamador |
| `x8` | `s0`/`fp` | chamado |
| `x9` | `s1` | chamado |
| `x10`–`x11` | `a0`–`a1` | chamador |
| `x12`–`x17` | `a2`–`a7` | chamador |
| `x18`–`x27` | `s2`–`s11` | chamado |
| `x28`–`x31` | `t3`–`t6` | chamador |

## Pseudoinstruções mais usadas

| Pseudo | Expande para |
|---|---|
| `BEQZ rs,imm` | `BEQ rs,x0,imm` |
| `J imm` | `JAL x0,imm` |
| `MV rd,rs` | `ADDI rd,rs,0` |
| `RET` | `JALR x0,0(ra)` |

---

## Fonte

- Patterson & Hennessy, *Computer Organization and Design: RISC-V Edition* — RISC-V Reference Card.
- Card: <http://www.riscbook.com/greencard-20181213.pdf>
- Opcodes, `funct3` e `funct7` **não** vêm do card (ele não traz codificações binárias). Foram escritos de memória a partir da especificação RISC-V não privilegiada e **ainda não foram conferidos** contra o PDF da especificação; conferir antes de escrever o decoder.
