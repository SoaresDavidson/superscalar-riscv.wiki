# Decode (Decodificação)

Converte o bundle de instruções vindo do [[Fetch]] em micro-operações com campos explícitos: opcode interno, registradores fonte/destino arquiteturais, imediato e sinais de controle.

> **Decisão em aberto:** ainda não está definido se o núcleo executará as instruções **em ordem** ou **fora de ordem**. O Decode é praticamente o mesmo nas duas alternativas; no núcleo em ordem os operandos podem ser lidos já aqui, no fora de ordem a leitura vai para depois da renomeação. Ver [[Pipeline-Control]].

## Objetivo

Decodificar `N` instruções em paralelo por ciclo, sem que o caminho crítico do decodificador limite a frequência do núcleo.

## Entradas e saídas

| Sinal | Direção | Descrição |
|---|---|---|
| `instr[0..N-1]`, `pc[0..N-1]`, `valid[0..N-1]` | entrada | Bundle do fetch buffer |
| `uop[0..N-1]` | saída | Micro-operações decodificadas para [[Rename-Dispatch]] |
| `illegal[0..N-1]` | saída | Instrução inválida, vira exceção tratada em [[Retirement]] |

## Formato da micro-operação

Campo mínimo que a micro-operação carrega pelo resto do pipeline:

```text
uop {
  pc            // para redirect e para exceções
  op            // operação interna (ALU, MUL, LOAD, STORE, BRANCH, JUMP)
  fu_type       // unidade funcional exigida: ver Issue/Execute
  rs1, rs2      // registradores arquiteturais fonte
  rd            // registrador arquitetural destino
  imm           // imediato já estendido em sinal
  uses_rs1/rs2  // se o operando é realmente lido
  writes_rd     // se escreve no banco
  is_branch     // marca para Branch Prediction
  br_pred       // predição associada (taken + alvo)
}
```

Normalizar imediato e sinais aqui evita replicar lógica de formato (R/I/S/B/U/J) nos estágios seguintes.

## Decisões de projeto

- **Decodificadores replicados**: `N` decodificadores combinacionais idênticos, um por slot. Não há dependência entre slots, então o decode é puramente paralelo.
- **Sem leitura de banco de registradores aqui**: diferente do pipeline escalar, a leitura dos operandos acontece depois do rename, no [[Issue]]. O Decode só produz nomes arquiteturais.
- **`x0` tratado no rename**: o Decode apenas marca `rd = 0`; a supressão da escrita é responsabilidade do [[Rename-Dispatch]].
- **Expansão de instrução**: instruções que viram mais de uma micro-operação (se houver) são decompostas aqui, nunca depois.

## Conflitos e casos de borda

- Slot inválido (`valid = 0`) propaga como bolha, sem consumir recurso de rename.
- Instrução ilegal não pode causar efeito colateral: marca `illegal` e segue pelo pipeline até ser retirada em ordem, gerando a exceção no ponto correto. Ver [[Retirement]].

## Em aberto

- Suporte à extensão C (instruções comprimidas) mudaria o alinhamento do [[Fetch]] — decidir se fica fora do escopo.
- Extensão M (multiplicação) já existe no projeto escalar; confirmar qual `fu_type` recebe.
