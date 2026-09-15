# Rename / Dispatch (Renomeação e Despacho)

Mapeia os registradores arquiteturais em registradores físicos e insere as instruções nas filas de execução.

> Etapa que **só existe se o núcleo for fora de ordem** — decisão ainda em aberto, ver [[Pipeline-Control]].

## Objetivo

Eliminar as dependências falsas (WAR e WAW) para que instruções independentes possam executar em qualquer ordem.

---
## Estapa de dispatch
#### Funções
1. Renomear registradores
2. Alocar uma entrada no ROB
3. Aloca Reservation Station 
4. Obtém valores/tags        
5. Roteia instrução 
> 1 e 2 só precisa caso as instruções sejam feitas fora de ordem

buffer de entrada e buffer de saída a serem detalhados

## Register rename

O trabalho do register rename é renomear o registrador, removendo dependencia de dados falsas causadas por reciclagem de registradores. Assim, registradores operandos podem receber dados do banco de registradores da arquitetura(ARF) ou do banco de registradores renomeados(RRF)

<img width="614" height="283" alt="image" src="https://github.com/user-attachments/assets/16b3b52a-daef-4f0f-8e9c-ba36dc3aeced" />

resumidamente:
```
if ARF[rs].busy == 0:
    operand = ARF[rs].data
else:
    tag = MapTable[rs]

    if RRF[tag].valid == 1:
        operand = RRF[tag].data

    else:
        operand = WAIT(tag)
```

#### Register Rename como estrutura separada

<img width="549" height="185" alt="image" src="https://github.com/user-attachments/assets/ce677123-3fc8-47a9-b941-ed21e62e9132" />

Nessa implementação o banco de reg da arquitetura(ARF) possui o campo dados, busy e tag
- busy indica que aquele reg possui uma escrita pendente
- tag indica para qual reg do register rename file(RRF) ele foi renomeado. 
- Necessária estrutura para que o RRF receba dados das uniades funcionais e consiga escrever no banco de registradores

Fluxo de exemplo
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

#### Register Rename como parte do ROB
ROB já possui estrutura para escrever e atualizar o ARF, além de já ser acessada pelo dispatch de toda forma

<img width="757" height="257" alt="image" src="https://github.com/user-attachments/assets/8153de20-807f-4d6b-882c-c94ba9fbfe54" />

- Mesma idea: registradores destinos recebem um novo nome e registradores operandos seguem o mesmo fluxo para escolher de onde ler o dado, com a diferença do tag ser usado como índice no ROB.

#### Pooled Register File (PRF)

Nessa implementação, o banco de registradores arquiteturais (ARF) e o banco de registradores renomeados (RRF) são substituídos por um único **Physical Register File (PRF)**. Cada registrador físico pode representar tanto o estado arquitetural atual quanto um resultado temporário de uma instrução ainda não concluída.


A associação entre registradores arquiteturais e físicos é mantida por uma **Map Table**:

```text
MapTable[R1] = P1
MapTable[R2] = P2
MapTable[R3] = P35
```
<img width="635" height="244" alt="image" src="https://github.com/user-attachments/assets/d5a884ae-84d9-4571-bcfe-33147d008f50" />

- free list --> fila circular com os registradores físicos livres
- pending target return queue --> fila circular dos registradores que foram substituídos, mas que suas instruções ainda precisam ser commitadas. Depois de commitas, esses regs irão para a free list

## Dispatch
<img width="512" height="353" alt="image" src="https://github.com/user-attachments/assets/b222def0-2bd4-4a54-9496-cd0b91fba2fd" />

O **dispatch** retira instruções do **Dispatch Buffer**, aloca os recursos necessários para sua execução e as envia para a **Reservation Station** correspondente.

Em uma implementação fora de ordem, para que uma instrução seja despachada devem existir os recursos necessários:

1. Uma entrada livre no **ROB**
2. Uma entrada livre na **Reservation Station**
3. Um registrador de rename livre, caso a instrução possua registrador de destino

Se algum recurso obrigatório não estiver disponível, o dispatch deve realizar um **stall**.

```text
Dispatch Buffer
      |
      v
+--------------------+
| Verifica recursos  |
+--------------------+
   |      |      |
   v      v      v
 Rename  ROB     RS
   |      |      |
   +------+------+
          |
          v
       Dispatch
```

---

### Entrada no ROB

O **Reorder Buffer (ROB)** mantém uma entrada para cada instrução que foi despachada, mas ainda não foi completada arquiteturalmente.

Uma instrução permanece no ROB enquanto estiver:

- esperando para executar;
- executando;
- com a execução finalizada, mas esperando sua vez de realizar commit.

Apesar das instruções poderem executar e terminar fora de ordem, suas entradas são alocadas no ROB em **ordem de programa**.

O ROB é organizado como uma **fila circular**, utilizando dois ponteiros:

```text
head -> instrução mais antiga, próxima candidata ao commit
tail -> próxima entrada livre a ser alocada
```

Durante o dispatch:

```text
ROB[tail] <- instrução
tail <- next(tail)
```

Exemplo:

```asm
I1: ADD R3, R1, R2
I2: SUB R5, R3, R4
I3: MUL R7, R5, R6
```

Pode resultar em:

```text
ROB[10] <- I1
ROB[11] <- I2
ROB[12] <- I3

head = 10
tail = 13
```

Mesmo que `I2` termine antes de `I1`, ela não pode realizar commit antes dela:

```text
ROB[10] -> ROB[11] -> ROB[12]
   I1        I2         I3
```

Isso permite que a execução aconteça fora de ordem enquanto o estado arquitetural continua sendo atualizado em ordem.

Uma entrada típica do ROB possui:

```text
+-------------------------------------------------------------+
| Busy | Issued | Finished | PC | Rename Reg | Spec. | Valid |
+-------------------------------------------------------------+
```

- **Busy**: indica que a entrada está ocupada
- **Issued**: indica que a instrução já foi enviada para execução
- **Finished**: indica que sua execução terminou
- **PC / Instruction Address**: endereço da instrução
- **Rename Register**: identifica o registrador renomeado associado ao destino
- **Speculative**: indica se a instrução está sendo executada especulativamente
- **Valid**: indica se a instrução continua válida

Quando uma instrução chega ao `head`, terminou sua execução e pode ser completada:

```text
commit
   |
   +-> atualiza o estado arquitetural
   +-> libera recursos de rename
   +-> libera entrada do ROB
   +-> head = next(head)
```

> O ROB contém todas as instruções **in flight**, desde o dispatch até o commit.

---

### Relação entre ROB e Register Rename

A função exata da entrada do ROB depende da implementação escolhida para o register rename.

#### RRF separado

Quando existe um **Rename Register File (RRF)** separado:

```text
ROB
 |
 +-> acompanha estado e ordem da instrução
 +-> guarda qual rename register pertence à instrução

RRF
 |
 +-> armazena o resultado
```

Exemplo:

```text
ROB[10].rename = RRF[6]

RRF[6].data
RRF[6].valid
```

Nesse caso, o identificador utilizado para representar esse resultado pode ser:

```text
tag = 6
```

ou seja:

```text
tag 6 -> RRF[6]
```

---

#### RRF como parte do ROB

Quando o próprio ROB armazena os resultados das instruções, sua entrada também pode funcionar como registrador de rename.

Nesse caso, o índice do ROB pode ser utilizado como **tag**:

```text
I1 -> ROB[10]

destination tag de I1 = 10
```

Uma instrução dependente pode então armazenar:

```text
WAIT(tag = 10)
```

indicando que espera o resultado produzido pela instrução associada a `ROB[10]`.

---

#### Physical Register File

Na implementação com **Physical Register File (PRF)**, o resultado é armazenado diretamente em um registrador físico.

Exemplo:

```text
R3 -> P35
```

Logo:

```text
destination tag = P35
```

Nesse caso, o ROB continua sendo usado principalmente para:

- acompanhar o estado das instruções;
- manter a ordem de programa;
- controlar commit;
- permitir recuperação de exceções e especulação.

---

## Reservation Station

A **Reservation Station (RS)** armazena instruções que já passaram pelo dispatch, mas ainda não foram enviadas para execução.

Uma instrução pode permanecer na Reservation Station porque:

- algum operando ainda não está disponível;
- a unidade funcional necessária está ocupada;
- outra instrução pronta possui prioridade para execução.

Uma entrada simplificada possui:

```text
+------------------------------------------------------+
| Busy | Operand 1 | V1 | Operand 2 | V2 | Ready      |
+------------------------------------------------------+
```

Onde:

- **Busy**: indica que a entrada está ocupada;
- **Operand 1 / Operand 2**: armazenam um **valor** ou uma **tag**;
- **V1 / V2**: indicam se o campo contém um valor válido;
- **Ready**: indica que todos os operandos estão disponíveis.

---

### Alocação da Reservation Station

Durante o dispatch, a unidade de alocação procura uma entrada da Reservation Station com:

```text
busy == 0
```

Exemplo:

```text
RS[0].busy = 1
RS[1].busy = 1
RS[2].busy = 0  <- selecionada
RS[3].busy = 0
```

A entrada `RS[2]` pode ser escolhida:

```text
allocate() -> RS[2]
```

e passa a ficar ocupada:

```text
RS[2].busy = 1
```

A seleção de uma entrada livre pode ser implementada, por exemplo, através de um **priority encoder**.

A alocação ocorre em três passos:

1. Selecionar uma entrada com `busy = 0`
2. Carregar os valores e/ou tags dos operandos
3. Marcar a entrada como ocupada

---

## Valor e Tag na Reservation Station

Para cada registrador fonte, o dispatch precisa determinar se o valor do operando já está disponível.

Existem dois casos:

```text
VALUE -> o dado já está disponível
TAG   -> o dado ainda será produzido por outra instrução
```

### Operando disponível

Se o resultado já existe:

```text
Operand1 = 20
Valid1   = 1
```

Nesse caso, `Operand1` contém diretamente o valor que será utilizado pela unidade funcional.

---

### Operando pendente

Se o resultado ainda está sendo produzido:

```text
Operand1 = tag 6
Valid1   = 0
```

O `6` **não é o valor do operando**.

Ele identifica **quem irá produzir o valor**.

Dependendo da implementação:

```text
tag 6  -> RRF[6]
```

ou:

```text
tag 10 -> ROB[10]
```

ou:

```text
tag P35 -> PRF[P35]
```

Portanto:

```text
valor = "já tenho o dado"

tag = "estou esperando o resultado identificado por este nome"
```

---

## Source Tag e Destination Tag

É importante diferenciar dois usos de tag.

### Source Tag

O **source tag** aparece quando uma instrução precisa de um operando que ainda não foi produzido.

Exemplo:

```asm
I1: ADD R3, R1, R2
I2: SUB R5, R3, R4
```

Se o resultado de `I1` foi renomeado como:

```text
R3 -> RRF[6]
```

então `I2` ainda não possui o valor de `R3`.

Sua Reservation Station guarda:

```text
src1.tag   = 6
src1.valid = 0
```

Isso significa:

```text
"Estou esperando o resultado identificado pelo tag 6"
```

---

### Destination Tag

A instrução produtora também possui um **destination tag**, que identifica o resultado que ela irá gerar.

Para `I1`:

```text
destination tag = 6
```

Quando `I1` termina, a unidade funcional produz:

```text
tag   = 6
value = resultado
```

Assim:

```text
Destination Tag do produtor
            |
            v
          tag 6
            |
            v
Source Tag do consumidor
```

Ou seja, o **destination tag do produtor** é comparado com os **source tags dos consumidores**.

---

## Espera por um resultado

Enquanto um operando possui:

```text
Valid = 0
```

a entrada da Reservation Station permanece esperando pelo resultado.

As Reservation Stations monitoram os **tag buses** utilizados para forwarding dos resultados.

Quando uma unidade funcional termina uma instrução, ela envia algo equivalente a:

```text
(tag, value)
```

Exemplo:

```text
tag   = 6
value = 30
```

Todas as entradas esperando operandos comparam o tag recebido com seus tags pendentes:

```text
if operand.valid == 0 and operand.tag == broadcast.tag:
    operand.value = broadcast.value
    operand.valid = 1
```

Antes:

```text
Operand1 = tag 6
Valid1   = 0
```

Resultado transmitido:

```text
tag   = 6
value = 30
```

Depois do **tag match**:

```text
Operand1 = 30
Valid1   = 1
```

O campo deixa de representar uma tag e passa a conter o valor real do operando.

---

## Quando uma instrução fica pronta

Para uma instrução com dois operandos, ela está pronta quando ambos estiverem válidos:

```text
ready = valid1 && valid2
```

Exemplo:

```text
Operand1 = 30
Valid1   = 1

Operand2 = 15
Valid2   = 1
```

Logo:

```text
Ready = 1
```

A instrução pode então participar da seleção para execução.

Se várias instruções estiverem prontas ao mesmo tempo, a lógica de **select/issue** decide quais serão enviadas para as unidades funcionais disponíveis.

```text
Reservation Station
        |
        | Ready
        v
+----------------+
| Select / Issue |
+----------------+
        |
        v
 Functional Unit
```

Depois que a instrução é emitida para execução, sua entrada na Reservation Station pode ser liberada:

```text
RS[x].busy = 0
```

A entrada correspondente no ROB, porém, continua ocupada até o **commit**.

---

## Exemplo completo

Considere:

```asm
I1: ADD R3, R1, R2
I2: SUB R5, R3, R4
```

Supondo uma implementação com RRF separado.

### Dispatch de I1

O destino `R3` recebe um novo registrador:

```text
R3 -> RRF[6]
```

A estrutura de rename é atualizada:

```text
MapTable[R3] = 6
ARF[R3].busy = 1
RRF[6].valid = 0
```

Também são alocados:

```text
ROB[10] <- I1
RS[2]   <- I1
```

Como `R1` e `R2` já estão disponíveis:

```text
RS[2]

src1 = valor(R1)
v1   = 1

src2 = valor(R2)
v2   = 1

destination tag = 6

ready = 1
```

`I1` já pode participar do issue.

---

### Dispatch de I2

O destino `R5` recebe outro registrador:

```text
R5 -> RRF[7]
```

Também são alocados:

```text
ROB[11] <- I2
RS[3]   <- I2
```

`R4` está disponível:

```text
src2 = valor(R4)
v2   = 1
```

Porém `R3` possui uma escrita pendente:

```text
ARF[R3].busy = 1
MapTable[R3] = 6
RRF[6].valid = 0
```

Portanto `I2` não recebe o valor de `R3`.

Ela recebe seu tag:

```text
src1 = tag 6
v1   = 0
```

A Reservation Station fica:

```text
RS[3]

src1 = tag 6
v1   = 0

src2 = valor(R4)
v2   = 1

destination tag = 7

ready = 0
```

`I2` deve esperar pelo resultado de `I1`.

---

### I1 termina

A unidade funcional executando `I1` produz:

```text
destination tag = 6
value           = 30
```

O resultado atualiza:

```text
RRF[6].data  = 30
RRF[6].valid = 1
```

e também é encaminhado para as Reservation Stations:

```text
(tag = 6, value = 30)
```

`RS[3]` está esperando:

```text
source tag = 6
```

Como:

```text
source tag == destination tag
```

ocorre um **tag match**.

A RS captura o valor:

```text
src1 = 30
v1   = 1
```

Agora:

```text
v1 = 1
v2 = 1

ready = 1
```

`I2` está pronta para ser executada.

---

## Fluxo geral do Dispatch

```mermaid
flowchart TD
    A["Instrução no Dispatch Buffer"] --> B{"Recursos disponíveis?"}

    B -->|"Não"| C["STALL"]
    B -->|"Sim"| D["Aloca destino renomeado"]

    D --> E["Aloca entrada no ROB"]
    E --> F["Seleciona Reservation Station"]
    F --> G["Aloca entrada livre"]

    G --> H["Resolve src1"]
    G --> I["Resolve src2"]

    H --> J{"Valor disponível?"}
    I --> K{"Valor disponível?"}

    J -->|"Sim"| L["Armazena valor<br/>Valid = 1"]
    J -->|"Não"| M["Armazena tag<br/>Valid = 0"]

    K -->|"Sim"| N["Armazena valor<br/>Valid = 1"]
    K -->|"Não"| O["Armazena tag<br/>Valid = 0"]

    L --> P["Reservation Station"]
    M --> P
    N --> P
    O --> P

    P --> Q{"Todos os operandos válidos?"}

    Q -->|"Não"| R["Espera resultado"]
    R --> S["Monitora Tag Bus"]
    S --> T{"Tag Match?"}

    T -->|"Não"| S
    T -->|"Sim"| U["Captura valor<br/>Valid = 1"]
    U --> Q

    Q -->|"Sim"| V["Ready = 1"]
    V --> W["Select / Issue"]
    W --> X["Unidade Funcional"]
```

---

## ROB vs Reservation Station

O ROB e a Reservation Station mantêm informações sobre a mesma instrução, mas possuem funções diferentes.

| Estrutura | Função |
|---|---|
| **ROB** | Manter ordem, estado da instrução e controlar o commit |
| **Reservation Station** | Esperar operandos e controlar quando a instrução pode executar |
| **RRF / PRF** | Armazenar os valores produzidos pelas instruções |

De forma resumida:

```text
                   Instrução
                       |
             +---------+---------+
             |                   |
             v                   v
            ROB                  RS
             |                   |
      ordem e estado      operandos e espera
      da instrução          pela execução
             |                   |
             |                   v
             |             Functional Unit
             |                   |
             |              resultado
             |                   |
             +-------------------+
                       |
                       v
                     Commit
```

A diferença fundamental é:

```text
ROB:
"Quando esta instrução pode alterar o estado arquitetural?"

Reservation Station:
"Esta instrução já possui os dados necessários para executar?"
```

E para cada operando dentro da Reservation Station:

```text
VALUE -> o dado já está disponível

TAG -> identifica o resultado que ainda precisa ser produzido
```

A instrução pode sair da Reservation Station assim que for emitida para execução, mas permanece no ROB até poder realizar **commit em ordem de programa**.


