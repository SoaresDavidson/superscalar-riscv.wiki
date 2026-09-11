# 10 - Memórias e arrays

Um array de `reg` é uma memória. A sintaxe põe a **largura antes** do nome e a **profundidade depois**:

```verilog
reg [31:0] registers [0:31];          // 32 palavras de 32 bits — banco de registradores
reg [31:0] instruction_memory [1023:0];  // 1024 instruções
reg [7:0]  memory [4095:0];           // 4 KB endereçados por byte
reg [66:0] buffer [0:255];            // 256 entradas do BTB
```

## Leitura e escrita
```verilog
assign A = registers[rs1];               // leitura combinacional, assíncrona
always @(posedge clk)
    if (RegWrite && rd != 5'b0)          // x0 é sempre zero: nunca escreve nele
        registers[rd] <= C;              // escrita síncrona
```
Esse padrão — **ler assíncrono, escrever no clock** — é o do banco de registradores clássico. A memória principal faz o mesmo: leitura em `always @(*)`, escrita em `always @(posedge clk)`.

## Endereçamento
A memória de instruções é indexada por palavra, mas o PC conta bytes:
```verilog
assign instruction = instruction_memory[addr >> 2];   // divide por 4
```
Já `main_memory` é endereçada por byte, e um `lw` junta 4 posições com concatenação — ver [09 - Concatenação e extensão de sinal](Verilog-09-Concatenacao-e-extensao-de-sinal).

## Inicializar com `for` e `integer`
Laços em Verilog são **desenrolados** em tempo de elaboração — não existe loop em execução no hardware, ele vira 32 cópias do circuito:
```verilog
always @(posedge clk or posedge rst) begin
    if (rst) begin : reset_loop      // bloco nomeado, exigido para declarar aqui dentro
        integer i;
        for (i = 0; i < 32; i = i + 1)
            registers[i] <= 32'b0;
    end
end
```
`integer` é uma variável de simulação/elaboração (32 bits com sinal), não um fio.

## Carregar de arquivo
```verilog
$readmemb("programa.bin", dut.im.instruction_memory);  // arquivo em binário ASCII
$readmemh("dados.hex",   dut.m_m.memory);              // arquivo em hexa
```
Só em testbench. É assim que o programa RISC-V entra na memória — ver [12 - Testbench](Verilog-12-Testbench).

Próximo: [11 - Instanciação de módulos](Verilog-11-Instanciacao-de-modulos)
