<html><head></head><body><h1>Decode (Decodificação de Instruções)</h1>
<p>Transforma a palavra de instrução de 64 bits vinda do fetch em uma <strong>tupla de execução</strong>: uma descrição estruturada de <em>o quê</em> executar, <em>quais</em> operandos ler e <em>onde</em> escrever o resultado. O núcleo é <strong>superescalar de 3 vias</strong> (decodifica 3 instruções por ciclo) e <strong>fora de ordem</strong>, então o decode também <strong>decodifica as 3 instruções do grupo em paralelo</strong>, <strong>detecta dependências entre elas</strong> e <strong>identifica desvios cedo</strong> para realimentar o fetch.</p>
<blockquote>
<p>Estágio posterior ao [[Fetch]] e anterior ao [[Dispatch]]. Como o núcleo é fora de ordem, a saída de detecção de dependências alimenta a [[Register-Rename]]. O comprimento fixo de 64 bits e o layout de campos são decisões de projeto, ver [[Decisoes-de-Projeto]].</p>
</blockquote>
<p>Termos usados nesta página (opcode, funct, imediato, sign-extend, formato, especificador de registrador, tupla de execução, grupo de decode, largura, RAW/WAW/WAR, XLEN, especulativo) estão explicados na <a href="#legenda-de-termos">legenda de termos</a> no fim da página.</p>
<hr>
<h2>Como funciona</h2>
<p>A instrução tem <strong>64 bits de comprimento fixo</strong>, então o fetch entrega o grupo de 3 já alinhado e o decode não precisa de nenhuma lógica para "achar a fronteira" entre instruções. Cada palavra de 64 bits é jogada em um decodificador independente.</p>
<p>Como os <a href="#formatos-de-instru%C3%A7%C3%A3o">campos de registrador e o opcode ficam em posição fixa</a> em todos os formatos, o decode <strong>extrai os especificadores de forma especulativa e em paralelo</strong>, antes mesmo de saber o formato, e só depois usa o opcode para decidir quais campos são válidos.</p>
<h3>Seleção de formato</h3>
<p>O <a href="#opcode">opcode</a> (bits <code>[7:0]</code>) determina o formato e, com isso, quais campos extraídos são válidos:</p>

Classe de opcode | Formato | Campos válidos | Imediato
-- | -- | -- | --
R | 3 fontes | rd, rs1, rs2, rs3, funct | —
I | imediato médio | rd, rs1, imm | imm[41:0]
LI | imediato longo | rd, imm | imm[48:0]

</body></html># Decode (Decodificação de Instruções)

Transforma a palavra de instrução de 64 bits vinda do fetch em uma **tupla de execução**: uma descrição estruturada de *o quê* executar, *quais* operandos ler e *onde* escrever o resultado. O núcleo é **superescalar de 3 vias** (decodifica 3 instruções por ciclo) e **fora de ordem**, então o decode também **decodifica as 3 instruções do grupo em paralelo**, **detecta dependências entre elas** e **identifica desvios cedo** para realimentar o fetch.

> Estágio posterior ao [[Fetch]] e anterior ao [[Dispatch]]. Como o núcleo é fora de ordem, a saída de detecção de dependências alimenta a [[Register-Rename]]. O comprimento fixo de 64 bits e o layout de campos são decisões de projeto, ver [[Decisoes-de-Projeto]].

Termos usados nesta página (opcode, funct, imediato, sign-extend, formato, especificador de registrador, tupla de execução, grupo de decode, largura, RAW/WAW/WAR, XLEN, especulativo) estão explicados na [[legenda de termos](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#legenda-de-termos)](#legenda-de-termos) no fim da página.

---

## Como funciona

A instrução tem **64 bits de comprimento fixo**, então o fetch entrega o grupo de 3 já alinhado e o decode não precisa de nenhuma lógica para "achar a fronteira" entre instruções. Cada palavra de 64 bits é jogada em um decodificador independente.

Como os [[campos de registrador e o opcode ficam em posição fixa](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#formatos-de-instru%C3%A7%C3%A3o)](#formatos-de-instrução) em todos os formatos, o decode **extrai os especificadores de forma especulativa e em paralelo**, antes mesmo de saber o formato, e só depois usa o opcode para decidir quais campos são válidos.

### Seleção de formato

O [[opcode](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#opcode)](#opcode) (bits `[7:0]`) determina o formato e, com isso, quais campos extraídos são válidos:

| Classe de opcode | Formato | Campos válidos                | Imediato       |
|---|---|---|---|
| R  | 3 fontes      | `rd`, `rs1`, `rs2`, `rs3`, `funct` | —              |
| I  | [imediato](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#imediato) médio | `rd`, `rs1`, `imm`                 | `imm[41:0]`    |
| LI | imediato longo | `rd`, `imm`                        | `imm[48:0]`    |

O [imediato](#imediato) sempre "cresce por cima" e tem o **bit de sinal fixo no bit 63**, de modo que a extensão de sinal ([[sign-extend](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#sign-extend)](#sign-extend)) é a mesma lógica para todos os formatos.

### Etapas do decode

Para cada instrução do grupo de 3, em um único ciclo:

1. **Extração especulativa** — fatia `opcode`, `rd`, `rs1`, `rs2`, `rs3` das posições fixas, sem depender do formato.
2. **Seleção de formato** — o `opcode` indexa a [[Tabela de Controle](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#tabela-de-controle)](#tabela-de-controle), que diz o formato e os sinais de controle.
3. **Geração do imediato** — o [[Gerador de Imediato](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#gerador-de-imediato)](#gerador-de-imediato) monta e estende o sinal do `imm`.
4. **Detecção de dependências** — a [[Malha de Comparadores](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#malha-de-comparadores-de-depend%C3%AAncia)](#malha-de-comparadores-de-dependência) compara os destinos com as fontes das outras instruções do grupo.
5. **Identificação de desvio** — a [[Lógica de Detecção de Desvio](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#l%C3%B3gica-de-detec%C3%A7%C3%A3o-de-desvio)](#lógica-de-detecção-de-desvio) sinaliza branch/jump para o fetch.

---

## Formatos de instrução

Layout de 64 bits fixo. `opcode`, `rd` e `rs1` ocupam os mesmos bits nos três formatos; `rs2`/`rs3` só valem em R, mas em posição fixa.

```
Formato R (3 fontes, sem imediato):
 63                        36 35    29 28    22 21    15 14     8 7      0
[ funct (28)                 ][ rs3 (7) ][ rs2 (7) ][ rs1 (7) ][ rd (7) ][ opcode (8) ]

Formato I (imediato médio):
 63                                      22 21    15 14     8 7      0
[ imm[41:0]  (sinal em 63)                 ][ rs1 (7) ][ rd (7) ][ opcode (8) ]

Formato LI (imediato longo — carrega constante grande):
 63                                              15 14     8 7      0
[ imm[48:0]  (sinal em 63)                         ][ rd (7) ][ opcode (8) ]
```

| Campo    | Bits      | Observação                                       |
|----------|-----------|--------------------------------------------------|
| `opcode` | `[7:0]`   | 256 opcodes primários                            |
| `rd`     | `[14:8]`  | especificador de 7 bits → 128 registradores      |
| `rs1`    | `[21:15]` | sempre nesta posição                             |
| `rs2`    | `[28:22]` | válido só em R                                    |
| `rs3`    | `[35:29]` | válido só em R (habilita ops de 3 fontes: FMA)   |
| `funct`  | `[63:36]` | sub-operação no formato R                         |
| `imm`    | topo      | cresce a partir do bit 63; sinal sempre no bit 63 |

> [!NOTE]
> Este layout é uma **proposta de referência**. Os ranges de `funct`, o número de classes de opcode e os tamanhos de imediato ainda podem mudar. Antes de fechar, validar contra as três regras da seção [[Regras do encoding](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#regras-do-encoding)](#regras-do-encoding).

### Regras do encoding

Como a ISA é nossa, estas três regras são o que mantém o decode barato — são as que o RISC-V segue e o x86 viola. **Toda instrução nova deve respeitá-las:**

1. **Campos de registrador em posição fixa** em todos os formatos → permite extração especulativa e paralela, sem muxes no caminho crítico.
2. **Bit de sinal do imediato no bit 63** → lógica de sign-extend compartilhada entre formatos (um fio, não um mux por formato).
3. **Opcode em posição fixa e baixa** → é o primeiro campo de que a lógica de controle precisa.

---

## Detecção de dependências

Num decode superescalar fora de ordem, além de decodificar, é preciso descobrir dependências **dentro do mesmo grupo de 3** antes de despachar. O `rd` de cada instrução é comparado com os `rs1`/`rs2`/`rs3` das instruções **posteriores** do grupo. Numa dependência verdadeira ([[RAW](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#raw--waw--war)](#raw--waw--war)), a fonte da instrução posterior é associada ao destino renomeado da anterior pela [[Register-Rename]], em vez de ler um valor obsoleto.

**Exemplo — duas instruções de um grupo, com RAW interno:**

```mermaid
flowchart TD
    A["I1: ADD r3, r1, r2"] --> B["Extrai rd=r3, rs1=r1, rs2=r2"]
    C["I2: SUB r5, r3, r4"] --> D["Extrai rd=r5, rs1=r3, rs2=r4"]

    B --> E["Comparador: I1.rd vs I2.rs1 / I2.rs2"]
    D --> E

    E --> F{"I1.rd == I2.rs1 ?"}
    F -->|Sim r3 == r3| G["Dependencia RAW em r3"]
    F -->|Nao| H["I2 independente de I1"]

    G --> I["I2 recebe a tag do destino renomeado de I1"]
    I --> J["Dispatch: I2 espera o resultado de I1"]
    H --> K["Dispatch: I1 e I2 podem seguir em paralelo"]
```

O resultado dessa comparação (para cada fonte, se depende de uma instrução anterior do grupo e de qual) é o que a [[Register-Rename]] usa para encadear as tags corretamente dentro do grupo.

---

## Configuração adotada

- **Largura: 3 vias** — o decode processa e despacha 3 instruções por ciclo.
- **Execução fora de ordem** — a tupla de execução é produzida em registradores **lógicos** e segue para a [[Register-Rename]], que os mapeia para registradores físicos, e depois para o [[Dispatch]].
- **O decode não lê os operandos** — num núcleo fora de ordem a leitura acontece no issue, a partir do banco físico. O decode só produz os especificadores e os sinais de controle.

---

## Estruturas

### Decodificador (Decode Unit)

Uma unidade por via (3 no total). Recebe uma palavra de 64 bits e produz a tupla de execução (campos + sinais de controle + imediato). Combinacional. As 3 unidades operam em paralelo sobre o grupo de fetch.

<!-- TODO: caminho de dados — docs/desenho_caminho_dados/decode_datapath/decode.drawio.svg -->

Estruturas internas: [[Tabela de Controle](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#tabela-de-controle)](#tabela-de-controle) · [[Gerador de Imediato](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#gerador-de-imediato)](#gerador-de-imediato)

### Tabela de Controle

Mapeia o [[opcode](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#opcode)](#opcode) (e o `funct`, quando R) para o formato e para os sinais de controle da instrução (tipo de operação, se escreve em `rd`, se acessa memória, se é desvio). É o análogo de uma ROM de controle: entrada = opcode, saída = formato + controle.

Usada em: [[Decodificador](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#decodificador-decode-unit)](#decodificador-decode-unit)

### Gerador de Imediato

Reconstrói o `imm` a partir dos bits corretos conforme o formato e faz o [[sign-extend](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#sign-extend)](#sign-extend) até XLEN (64 bits). Como o bit de sinal está sempre no bit 63 (regra 2 do [[encoding](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#regras-do-encoding)](#regras-do-encoding)), a lógica de sinal é compartilhada — não há um mux de sinal por formato.

Usada em: [[Decodificador](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#decodificador-decode-unit)](#decodificador-decode-unit)

### Malha de Comparadores de Dependência

Rede de comparadores que confronta o `rd` de cada instrução com os `rs1`/`rs2`/`rs3` das instruções **posteriores** do mesmo grupo de 3, detectando [[RAW/WAW/WAR](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#raw--waw--war)](#raw--waw--war) intra-grupo. Saída: para cada fonte, se ela depende de uma instrução anterior do grupo (e de qual), repassada à [[Register-Rename]].

Usada em: [[Decodificador](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#decodificador-decode-unit)](#decodificador-decode-unit)

### Lógica de Detecção de Desvio

Identifica branches e jumps o mais cedo possível (pelo `opcode`) e sinaliza o [[Fetch]] para redirecionar a busca, evitando gastar banda no caminho errado.

Usada em: [[Decodificador](https://github.com/SoaresDavidson/superscalar-riscv/wiki/Decode/_edit#decodificador-decode-unit)](#decodificador-decode-unit)

---

## Custo do encoding de 64 bits

> [!NOTE]
> O comprimento de 64 bits pesa no [[Fetch]], não no decode: para entregar as 3 instruções do grupo por ciclo, a porta da I-cache precisa entregar **3 × 8 = 24 bytes/ciclo** (em vez de 12, se fossem 32 bits). É o ponto a vigiar numa síntese em FPGA.

---

## Legenda de termos

| Termo | Significado |
|---|---|
| **opcode** | Campo `[7:0]` que identifica a operação primária e determina o formato da instrução. |
| **funct** | Campo `[63:36]` (formato R) que refina a operação dentro de um mesmo opcode (sub-operação). |
| **imediato (imm)** | Constante embutida na instrução. Nos formatos I e LI, cresce a partir do topo com o sinal fixo no bit 63. |
| **sign-extend** | Extensão de sinal: replica o bit mais significativo do imediato até preencher os 64 bits (XLEN). |
| **formato** | Estrutura de campos de uma instrução (R, I, LI). Define quais campos extraídos são válidos. |
| **especificador de registrador** | Campo que nomeia um registrador arquitetural (`rd`, `rs1`, `rs2`, `rs3`). Com 7 bits, endereça 128 registradores. |
| **tupla de execução** | Saída do decode: descrição estruturada da instrução (operação, fontes, destino, imediato, controle) consumida pela [[Register-Rename]] e pelo [[Dispatch]]. |
| **grupo de decode / grupo de fetch** | Conjunto das 3 instruções processadas juntas em um ciclo (largura do pipeline). |
| **largura (width)** | Número de instruções decodificadas/despachadas por ciclo. Neste projeto, **3**. |
| **RAW / WAW / WAR** | Dependências entre instruções. *Read After Write* (verdadeira) exige espera; *Write After Write* e *Write After Read* (falsas) são eliminadas pela [[Register-Rename]]. |
| **XLEN** | Tamanho da palavra da arquitetura, em bits. Neste projeto `XLEN = 64`. **Não confundir com o comprimento da instrução**, que também é 64 bits mas é uma escolha independente. |
| **especulativo** | Feito antes de ter certeza da validade — aqui, extrair os campos de registrador antes de saber o formato, descartando os inválidos depois. |