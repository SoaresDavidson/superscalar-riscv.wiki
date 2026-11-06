# Execute (Execução)

Executa as instruções emitidas nas unidades funcionais — ALU, unidade de desvio e cálculo de endereço — e disponibiliza o resultado ao resto do núcleo.

> **Aviso de interface (reunião de alinhamento):** o Decode e o Execute conversam pelos tipos de **`rtl/execute/execute_pkg.sv`**. O Decode produz os tipos de requisição definidos ali; o Execute os consome. Qualquer mudança nesses tipos é alteração de contrato entre os dois estágios e exige combinar com os dois donos (Execute e Decode) e atualizar esta página e os READMEs no mesmo commit. **Não** manter dois pacotes concorrentes para a mesma informação.

> **Base da ISA:** RV64I, sem multiplicador (ver [[Decisoes-de-Projeto]], decisões 1 e 11). Instrução de 32 bits, dado de `XLEN = 64`, 32 registradores. **Não há FU de multiplicação.** Fora de ordem (decisão 12): as FUs publicam o resultado com a sua tag.

## Objetivo

Prover unidades funcionais suficientes para a largura do núcleo e resolver os desvios o mais cedo possível, limitando o custo de uma predição errada.

## Visão geral

O [[Issue]] entrega a cada ciclo até `WIDTH` instruções com os operandos já prontos. Cada instrução vai para **exatamente uma** FU, conforme a operação. As FUs devolvem o resultado ao write-back (na fase fora de ordem, um CDB que também faz broadcast para as estações do [[Issue]]); a unidade de desvio ainda avisa o [[Pipeline-Control]] quando a predição estava errada.

```mermaid
flowchart LR
    ISS["Issue"] --> ALU["ALU"]
    ISS --> BR["Branch Unit"]
    ISS --> AGU["AGU"]
    ALU --> WB["Write-back / CDB"]
    BR --> WB
    AGU --> MEM["Memory (endereço)"]
    BR -->|"redirect (pc, age)"| PC["Pipeline-Control"]
```

## Unidades funcionais

Sem multiplicador nem divisor (decisão 1), **todas as FUs têm latência de 1 ciclo**.

| FU | Operações | Latência | Estado |
|---|---|---|---|
| **ALU** | `add(w)`, `sub(w)`, `and`, `or`, `xor`, `slt`, `sltu`, `sll(w)`, `srl(w)`, `sra(w)`, `lui`, `auipc` | 1 ciclo | implementada (revisão RV64I pendente) |
| **Branch Unit** | `beq`, `bne`, `blt`, `bge`, `bltu`, `bgeu`, `jalr` | 1 ciclo | a fazer |
| **AGU** | endereço de load/store = `src1 + imm` (`lb/lh/lw/ld/lbu/lhu/lwu`, `sb/sh/sw/sd`) | 1 ciclo | a fazer |

`jal` **não passa pelo Execute**: o alvo é resolvido no [[Decode]] e o [[Fetch]] é redirecionado lá (decisão 7). O valor de retorno do `jalr` é **`pc + 4`** (instrução de 4 bytes).

### ALU

Operação combinacional seguida de um registrador de saída. O segundo operando é `imm` quando a micro-operação assim indicar, senão `src2`. As instruções `W` operam nos 32 bits baixos e estendem o sinal do resultado para 64. Deslocamentos usam `shamt` de 6 bits (5 bits nas formas `W`). Não gera exceções. Contrato em `rtl/execute/README.md`.

### Branch Unit

Compara `src1`/`src2` (com ou sem sinal), calcula o alvo (`pc + imm`, ou `src1 + imm` para `jalr`) e compara com a predição do Fetch. Em erro, ativa `redirect` (`valid`, `pc`, `age`) para o [[Pipeline-Control]].

### AGU

Somador de `XLEN` bits: `endereço = src1 + imm`. O acesso pertence ao [[Memory]]. Sinaliza exceção de desalinhamento a partir do tamanho do acesso (vindo da operação) e dos bits baixos do endereço.

## Interface

Convenções do projeto: handshake `valid`/`ready`, reset síncrono ativo em alto, `flush`/`flush_age` para o flush seletivo. Tipos em `rtl/execute/execute_pkg.sv`. O detalhamento campo a campo da requisição, da resposta e do `redirect` está no README do bloco, para manter uma única fonte.

## Regras

1. **`x0`**: chega com `wr_en = 0`; as FUs repassam sem alterar.
2. **Back-pressure**: com `resp_ready = 0`, a FU segura o resultado e baixa `req_ready`; nada é perdido nem duplicado.
3. **Flush seletivo**: com `flush = 1`, morrem só as instruções **mais novas** que `flush_age`; uma **mais antiga** ainda em voo termina.
4. **Resultado único** por instrução (decisão 6).

## Verificação

Cada FU tem testbench unitário autoverificável em `tb/unit/<fu>_tb.sv`, escrito antes do RTL, que imprime `PASS` e chama `$fatal` em falha. Casos obrigatórios: limites aritméticos e de comparação; instruções `W` (resultado estendido); mesmo registrador como fonte e destino; `rd = x0`; back-pressure prolongado; flush com instrução mais antiga (sobrevive) e mais nova (morre), inclusive no wraparound de `age`. Integração em `tb/integration/execute_tb.sv`. Verificação do núcleo completo: decisão 13 (em aberto).

## Questões em aberto

1. **Instruções `W` e `shamt` de 6 bits** na ALU: pendente a revisão do RTL atual, que foi escrito para registradores de 7 bits e precisa passar para 5.
2. **Quem define o enum de operação** dentro do `execute_pkg`, e como o Decode o preenche a partir do opcode.
3. **Quantas FUs de cada tipo** para a largura 3, e portas de escrita do write-back.
4. **Interface com a predição** (`pred_taken`, `pred_target`), com [[Branch-Prediction]].
5. **Dado do store** até o [[Memory]].
6. **Largura de `age`**.
