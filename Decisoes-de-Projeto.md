# Decisões de Projeto

Decisões de projeto do núcleo superescalar, organizadas pelo que a arquitetura **RISC-V** impõe ou facilita. Cada decisão traz o fato da ISA que a motiva, a escolha feita e o estado atual (**decidida** ou **em aberto**).

> **Base da ISA (reunião de alinhamento):** o núcleo é **RV64I**, sem multiplicador, sem divisor e sem a extensão C. Os **dados** (registradores, PC, endereços) têm **64 bits** (`XLEN = 64`); as **instruções** têm **32 bits**, nos mesmos seis formatos do RV32 e com 32 registradores (5 bits por especificador). A largura da instrução é independente da largura do dado.

A ISA foi projetada para ser fácil de implementar em pipelines largos: codificação de tamanho fixo, campos de registrador em posição fixa, ausência de flags de condição, ausência de delay slots e no máximo um registrador de destino por instrução. Boa parte das decisões abaixo é consequência direta disso.

---

## 1. Subconjunto da ISA: RV64I, sem multiplicador e sem extensão C

**Estado: decidida (revisada na reunião de alinhamento).**

O núcleo implementa **RV64I**, sem a extensão M (sem `mul`/`mulh`/`div`/`rem`) e sem a extensão C. A versão anterior desta decisão era RV32IM; a mudança para 64 bits e a retirada da multiplicação foram decididas em reunião.

**Instrução x dado — a distinção que motivava confusão:**

| | Largura | Serve para |
|---|---|---|
| **Instrução** | 32 bits, fixa, alinhada a 4 bytes | identificar a operação e **quais** registradores usar (5 bits por especificador → 32 registradores) |
| **Dado** (`XLEN`) | 64 bits | o **conteúdo** de cada registrador, o PC, os endereços e os imediatos estendidos |

São independentes: a instrução não cresce porque o dado é de 64 bits, pois ela só carrega o número do registrador (0 a 31), não o valor dentro dele. É o RV64I padrão.

**O que o RV64 acrescenta ao RV32I:** as instruções `W` (`addw`, `subw`, `sllw`, `srlw`, `sraw` e as formas com imediato), que operam nos 32 bits baixos e estendem o sinal para 64; os acessos `ld`, `sd` e `lwu`; e deslocamentos com `shamt` de 6 bits.

A extensão **C** (instruções comprimidas de 16 bits) fica **fora do escopo**. Com ela, uma instrução pode começar em qualquer endereço múltiplo de 2 e atravessar a fronteira do bundle de busca, o que obriga o [[Fetch]] a realinhar e o [[Decode]] a expandir antes de decodificar. Sem C, toda instrução tem 32 bits e o bundle de `N` instruções é um bloco alinhado de `4N` bytes — a memória de instruções entrega `N` palavras por ciclo sem lógica de realinhamento.

## 2. Largura do núcleo: 3

**Estado: decidida como ponto de partida.**

Busca, decodificação, emissão e retirada de **3 instruções por ciclo** (por enquanto). A largura inicial era 2; passou a 3 para exercitar dependências dentro do bundle além do caso de um único par. A largura entra como parâmetro dos módulos para que mudar a largura seja uma mudança de constante, não de estrutura.

## 3. Decodificação paralela usando as posições fixas da ISA

**Estado: decidida.**

Em todos os formatos RISC-V (R, I, S, B, U, J), os campos ficam nos mesmos bits:

| Campo | Bits |
|---|---|
| `opcode` | 6:0 |
| `rd` | 11:7 |
| `funct3` | 14:12 |
| `rs1` | 19:15 |
| `rs2` | 24:20 |
| `funct7` | 31:25 |

Só o imediato muda de formato para formato. Consequências aproveitadas:

- Os `N` decodificadores são cópias idênticas e independentes — não há dependência entre slots.
- As dependências entre instruções do **mesmo bundle** (o `rs1`/`rs2` de um slot é igual ao `rd` de um slot anterior?) podem ser detectadas comparando bits fixos **antes** da decodificação completa, em paralelo com ela. Isso tira a rede de comparadores do caminho crítico do [[Dispatch]]. **Decidido**: os comparadores ficam no [[Decode]], e o [[Register-Rename]] recebe as dependências do bundle já resolvidas (para cada fonte e cada `rd`, qual slot anterior é o escritor mais próximo); o rename não compara números de registrador.
- Para saber se uma instrução escreve `rd`, basta o `opcode`: stores (`S`) e branches (`B`) não escrevem; todo o resto escreve. Não é preciso decodificar `funct3`/`funct7` para isso.

## 4. Sem flags de condição

**Estado: decidida (imposta pela ISA).**

RISC-V não tem registrador de flags. Os desvios condicionais (`beq`, `bne`, `blt`, `bge`, `bltu`, `bgeu`) comparam `rs1` com `rs2` diretamente, e `slt`/`sltu` produzem o resultado em um registrador comum.

Consequência: **não existe renomeação de flags** nem dependência implícita entre instruções aritméticas e desvios. A unidade de desvio é um comparador de 32 bits mais um somador para o alvo; o renomeador só lida com registradores inteiros. Arquiteturas com flags (x86, ARM) precisam de um mecanismo separado para isso — aqui ele simplesmente não existe.

## 5. `x0` fixo em zero

**Estado: decidida (imposta pela ISA).**

`x0` sempre lê zero e ignora escritas. Tratamento:

- Instrução com `rd = x0` não aloca registrador físico, não escreve no banco e não precisa de write-back. Vale para `nop` (`addi x0, x0, 0`) e para usos como `jal x0, alvo` (jump sem link).
- Leitura de `rs = x0` devolve a constante zero, sem consultar o banco físico. No caminho fora de ordem, o operando já nasce pronto.

## 6. No máximo um registrador de destino por instrução

**Estado: decidida (imposta pela ISA).**

Nenhuma instrução de RV64I escreve mais de um registrador. Logo o [[Register-Rename]] aloca **no máximo um** registrador físico por instrução e o ROB guarda **um** mapeamento antigo por entrada. Stores, branches e `fence` não alocam nada.

A única exceção prática são pares `mulh`/`mul` (ou `mulhu`/`mul`) com os mesmos operandos, que a especificação recomenda fundir para obter os 64 bits do produto de uma vez. **Em aberto**: implementar essa fusão no [[Decode]] ou tratar como duas instruções independentes.

## 7. Predição de desvios com as convenções da ISA

**Estado: decidida.**

RISC-V não tem bits de dica estática nos desvios. O que a ISA oferece:

- **Retornos**: a especificação define que `jalr` com `rs1 = x1` ou `x5` é retorno (pop na pilha de retorno) e `jal`/`jalr` com `rd = x1` ou `x5` é chamada (push). A [[Branch-Prediction]] implementa uma **RAS** seguindo essa convenção — é o que permite prever `ret` mesmo quando o alvo muda a cada chamador.
- **Sinal do imediato**: em `B`-type o deslocamento tem sinal; deslocamento negativo indica laço. Heurística de partida a frio: **tomado se para trás, não tomado se para frente**, até o preditor dinâmico aquecer.
- **`jal`**: alvo é `pc + imm`, conhecido já no decode. Não precisa de BTB nem de resolução em [[Execute]] — o [[Fetch]] pode redirecionar assim que a instrução for identificada.

O BTB do pipeline escalar é reaproveitado para `jalr` genérico e para os alvos dos branches.

## 8. Acesso à memória: só base + deslocamento

**Estado: decidida (imposta pela ISA).**

Loads e stores usam um único modo de endereçamento: `rs1 + imm12`. A AGU é um somador de 32 bits. Tamanhos byte/half/word com extensão de sinal (`lb`, `lh`) ou zero (`lbu`, `lhu`) — resolvidos por `funct3`, sem estado extra.

Acessos **desalinhados**: a ISA permite ao hardware suportar ou gerar exceção. Decisão: **gerar exceção de desalinhamento**, como no pipeline escalar. Suporte em hardware exigiria dividir o acesso em dois e complicaria a fila de stores.

Ordem de bytes: **little-endian**, como no RISC-V.

## 9. Modelo de memória e `fence`

**Estado: em aberto.**

RISC-V adota o modelo RVWMO. Com um único núcleo e sem dispositivos mapeados em memória, a ordem observada é a do próprio programa e `fence` pode ser tratado como instrução que **drena a fila de stores** antes de prosseguir. `fence.i` (sincronização de instruções) exige descartar o que foi buscado e recomeçar do próximo PC — importa só se houver código automodificável nos testes.

A decidir: se `fence` vira nop ou dreno, e se `fence.i` entra no escopo.

## 10. Exceções precisas e CSRs mínimos

**Estado: decidida em parte.**

A especificação exige exceções **precisas**: `mepc` deve apontar para a instrução faltosa e nenhum efeito de instrução posterior pode ser visível. Fontes de exceção no subconjunto: instrução ilegal, `ecall`, `ebreak`, acesso desalinhado.

- Em um núcleo **em ordem**, precisão vem por construção.
- Em um núcleo **fora de ordem**, é o motivo de existir o ROB: a exceção só é levantada quando a instrução chega ao topo, em [[Retirement]].

CSRs mínimos para isso (Zicsr): `mepc`, `mcause`, `mtvec`, `mtval`. **Em aberto**: se o núcleo terá tratador de exceção de verdade ou apenas parará a simulação reportando a causa — o suficiente para validar a precisão.

Instruções que alteram estado de controle (`csrrw`, `ecall`, `fence.i`, `mret`) são **serializantes**: executam apenas quando são a instrução mais antiga em voo, com o pipeline drenado.

## 11. Extensão M

**Estado: cancelada (reunião de alinhamento).** O núcleo é RV64I, sem multiplicação (decisão 1). Não há unidade MUL no Execute, e o `MulPipelined32Bits` do pipeline escalar não é reaproveitado — ele é de 32 bits e não serviria para `XLEN = 64` de qualquer modo. Texto original mantido como histórico:

> `mul`, `mulh`, `mulhu`, `mulhsu` iriam para o `MulPipelined32Bits` do pipeline escalar. Uma única unidade MUL para a largura 3.

## 12. Execução em ordem x fora de ordem

**Estado: decidida (reunião de alinhamento).** O núcleo é **fora de ordem**. O [[Register-Rename]] (variante PRF), o ROB externo e o dispatch de bundle já seguem esse modelo. A tabela e os critérios abaixo ficam como registro da análise que levou à decisão.

Superescalar e fora de ordem são escolhas independentes: o núcleo pode buscar e emitir várias instruções por ciclo mantendo a ordem estrita do programa. A ISA não força nenhuma das duas — mas as decisões 4, 5 e 6 acima (sem flags, `x0`, um destino por instrução) tornam a renomeação em RISC-V mais barata do que em outras arquiteturas, o que pesa a favor do fora de ordem.

| | Superescalar **em ordem** | Superescalar **fora de ordem** |
|---|---|---|
| Emissão | Em pares, na ordem do programa | Qualquer instrução pronta, em qualquer ordem |
| Dependência falsa (WAR/WAW) | Não aparece | Precisa de renomeação |
| Estruturas necessárias | Scoreboard, forwarding | RAT, banco físico, free list, issue queue, ROB |
| [[Register-Rename]] | Não existe | Essencial |
| [[Dispatch]] | Não existe | Essencial |
| [[Completion]] x [[Retirement]] | São a mesma coisa | Separados |
| Exceções precisas | Por construção | Só com ROB |
| Custo de miss de cache | Trava o núcleo | Só trava as dependentes |
| Esforço de verificação | Próximo do pipeline escalar atual | Bem maior |

Critérios para decidir:

- **Escopo**: o fora de ordem é um projeto novo; o em ordem é uma extensão incremental do pipeline escalar existente.
- **Ganho real**: medir em simulação quanto o em ordem perde por bloqueio de dependência nos binários de teste.
- **Caminho incremental**: construir o em ordem primeiro e usá-lo como base — e como modelo de referência — para o fora de ordem. [[Fetch]], [[Decode]], [[Branch-Prediction]] e boa parte do [[Execute]] servem aos dois.

## 13. Verificação contra o pipeline escalar

**Estado: em aberto (reaberta na reunião).** O RV32I-pipeline não serve mais como referência direta: ele é RV32I e este núcleo é RV64I, então os binários não são os mesmos. É preciso um **modelo de referência RV64I** (por exemplo, um simulador de ISA em software, ou Spike) cujo estado arquitetural final seja comparado ao do núcleo. A definição desse modelo fica pendente. Texto original mantido como histórico:

> O RV32I-pipeline viraria modelo de referência: os mesmos binários rodariam nos dois núcleos e o estado arquitetural final precisaria ser idêntico.

## 14. Dono da fila de ordem: ROB externo

**Estado: decidida** (para PRF e RRF; a escolha da variante de rename segue em aberto).

O ROB é um módulo à parte e o único dono da ordem de programa. O módulo de [[Register-Rename]] não guarda fila de ordem: no dispatch devolve `dst_tag` e `old_tag`, e no commit recebe do ROB `commit_rd`, `commit_tag` e `commit_old_tag` apenas para instruções com destino (`has_dest`). Isso evita duas filas (`head`/`tail`/`count`) que precisariam andar sincronizadas, e permite que stores e desvios ocupem o ROB sem passar pelo rename.

- **Motivo**: o rename só enxerga instruções que escrevem registrador; o ROB precisa enxergar todas. A `old_tag` só existe no ciclo do dispatch, então o ROB a captura ali.
- **Custo**: o rename perde o commit autônomo e o testbench unitário passa a usar um ROB simulado (mock) para dirigir as entradas de commit.
- **Em aberto**: caminho de leitura do valor retirado para a verificação da decisão 13 (hoje `commit_data`).

## 15. Dispatch do bundle: tudo ou nada

**Estado: decidida.**

O bundle de até `W` instruções entra no rename inteiro ou não entra. Se as tags livres não bastam para todos os slots que escrevem registrador, ou se o ROB ou a Reservation Station não têm entradas para todos os slots válidos, o bundle inteiro espera; não há aceitação parcial de um prefixo.

- **Motivo**: um único `dispatch_ready` para o bundle. Com aceitação parcial, o Decode precisaria reapresentar os slots restantes deslocados para o slot 0, e as dependências calculadas para o bundle original deixariam de valer.
- **Custo**: com poucas tags livres, um bundle cujo primeiro slot caberia fica parado. Só pesa quando a Free List está quase vazia.
- **Reservation Station**: o rename recebe um único `rs_ready` para o bundle. Como esse bit é calculado (uma RS centralizada ou uma contagem por tipo de unidade funcional) depende da organização das RS, que segue em aberto em [[Home]].

## 16. Valor do operando lido no issue, não no dispatch

**Estado: decidida** (vale para o rename PRF; a escolha da variante de rename segue em aberto).

O dispatch devolve para cada fonte só `src*_tag` e `src_ready`. O valor não sai do rename nesse ciclo: quem precisa dele (o issue) lê `value[tag]` pelas portas `read_tag -> read_data` do [[Register-Rename]]. O bypass do writeback continua no `src_ready` do dispatch, para a instrução não perder o broadcast do ciclo.

- **Motivo**: sintetizado em sky130 a 25 ns, o caminho `rs` -> mapa -> `value[]` -> bypass -> `src*_data` era o crítico, e as 6 portas de dados do dispatch somavam-se às 6 portas `read_tag` (12 muxes 64:1 de 64 bits sobre flip-flops).
- **Custo**: a Reservation Station não captura o valor no dispatch; operandos prontos são lidos no issue, o que pede portas de leitura no caminho do issue. A página [[Dispatch]] descreve a captura de valor na RS como no livro; neste projeto a RS guarda tag e ready.
- **Em aberto**: quantas portas de leitura (`READ_N`) e em que ciclo o issue as usa. Proposta implementada: `READ_N = 6` (2 da ALU, 2 da Branch Unit, 2 da AGU, decisão 17), lidas no mesmo ciclo da emissão.

## 17. Memória: loads e stores emitidos fora de ordem

**Estado: decidida em parte.** Detalhes em [[Memory]], seção "Emissão fora de ordem".

Loads e stores saem da `rs_mem` fora de ordem, em vez da emissão em ordem da organização de referência do livro (Shen & Lipasti, fig. 5.33). Um store parado esperando o dado deixa de segurar os loads que não dependem dele. O mecanismo segue o livro (fig. 5.36) e o MOB do Intel P6 (Shen & Lipasti, 7.6):

- **Alocação no dispatch, em ordem de programa:** cada load reserva uma entrada no load buffer e cada store uma entrada no store buffer, e a uop carrega o índice. Buffer cheio para o dispatch. O Memory exporta `sb_free`/`sb_tail` e `lb_free`/`lb_tail`; o Dispatch calcula o índice e a cor de cada slot e devolve as máscaras `sb_alloc`/`lb_alloc`. O índice e a cor vão na entrada da `rs_mem` e seguem até o Memory por portas laterais da AGU (`agu_lsq_idx`, `agu_color`), sem mudar o `fu_req_t` nem o `fu_resp_t`. A reserva não guarda conteúdo: endereço, dado e `op` (tamanho e sinal) chegam todos pela AGU (`agu_op`). Interface em [[Memory]], seção "Alocação no dispatch: interface".
- **Cor do store (*store coloring*):** cada load guarda o índice do último store alocado antes dele e só compara o endereço com stores mais antigos.
- **Load especulativo:** o load executa sem esperar stores mais antigos de endereço desconhecido e fica no load buffer no estado *finished* (o *finished load buffer* do livro é o mesmo load buffer). Quando um store executa, o endereço dele é comparado com os loads *finished* mais novos que ele; se houver match, a entrada do store no ROB é marcada e, no commit do store, todas as instruções mais novas são descartadas e executadas de novo. A checagem não fica no commit, como no livro, porque o ROB faz commit de até `W` instruções por ciclo e o load com violação poderia fazer commit no mesmo ciclo que o store.
- **Load bypassing e load forwarding** a partir do store buffer. O forwarding só acontece quando o store mais novo com match cobre todos os bytes do load; com cobertura parcial (`SB` seguido de `LD`, por exemplo) o load espera o store sair do store buffer, como no P6 (Shen & Lipasti, 7.6).
- **Dado do store, em duas etapas:**
  1. O store é uma uop e uma entrada de RS, e só sai com `src1` e `src2` prontos. A AGU repassa o dado por uma porta nova, `agu_store_data`; o `fu_resp_t` não muda.
  2. Só se as violações medidas nos testes pesarem: o [[Dispatch]] separa o store em STA (endereço, pela AGU) e STD (dado, da RS direto para o store buffer), como no P6. O Decode continua gerando uma uop por store.
- **Descartado:** separar o store em duas uops no Decode, porque um bundle com store teria mais uops que os `W` slots e cada store ocuparia dois slots de rename, dispatch e commit.
- **Uma AGU para loads e stores**, por recomendação do professor Ivan (dezembro de 2026). A `rs_mem` emite um acesso por ciclo: loads primeiro e, entre dois loads ou dois stores, o mais antigo. Antes o projeto tinha duas AGUs, uma para load e outra para store, como no P6. A checagem de violação do store também compara com o load que executa no mesmo ciclo pelo caminho do load (um load reemitido pelo load buffer), porque nenhuma das duas buscas enxerga a outra nesse caso.
- **Load que não pode terminar espera no load buffer**, como no P6, e não volta para a `rs_mem`. O load buffer o reemite quando o store que bloqueia sai do store buffer (segunda busca associativa, pelo índice do store).
- **Sinal de violação gerado pelo load buffer:** a checagem é feita no load buffer, e é ele que avisa o ROB, numa porta própria, com a idade do store; o ROB marca a entrada do store e faz o flush no commit dele.
- **Flush de violação no ROB:** o `retire_team` recebe `viol_valid` e `viol_age` (a idade do store) e marca a entrada do store com um bit próprio, separado do de exceção, porque a violação chega no mesmo ciclo em que o store completa e a marca de exceção só vale para entradas ainda não completas. O store marcado faz commit como qualquer store; as instruções mais novas do mesmo grupo não fazem commit, o flush é total e o Fetch recomeça em `pc_do_store + 4`, sem trap (`mepc`, `mcause` e `mtval` não mudam). Se o store também tem exceção, vale a exceção. Entre violação e desvio mal previsto, o mais antigo define o flush. Flush seletivo, recomeçando no PC do load, fica para quando houver flush por idade.
- **Tamanhos do P6:** store buffer com 12 entradas e load buffer com 16, como parâmetros.
- **Sem memória virtual:** não há TLB; o endereço da AGU já é físico.
- **Sem cache, por enquanto:** a memória de dados é uma memória simples e **síncrona** (dado pelo menos um ciclo depois do endereço), com uma porta de leitura e uma de escrita (1R1W), palavra de 64 bits com *byte enable* na escrita, conteúdo inicial por `$readmemh` (só na simulação) e interface com handshake, para que uma cache possa entrar depois no mesmo lugar. Na síntese, duas macros SRAM do sky130 (OpenRAM, `sky130_sram_2kbyte_1rw1r_32x512_8`) formam a palavra de 64 bits. Detalhes em [[Memory]], seções "Cache e hierarquia" e "Caminho do load e memória de dados".

- **Motivo**: loads costumam abrir cadeias de dependência; executá-los cedo adianta as instruções que dependem deles.
- **Custo**: load buffer e store buffer com busca associativa, e um tipo de flush a mais no ROB, sem trap.
- **Em aberto**:
  - na etapa 2, como o STD avisa o ROB que terminou;
  - o tipo de cache, quando a memória de dados simples for trocada por uma;
  - o tratamento de `fence`, que continua na decisão 9.

---

## Resumo

| # | Decisão | Estado |
|---|---|---|
| 1 | RV64I, sem M, sem C; instrução de 32 bits, dado de 64 bits | decidida |
| 2 | Largura 3, parametrizável | decidida |
| 3 | Decode paralelo por campos fixos; comparadores do bundle no decode | decidida |
| 4 | Sem renomeação de flags | imposta pela ISA |
| 5 | `x0` não aloca nem lê do banco | imposta pela ISA |
| 6 | Um destino físico por instrução | imposta pela ISA |
| 7 | RAS por convenção de `x1`/`x5`; `jal` resolvido no decode | decidida |
| 8 | AGU = somador; desalinhado gera exceção; little-endian | decidida |
| 9 | Tratamento de `fence` / `fence.i` | em aberto |
| 10 | Exceções precisas; CSRs mínimos; serialização | em parte |
| 11 | Extensão M | cancelada (sem multiplicador) |
| 12 | Fora de ordem | decidida |
| 14 | ROB externo é dono da fila de ordem; rename sem fila | decidida |
| 16 | Valor do operando lido no issue; dispatch só devolve tag e ready | decidida |
| 13 | Modelo de referência de verificação | **em aberto** (precisa de modelo RV64I) |
| 15 | Dispatch do bundle tudo ou nada | decidida |
| 17 | Loads e stores fora de ordem; alocação no dispatch; dado do store em duas etapas | em parte |
