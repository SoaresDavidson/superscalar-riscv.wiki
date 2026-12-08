# Glossário

Siglas e termos usados na wiki, nos READMEs e no código. Em ordem alfabética dentro de cada grupo. Termos de rename com mais detalhe estão na [legenda do Register Rename](Register-Rename#legenda-de-termos).

## Estruturas e blocos do núcleo

| Termo | Nome completo | O que é |
|---|---|---|
| **AGU** | Address Generation Unit | Unidade funcional que calcula o endereço de load/store: `src1 + imm`. Também detecta desalinhamento. |
| **ALU** (ULA) | Arithmetic Logic Unit | Unidade funcional de operações inteiras: soma, subtração, lógicas, deslocamentos, comparações. |
| **ARF** | Architectural Register File | Banco com os 32 registradores arquiteturais (`x0`–`x31`). Só existe nas variantes de rename com RRF; o núcleo usa PRF unificado. |
| **BTB** | Branch Target Buffer | Tabela que guarda o destino de desvios já vistos, para o Fetch saber para onde ir antes de decodificar. |
| **Branch Unit** | | Unidade funcional que resolve desvios (`BEQ`, `JALR`...) e pede redirect quando a predição erra. |
| **Bundle** | | Grupo de até `W` instruções que andam juntas por um estágio no mesmo ciclo. |
| **CDB** | Common Data Bus | Barramento que leva `(tag, valor)` de uma unidade funcional para o PRF e para as RS. No código: `wb_valid`/`wb_tag`/`wb_data`. |
| **D-cache / I-cache** | Data / Instruction cache | Cache de dados (loads e stores) e cache de instruções (Fetch). |
| **Finished load buffer** | | Nome do livro para os loads já executados especulativamente, esperando o commit. Neste núcleo é o próprio load buffer, no estado *finished*. Ver [[Memory]]. |
| **Load buffer** (LB) | | Fila de loads em voo, alocada no dispatch em ordem de programa. Guarda endereço e tamanho de cada load executado, para detectar violações. Ver [[Memory]]. |
| **Free List** | | Fila dos registradores físicos livres; o rename tira um dela para cada destino. |
| **FU** | Functional Unit | Unidade funcional: ALU, Branch Unit ou AGU. |
| **L1 / L2** | Level 1 / Level 2 | Níveis da hierarquia de cache. L1 é o mais próximo do núcleo, pequeno e rápido; L2 é maior e mais lento. |
| **LSQ** | Load/Store Queue | Nome genérico para as filas de loads e stores em voo. Inclui o store buffer. |
| **LSU** | Load/Store Unit | A unidade que executa o acesso à memória: lê a cache para loads, gerencia o store buffer. No projeto é o bloco [[Memory]]; por isso as portas se chamam `lsu_resp`, `lsu_ready`. |
| **Mapping Table** (RAT) | Register Alias Table | Tabela `registrador arquitetural → registrador físico` atual. |
| **Missed load queue** | | Fila de loads que falharam na cache, numa cache não bloqueante. Smith & Sohi chamam de **MHSR** (Miss Handling Status Registers). |
| **MOB** | Memory Order Buffer | Nome do Intel P6 para o conjunto load buffer + store buffer. |
| **PipeFifo** | | FIFO entre Fetch e Decode no código (`rtl/buffer/`). |
| **PRF** | Physical Register File | Banco de registradores físicos. No PRF unificado (decisão 14), guarda tanto o estado arquitetural quanto os resultados especulativos. |
| **RAS** | Return Address Stack | Pilha que prevê o endereço de retorno de funções (`JALR` de retorno). |
| **ROB** | Reorder Buffer | Fila circular em ordem de programa. Instruções terminam fora de ordem, mas só fazem commit na cabeça do ROB, em ordem. Garante exceções precisas. No código: `retire_team`. |
| **RRAT** | Retirement RAT | Cópia da Mapping Table só com mapeamentos que já fizeram commit. Restaura o rename num flush (`retire_rrat.v`). |
| **RRF** | Rename Register File | Banco separado para resultados especulativos, nas variantes de rename sem PRF unificado. |
| **RS** | Reservation Station | Fila onde a instrução espera os operandos ficarem prontos antes de ir para a FU. No código: `rs_int` (ALU e desvios) e `rs_mem` (AGU). |
| **SAB / SDB** | Store Address / Data Buffer | No P6, o store buffer dividido em endereços e dados. |
| **Store buffer** (SB) | | Fila de stores esperando para escrever na memória, dividida em *finished* e *completed*. Ver [[Memory]]. Não confundir com a instrução `SB` (store byte). |
| **TLB** | Translation Lookaside Buffer | Cache de traduções endereço virtual → físico. Não existe no projeto (sem memória virtual). |

## Estágios e eventos

| Termo | O que é |
|---|---|
| **Fetch** | Busca `W` instruções por ciclo na memória de instruções. |
| **Decode** | Transforma cada instrução de 32 bits numa uop. |
| **Rename** | Troca registradores arquiteturais por físicos (tags). |
| **Dispatch** | Coloca a instrução renomeada na RS e aloca uma entrada no ROB. |
| **Issue** | A RS escolhe uma instrução com operandos prontos e manda para a FU. *Select* é escolher; *wakeup* é marcar um operando como pronto quando a tag dele passa no CDB. |
| **Execute** | A FU calcula o resultado. |
| **Finish** | A instrução terminou a execução (resultado pronto), ainda especulativa. |
| **Complete** | A instrução fez commit: o resultado virou estado arquitetural. |
| **Commit** | Mesmo que *complete* no projeto. Sempre em ordem de programa, na cabeça do ROB. |
| **Retire** | Para stores (Shen & Lipasti): escrever de fato na memória, depois do commit. Em outros textos é sinônimo de commit; o bloco `retire_team` usa nesse sentido. |
| **WB** (write-back) | Escrita do resultado da FU no PRF, com aviso às RS pelo CDB. |
| **Flush** | Descarta todo o trabalho especulativo (instruções mais novas que um desvio errado ou uma exceção). |
| **Redirect** | Pedido para o Fetch recomeçar em outro PC (desvio mal previsto, `JAL`, trap). |
| **Stall** | Um estágio fica parado por falta de recurso ou de operando. |
| **Back-pressure** | O estágio seguinte baixa `ready` e o anterior para de enviar. |
| **Trap** | Desvio para o tratador de exceção (`mtvec`). |

## Conceitos

| Termo | Nome completo | O que é |
|---|---|---|
| **Aliasing** | | Dois acessos à memória no mesmo endereço. |
| **Bank conflict** | | Dois acessos no mesmo ciclo ao mesmo banco de uma cache dividida em bancos; um espera o outro. |
| **Exceção precisa** | | Ao entrar no trap, todas as instruções anteriores à faltosa fizeram commit e nenhuma posterior deixou efeito. |
| **Hit / miss** | | O dado está / não está na cache. |
| **IPC** | Instructions Per Cycle | Instruções que fazem commit por ciclo, em média. Mede o desempenho do núcleo. |
| **Load bypassing** | | Load executa antes de stores mais antigos com endereço diferente. |
| **Load forwarding** | | Load recebe o dado direto de um store mais antigo com o mesmo endereço, sem ler a cache. |
| **OoO** | Out-of-Order | Execução fora de ordem. |
| **RAW / WAR / WAW** | Read/Write After Write/Read | Tipos de dependência. RAW é verdadeira; WAR e WAW são falsas (só de nome) e o rename as elimina. |
| **Serializante** | | Instrução que só executa quando é a mais antiga em voo, com o pipeline vazio (`ecall`, `fence.i`, CSR). |
| **Especulativo** | | Resultado de uma instrução que ainda pode ser descartada (está depois de um desvio não resolvido ou de uma possível exceção). |

## ISA (RISC-V)

| Termo | O que é |
|---|---|
| **ISA** | Instruction Set Architecture: o conjunto de instruções visível ao programador. |
| **RV64I** | RISC-V de 64 bits, só inteiros, sem multiplicação/divisão (decisões 1 e 11). Detalhes em [[ISA-RV64]]. |
| **XLEN** | Largura dos dados e registradores: 64 no projeto. Parâmetro, nunca valor fixo no código. |
| **opcode / funct3 / funct7** | Campos da instrução que identificam a operação. |
| **rs1 / rs2 / rd** | Registradores fonte 1 e 2 e de destino (arquiteturais, 5 bits). |
| **imm** | Imediato: constante codificada na instrução, estendida com sinal até `XLEN`. |
| **shamt** | *Shift amount*: quantidade de deslocamento (6 bits no RV64). |
| **Instruções W** | `ADDW`, `SLLIW`...: operam nos 32 bits baixos e estendem o sinal do resultado. |
| **CSR** | Control and Status Register: registradores de controle (`mstatus`, `mtvec`...), acessados pela extensão **Zicsr**. |
| **mtvec / mepc / mcause / mtval** | Endereço do tratador de trap / PC da instrução faltosa / causa / valor extra (ex.: endereço desalinhado). |
| **ecall / ebreak / mret** | Chamada de sistema / breakpoint / retorno do tratador de trap. |
| **fence / fence.i** | Ordena acessos à memória / sincroniza memória de instruções com a de dados (extensão **Zifencei**). |
| **RVWMO** | RISC-V Weak Memory Ordering: o modelo de memória do RISC-V. |

## Nomes no código

| Nome | O que é |
|---|---|
| **uop** (`uop_t`) | *Micro-operation*: a instrução já decodificada, no formato que o núcleo usa (`rtl/execute/execute_pkg.sv`). |
| **`exec_op_t`** | Enum da operação que a FU executa (`ALU_ADD`, `AGU_LD`...). |
| **`fu_req_t` / `fu_resp_t`** | Pedido para uma FU (operandos, `dst_tag`, `age`) e resposta dela (resultado, exceção). |
| **`W`** / `WIDTH` | Largura do núcleo: instruções por ciclo em fetch, decode, dispatch e commit. Hoje 3. |
| **`REG_W`** | Bits de um registrador **arquitetural** (5). |
| **`TAG_W`** | Bits de uma **tag** = índice de registrador físico (`$clog2(PRF_ENTRIES)`). |
| **`AGE_W`** / `age` | Bits da **idade**: posição em ordem de programa, para saber quem é mais velho num flush seletivo. |
| **`dst_tag` / `old_tag`** | Registrador físico novo do destino / o que ele substituiu (liberado no commit). |
| **`has_dest`** | A instrução escreve registrador. |
| **`WB_N` / `ROB_N`** | Número de barramentos de write-back / de portas de resposta ao ROB. |
| **`valid` / `ready`** | Handshake: transferência acontece quando os dois estão em 1. |
| **`st_commit` / `ld_commit`** | Stores / loads que fizeram commit neste ciclo. |
| **`lsu_resp` / `lsu_ready`** | Resposta do Memory com o dado do load / Memory pronto para receber commit de store. |
| **`agu_is_load`** | A resposta da AGU é de um load (o load só termina quando o dado volta). |
| **`DEEP2`** | Parâmetro que escolhe a variante do `retire_team`. |

### Prefixos e sufixos

Um sinal costuma ter a forma `<grupo>_<campo>`: o prefixo diz a que porta ou evento o sinal pertence, e o campo diz o que ele carrega (`ex_addr` é o endereço do load que executa; `reissue_age` é a idade do load reemitido). Os mesmos campos aparecem em vários grupos: `_valid`, `_ready`, `_addr`, `_op`, `_idx`, `_age`, `_dst_tag`, `_color`, `_data`.

**Prefixos de grupo no Memory** (`rtl/memory/`):

| Prefixo | Significa | Exemplos |
|---|---|---|
| `sb_` / `lb_` | store buffer / load buffer, na interface com o Dispatch | `sb_alloc`, `sb_free`, `sb_tail`, `lb_alloc` |
| `st_` | store: a resposta da AGU com um store, no `store_buffer`, ou o commit de stores | `st_valid`, `st_data`, `st_idx`, `st_commit` |
| `ld_` | load: o commit de loads | `ld_commit` |
| `ex_` | *execution*: o load que executa neste ciclo e a resposta da busca para ele, do `load_pipe` para o `load_buffer` | `ex_valid`, `ex.ld.addr`, `ex.fw.full`, `ex_done` |
| `reissue_` | *reissue*: o load que o `load_buffer` oferece para executar de novo | `reissue_valid`, `reissue_ready`, `reissue.addr` |
| `sx_` | *store execution*: o store que a AGU executa, visto pelo `load_buffer` para checar violação | `sx_valid`, `sx.addr`, `sx.age` |
| `fw_` | *forwarding*: a busca de um load no `store_buffer` e a resposta dela | `fw_req.addr`, `fw_req.color`, `fw_resp.match`, `fw_resp.full`, `fw_resp.data` |
| `ret_` | *retired*: o store que saiu do `store_buffer` (gravou na memória) neste ciclo | `ret_valid`, `ret_idx` |
| `viol_` | violação de ordem de memória, do `load_buffer` para o ROB | `viol_valid`, `viol_age` |
| `wr_` / `rd_` | porta de escrita / de leitura da memória de dados | `wr.strb`, `rd_addr`, `rd_resp_valid` |
| `lsu_` | a interface do Memory com o resto do núcleo (*Load/Store Unit*) | `lsu_resp`, `lsu_ready` |
| `lsq_` | índice numa das filas (*Load/Store Queue*): store buffer ou load buffer | `lsq_idx_t`, `agu_lsq_idx` |
| `agu_` | saída da AGU (uma só, para loads e stores) | `agu_resp`, `agu_store_data`, `agu_op` |
| `ent` / `ent_` | `ent[i]` é a entrada `i` de um buffer, um struct (`sb_ent_t`, `lb_ent_t`); um array `ent_x` é uma visão calculada a partir dele, um elemento por entrada | `ent[i].state`, `ent[i].ld`, `ent_mask`, `ent_viol` |
| `e1` | o load no estágio E1 do `load_pipe`, um `ld_info_t`: o reemitido ou o da AGU, o que o `pick_reissue` escolheu | `e1.addr`, `e1_valid` |
| `e2` | registrador do estágio E2 do `load_pipe`, um `e2_t` | `e2.valid`, `e2.data` |

Atenção a `rd_`: no Memory é a porta de leitura da memória; em `rd_tag`/`rd_data` do `core` são as portas de leitura do PRF; e `rd` sozinho é o registrador de destino da instrução RISC-V.

**Outros prefixos de grupo:**

| Prefixo | Significa | Exemplos |
|---|---|---|
| `ren_` | rename, na interface com o Dispatch | `ren_rs_ready` |
| `rob_` | ROB | `rob_alloc` |
| `wb_` | write-back (o CDB) | `wb_valid`, `wb_tag`, `wb_data` |

**Sufixos e convenções:**

| Forma | Significa | Exemplos |
|---|---|---|
| `_valid` / `_ready` | os dois lados do handshake | `rd_valid`, `rd_ready` |
| `_go` | o handshake aconteceu: `valid && ready`, a transferência sai nesta borda | `rd_go`, `wr_go` |
| `_resp` | resposta de uma unidade | `agu_resp`, `lsu_resp`, `rd_resp_data` |
| `_q` | saída de registrador (o valor guardado, visto um ciclo depois) | `valid_q`, `stall_q` |
| `_next` | o valor que o registrador vai receber na próxima borda | `head_next`, `commit_ptr_next` |
| `_idx` | índice numa fila ou tabela | `st_idx`, `fw_idx` |
| `_ptr` | ponteiro de fila com bit de volta | `commit_ptr`, `sb_ptr_t` |
| `_tail` / `_head` | fim (onde aloca) / começo (o mais antigo) de uma fila | `sb_tail`, `lb_tail` |
| `_free` / `_alloc` | entradas livres / alocação neste ciclo | `sb_free`, `lb_alloc` |
| `_cand` | candidato a usar um recurso, antes do árbitro | `agu_cand`, `ld_cand` |
| `_t` | tipo (`typedef`) | `uop_t`, `fu_resp_t`, `sb_ptr_t` |
| `_pkg` | package | `execute_pkg`, `memory_pkg` |
| `_W` | largura em bits | `TAG_W`, `SB_PTR_W` |
| `_ENTRIES` | número de entradas de uma estrutura | `SB_ENTRIES`, `LB_ENTRIES` |
| `n_` | contagem | `n_alloc`, `n_commit` |
| `S_` | estado de uma máquina de estados ou de uma entrada | `S_FREE`, `S_WAIT`, `S_FIN` |
| `g_` | bloco `generate` | `g_view`, `g_half` |
| `u_` | instância de módulo | `u_agu`, `u_sram` |
| `unused_` | fio que só junta bits sem uso, para o lint não reclamar | `unused_resp`, `unused_dout0` |
| `b` no final | sinal ativo em nível baixo (*bar*), nas macros SRAM | `csb0`, `web0` |

## Ferramentas e verificação

| Termo | O que é |
|---|---|
| **RTL** | Register Transfer Level: o código SystemVerilog sintetizável (`rtl/`). |
| **TB** | Testbench: código que gera estímulos e confere o resultado (`tb/`). |
| **DUT** | Device Under Test: o módulo sendo testado. |
| **Verilator** | Simulador e lint. `make test` compila cada testbench num binário (`--binary --timing`), `make lint` checa o RTL com `-Wall`. O CI usa a imagem `verilator/verilator:v5.054`. Simula dois estados: sem `x`, um registrador sem reset começa em 0. |
| **Lint** | Checagem estática de erros e avisos no código, sem simular. |
| **PnR** | Place and Route: posicionamento e roteamento físico (`make librelane`, com LibreLane). |
| **Spike** | Simulador de referência da ISA RISC-V, candidato a modelo de referência (decisão 13, em aberto). |
