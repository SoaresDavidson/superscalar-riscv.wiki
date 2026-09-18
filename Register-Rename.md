# Register Rename (Renomeação de Registradores)

Mapeia os registradores arquiteturais em registradores renomeados para eliminar as dependências falsas (WAR e WAW) causadas pela reciclagem de registradores. Com isso, instruções independentes podem executar em qualquer ordem.

> Etapa que **só existe se o núcleo for fora de ordem** — decisão ainda em aberto, ver [[Decisoes-de-Projeto]]. O despacho das instruções para as filas está em [[Dispatch]].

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

---

## Estruturas

Visão geral de todas as estruturas juntas:

![Estruturas do register rename](https://github.com/SoaresDavidson/superscalar-riscv/blob/main/docs/desenho_caminho_dados/register_rename_structures/register_rename_structures.drawio.svg)

### Mapping Table

Tabela com uma entrada por registrador arquitetural (32 no RV32I). Para cada um guarda se ele está renomeado e, se sim, a tag para onde foi renomeado. Lida no dispatch (`rs1`, `rs2`) e escrita quando um novo destino é alocado (`rd`).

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
