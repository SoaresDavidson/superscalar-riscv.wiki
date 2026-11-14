# Register Rename (Renomeação de Registradores)

Mapeia os registradores arquiteturais em registradores renomeados para eliminar as dependências falsas (WAR e WAW) causadas pela reciclagem de registradores. Com isso, instruções independentes podem executar em qualquer ordem.

> Etapa que **só existe se o núcleo for fora de ordem**, e por decisão 12 o núcleo **é** fora de ordem, com a variante **PRF unificado** — ver [[Decisoes-de-Projeto]]. O despacho das instruções para as filas está em [[Dispatch]]. O módulo implementado é o `rtl/rename/PRFRename.sv`; as outras duas variantes descritas abaixo ficam como registro da análise.

Termos usados nesta página (XLEN, tag, commit, allocate, WB, metadata, registrador físico / arquitetural / renomeado) estão explicados na [legenda de termos](#legenda-de-termos) no fim da página.

---

## Como funciona

Cada instrução que escreve em um registrador de destino recebe um **novo nome** para esse destino. Os registradores de operando podem então ler seus dados de dois lugares: do banco de registradores arquiteturais ([ARF](#arf)) ou do banco de registradores renomeados ([RRF](#rrf)).

<img width="614" height="283" alt="Register rename: ARF e RRF" src="https://github.com/user-attachments/assets/16b3b52a-daef-4f0f-8e9c-ba36dc3aeced" />

### Escolha da origem do operando

Para cada registrador fonte `rs`, o operando é escolhido pela seguinte regra:

- Se `rs` **não possui escrita pendente** (`busy = 0`), o valor é lido diretamente do ARF.
- Se `rs` **possui escrita pendente** (`busy = 1`), a [Mapping Table](#mapping-table) indica a tag do RRF para onde ele foi renomeado:
  - se a entrada do RRF já está **válida**, o valor é lido do RRF;
  - se ainda **não está válida**, a instrução recebe apenas a **tag** e espera o resultado ser escrito.

| `ARF[rs].busy` | `RRF[tag].valid` | Origem do operando |
|---|---|---|
| 0 | — | `ARF[rs].data` |
| 1 | 1 | `RRF[tag].data` |
| 1 | 0 | espera pela `tag` |

### Ciclo de vida de um destino renomeado

1. **Allocate** (no dispatch): o destino `rd` recebe um RRF livre; `MapTable[rd]` passa a apontar para ele e `ARF[rd].busy = 1`.
2. **Writeback** (fim da execução): o resultado é escrito no RRF e a entrada fica `valid = 1`.
3. **Commit** (retirement): o valor do RRF é copiado para o ARF, `ARF[rd].busy = 0` e o RRF é liberado.

---

## Implementações

Existem três formas de organizar as estruturas do register rename. Todas seguem a mesma ideia: o destino recebe um novo nome e os operandos seguem a regra acima para decidir de onde ler o dado. O que muda é **onde o valor renomeado fica armazenado** e, portanto, **o que a tag indexa**.

| Implementação | Onde o valor renomeado fica | A tag indexa |
|---|---|---|
| [RRF separado](#register-rename-como-estrutura-separada) | RRF | entrada do RRF |
| [Parte do ROB](#register-rename-como-parte-do-rob) | entrada do ROB | entrada do ROB |
| [PRF unificado](#pooled-register-file-prf) | registrador físico | registrador físico |

---

### Register Rename como estrutura separada

<img width="549" height="185" alt="RRF separado (livro)" src="https://github.com/user-attachments/assets/ce677123-3fc8-47a9-b941-ed21e62e9132" />

Nessa implementação o [ARF](#arf) possui os campos `data`, `busy` e `tag`:

- `busy` indica que aquele registrador possui uma escrita pendente;
- `tag` indica para qual entrada do [RRF](#rrf) ele foi renomeado (esse campo pode ficar no próprio ARF ou em uma [Mapping Table](#mapping-table) separada).

É necessária uma estrutura para que o RRF receba os resultados das unidades funcionais (writeback) e consiga escrever no ARF (commit). A entrada do [ROB](#rob-entry) guarda qual RRF pertence a cada instrução, e a [Free List](#free-list) controla quais RRFs estão livres.

**Caminho de dados:**

![Caminho de dados — register rename com RRF separado](https://github.com/SoaresDavidson/superscalar-riscv/blob/main/docs/desenho_caminho_dados/register_rename_datapath/register_rename.drawio.svg)

Estruturas usadas: [ARF](#arf) · [Mapping Table](#mapping-table) · [RRF](#rrf) · [Free List](#free-list) · [ROB Entry](#rob-entry)

**Fluxo de exemplo:**

```mermaid
flowchart TD
    A["I1: ADD R3, R1, R2"] --> B["Aloca RRF[6]"]
    B --> C["tag = 6"]
    C --> D["MapTable[R3] = 6"]
    D --> E["ARF[R3].busy = 1"]

    F["I2: SUB R5, R3, R4"] --> G["Consulta ARF[R3]"]
    G --> H{"busy = 1?"}

    H -->|Sim| I["Lê MapTable[R3]"]
    I --> J["tag = 6"]
    J --> K["Indexa RRF[6]"]

    K --> L{"RRF[6].valid?"}

    L -->|1| M["Usa RRF[6].data"]
    L -->|0| N["Envia tag 6 para a Reservation Station"]

    N --> O["RS espera resultado com tag 6"]

    P["I1 termina: resultado = 30"] --> Q["Escreve RRF[6] = 30"]
    Q --> R["RRF[6].valid = 1"]
    R --> O
```

---

### Register Rename como parte do ROB

<img width="757" height="257" alt="RRF como parte do ROB (livro)" src="https://github.com/user-attachments/assets/8153de20-807f-4d6b-882c-c94ba9fbfe54" />

O ROB já possui estrutura para escrever e atualizar o ARF, além de já ser acessado pelo dispatch de toda forma. Por isso o valor renomeado pode ficar na própria [entrada do ROB](#rob-entry), eliminando o RRF como estrutura separada.

Mesma ideia: registradores destino recebem um novo nome e registradores operandos seguem o mesmo fluxo para escolher de onde ler o dado, com a diferença de que a **tag é o índice da entrada no ROB**. Como o ROB é alocado em ordem de programa, não há Free List: a entrada é liberada no commit, quando o `head` avança.

**Caminho de dados:**

![Caminho de dados — register rename como parte do ROB](https://github.com/SoaresDavidson/superscalar-riscv/blob/main/docs/desenho_caminho_dados/register_rename_rob_datapath/register_rename_rob.drawio.svg)

> [!WARNING]
> dessa forma instruções que não escrevem em registrador(como jumps) vão receber um register rename de todo jeito

Estruturas usadas: [ARF](#arf) · [Mapping Table](#mapping-table) · [ROB Entry](#rob-entry)

---

### Pooled Register File (PRF)

<img width="635" height="244" alt="Physical Register File e Map Table (livro)" src="https://github.com/user-attachments/assets/d5a884ae-84d9-4571-bcfe-33147d008f50" />

Nessa implementação, o ARF e o RRF são substituídos por um único **Physical Register File** ([PRF](#prf-unificado)). Cada registrador físico pode representar tanto o estado arquitetural atual quanto um resultado temporário de uma instrução ainda não concluída, e a tag é o **índice do registrador físico**.

A associação entre registradores arquiteturais e físicos é mantida pela [Mapping Table](#mapping-table):

```text
MapTable[R1] = P1
MapTable[R2] = P2
MapTable[R3] = P35
```

Como não existe cópia de valor no commit (o registrador físico simplesmente passa a ser o estado arquitetural), são necessárias duas filas:

- [Free List](#free-list): fila circular com os registradores físicos livres;
- [Pending Target Return Queue](#pending-target-return-queue): fila circular dos registradores físicos que foram substituídos por um novo mapeamento, mas cujas instruções ainda precisam ser commitadas. Depois do commit, esses registradores voltam para a Free List.

**Caminho de dados:**

![Caminho de dados — register rename com PRF unificado](https://github.com/SoaresDavidson/superscalar-riscv/blob/main/docs/desenho_caminho_dados/register_rename_prf_datapath/register_rename_prf.drawio.svg)

Estruturas usadas: [PRF unificado](#prf-unificado) · [Mapping Table](#mapping-table) · [Free List](#free-list) · [Pending Target Return Queue](#pending-target-return-queue) · [ROB Entry](#rob-entry)

#### Interface com o ROB externo (decisão 14)

O módulo de rename **não guarda fila de ordem**. O [ROB](#rob-entry) é um módulo à parte e é o único dono da ordem de programa: o rename é uma tabela passiva de tags que reage a comandos (alocar, promover, liberar, restaurar no flush). A [Pending Target Return Queue](#pending-target-return-queue) deixa de existir como fila dentro do rename: ela é o campo `old_tag` das entradas do ROB.

> [!NOTE]
> Os nomes de sinais abaixo são a proposta inicial da interface; o README de `rtl/rename/` e o RTL devem segui-los. Se um nome mudar, atualizar aqui na mesma alteração.

**Dispatch** (rename → ROB, no mesmo ciclo da alocação):

| Sinal | Sentido (do rename) | Significado |
|---|---|---|
| `dispatch_valid` | entrada | há uma instrução tentando entrar |
| `rs1`, `rs2`, `rd`, `writes_rd` | entrada | registradores arquiteturais e se a instrução escreve `rd` |
| `rob_ready` | entrada | o ROB tem entrada livre para a instrução |
| `rs_ready` | entrada | a Reservation Station tem entrada livre para a instrução |
| `dispatch_ready` | saída | o rename aceita: há tag livre, ou a instrução não precisa de tag |
| `src_ready`, `src1_tag`, `src2_tag` | saída | resolução das fontes, feita **antes** da alocação de `rd`; só tag e pronto, sem valor |
| `dst_tag` | saída | tag nova alocada para `rd` |
| `old_tag` | saída | `map[rd]` de **antes** da alocação |

A transferência acontece quando `dispatch_valid && dispatch_ready && rob_ready && rs_ready` e a instrução escreve registrador (`writes_rd && rd != 0`). `rob_ready` e `rs_ready` entram no rename para que ele **nunca aloque uma tag que o ROB ou a Reservation Station recusou**: sem isso a tag vazaria e o `dispatch_ready` acabaria travando.

`old_tag` só pode ser capturada nesse ciclo: na mesma borda em que é lida, `map[rd]` é sobrescrito com `dst_tag`, e depois disso o valor antigo não existe mais em nenhum lugar do rename. O ROB deve guardá-lo na entrada, junto com `dst_tag`.

**Commit** (ROB → rename, em ordem de programa):

| Sinal | Sentido (do rename) | Significado |
|---|---|---|
| `commit_valid` | entrada | o ROB retira uma instrução **com destino** neste ciclo |
| `commit_rd` | entrada | registrador arquitetural atualizado |
| `commit_tag` | entrada | tag que passa a `AR` e entra no `committed_map` |
| `commit_old_tag` | entrada | tag substituída, que volta para `FREE` |

O ROB marca cada entrada com `has_dest = writes_rd && rd != 0`, calculado no dispatch com a mesma condição da alocação. Entradas sem destino (stores, desvios, escritas em `x0`) são retiradas pelo ROB sem nenhum comando ao rename. O rename não tem `commit_ready`: aceita sempre o comando de commit.

**Writeback** (inalterado): `wb_valid`, `wb_tag` e `wb_data` preenchem `value[wb_tag]` e levam o estado a `RB_VALID`. O ROB observa o mesmo writeback para marcar a própria entrada como `finished`; quem decide se o head pode retirar é o ROB, não mais o estado da tag.

**Bypass do writeback no dispatch**: um writeback no mesmo ciclo do dispatch é visível para as fontes. Se `wb_valid && wb_tag == src*_tag`, a fonte sai com `src_ready = 1`, embora `value[wb_tag]` só seja escrito na borda. Sem isso, a instrução sairia com `src_ready = 0` e perderia o broadcast do produtor, que acontece nesse mesmo ciclo, antes de ela entrar na reservation station: ficaria esperando a tag para sempre. A tag 0 (`x0`) não participa do bypass. Custo: um comparador de `TAG_W` bits por par (fonte, porta de writeback) no dispatch, mais um comparador e um mux de `XLEN` bits por par (porta `read_tag`, porta de writeback).

**Leitura `tag → valor`**: `READ_N` portas (padrão 6) independentes do dispatch e sem handshake. `read_tag[r]` (entrada) seleciona a tag; `read_data[r]` (saída, combinacional) devolve `value[read_tag[r]]` e `read_valid[r]` (saída) indica que o valor existe: estado `RB_VALID` ou `AR`. Um writeback no mesmo ciclo é repassado como no dispatch (`wb_tag[p] == read_tag[r]` dá `read_valid[r] = 1` e `read_data[r] = wb_data[p]`), e a tag 0 não participa do bypass. O dispatch não lê valores: o valor de uma fonte pronta é lido por essas portas, com `read_tag = src*_tag`. **Em aberto**: quantas portas são necessárias; `READ_N = 6` corresponde a duas fontes por slot com `W = 3`.

**Flush**: descarta os escritores especulativos e restaura o `map` a partir do `committed_map`; os estados voltam a `FREE`, exceto as tags arquiteturais. O ROB esvazia a própria fila. O controle do pipeline deve cancelar os writebacks das instruções descartadas, pois uma tag pode ser reutilizada.

Um commit no mesmo ciclo do flush não é especulativo (é a instrução mais antiga, já terminada) e é aplicado junto com a restauração: `commit_tag` passa a `AR`, `commit_old_tag` volta para a Free List e `map[commit_rd]` recebe `commit_tag`. Como `committed_map` só é atualizado na borda, a restauração do `map` precisa aplicar esse commit por cima da cópia; caso contrário, `map[commit_rd]` apontaria para `commit_old_tag`, que acabou de ser liberada. Depois do flush a Free List tem sempre `ENTRIES - 32` tags.

#### Bundle de largura `W` (decisões 2, 3 e 15)

As tabelas acima descrevem um slot. Com largura `W` (3 no núcleo), cada sinal por instrução vira um vetor indexado pelo slot `k = 0..W-1`, em ordem de programa (slot 0 é a mais antiga do bundle). O handshake continua único para o bundle.

**Dispatch** (o que muda):

| Sinal | Sentido (do rename) | Significado |
|---|---|---|
| `dispatch_valid` | entrada | há um bundle tentando entrar |
| `slot_valid[k]` | entrada | o slot `k` tem instrução (um bundle pode vir incompleto, por exemplo após um desvio tomado) |
| `rs1[k]`, `rs2[k]`, `rd[k]`, `writes_rd[k]` | entrada | como no caso de um slot |
| `rs1_dep[k]`, `rs2_dep[k]`, `rd_dep[k]` | entrada | vindos do [[Decode]]: one-hot de `W` bits; o bit `i` (`i < k`) indica que o slot `i` é o escritor mais próximo daquele registrador dentro do bundle; zero se nenhum |
| `rob_ready` | entrada | o ROB tem entradas para todos os slots válidos |
| `rs_ready` | entrada | a Reservation Station aceita todos os slots válidos; o [[Dispatch]] calcula esse bit único a partir das RS |
| `dispatch_ready` | saída | há tags livres para todos os slots que alocam |
| `src_ready[k]`, `src1_tag[k]`, `src2_tag[k]`, `dst_tag[k]`, `old_tag[k]` | saída | como no caso de um slot, por slot |

O Decode calcula as dependências já levando em conta a validade do produtor (`slot_valid[i] && writes_rd[i] && rd[i] != 0`); o rename não compara números de registrador (decisão 3).

- **Tudo ou nada** (decisão 15): o bundle entra quando `dispatch_valid && dispatch_ready && rob_ready && rs_ready`. Um slot `k` aloca tag se `slot_valid[k] && writes_rd[k] && rd[k] != 0`; `dispatch_ready` exige que a Free List tenha pelo menos tantas tags quanto slots que alocam.
- **Alocação**: as tags saem da Free List em ordem de slot. O slot `k` recebe a tag seguinte às dos slots anteriores que alocam.
- **Fonte encadeada**: se `rs1_dep[k]` tem o bit `i`, então `src1_tag[k] = dst_tag[i]` e `src_ready[k][0] = 0`, sem ler a Mapping Table nem o banco (o produtor ainda não executou). O bypass do writeback vale só para fontes lidas da Mapping Table. Idem para `rs2`.
- **`old_tag` encadeado**: se `rd_dep[k]` tem o bit `i`, então `old_tag[k] = dst_tag[i]` (escrita do mesmo `rd` dentro do bundle, WAW); senão `old_tag[k] = map[rd[k]]`.
- **Escrita da Mapping Table**: todas as alocações do bundle na mesma borda; se dois slots escrevem o mesmo `rd`, vale o de maior `k`.

**Commit**: até `W` instruções por ciclo. `commit_valid[k]`, `commit_rd[k]`, `commit_tag[k]` e `commit_old_tag[k]` em ordem de programa (slot 0 é a mais antiga). Cada `commit_old_tag[k]` volta para a Free List em ordem; na `committed_map`, se dois commits do ciclo têm o mesmo `commit_rd`, vale o de maior `k`. No ciclo do flush, todos os commits do ciclo são aplicados por cima da restauração, na mesma ordem.

**Writeback**: uma porta `(wb_valid, wb_tag, wb_data)` por resultado que pode chegar no mesmo ciclo; o bypass compara cada fonte lida da Mapping Table com todas as portas. **Em aberto**: o número de portas de writeback, que depende das unidades funcionais ([[Execute]]).

**Em aberto**: como o valor retirado chega à verificação final (decisão 13). Hoje o módulo expõe `commit_data`; com o ROB externo, as opções são uma porta de leitura `commit_tag → commit_data` no rename ou outro caminho de leitura do `value[]`. Não decidido.

Esta decisão vale para o PRF e para o RRF, que têm a mesma fila de ordem. Na variante [ROB-based](#register-rename-como-parte-do-rob) o ROB já é o banco de renomeação e a pergunta não existe. A variante que o núcleo usa é o **PRF unificado** (decisão 12).

**Formato das dependências, confirmado contra o Decode implementado:** as três máscaras `rs1_dep`, `rs2_dep` e `rd_dep` são one-hot de `W` bits e vêm prontas do [[Decode]] (portas `out_dep_rs1`, `out_dep_rs2`, `out_dep_rd`). O `rd_dep` não é opcional: é dele que sai o `old_tag` no caso WAW dentro do bundle. Sem ele, dois escritores do mesmo registrador no mesmo bundle devolvem o mesmo `commit_old_tag`, aquela tag entra duas vezes na Free List e a intermediária vaza — falha silenciosa até a Free List esvaziar.

**`WB_N` = 3**, com as 3 FUs decididas (uma ALU, uma Branch Unit, uma AGU): a ALU escreve no PRF, a Branch Unit escreve (o link do `jalr`) e o retorno do load vem do [[Memory]]. A **AGU não escreve no PRF** — a resposta dela é um endereço. O default do módulo é `WB_N = 1`, então o valor precisa ser passado na instanciação.

---

## Estruturas

### Mapping Table

Tabela com uma entrada por registrador arquitetural (32 no RV64I — o número de registradores não mudou com `XLEN`, só a largura de cada um). Para cada um guarda se ele está renomeado e, se sim, a tag para onde foi renomeado. Lida no dispatch (`rs1`, `rs2`) e escrita quando um novo destino é alocado (`rd`).

- `Renamed = 0`: ler o ARF;
- `Renamed = 1`: usar a tag para ler o RRF (ou o ROB / PRF, conforme a implementação).

![Mapping Table](https://github.com/SoaresDavidson/superscalar-riscv/blob/main/docs/desenho_caminho_dados/register_rename_structures/mapping_table.drawio.svg)

Usada em: [RRF separado](#register-rename-como-estrutura-separada) · [Parte do ROB](#register-rename-como-parte-do-rob) · [PRF](#pooled-register-file-prf)

### ARF

**Architectural Register File** — 32 × XLEN bits. Contém somente o estado arquitetural confirmado; a escrita ocorre no commit. `x0` é constante zero.

![ARF](https://github.com/SoaresDavidson/superscalar-riscv/blob/main/docs/desenho_caminho_dados/register_rename_structures/arf.drawio.svg)

Usada em: [RRF separado](#register-rename-como-estrutura-separada) · [Parte do ROB](#register-rename-como-parte-do-rob)

### RRF

**Rename Register File** — N × (`busy` + `valid` + XLEN bits). Guarda os valores especulativos das instruções ainda não commitadas.

- `allocate`: `busy ← 1`, `valid ← 0`
- `writeback`: `value ← result`, `valid ← 1`
- `free` (commit): `busy ← 0`, `valid ← 0`

![RRF](https://github.com/SoaresDavidson/superscalar-riscv/blob/main/docs/desenho_caminho_dados/register_rename_structures/rrf.drawio.svg)

Usada em: [RRF separado](#register-rename-como-estrutura-separada)

### ROB Entry

Uma entrada do **Reorder Buffer**. Guarda o destino arquitetural (`rd`), a tag do destino renomeado, os bits `valid` / `finished` / `exception` e os metadata da instrução (PC, predição de desvio, dados/endereço de store, causa de exceção). Quando o rename é parte do ROB, a entrada também armazena o valor do resultado.

No [PRF](#pooled-register-file-prf) com ROB externo, a entrada guarda ainda `old_tag` (a tag substituída, devolvida ao rename no commit) e `has_dest` (a instrução alocou tag). Veja [Interface com o ROB externo](#interface-com-o-rob-externo-decisão-14).

A posição no ROB preserva a ordem do programa; somente a entrada em `head` pode fazer commit.

![ROB Entry](https://github.com/SoaresDavidson/superscalar-riscv/blob/main/docs/desenho_caminho_dados/register_rename_structures/rob_entry.drawio.svg)

Usada em: [RRF separado](#register-rename-como-estrutura-separada) · [Parte do ROB](#register-rename-como-parte-do-rob) · [PRF](#pooled-register-file-prf)

### PRF unificado

**Unified Physical Register File** — N entradas físicas, com registradores arquiteturais e de rename no mesmo array. Cada entrada está em exatamente um dos estados:

- `FREE`: disponível para alocação;
- `RB_NOT_VALID`: alocada, aguardando writeback;
- `RB_VALID`: resultado especulativo pronto;
- `AR`: valor arquitetural confirmado.

`valid = 1` somente em `AR` ou `RB_VALID`.

![Unified Physical Register File](https://github.com/SoaresDavidson/superscalar-riscv/blob/main/docs/desenho_caminho_dados/register_rename_structures/unified_physical_register_file.drawio.svg)

Usada em: [PRF](#pooled-register-file-prf)

### Free List

Fila circular com as tags livres. `allocate` remove em `head`; o commit insere a tag antiga liberada em `tail`. Sinaliza `empty` (dispatch deve fazer stall) e `full`.

![Free List](https://github.com/SoaresDavidson/superscalar-riscv/blob/main/docs/desenho_caminho_dados/register_rename_structures/free_list.drawio.svg)

Usada em: [RRF separado](#register-rename-como-estrutura-separada) · [PRF](#pooled-register-file-prf)

### Pending Target Return Queue

Fila circular dos registradores físicos que já foram **substituídos** por um novo mapeamento na Mapping Table, mas cuja instrução substituta ainda não fez commit. Enquanto isso o registrador antigo ainda representa o estado arquitetural e não pode ser reutilizado. No commit da instrução substituta, o registrador antigo sai desta fila e entra na [Free List](#free-list).

Com o ROB como módulo à parte (decisão 14), esta fila não é uma estrutura do rename: ela é o campo `old_tag` das entradas do [ROB](#rob-entry), e o ROB a devolve ao rename em `commit_old_tag`.

Usada em: [PRF](#pooled-register-file-prf)

---

## Legenda de termos

| Termo | Significado |
|---|---|
| **XLEN** | Tamanho da palavra da arquitetura, em bits. No RV32I, `XLEN = 32`; os registradores e os campos `data[XLEN-1:0]` têm essa largura. |
| **tag** | Índice que identifica **quem irá produzir** um valor ainda pendente. É o índice de uma entrada no RRF, no ROB ou no PRF, conforme a implementação. Uma instrução que espera um operando guarda a tag em vez do valor. |
| **allocate** | Alocar uma entrada em uma estrutura (RRF, ROB, Reservation Station, registrador físico) para uma instrução no momento do dispatch. Marca a entrada como `busy`. |
| **WB** (writeback) | Escrita do resultado produzido pela unidade funcional na estrutura de rename (RRF / ROB / PRF). Deixa a entrada `valid = 1` e transmite `(tag, value)` para as Reservation Stations. |
| **commit** (retirement) | Tornar o resultado parte do estado arquitetural: escrever o valor no ARF (ou marcar o registrador físico como `AR`), liberar o registrador renomeado antigo e a entrada do ROB. Sempre em ordem de programa. |
| **metadata** | Informações da instrução guardadas junto com a entrada do ROB, além do resultado: PC, predição de desvio, dados e endereço de store, causa de exceção. |
| **registrador arquitetural** | Registrador visível ao programador, definido pela ISA (`x0`–`x31` no RV32I). É o que a instrução nomeia em `rs1`, `rs2` e `rd`. |
| **registrador renomeado** | Entrada temporária (RRF ou ROB) que guarda o resultado de uma instrução até o commit. Recebe um novo nome (tag) a cada escrita, evitando WAR e WAW. |
| **registrador físico** | Entrada do PRF unificado. Pode estar fazendo o papel de registrador arquitetural (`AR`) ou de registrador renomeado (`RB_*`), dependendo do seu estado. |
| **busy** | A entrada está alocada / o registrador arquitetural possui uma escrita pendente. |
| **valid** | O valor da entrada está pronto para ser lido. |
| **WAR / WAW** | Dependências falsas *Write After Read* e *Write After Write*, causadas por reutilização do mesmo nome de registrador. Eliminadas pelo rename. |
