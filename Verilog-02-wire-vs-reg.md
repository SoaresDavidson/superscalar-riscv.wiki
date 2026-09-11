# 02 - wire vs reg

A confusão nº 1 de quem vem de software. `reg` **não** significa "registrador" e `wire` não significa "variável".

| | `wire` | `reg` |
|---|---|---|
| Atribuído por | `assign` | dentro de `always` / `initial` |
| Representa | ligação contínua | valor que o simulador guarda entre eventos |
| Vira no hardware | fio | flip-flop **ou** lógica combinacional, depende do `always` |

## O que decide se é flip-flop
Não é o `reg`, é a **lista de sensibilidade** do `always`:

```verilog
// reg, mas vira combinacional (só fios e portas)
reg [31:0] C;
always @(*) C = A + B;

// reg, e vira flip-flop de verdade
reg [31:0] pc;
always @(posedge Clk) pc <= pc + 4;
```

## Exemplos do projeto
- `IF_ID.v`: `reg [31:0] register;` guarda a instrução (flip-flop), e as saídas são `wire` fatiadas dela com `assign`.
- `ULA.v`: `output reg [31:0] C` é puramente combinacional — `reg` só porque é escrito dentro de um `always`.

## Regra de bolso
Precisa escrever dentro de um `always`? Declare `reg`. Fora disso, `wire`. Veja [04 - Lógica combinacional](Verilog-04-Logica-combinacional) e [05 - Lógica sequencial e reset](Verilog-05-Logica-sequencial-e-reset).

> Em SystemVerilog (`.sv`) existe `logic`, que serve para os dois casos e elimina essa escolha.
