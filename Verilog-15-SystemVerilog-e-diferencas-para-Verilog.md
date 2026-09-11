# 15 - SystemVerilog e diferenças para Verilog

SystemVerilog (IEEE 1800) é um **superset** de Verilog (IEEE 1364): todo código Verilog válido é SystemVerilog válido. Não existe migração, existe adoção gradual — basta renomear o arquivo para `.sv` e passar a usar os recursos novos onde eles ajudam.

No projeto, `FullMultiplierPipelinedFunctionalUS.sv` é o único `.sv`. Curiosidade útil: ele **não usa nenhum recurso exclusivo de SystemVerilog** — é Verilog-2001 com `generate`/`genvar` e um nome de arquivo diferente. Tudo abaixo é o que ele ganharia se usasse.

## 1. `logic` no lugar de `wire`/`reg`
A escolha descrita em [02 - wire vs reg](Verilog-02-wire-vs-reg) desaparece. `logic` serve para os dois casos:
```verilog
logic [31:0] pc;          // pode ser dirigido por always OU por assign
logic [63:0] partials [16];
```
Só continua precisando de `wire` quando o sinal tem **múltiplos drivers** (barramento tri-state) — raro em projeto de processador. Portas também: `output logic [31:0] C`.

## 2. `always_comb`, `always_ff`, `always_latch`
Substituem `always @(*)` e `always @(posedge clk)` dizendo a **intenção** — e o compilador cobra:
```verilog
always_comb begin              // erro se você criar um latch aqui
    Branch = 1'b0;
    if (opcode == 7'b1100011) ...
end

always_ff @(posedge clk or posedge rst) begin
    if (rst) pc <= 32'b0;
    else     pc <= pc + 4;
end
```
Ganhos concretos: `always_comb` monta a lista de sensibilidade sozinho, roda uma vez no tempo zero (sem `x` inicial) e **acusa latch acidental em tempo de compilação** — o erro da nota [07 - case, if e latches acidentais](Verilog-07-case-if-e-latches-acidentais) deixa de ser possível. `always_ff` recusa código que não seja um flip-flop.

## 3. Portas ANSI e conexão abreviada
```verilog
ULA alu (.A(ULA_A), .B(ULA_B), .*);   // .* conecta o resto por nome igual
ULA alu (.A, .B, .C);                 // .A equivale a .A(A)
```
Reduz muito a fiação do topo ([11 - Instanciação de módulos](Verilog-11-Instanciacao-de-modulos)), mas exige disciplina de nomes. Use `.*` só quando os nomes forem realmente idênticos e documentados.

## 4. `typedef`, `enum` e `struct`
Substituem constantes soltas por tipos com nome:
```verilog
typedef enum logic [3:0] {
    ALU_ADD = 4'b0000, ALU_SUB = 4'b0001,
    ALU_XOR = 4'b0010, ALU_SLT = 4'b1000
} alu_op_e;

typedef struct packed {          // packed = vira um vetor contíguo
    logic [31:0] pc;
    logic [31:0] target;
    logic [1:0]  state;
    logic        valid;
} btb_entry_t;                   // 67 bits, igual ao buffer do BTB.v
```
Isso resolve o ponto mais frágil do `BTB.v`, que hoje empacota a entrada à mão e depende de comentário para lembrar o layout (`pc[66:35], target[34:3], ...`). Com `struct packed` você escreve `buffer[idx].target` e o compilador cuida dos índices. Comparar: [09 - Concatenação e extensão de sinal](Verilog-09-Concatenacao-e-extensao-de-sinal).

Nas ondas do GTKWave, um `enum` aparece como `ALU_SUB` em vez de `0001`.

## 5. `unique` e `priority` em `case`
```verilog
unique case (funct3)      // avisa se dois casos casarem ou se nenhum casar
    3'b000: ...
endcase
```
`unique` promete casos mutuamente exclusivos (vira lógica paralela); `priority` promete que a ordem importa. Documentam a intenção e geram aviso em simulação quando ela é violada — exatamente o tipo de bug de prioridade citado no final de [07 - case, if e latches acidentais](Verilog-07-case-if-e-latches-acidentais).

## 6. Vetores multidimensionais e arrays melhores
```verilog
logic [63:0] partials [16];        // sintaxe curta de tamanho
logic [15:0][63:0] pp_matrix;      // packed 2D: dá para fatiar tudo de uma vez
```
Com array *packed* você pode passar a matriz inteira por uma porta — coisa que Verilog não permite e que obriga o multiplicador do projeto a achatar sinais à mão.

## 7. Operadores e laços de linguagem
```verilog
for (int i = 0; i < 32; i++)   // declara o índice no próprio for
    registers[i] <= '0;        // '0 preenche com zero na largura certa
count += 1;                    // += -= *= também existem
```
`'0`, `'1`, `'x` se adaptam à largura do alvo — some a classe de bug de largura da nota [03 - Vetores, literais e bits](Verilog-03-Vetores-literais-e-bits). E o bloco nomeado com `integer i` dentro, usado em `register_bank.v` ([10 - Memórias e arrays](Verilog-10-Memorias-e-arrays)), vira uma linha.

## 8. Tipos de 2 estados
`bit`, `int`, `byte` só assumem 0 e 1 (sem `x`/`z`), simulam mais rápido e servem para contadores e variáveis de testbench. Para RTL, prefira `logic`: você **quer** ver o `x` quando algo não foi inicializado ([14 - Erros comuns](Verilog-14-Erros-comuns)).

## 9. Assertions
```verilog
always_ff @(posedge clk)
    assert (!(PCWrite && Flush))
        else $error("PCWrite e Flush juntos em t=%0t", $time);
```
Uma linha que verifica um invariante a cada ciclo. Vale muito para as regras da `hazard_detection_unit`. (Assertions concorrentes com `property`/`sequence` são mais poderosas, mas o Icarus não as suporta.)

## 10. `package` e `interface`
`package` agrupa `typedef`s e parâmetros compartilhados:
```verilog
package rv32i_pkg;
    typedef enum logic [6:0] { OP_R = 7'b0110011, OP_B = 7'b1100011 } opcode_e;
endpackage

import rv32i_pkg::*;
```
`interface` empacota um conjunto de sinais relacionados em um único conector — útil para barramentos, exagero para um pipeline pequeno.

## 11. Lado de verificação
SystemVerilog também traz `class`, randomização com restrições, `mailbox`, `covergroup` — a base de UVM. Isso é o mundo de verificação profissional e **não roda no Icarus Verilog**. Para testbench aqui, o que dá para usar é `always_comb`, `logic`, `typedef` e `assert` imediato ([12 - Testbench](Verilog-12-Testbench)).

## Suporte no Icarus
O Icarus implementa um **subconjunto** de SystemVerilog. Funciona bem: `logic`, `always_comb`/`always_ff`, `typedef`/`enum`/`struct packed`, `int`, `++`/`+=`, `assert` imediato, `.*`. Não funciona: classes, randomização com restrições, assertions concorrentes, covergroups.

Exige a flag de versão — que o Makefile do projeto já usa para todos os arquivos ([13 - Simulação com Icarus Verilog](Verilog-13-Simulacao-com-Icarus-Verilog)):
```makefile
IVFLAGS := -g2012
```
Como a flag é global, **arquivos `.v` também podem usar recursos de SystemVerilog** nesta compilação. Ainda assim, mantenha `.sv` para arquivos que dependem deles: a extensão é a documentação.

## Resumo prático
| Situação | Verilog | SystemVerilog |
|---|---|---|
| Declarar sinal | `wire` ou `reg`, decida | `logic` |
| Combinacional | `always @(*)` | `always_comb` |
| Sequencial | `always @(posedge clk)` | `always_ff @(posedge clk)` |
| Codificar operação | `4'b0001` + comentário | `enum` com nome |
| Agrupar campos | concatenação + comentário do layout | `struct packed` |
| Zerar com largura certa | `32'b0` | `'0` |
| Índice de laço | `integer i` em bloco nomeado | `for (int i = ...)` |
| Verificar invariante | `if` + `$display` | `assert ... else $error` |

## Por onde começar a adotar
Ordem de melhor retorno por esforço, sem reescrever o projeto:
1. `always_comb` em todos os módulos combinacionais — pega latch de graça.
2. `logic` no lugar de `wire`/`reg`.
3. `enum` para códigos de operação da ULA e opcodes.
4. `struct packed` na entrada do BTB.
5. `assert` nas regras da unidade de hazard.

Volta ao [índice da trilha](Verilog).
