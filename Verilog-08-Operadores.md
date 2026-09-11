# 08 - Operadores

## Aritméticos e lógicos
`+ - * / %` — `+` e `-` sintetizam bem; `*` vira um multiplicador grande (por isso o projeto tem um módulo dedicado); `/` e `%` raramente sintetizam, evite.

## Bit a bit vs lógico
| Bit a bit | Lógico (resultado 1 bit) |
|---|---|
| `&` `\|` `^` `~` | `&&` `\|\|` `!` |

`a & b` opera bit a bit nos 32 bits; `a && b` responde "ambos são diferentes de zero?". Trocar um pelo outro compila e dá resultado errado.

## Comparação e sinal
Verilog trata vetores como **não-sinalizados** por padrão. Para comparação com sinal, use `$signed`:
```verilog
C = ($signed(A) < $signed(B)) ? 32'b1 : 32'b0;   // SLT
C = (A < B)                   ? 32'b1 : 32'b0;   // SLTU
```
É exatamente a diferença entre `BLT` e `BLTU` em `Branch_Decider.v`. Esquecer o `$signed` faz `-6 < 4` dar falso, porque `-6` vira 4294967290.

## Deslocamentos
```verilog
A << B[4:0]    // shift left lógico  (SLL)
A >> B[4:0]    // shift right lógico (SRL) — entra 0
$signed(A) >>> B  // shift right aritmético (SRA) — replica o bit de sinal
```
`>>>` só é aritmético se o operando for sinalizado — daí o `$signed`. O `B[4:0]` limita o shift a 0–31, como manda a spec RISC-V.

## Ternário
```verilog
assign Target = jump ? forwarding_rs1 : IFID_pc;
```
É o multiplexador em uma linha. Ternários aninhados (usados em `RV32i.v`) funcionam, mas passam de dois níveis viram ilegíveis — prefira um `always @(*)` com `case`.

Próximo: [09 - Concatenação e extensão de sinal](Verilog-09-Concatenacao-e-extensao-de-sinal)
