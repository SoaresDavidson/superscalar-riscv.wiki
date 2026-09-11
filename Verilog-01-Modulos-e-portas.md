# 01 - Módulos e portas

O **módulo** é a unidade básica do Verilog: uma caixa com entradas e saídas. Todo componente do projeto (PC, ULA, banco de registradores) é um módulo.

```verilog
module ULA (
    input  wire [31:0] A,
    input  wire [31:0] B,
    input  wire [3:0]  ula_op,
    output reg  [31:0] C,
    output reg         ULA_zero
);
    // corpo
endmodule
```

## Direções
- `input` — entra no módulo. Sempre `wire`.
- `output` — sai do módulo. Pode ser `wire` (dirigido por `assign`) ou `reg` (dirigido dentro de `always`).
- `inout` — bidirecional. Não é usado no projeto.

## Regras práticas
- Um arquivo, um módulo, mesmo nome (`ULA.v` contém `module ULA`). Facilita o `Makefile` e a leitura.
- Nomes de porta são o contrato do módulo — mudar um nome quebra todas as instanciações. Veja [11 - Instanciação de módulos](Verilog-11-Instanciacao-de-modulos).
- `` `default_nettype none `` no topo do arquivo (usado em `RV32i.v`) desliga a criação automática de fios de 1 bit. Um nome digitado errado vira erro de compilação em vez de bug silencioso. Vale sempre a pena.

## Hierarquia
O módulo topo (`RV32i`) só declara fios e instancia os outros módulos. Ele não tem lógica própria além de multiplexadores. Essa separação é o padrão: **folhas fazem, topo conecta**.

Próximo: [02 - wire vs reg](Verilog-02-wire-vs-reg)
