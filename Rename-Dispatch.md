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

## Register rename

O trabalho do register rename é renomear o registrador, removendo dependencia de dados falsas causadas por reciclagem de registradores. Assim, registradores operandos podem receber dados do banco de registradores da arquitetura(ARF) ou do banco de registradores renomeados(RRF)

```mermaid
flowchart TD
    A[Registrador fonte<br/>Register Specifier] --> B[Consultar entrada no ARF]

    B --> C{ARF.busy = 0?}

    C -->|Sim| D[CASO 1<br/>Operando está atualizado no ARF]
    D --> E[Ler ARF.data]
    E --> F[Enviar valor do operando<br/>para a Reservation Station]

    C -->|Não<br/>ARF.busy = 1| G[Registrador foi renomeado<br/>ARF.data está stale]

    G --> H[Consultar Map Table]
    H --> I[Obter rename tag]
    I --> J[Usar tag para indexar o RRF]

    J --> K{RRF.valid = 1?}

    K -->|Sim| L[CASO 2<br/>Produtor já terminou execução]
    L --> M[Ler RRF.data]
    M --> F

    K -->|Não<br/>RRF.valid = 0| N[CASO 3<br/>Produtor ainda não terminou execução]
    N --> O[Enviar rename tag<br/>para a Reservation Station]
    O --> P[Operando fica aguardando<br/>resultado identificado pelo tag]
    P --> Q[Resultado produzido]
    Q --> R[Reservation Station recebe o valor]
    R --> F`
```


#### Register Rename como estrutura separada

<img width="549" height="185" alt="image" src="https://github.com/user-attachments/assets/ce677123-3fc8-47a9-b941-ed21e62e9132" />

Nessa implementação o banco de reg da arquitetura(ARF) possui o campo dados, busy e tag, busy indica que aquele reg possui uma escrita pendente e tag indica para qual reg do register rename file(RRF) ele foi renomeado. 


