# 05 - Lógica sequencial e reset

Guarda estado. Só muda na **borda** do clock. É o que vira flip-flop.

```verilog
always @(posedge Clk or posedge Reset) begin
    if (Reset) begin
        pc <= 32'b0;
    end
    else if (Enable && PCWrite) begin
        pc <= pc + 4;
    end
end
```
(`PC.v`, simplificado)

## Anatomia
- `posedge Clk` — borda de subida. (`negedge` existe, mas não misture os dois domínios sem motivo.)
- `or posedge Reset` — **reset assíncrono**: age na hora, sem esperar clock. O projeto usa esse estilo em todos os registradores.
- `<=` (non-blocking) é obrigatório aqui. Ver [06 - Blocking vs Non-blocking](Verilog-06-Blocking-vs-Non-blocking).

## Reset síncrono (alternativa)
```verilog
always @(posedge clk) begin
    if (rst) register <= 32'b0;
    else     register <= instruction;
end
```
Sem o `rst` na lista de sensibilidade. Mais amigável para síntese em FPGA; o assíncrono responde mais rápido. Escolha um estilo e mantenha no projeto inteiro.

## Prioridade dos ifs
A ordem dos `if/else if` vira prioridade no hardware. Em `IF_ID.v`:
```verilog
if (rst)             ...   // maior prioridade
else if (Flush)      ...   // anula a instrução (branch mal previsto)
else if (enable && IFIDWrite) ...   // escrita normal
// nenhum caso: mantém o valor — é isso que cria a bolha do pipeline
```
Esse "não fazer nada" é intencional: um flip-flop sem enable ativo **preserva** o valor. É exatamente assim que o stall do pipeline é implementado.

Registradores sequenciais do projeto: `PC`, `IF_ID`, `ID_EX`, `EX_MEM`, `MEM_WB`, `register_bank`, `BranchTargetBuffer`.

Próximo: [06 - Blocking vs Non-blocking](Verilog-06-Blocking-vs-Non-blocking)
