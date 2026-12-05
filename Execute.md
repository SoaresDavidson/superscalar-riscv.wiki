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

São **3 FUs, uma de cada tipo** (decidido em reunião), para a largura 3.

| FU | Operações | Latência | Estado |
|---|---|---|---|
| **ALU** | `add(w)`, `sub(w)`, `and`, `or`, `xor`, `slt`, `sltu`, `sll(w)`, `srl(w)`, `sra(w)`, `lui`, `auipc`, link do `jal` | 1 ciclo | **implementada**, já com as instruções `W` |
| **Branch Unit** | `beq`, `bne`, `blt`, `bge`, `bltu`, `bgeu`, `jalr` | 1 ciclo | a fazer |
| **AGU** | endereço de load/store = `src1 + imm` (`lb/lh/lw/ld/lbu/lhu/lwu`, `sb/sh/sw/sd`) | 1 ciclo | **implementada** |

> **Consequência da largura:** com uma única ALU e largura 3, um bundle de 3
> instruções aritméticas — o caso comum — leva 3 ciclos para emitir. É uma
> escolha deliberada para a primeira versão, porque mantém o write-back
> simples, mas o [[Issue]] vai precisar de arbitragem para a porta única da
> ALU, e o gargalo é previsível.

**Portas de write-back no banco físico: 3.** A ALU escreve, a Branch Unit
escreve (o link do `jalr`) e o retorno do load vem do [[Memory]]. A **AGU não
escreve** — a resposta dela é um endereço, que segue para o [[Memory]]. Logo
`WB_N = 3` no [[Register-Rename]], e não "3 porque são 3 FUs".

`jal` **não passa pelo Execute**: o alvo é resolvido no [[Decode]] e o [[Fetch]] é redirecionado lá (decisão 7). O valor de retorno do `jalr` é **`pc + 4`** (instrução de 4 bytes).

### ALU

Operação combinacional seguida de um registrador de saída. O segundo operando é `imm` quando a micro-operação assim indicar, senão `src2`. As instruções `W` operam nos 32 bits baixos e estendem o sinal do resultado para 64. Deslocamentos usam `shamt` de 6 bits (5 bits nas formas `W`). Não gera exceções. Contrato em `rtl/execute/README.md`.

### Branch Unit

Resolve `beq`/`bne`/`blt`/`bge`/`bltu`/`bgeu` (comparação de `src1` e `src2` em `XLEN` bits, com ou sem sinal; alvo `pc + imm`) e `jalr` (alvo `src1 + imm` com o bit 0 zerado; link `pc + 4`). Compara o PC correto com o previsto pelo Fetch (`pc + 4` quando `pred_taken = 0`) e, em erro, ativa `redirect` (`valid`, `pc`, `age`) para o ROB, no mesmo ciclo da resposta. Um alvo tomado desalinhado gera *instruction address misaligned*. Contrato em `rtl/execute/README.md`.

### AGU

Somador de `XLEN` bits: `endereço = src1 + imm`. **Implementada.** O acesso pertence ao [[Memory]]. Sinaliza exceção de desalinhamento a partir do tamanho do acesso (vindo da operação) e dos bits baixos do endereço: byte sempre alinhado, half exige `addr[0] = 0`, word exige `addr[1:0] = 0`, double exige `addr[2:0] = 0`. Ignora `use_imm` e soma sempre `imm`, o que é correto — o RV64I só tem `rs1 + imm12` como modo de endereçamento (decisão 8).

Com a alocação no dispatch da decisão 17, a AGU ganha portas laterais ao `fu_req_t`/`fu_resp_t`, registradas junto com a resposta como o `resp_is_load`: entra `req_lsq_idx` e `req_color` vindos da `rs_mem`; saem `resp_store_data` (o `src2` do store), `resp_op`, `resp_lsq_idx` e `resp_color`. O `fu_req_t` e o `fu_resp_t` não mudam. Interface em [[Memory]], seção "Alocação no dispatch: interface". Implementado em `rtl/execute/agu.sv`; o índice e a cor chegam em 0 até o Dispatch reservar as entradas.

O `core` instancia **uma AGU**, para loads e stores (decisão 17). A `rs_mem` emite um acesso por ciclo: loads primeiro e, entre iguais, o mais antigo pelo `age`. A AGU responde ao ROB pela porta 2 da `completion` por todo store e por um load só com exceção; o `resp_is_load` diz qual é o caso.

## Interface

Convenções do projeto: handshake `valid`/`ready`, reset síncrono ativo em alto, `flush`/`flush_age` para o flush seletivo. Tipos em `rtl/execute/execute_pkg.sv`. O detalhamento campo a campo da requisição, da resposta e do `redirect` está no README do bloco, para manter uma única fonte.

## Regras

1. **`x0`**: chega com `wr_en = 0`; as FUs repassam sem alterar.
2. **Back-pressure**: com `resp_ready = 0`, a FU segura o resultado e baixa `req_ready`; nada é perdido nem duplicado.
3. **Flush seletivo**: com `flush = 1`, morrem só as instruções **mais novas** que `flush_age`; uma **mais antiga** ainda em voo termina.
4. **Resultado único** por instrução (decisão 6).

## Verificação

Cada FU tem testbench unitário autoverificável em `tb/unit/<fu>_tb.sv`, escrito antes do RTL, que imprime `PASS` e chama `$fatal` em falha. Casos obrigatórios: limites aritméticos e de comparação; instruções `W` (resultado estendido); mesmo registrador como fonte e destino; `rd = x0`; back-pressure prolongado; flush com instrução mais antiga (sobrevive) e mais nova (morre), inclusive no wraparound de `age`. Integração em `tb/integration/execute_tb.sv`. Verificação do núcleo completo: decisão 13 (em aberto).

## Questões fechadas

1. ~~**Instruções `W` e `shamt` de 6 bits** na ALU~~ — **feito.** O
   `exec_op_t` ganhou `ALU_ADDW/SUBW/SLLW/SRLW/SRAW` e o `alu.sv` tem o
   caminho de 32 bits com extensão de sinal; `shamt` é de 6 bits nas formas de
   64 e de 5 nas `W`.

   A outra metade desta questão estava **mal formulada** e levou a uma
   correção errada. Ela dizia que o RTL "foi escrito para registradores de 7
   bits e precisa passar para 5", e o `REG_W` foi de 7 para 5. Mas o campo de
   destino do `fu_req_t`/`fu_resp_t` não é um registrador arquitetural: num
   núcleo com PRF ele carrega a **tag física**, que é o `dst_tag` que o rename
   devolve e o `wb_tag` que o CDB transmite. Com 5 bits a tag (6 bits hoje)
   fica truncada e o write-back escreve no registrador físico errado. São três
   larguras distintas:

   | Nome | O quê | Onde |
   |---|---|---|
   | `REG_W` = 5 | registrador arquitetural `x0`–`x31` | `uop_t.rs1/rs2/rd` |
   | `TAG_W` = `$clog2(PRF_ENTRIES)` | registrador físico | `fu_req_t.dst_tag`, `fu_resp_t.dst_tag` |
   | `AGE_W` = 8 | posição na ordem de programa | flush seletivo |

2. ~~**Quem define o enum de operação**~~ — o `exec_op_t` do
   `rtl/execute/execute_pkg.sv`, e o [[Decode]] o preenche direto do opcode.
   O pacote é **único**: o `uop_t` passou a morar nele e o `rtl/core_pkg.sv`
   foi apagado. Um campo `op` substitui os seis campos de classificação que o
   `core_pkg` tinha, porque o `exec_op_t` já codifica a FU (`fu_of(op)`), o
   tamanho e o sinal do acesso (`AGU_LB` x `AGU_LBU` x `AGU_LD`) e a semântica
   de 32 bits (`ALU_ADDW` x `ALU_ADD`).

3. ~~**Quantas FUs de cada tipo**~~ — 3, uma de cada. Portas de write-back: 3
   (ALU, Branch, retorno de load). Ver a tabela acima.

## Questões em aberto

1. **Interface com a predição** (`pred_taken`, `pred_target`), com
   [[Branch-Prediction]]. Os campos existem no `fu_req_t`, mas o `uop_t` não
   tem equivalente e não há de onde preenchê-los. Bloqueia a Branch Unit.
2. **Dado do store** até o [[Memory]]. A AGU recebe `src2` e hoje o ignora.
   **Decidido** em [[Memory]] (emissão fora de ordem, item 3), em duas etapas.
   Etapa 1: a AGU repassa `src2` por uma porta nova, `agu_store_data`, junto
   com o endereço; o `fu_resp_t` não muda. Etapa 2, só se as violações
   medidas pesarem: o Dispatch separa o store em STA (endereço, pela AGU) e STD
   (dado, da RS direto para o store buffer), como no Intel P6, e a AGU volta a
   ignorar `src2`.
3. **`PRF_ENTRIES`**, e portanto `TAG_W`. Hoje só existe o default 64 do
   `PRFRename`. Bloqueia o [[Dispatch]], que monta o `fu_req_t`.
4. **Quem atribui `age`.** Se for o índice do ROB, quem atribui é o
   [[Dispatch]] — e há uma restrição que ninguém tinha escrito:
   `age_is_younger` só é correta com menos de `2^(AGE_W-1)` instruções em voo,
   ou seja o ROB tem no máximo **128** entradas com `AGE_W = 8`. Um ROB maior
   cheio faz o flush seletivo matar a instrução errada.
5. **Modelo de flush.** A ALU e a AGU fazem flush **seletivo** por idade: morre
   só o que é mais novo que `flush_age`, e um resultado mais antigo guardado na
   saída sobrevive. O `PRFRename` faz flush **total**: restaura o
   `committed_map` e devolve todas as tags não-`AR`. Os dois não coexistem — um
   flush total invalida as tags das instruções mais antigas que o Execute
   deliberadamente deixou terminar. Quem resolve é o [[Pipeline-Control]], cuja
   página está vazia.
6. **`ALU_PC4`** foi acrescentado ao `exec_op_t` pelo Decode, para o valor de
   link do `jal` (que não passa pela Branch Unit, decisão 7). Acréscimo de
   contrato: precisa do aval do dono do Execute.
