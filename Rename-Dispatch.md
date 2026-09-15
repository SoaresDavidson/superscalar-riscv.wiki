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

O dispatch retira instruções do **Dispatch Buffer** e aloca os recursos necessários para que elas entrem no núcleo de execução.

Para uma instrução ser despachada em um núcleo fora de ordem, normalmente precisam existir simultaneamente:

1. um registrador de rename livre, caso a instrução possua destino;
2. uma entrada livre no **ROB**;
3. uma entrada livre na **Reservation Station** adequada.

Se algum dos recursos necessários não estiver disponível, o dispatch deve parar (`stall`). As entradas do ROB são sempre alocadas em **ordem de programa**, mesmo que posteriormente as instruções executem fora de ordem.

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
 register entry  entry
   |      |      |
   +------+------+
          |
          v
     Dispatch


