# Decode

> **Status:** especificação do estágio implementado. Itens marcados
> **em aberto** não devem ser implementados até decisão.
>
> Esta página substitui a versão anterior, que descrevia instruções de **64
> bits de comprimento** e um campo `rs3` — contrariando as decisões 1 e 3. A
> instrução tem 32 bits; o *dado* tem 64.

Estágio que traduz instruções brutas vindas do [[Fetch]] em micro-operações
(`uop_t`) consumidas pelo [[Register-Rename]]. Decodifica `WIDTH` instruções
por ciclo e, por decisão 3, **também resolve as dependências dentro do
bundle**.

Referência conceitual: Shen & Lipasti, cap. 4 (organização superescalar) e
5.1 (fluxo de instruções); Smith & Sohi, seção de decodificação paralela.

---

## 1. Papel do estágio

O Decode faz quatro coisas:

1. **Extrai campos** da instrução de 32 bits — opcode, especificadores de
   registrador, `funct3`/`funct7`, imediato.
2. **Classifica** a instrução em uma micro-operação: classe de unidade
   funcional, operação, seleção de operandos.
3. **Sinaliza `has_dest`** e a validade de `rs1`/`rs2`, para que o Rename
   saiba o que consultar e o que alocar.
4. **Resolve as dependências intra-bundle** (decisão 3): para cada fonte de
   cada slot, qual slot anterior do mesmo bundle é o escritor mais próximo.

O que o Decode **não** faz:

- Não aloca tags, não consulta o mapa de renomeação, não conhece a variante de
  rename adotada. O Decode fala apenas em **registradores arquiteturais**
  (`x0`–`x31`), nunca em tags.
- Não lê valores de registrador.
- Não detecta dependências contra instruções de bundles **anteriores** — isso
  é o mapa de renomeação, e é do [[Register-Rename]].
- Não calcula alvos de desvio condicional, exceto na extensão da §10.

---

## 2. Parâmetros

| Parâmetro | Default | Significado |
|---|---|---|
| `WIDTH` | 3 | instruções decodificadas por ciclo (decisão 2) |

`WIDTH` é o **único** parâmetro. `XLEN` **não** é parâmetro deste módulo: vem
de `execute_pkg::XLEN`, como em `alu.sv` e `agu.sv`. O motivo é concreto: os
campos `pc` e `imm` do `uop_t` são do tipo `xlen_t`, fixo na largura do
*pacote*. Se `XLEN` fosse sobrescritível no módulo, as portas ficariam com uma
largura e o struct com outra, sem erro em lugar nenhum. Um `XLEN` de módulo
também disparava `VARHIDDEN` no Verilator, por sombrear o do pacote.

`WIDTH` nunca aparece como literal no RTL. Todo vetor de slot é
`[WIDTH-1:0]` e todo laço é `for (int i = 0; i < WIDTH; i++)`.

---

## 3. ISA decodificada

**RV64I, sem extensão M e sem extensão C** (decisões 1 e 11). São **52
instruções**. Não há multiplicador nem divisor no núcleo, então `MUL`, `MULH`,
`MULHSU`, `MULHU`, `MULW` e toda a família `DIV`/`REM` são **ilegais** — não
"não implementadas": o Decode as marca `illegal = 1` como qualquer encoding
desconhecido. Tabela completa de codificações em [[ISA-RV64]].

Como a extensão C está fora, **toda instrução tem exatamente 32 bits e está
alinhada em 4 bytes**. Os `WIDTH` slots de um bundle ficam em offsets
conhecidos em tempo de elaboração, e a *tradução* dos slots é completamente
paralela. A única parte serial do estágio é o cálculo de dependências
intra-bundle (§8) e, se adotada, a máscara de kill da §10.

---

## 4. Interface

```systemverilog
module decode
  import execute_pkg::*;
#(
  parameter int WIDTH = 3
) (
  input  logic                          clk,
  input  logic                          reset,  // síncrono, ativo-alto
  input  logic                          flush,  // cancela estado especulativo

  // --- entrada: Fetch -> Decode -------------------------------------------
  input  logic                          in_valid,
  output logic                          in_ready,
  input  logic [WIDTH-1:0]              in_slot_valid,
  input  logic [WIDTH-1:0][31:0]        in_inst,
  input  logic [WIDTH-1:0][XLEN-1:0]    in_pc,

  // --- saída: Decode -> Register Rename / Dispatch ------------------------
  output logic                          out_valid,
  input  logic                          out_ready,
  output uop_t [WIDTH-1:0]              out_uop,

  // dependências intra-bundle, one-hot por slot -- ver §8
  output logic [WIDTH-1:0][WIDTH-1:0]   out_dep_rs1,
  output logic [WIDTH-1:0][WIDTH-1:0]   out_dep_rs2,
  output logic [WIDTH-1:0][WIDTH-1:0]   out_dep_rd,

  // --- redirecionamento de JAL (decisão 7) -- ver §10 ---------------------
  output logic                          redirect_valid,
  output logic [XLEN-1:0]               redirect_pc,
  output logic [WIDTH-1:0]              out_slot_kill
);
```

Não há `PROD_BITS`: as máscaras de dependência são one-hot de `WIDTH` bits, e
não índices binários de produtor. Isso custa `WIDTH` bits por fonte em vez de
`$clog2(WIDTH)`, e em troca é **exatamente** o formato que o `PRFRename`
consome, sem conversão no Dispatch. Ver §8.

### Handshake

`valid`/`ready` em ambos os lados; a transferência ocorre no ciclo em que os
dois estão altos.

- `in_ready` é alto quando o estágio pode aceitar um bundle novo.
- Back-pressure do Rename/Dispatch (`out_ready` baixo) propaga para
  `in_ready`.
- **A saída é tudo ou nada** (decisão 15): o bundle inteiro é aceito ou
  nenhum slot é. Não existe aceitação parcial de prefixo, porque as
  dependências de §8 foram calculadas para o bundle como um todo e deixariam
  de valer se os slots fossem reapresentados deslocados.
- A **entrada**, por outro lado, pode vir parcialmente válida:
  `in_slot_valid` com zeros à direita indica que o Fetch trouxe menos de
  `WIDTH` instruções (fim de linha de cache, redirecionamento). Slots
  inválidos produzem `uop.valid = 0` e não participam do cálculo de
  dependências.

### Reset e flush

- `reset` síncrono ativo-alto zera todo estado de pipeline do estágio;
  `out_valid` vai a 0.
- `flush` tem o mesmo efeito sobre o conteúdo em voo, sem zerar configuração.
- `flush` tem **precedência sobre o handshake**: um bundle não é propagado
  mesmo que `in_valid && in_ready` tenham sido altos no ciclo.

---

## 5. Tipo de saída: `uop_t`

Um `uop_t` por slot.

Vive em **`rtl/execute/execute_pkg.sv`**, o pacote único do núcleo
(`AGENTS.md`). Não existe mais um `core_pkg.sv`: manter dois pacotes fazia os
dois declararem `ALU_ADD`, `ALU_SUB`, `ALU_SLL`… e o Dispatch, que precisa dos
dois ao mesmo tempo, colidia.

| Campo | Largura | Significado |
|---|---|---|
| `valid` | 1 | slot carrega instrução no caminho certo |
| `pc` | `XLEN` | PC da instrução (usado por `AUIPC`, `JAL`, desvios, exceções) |
| `op` | `exec_op_t` | a operação; a FU sai de `fu_of(op)` |
| `use_imm` | 1 | segundo operando é `imm` (1) ou `rs2` (0) |
| `imm` | `XLEN` | imediato já montado e estendido; `shamt` nos shifts |
| `rs1`, `rs1_valid` | 5 + 1 | fonte 1 arquitetural |
| `rs2`, `rs2_valid` | 5 + 1 | fonte 2 arquitetural |
| `rd`, `has_dest` | 5 + 1 | destino arquitetural (nome conforme decisão 14) |
| `is_jal` | 1 | o Decode já redirecionou o Fetch por este slot (§10.1) |
| `serializing` | 1 | executa só como instrução mais antiga, pipeline drenado |
| `illegal` | 1 | encoding não reconhecido |

**Um campo `op` no lugar de seis.** O `exec_op_t` já carrega tudo o que a
versão anterior espalhava em `uop_class`, `alu_op`, `mul_op`, `br_op`,
`mem_size`, `mem_unsigned` e `word_op`:

| Campo antigo | Onde foi |
|---|---|
| `uop_class` | `fu_of(op)` → `FU_ALU` / `FU_BRANCH` / `FU_AGU` / `FU_NONE` |
| `alu_op`, `br_op` | o próprio `op` (`ALU_*`, `BR_*`) |
| `mul_op` | removido — decisão 11, não há multiplicador |
| `mem_size`, `mem_unsigned` | o próprio `op`: `AGU_LB` x `AGU_LBU` x `AGU_LD` |
| `word_op` | o próprio `op`: `ALU_ADDW` x `ALU_ADD` |
| `op_a_sel`, `op_b_sel` | `use_imm`; `OPA_PC` virou `ALU_AUIPC` e `OPA_ZERO` virou `ALU_LUI` |

O ganho não é só tamanho: o `uop_t` fica quase campo-a-campo igual ao
`fu_req_t`, então o Dispatch monta a requisição **copiando** campos, sem
traduzir enum nenhum.

Os casos especiais são absorvidos pelo próprio `op`:

| Instrução | `op` | `use_imm` | Observação |
|---|---|---|---|
| `LUI` | `ALU_LUI` | 1 | resultado **é** o imediato |
| `AUIPC` | `ALU_AUIPC` | 1 | resultado é `pc + imm` |
| `ADDI` | `ALU_ADD` | 1 | |
| `ADD` | `ALU_ADD` | 0 | |
| `JAL` | `ALU_PC4` | 0 | só grava `pc + 4`; o alvo já foi resolvido aqui |
| `JALR` | `BR_JALR` | 1 | alvo e link vêm da Branch Unit |
| `FENCE`, `ECALL`, CSR | `OP_NONE` | 0 | sem FU; `illegal = 0` os distingue de um encoding ruim |

`ALU_PC4` é novo no `exec_op_t`. `JAL` não passa pelo Execute (decisão 7), mas
ainda precisa escrever o valor de link em `rd`, e a ALU é onde isso cabe — a
Branch Unit já está ocupada calculando o alvo do `JALR`. **Acréscimo de
contrato: precisa do aval do dono do Execute.**

### `serializing`

Por decisão 10, `csrrw`, `ecall`, `fence.i` e `mret` executam apenas quando
são a instrução mais antiga em voo, com o pipeline drenado. O Decode é quem
identifica isso, pelo opcode e `funct3`, e marca a flag. O consumo da flag é
do [[Pipeline-Control]].

`FENCE` também sai com `serializing = 1`. Isso é a leitura **conservadora**
enquanto a decisão 9 está em aberto: drenar a fila de stores nunca está
errado, tratar o fence como nop só está certo se o grupo decidir assim.
Baixar essa flag depois é otimização; levantá-la depois seria correção de bug.

### Independência da variante de rename

O `uop_t` não contém nenhum campo de tag, índice de PRF, índice de ROB ou
ponteiro de reservation station. Carrega apenas especificadores
arquiteturais — a tag ainda **não existe** neste ponto do pipeline, é o
[[Register-Rename]] que a produz. Qualquer variante em `rtl/rename/` consome
esse tipo sem alteração.

É também por isso que `rd`/`has_dest` do `uop_t` têm 5 bits, enquanto o
`dst_tag` do `fu_req_t` tem `TAG_W`: são coisas diferentes, e o Dispatch
substitui um pelo outro ao montar a requisição.

---

## 6. Comportamento: extração de campos

Por decisão 3, os campos de registrador ocupam **sempre a mesma posição** em
todos os formatos onde existem. A extração é incondicional, sem mux:

```systemverilog
opcode = inst[6:0];
rd     = inst[11:7];
funct3 = inst[14:12];
rs1    = inst[19:15];
rs2    = inst[24:20];
funct7 = inst[31:25];
```

Mapa dos seis formatos (idênticos em RV32 e RV64):

```
        31      25 24   20 19   15 14    12 11      7 6        0
R:    [ funct7   ][ rs2  ][ rs1  ][ funct3][   rd    ][ opcode ]
I:    [    imm[11:0]     ][ rs1  ][ funct3][   rd    ][ opcode ]
S:    [ imm[11:5]][ rs2  ][ rs1  ][ funct3][imm[4:0] ][ opcode ]
B:    [imm[12|10:5]][rs2 ][ rs1  ][ funct3][imm[4:1|11]][opcode]
U:    [        imm[31:12]                 ][   rd    ][ opcode ]
J:    [    imm[20|10:1|11|19:12]          ][   rd    ][ opcode ]
```

Validade por formato:

| Formato | `rs1_valid` | `rs2_valid` | `has_dest` |
|---|---|---|---|
| R | 1 | 1 | 1 |
| I | 1 | 0 | 1 |
| S | 1 | 1 | 0 |
| B | 1 | 1 | 0 |
| U | 0 | 0 | 1 |
| J | 0 | 0 | 1 |

Conforme decisão 3, `has_dest` sai **só do opcode**: stores (`S`) e desvios
(`B`) não escrevem, todo o resto escreve. Não é preciso decodificar
`funct3`/`funct7` para isso — o que tira esse sinal do caminho longo.

---

## 7. Comportamento: montagem do imediato

Bit de sinal é sempre `inst[31]`. Extensão até `XLEN = 64`:

```systemverilog
imm_i = {{52{inst[31]}}, inst[31:20]};
imm_s = {{52{inst[31]}}, inst[31:25], inst[11:7]};
imm_b = {{51{inst[31]}}, inst[31], inst[7], inst[30:25], inst[11:8], 1'b0};
imm_u = {{32{inst[31]}}, inst[31:12], 12'b0};
imm_j = {{43{inst[31]}}, inst[31], inst[19:12], inst[20], inst[30:21], 1'b0};
```

Pontos de atenção, cada um já responsável por bug conhecido em projetos
semelhantes:

- **`imm_b` e `imm_j` terminam em `1'b0`.** Desvios e saltos endereçam
  múltiplos de 2 bytes; o bit 0 do deslocamento é implícito e **não é
  codificado**. Omiti-lo faz o processador saltar metade da distância.
- **`imm_u` estende sinal.** Em RV64, `LUI` e `AUIPC` estendem o sinal do
  imediato de 32 bits até 64 — não é extensão de zero.
- **Shifts imediatos não usam `imm_i`.** Ver §9.3.

---

## 8. Comportamento: dependências intra-bundle

Por decisão 3, esta lógica mora no Decode, e o [[Register-Rename]] recebe as
dependências já resolvidas — **o rename não compara números de registrador**
entre slots.

São **três** máscaras, uma por registrador que o rename precisa encadear:
`out_dep_rs1`, `out_dep_rs2` e `out_dep_rd`. Cada uma tem `WIDTH` bits por
slot e é **one-hot**:

> Para o slot `i` e o registrador `r`, o bit `j` da máscara está ligado quando
> `j` é o **maior** índice com `j < i`, `uop[j].valid`, `uop[j].has_dest` e
> `uop[j].rd == r`. Máscara toda zero significa "nenhum produtor neste
> bundle": o rename lê a Mapping Table.

O tipo **não existe como `typedef`**: depende de `WIDTH`, e um pacote
SystemVerilog não é parametrizável, logo não pode morar no `execute_pkg` junto
com o `uop_t`. As três portas `out_dep_*` da §4 *são* o struct.

**Por que one-hot e não (bit + índice de produtor).** A versão anterior desta
página especificava `rs1_in_bundle` (1 bit) mais `rs1_producer` (índice
binário). O `PRFRename` já implementado espera one-hot, e a página
[[Register-Rename]] (§"Bundle de largura `W`") também. Manter o formato antigo
obrigaria o Dispatch a converter no meio do caminho, sem ganho nenhum —
`WIDTH` bits contra `$clog2(WIDTH)` é irrelevante para `WIDTH = 3`.

**Por que existe `out_dep_rd`, e não só as duas fontes.** Esta é a correção de
fundo. O `PRFRename` deriva `old_tag[k]` de `rd_dep[k]`; sem essa máscara,
dois slots do mesmo bundle que escrevem o mesmo registrador
(`add x5,…` seguido de `add x5,…`) sairiam **os dois** com
`old_tag = map[x5]`, a tag de antes do bundle. O ROB então devolveria o mesmo
`commit_old_tag` duas vezes: aquela tag entra duas vezes na Free List
(double-free) e a tag intermediária nunca é liberada (leak). A falha é
silenciosa — só aparece quando a Free List esvazia. É o WAW intra-bundle, e
quem o resolve é o Decode, porque é quem compara números de registrador
(decisão 3).

Três condições de guarda importam:

- **`j < i` estrito.** Uma instrução não depende de si mesma. O caso "mesmo
  registrador como fonte e destino" (`add x5, x5, x1`) não gera dependência
  intra-bundle no próprio slot — mas, se um slot anterior escreveu `x5`, gera
  dependência de fonte **e** entrada em `out_dep_rd`.
- **`rd != 0`.** Consequência das decisões 3 e 5 combinadas: duas instruções
  que escrevem `x0` não criam dependência, porque nenhuma delas produz valor
  nem aloca tag. Vale também para `out_dep_rd`. Ver §9.4.
- **O maior `j`, não o primeiro.** Se dois slots anteriores escrevem o mesmo
  registrador, o produtor é o último — ordem de programa. No RTL isso é um
  laço crescente **sem `break`**, deixando a última escrita vencer: `break` é
  aceito pelo Icarus 12, avisado com `sorry:` e então ignorado.

Duas condições a mais, específicas do `out_dep_rd`:

- **Só slots que alocam.** `out_dep_rd[i]` é zero quando o próprio slot `i`
  não aloca destino (store, desvio, `rd = x0`, encoding ilegal): sem alocação
  não há `old_tag` para encadear.
- **Um slot que não aloca não quebra a cadeia.** Um store entre dois
  escritores de `x5` não é produtor; o segundo escritor aponta para o
  primeiro, não para o store.

A comparação é de 5 bits e usa campos de posição fixa, então pode acontecer
**em paralelo** com a tradução de §6–§7 em vez de depois dela. É o ganho que a
decisão 3 buscava: a rede de comparadores sai do caminho crítico do
[[Dispatch]].

Slots mortos pelo kill de `JAL` (§10.3) não participam de nenhuma das três
máscaras: estão no caminho errado, então não produzem nem consomem.

Custo em comparadores: `WIDTH × (WIDTH-1)` por registrador comparado, ou seja
6 cada e **18** no total para `WIDTH = 3` (`rs1`, `rs2` e `rd`). Cresce
quadraticamente com `WIDTH` — ponto a reavaliar se a largura mudar.

---

## 9. Comportamento: classificação

### 9.1 Opcodes

| `inst[6:0]` | Nome | Formato | FU (`fu_of(op)`) | Instruções |
|---|---|---|---|---|
| `0110111` | LUI | U | `FU_ALU` | `ALU_LUI` |
| `0010111` | AUIPC | U | `FU_ALU` | `ALU_AUIPC` |
| `1101111` | JAL | J | `FU_ALU` | `ALU_PC4` (+ `is_jal`, redireciona aqui) |
| `1100111` | JALR | I | `FU_BRANCH` | `BR_JALR` |
| `1100011` | BRANCH | B | `FU_BRANCH` | 6 desvios condicionais |
| `0000011` | LOAD | I | `FU_AGU` | `LB` `LH` `LW` `LD` `LBU` `LHU` `LWU` |
| `0100011` | STORE | S | `FU_AGU` | `SB` `SH` `SW` `SD` |
| `0010011` | OP-IMM | I | `FU_ALU` | 9 operações com imediato |
| `0110011` | OP | R | `FU_ALU` | 10 operações (`funct7 = 0000001` é ilegal) |
| `0011011` | OP-IMM-32 | I | `FU_ALU` | `ADDIW` `SLLIW` `SRLIW` `SRAIW` |
| `0111011` | OP-32 | R | `FU_ALU` | `ADDW` `SUBW` `SLLW` `SRLW` `SRAW` |
| `0001111` | MISC-MEM | I | `FU_NONE` | `FENCE`, `FENCE.I` |
| `1110011` | SYSTEM | I | `FU_NONE` | `ECALL` `EBREAK`, CSRs (decisão 10) |

Qualquer outro valor → `illegal = 1` e `op = OP_NONE`.
`inst[1:0] != 2'b11` indica instrução comprimida, que está fora do escopo
(decisão 1), e também é ilegal.

As duas últimas linhas saem com `op = OP_NONE`, o mesmo valor de um encoding
ilegal. O que as distingue é o bit `illegal`: `illegal = 0` com
`fu_of(op) = FU_NONE` significa "instrução de sistema, tratada no
[[Retirement]], não numa FU". Quando a decisão 10 fechar, essas instruções
ganham encodings próprios no `exec_op_t` e param de compartilhar `OP_NONE`.

`FENCE.I` pertence à extensão Zifencei e **não está no RV64I**; o Decode já o
aceita como serializante, mas se ele fica no escopo depende da decisão 9, hoje
em aberto.

### 9.2 Desempate por `funct3` / `funct7`

**BRANCH:** `000` `BEQ`, `001` `BNE`, `100` `BLT`, `101` `BGE`,
`110` `BLTU`, `111` `BGEU`. `010` e `011` ilegais.

**LOAD:** `000` `LB`, `001` `LH`, `010` `LW`, `011` `LD`, `100` `LBU`,
`101` `LHU`, `110` `LWU`. `111` ilegal.

**STORE:** `000` `SB`, `001` `SH`, `010` `SW`, `011` `SD`. Resto ilegal.

**OP-IMM:** `000` `ADDI`, `010` `SLTI`, `011` `SLTIU`, `100` `XORI`,
`110` `ORI`, `111` `ANDI`, `001` `SLLI`, `101` `SRLI`/`SRAI`.

**OP** com `funct7`:

| `funct7` | `funct3` | Instrução |
|---|---|---|
| `0000000` | 000…111 | `ADD` `SLL` `SLT` `SLTU` `XOR` `SRL` `OR` `AND` |
| `0100000` | `000` / `101` | `SUB` / `SRA` |
| `0100000` | demais | **ilegal** |
| `0000001` | 000…111 | **ilegal** — toda a extensão M (decisões 1 e 11) |
| demais | — | **ilegal** |

A extensão M **não tem opcode próprio**: compartilharia `0110011` com a ALU,
distinguida por `funct7 == 7'b0000001`. Como o núcleo não tem multiplicador
nem divisor, esse `funct7` inteiro é ilegal — `MUL`, `MULH`, `MULHSU`,
`MULHU`, `DIV`, `DIVU`, `REM` e `REMU` juntos. Custa **um** comparador de
`funct7` no Decode, não oito encodings.

**OP-32** com `funct7`: `0000000` → `ADDW` `SLLW` `SRLW`; `0100000` → `SUBW`
`SRAW`; `0000001` → ilegal para todo `funct3` (`MULW`, `DIVW`, `DIVUW`,
`REMW`, `REMUW`). Qualquer outro `funct3` nesses dois `funct7` também é
ilegal: em OP-32 só `000`, `001` e `101` têm significado.

### 9.3 Shifts imediatos — o caso especial

Em RV64, `shamt` precisa de 6 bits, o que muda o encoding em relação ao RV32:

| Opcode | discriminador | `shamt` | Instruções |
|---|---|---|---|
| `0010011` (OP-IMM) | `funct6 = inst[31:26]` | `inst[25:20]`, 6 bits | `SLLI` `SRLI` `SRAI` |
| `0011011` (OP-IMM-32) | `funct7 = inst[31:25]` | `inst[24:20]`, 5 bits | `SLLIW` `SRLIW` `SRAIW` |

Com `funct6`/`funct7` igual a `000000`/`0000000` para deslocamento lógico e
`010000`/`0100000` para aritmético.

Em OP-IMM-32, **`inst[25]` ligado é instrução ilegal** — o deslocamento é
sobre 32 bits, logo `shamt >= 32` não tem significado.

**O que o campo `imm` carrega num shift imediato.** A §7 diz que shifts não
usam `imm_i`, mas não dizia o que sai no lugar. Fica definido: `op_b_sel` é
`IMM` e `imm` recebe o **`shamt` estendido com zero** (6 bits em OP-IMM, 5 bits
em OP-IMM-32), não o `imm_i` de 12 bits. Extensão de zero, não de sinal: um
deslocamento é uma contagem, nunca negativo. Sem essa regra o operando B de um
`SRAI` carregaria o discriminador `funct6` junto com o `shamt` e a ALU
deslocaria pelo valor errado.

Nos shifts registrador-registrador, o deslocamento vem de `rs2[5:0]`; nas
variantes `W`, de `rs2[4:0]`. Isso é responsabilidade da ALU; o Decode apenas
marca `word_op`.

### 9.4 Tratamento de `x0`

Decisão 5: instrução com `rd = x0` não aloca registrador físico, não escreve
no banco e não precisa de write-back; leitura de `rs = x0` devolve zero sem
consultar o banco.

Para o Decode isso se traduz em: **`has_dest` é rebaixado quando
`rd == 0`.** Não é escolha de estilo — decorre de combinar as decisões 3 e 5.
Como os comparadores de dependência moram aqui (§8), um escritor de `x0`
precisa ser invisível para eles; se o Decode emitisse `has_dest = 1` com
`rd = 0`, duas instruções escrevendo `x0` apareceriam como dependentes e o
Rename, que por decisão 3 não compara registradores, não teria como
desfazer o erro.

Mesmo raciocínio para as fontes, e **decidido**: `rs1_valid`/`rs2_valid` são
rebaixados quando o especificador é `x0`, já que o operando nasce pronto. Do
lado do destino o rebaixamento é obrigatório por correção (o parágrafo acima);
do lado das fontes é otimização — o banco devolveria zero de qualquer forma —,
mas evita uma consulta ao mapa de renomeação e uma espera de operando por
ciclo em cada `nop` (`addi x0, x0, 0`) e em cada constante carregada com
`addi rd, x0, imm`.

Isso estabelece uma convenção para os estágios seguintes:

> **Fonte inválida ⇒ o operando vale 0.**

A convenção é consistente com o resto do `uop_t`: nos formatos que não têm
fonte alguma (U e J), o próprio `op` já diz de onde vem o operando
(`ALU_LUI` = o imediato, `ALU_AUIPC` = `pc + imm`, `ALU_PC4` = `pc + 4`), de
modo que `rs1`/`rs2` não são consultados. Não existe instrução no RV64I em que
uma fonte esteja ausente e o operando devesse valer algo diferente de zero.

Quando a fonte é rebaixada, o conteúdo do campo `rs1`/`rs2` passa a ser
irrelevante (o Decode emite o especificador extraído, que é `0`); nenhum
consumidor deve olhá-lo com `*_valid` baixo.

*Resolve o item que estava em aberto na versão anterior desta página.*

### 9.5 Instrução ilegal

Um encoding não reconhecido produz `op = OP_NONE`, `illegal = 1`,
`has_dest = 0`, `rs1_valid = 0`, `rs2_valid = 0`. A instrução **continua
fluindo** pelo pipeline até o [[Retirement]], que é quem levanta a exceção —
é assim que a precisão exigida pela decisão 10 é mantida num núcleo fora de
ordem (decisão 12). O Decode não aborta nem bloqueia.

Por decisão 10, os CSRs mínimos (`mepc`, `mcause`, `mtvec`, `mtval`) estão no
escopo, então há onde registrar a causa. **Em aberto** (decisão 10): se o
núcleo terá tratador de exceção de verdade ou apenas parará a simulação
reportando a causa.

---

## 10. Redirecionamento de desvio no Decode

Detalhamento em [[Branch-Prediction]] §4.

### 10.1 `JAL` — decidido

Decisão 7: o alvo de `jal` é `pc + imm_j`, conhecido já no decode, e o
[[Fetch]] pode redirecionar assim que a instrução for identificada. Não
precisa de BTB nem de resolução em [[Execute]].

Isso **já está decidido** e faz parte do escopo deste estágio.

### 10.2 Correção geral de desvio — em aberto

Estender o mecanismo acima para desvios condicionais e falsos positivos do
BTB — o *branch address calculator* do P6 (Shen & Lipasti, cap. 7.3) — é
decisão separada e ainda não tomada. Ver [[Branch-Prediction]] §4.

### 10.3 Kill intra-bundle

Necessário já para o caso 10.1: se um slot redireciona, os slots à sua
**direita** estão no caminho errado e não podem chegar ao Rename. O Decode
mantém uma máscara de validade que se propaga em ordem de programa — o
primeiro slot que redireciona invalida todos os posteriores e gera
**exatamente um** `redirect_valid`.

Interage com a decisão 15: como o bundle é tudo-ou-nada, os slots mortos
seguem para o Rename com `valid = 0` em vez de o bundle ser reapresentado.

Interface: `redirect_valid`, `redirect_pc` e `out_slot_kill` já fazem parte da
lista de portas da §4. `redirect_valid` é **um pulso de um ciclo** — mesmo com
dois `JAL` no bundle, sobe uma vez só (caso de teste 28).

---

## 11. Casos de teste obrigatórios

Em `tb/unit/decode_tb.sv`. Imprime `PASS` ao final e chama `$fatal` em
qualquer verificação falha.

**Cobertura de encoding**

1. Uma instrução de cada uma das **52**, verificando todos os campos do
   `uop_t`. O testbench conta e falha se o total não der 52.
2. `imm_i` com `+2047` e `-2048`, conferindo extensão de sinal até o bit 63.
3. `imm_b` e `imm_j` com deslocamento máximo nas duas direções, conferindo
   explicitamente que o bit 0 do resultado é zero.
4. `imm_u` com `inst[31] = 1`, conferindo extensão de **sinal**.
5. `SLLI`/`SRLI`/`SRAI` com `shamt = 63` — valida o campo de 6 bits.
6. `SLLIW`/`SRLIW`/`SRAIW` com `shamt = 31` (legal) e `inst[25] = 1` (ilegal).
7. `SRLI` vs `SRAI` e `SRL` vs `SRA`: mesmo `funct3`, só o discriminador muda.
8. `ADD` vs `MUL`: mesmo opcode e `funct3`, `funct7` diferente — e o `MUL`
   sai `illegal = 1` (decisão 11).
9. **Toda** a extensão M → `illegal = 1`: `funct7 = 0000001` com `funct3`
   de `000` a `111` em OP (`MUL` `MULH` `MULHSU` `MULHU` `DIV` `DIVU` `REM`
   `REMU`) e em OP-32 (`MULW` `DIVW` `DIVUW` `REMW` `REMUW`).
10. `inst[1:0] != 2'b11` → `illegal = 1`.
11. `funct3` reservados de BRANCH (`010`, `011`), LOAD (`111`), STORE
    (`100`–`111`) e JALR (`!= 000`), mais `funct7` inválidos de OP e `funct3`
    inválidos de OP-32 / OP-IMM-32 → `illegal = 1`.
12. `ECALL`, `EBREAK`, os CSRs e `FENCE.I` → `serializing = 1`,
    `op = OP_NONE`, `illegal = 0`.

**Dependências intra-bundle (decisão 3)**

13. Bundle sem nenhuma dependência → as três máscaras todas zero.
14. Slot 1 lê o `rd` do slot 0 → `out_dep_rs1[1]` one-hot no bit 0.
15. **Escritor mais próximo:** slots 0 e 1 escrevem `x5`, slot 2 lê `x5` →
    `out_dep_rs1[2]` aponta o slot **1**, não o 0; e o WAW entre 0 e 1 aparece
    em `out_dep_rd[1]`.
16. **Mesmo registrador como fonte e destino:** `add x5, x5, x1` no slot 1
    depois de um escritor de `x5` no slot 0 → a dependência da *fonte* é
    detectada, o slot 1 não cria autodependência, e `out_dep_rd[1]` aponta o
    slot 0.
17. **Escritores de `x0`:** dois slots com `rd = x0` e um terceiro lendo `x0`
    → nenhuma dependência intra-bundle em nenhuma das três máscaras (nem o WAW
    entre os dois escritores de `x0`), `has_dest = 0` nos dois escritores.
18. Dependência via `rs2` e via as duas fontes ao mesmo tempo.
19. Store e desvio como produtores: nunca aparecem como produtor, pois
    `has_dest = 0`.
20. Dependência atravessando slot inválido: slot 0 válido escreve `x5`, slot 1
    inválido, slot 2 lê `x5` → o produtor é o slot 0, e o slot inválido não
    entra em `out_dep_rd`.

**Cobertura de estágio**

21. Bundle cheio decodificado em um ciclo.
22. Bundle parcial: `in_slot_valid = 3'b001` e `3'b011`.
23. Back-pressure: `out_ready` baixo por N ciclos; `in_ready` cai, nada é
    perdido, o bundle sai intacto — **inteiro**, conforme decisão 15.
24. `flush` no mesmo ciclo de um handshake de entrada: bundle descartado,
    `out_valid = 0`.
25. `reset` síncrono: `out_valid` em 0 no ciclo seguinte.
26. `JAL` no slot 0 de um bundle cheio → slots 1 e 2 com `out_slot_kill`
    ligado, um único `redirect_valid` (um pulso de um ciclo), 
    `redirect_pc = pc0 + imm_j`, os slots mortos com `uop.valid = 0` e fora
    das máscaras de dependência.
27. `JAL` no último slot → nenhum slot morto.
28. Dois `JAL` no mesmo bundle → só o primeiro redireciona.

**WAW intra-bundle — o `old_tag` do rename (§8)**

29. Três escritores de `x5` no mesmo bundle → `out_dep_rd` zero no slot 0,
    bit 0 no slot 1, bit **1** no slot 2 (o mais próximo, não o primeiro).
30. Um slot que não aloca (store) entre dois escritores de `x5` → máscara
    `rd` vazia no store, e o segundo escritor ainda aponta para o primeiro: um
    não-alocador não quebra a cadeia.
31. Escritores de registradores **diferentes** não são WAW → `out_dep_rd`
    todo zero.
32. Parametrização: a suíte roda com `WIDTH` em 1, 2, 3 e 4
    (`PARAMS_decode` no Makefile).

**Hazards fora de ordem que pertencem a outros estágios.** Estruturas cheias
além do back-pressure deste estágio, flush com resultados em voo, e reuso de
tag após flush dependem de tags e do ROB, que o Decode não conhece. Cobri-los
é requisito de `tb/unit/PRFRename_tb.sv` e de `tb/integration/`.

O caso que **falta** e não cabe aqui: um `tb/integration/decode_rename_tb.sv`
ligando este estágio ao `PRFRename`, conferindo que cada `old_tag` é a tag do
escritor anterior do mesmo bundle e que a Free List não repete nem perde tag
após `W` commits. É o teste que fecha o double-free descrito na §8, e depende
de as duas branches estarem na mesma árvore.

---

## 12. Itens em aberto

| # | Item | Impacto |
|---|---|---|
| 1 | Correção geral de desvio no Decode (§10.2) | três interfaces novas |
| 2 | Tratador de exceção real vs parar a simulação (decisão 10) | interface Decode → Retirement |
| 3 | ~~Fusão `mulh`/`mul` no Decode (decisão 6)~~ | **sem efeito:** a decisão 11 cancelou a extensão M, não há par a fundir |
| 4 | `fence.i` no escopo (decisão 9) | uma entrada na tabela de opcodes |
| 5 | ~~`uop_t`/`bundle_dep_t` como `struct packed` ou vetores paralelos~~ | **resolvido, medido no Icarus 12.0:** `uop_t` fica `struct packed` (indexação por constante ou `genvar` funciona); as dependências são achatadas em três portas one-hot, por dependerem de `WIDTH`. Ver §4, §8 e as convenções em `AGENTS.md` |
| 6 | Largura do barramento de instruções: 96 ou 128 bits | não afeta esta interface |
| 7 | `ALU_PC4` no `exec_op_t` para o link do `JAL` (§5) | acréscimo de contrato: precisa do aval do dono do Execute |
| 8 | `PRF_ENTRIES`, e portanto `TAG_W` | o Dispatch precisa dele para montar o `fu_req_t`; hoje só o default 64 do `PRFRename` |

---

## 13. Referências

- Shen, J. P.; Lipasti, M. H. *Modern Processor Design: Fundamentals of
  Superscalar Processors.* Cap. 4 (organização superescalar); 5.1 (fluxo de
  instruções); 5.2 (fluxo de dados de registrador); 7.3 (decodificação no P6,
  incluindo o *branch address calculator*).
- Smith, J. E.; Sohi, G. S. *The Microarchitecture of Superscalar Processors*,
  1995 — seções de fetch e decodificação paralela.
- *RISC-V Instruction Set Manual, Volume I: Unprivileged ISA* — capítulos do
  RV32I, RV64I e da extensão M; tabela de opcodes no apêndice.