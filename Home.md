# Superscalar RISC-V

Documentação dos estudos e decisões de projeto do processador superescalar RISC-V.

O ponto de partida é o [RV32I-pipeline](https://github.com/SoaresDavidson/RV32I-pipeline): pipeline escalar de 5 estágios com forwarding, detecção de hazards, BTB e multiplicador pipelined. Este projeto estende aquele núcleo para **busca, emissão e retirada múltiplas por ciclo**.

## Diagrama
![alt](https://github.com/SoaresDavidson/superscalar-riscv/blob/main/docs/desenho_caminho_dados/superscalar_datapath/superscalar_datapath.drawio.svg)

## Decisões de projeto

As decisões tomadas e as ainda em aberto estão em **[[Decisoes-de-Projeto]]**, organizadas pelo que a ISA RISC-V impõe ou facilita: subconjunto RV32IM sem C, largura 2, decode paralelo por campos fixos, ausência de flags, `x0`, RAS por convenção de `x1`/`x5`, exceções precisas, entre outras.

A decisão principal segue **em aberto**: se as instruções serão executadas **em ordem** ou **fora de ordem**. As etapas marcadas com † abaixo só existem — ou só se separam das demais — se a escolha for pela execução fora de ordem.
# Decisões de Projeto do Processador Superscalar

## ISA

- [ ] Quantos bits terá a arquitetura?
  - [ ] 32 bits
  - [ ] 64 bits

- [ ] Quais extensões da ISA serão suportadas?
  - [ ] Base inteira
  - [ ] Extensão de multiplicação e divisão
  - [ ] Outras extensões

- [ ] Quais formatos de instrução serão suportados?
  - [ ] Tipo R
  - [ ] Tipo I
  - [ ] Tipo B
  - [ ] Tipo U
  - [ ] Tipo J

- [ ] Haverá chamadas de sistema?
- [ ] Haverá suporte a acessos desalinhados à memória?

---

## Largura Superscalar

- [ ] Quantas instruções poderão ser buscadas por ciclo?
- [ ] Quantas instruções poderão ser decodificadas por ciclo?
- [ ] Quantas instruções poderão ser despachadas por ciclo?
- [ ] Quantas instruções poderão iniciar execução por ciclo?
- [ ] Quantas instruções poderão completar por ciclo?
- [ ] Quantas instruções poderão ser retiradas por ciclo?

---

## Pipeline

- [ ] Quantos estágios terá o pipeline?
- [ ] Será baseado no TEM?
  - [ ] Fetch
  - [ ] Decode
  - [ ] Dispatch
  - [ ] Execute
  - [ ] Complete
  - [ ] Retire

- [ ] Quais buffers existirão entre os estágios?
- [ ] Qual será a política de stall/backpressure?
- [ ] Os pipelines serão interconectados?

---

## Functional Units

- [ ] Quantas ALUs inteiras?
- [ ] Haverá unidade de multiplicação?
- [ ] Haverá unidade de divisão?
- [ ] Haverá Load/Store Unit?
- [ ] Haverá Branch Unit?
- [ ] As Functional Units terão pipelines próprios?
- [ ] Qual será a latência de cada Functional Unit?
  - [ ] ADD/SUB
  - [ ] MUL
  - [ ] DIV
  - [ ] LOAD
  - [ ] STORE
  - [ ] Branch

---

## Banco de Registradores

- [ ] Quantos registradores arquiteturais?
- [ ] Quantas portas de leitura?
- [ ] Quantas portas de escrita?
- [ ] Haverá forwarding/bypassing?
- [ ] Quantos resultados poderão ser escritos simultaneamente?

---

## Dependências de Dados

- [ ] Como será detectada dependência RAW?
- [ ] Como WAR será tratada?
- [ ] Como WAW será tratada?
- [ ] Dependências falsas serão resolvidas por:
  - [ ] Stall
  - [ ] Register Rename

- [ ] Como serão tratados conflitos estruturais?

---

## Execução Fora de Ordem

- [ ] Vai ter execução fora de ordem?

Caso tenha:

### Register Rename

- [ ] Register Rename será:
  - [ ] Estrutura separada (RRF)
  - [ ] Parte do ROB
  - [ ] Physical Register File unificado

- [ ] Quantos registradores físicos existirão?
- [ ] Haverá Free List?
- [ ] Quando um registrador físico antigo será liberado?

### Reservation Stations

- [ ] Dispatch / Reservation Stations serão:
  - [ ] Centralizadas
  - [ ] Descentralizadas
  - [ ] Híbridas / Clustered

- [ ] Quantas entradas terão as Reservation Stations?

### Scheduler

- [ ] Haverá Dynamic Instruction Scheduler?
- [ ] Como será implementado o Wakeup?
- [ ] Como será implementado o Select?
- [ ] Quantas instruções poderão ser selecionadas por ciclo?

### ROB

- [ ] Qual será o tamanho do ROB?
- [ ] Quantas instruções poderão ser inseridas no ROB por ciclo?
- [ ] Quantas poderão ser retiradas por ciclo?
- [ ] O retire será sempre em ordem?

---

## Execução em Ordem

Caso não haja OoO:

- [ ] Dispatch será estritamente em ordem?
- [ ] Uma instrução bloqueada impedirá instruções posteriores de avançar?
- [ ] WAR/WAW serão tratadas por stalls?
- [ ] Haverá forwarding para reduzir stalls?

---

## Fetch

- [ ] Qual será o tamanho do Fetch Group?
- [ ] Como será tratado Row Boundary?
- [ ] Como será tratado Fetch Misalignment?
- [ ] Qual será o tamanho do Instruction Buffer?
- [ ] Será possível buscar mais de uma linha da I-cache no mesmo ciclo?

---

## Predição de Desvio

- [ ] Vai ter predição de desvio?

Caso tenha:

- [ ] Método de predição:
  - [ ] Always Not Taken
  - [ ] Backward Taken / Forward Not Taken
  - [ ] History-Based
  - [ ] Preditor de 2 bits
  - [ ] Preditor dinâmico avançado (Capítulo 9)

- [ ] Haverá BTB?
- [ ] Qual será o tamanho da BTB?
- [ ] Haverá speculation tags?
- [ ] Quantos branches não resolvidos poderão existir simultaneamente?
- [ ] Como será feita recuperação de misprediction?
  - [ ] Flush
  - [ ] Squash seletivo

---

## Hierarquia de Memória

- [ ] Vai ter hierarquia de memória?
- [ ] Haverá I-cache?
- [ ] Haverá D-cache?

### Cache

- [ ] Tamanho da I-cache
- [ ] Tamanho da D-cache
- [ ] Tamanho da cache line
- [ ] Associatividade:
  - [ ] Direct-Mapped
  - [ ] 2-Way
  - [ ] 4-Way
  - [ ] Outra

- [ ] Cache será:
  - [ ] Blocking
  - [ ] Nonblocking

- [ ] Política de escrita:
  - [ ] Write-Through
  - [ ] Write-Back

- [ ] Haverá Dirty Bit?
- [ ] Qual será a latência de cache hit?
- [ ] Qual será a latência simulada da memória principal?
- [ ] Como será tratado cache miss?
- [ ] Outros acessos poderão continuar durante um cache miss?

---

## Load / Store

- [ ] Haverá Store Buffer?
- [ ] Haverá Load Queue?
- [ ] Haverá Load/Store Queue unificada?
- [ ] Loads poderão ultrapassar Stores?
- [ ] Haverá Store-to-Load Forwarding?
- [ ] Haverá detecção de dependências de memória?
- [ ] Loads poderão executar especulativamente?
- [ ] Quantos Loads/Stores poderão ser iniciados por ciclo?

---

## Complete e Retire

- [ ] Onde os resultados serão armazenados após Execute?
  - [ ] ARF
  - [ ] RRF
  - [ ] ROB
  - [ ] Physical Register File

- [ ] Quando o estado arquitetural será atualizado?
- [ ] Quantas instruções poderão completar por ciclo?
- [ ] Quantas instruções poderão fazer retire por ciclo?

---

## Interrupções e Exceções

- [ ] Vai ter tratamento de interrupções?
- [ ] Vai ter tratamento de exceções?

- [ ] Quais exceções serão suportadas?
  - [ ] Instrução ilegal
  - [ ] Divisão por zero
  - [ ] Acesso desalinhado
  - [ ] Acesso inválido à memória
  - [ ] Page Fault

- [ ] As exceções serão precisas?
- [ ] Como será feito o flush do pipeline após uma exceção?

---

## Memória Virtual

- [ ] Haverá memória virtual?

Caso tenha:

- [ ] MMU
- [ ] TLB
- [ ] Page Table
- [ ] Page Table Walker
- [ ] Page Fault
- [ ] Permissões de página
- [ ] Tradução de endereço virtual para físico

---

## Métricas e Instrumentação

- [ ] Medir IPC
- [ ] Medir CPI
- [ ] Contar ciclos totais
- [ ] Contar instruções executadas
- [ ] Contar stalls por dependência
- [ ] Contar stalls estruturais
- [ ] Medir taxa de acerto da predição de desvio
- [ ] Medir I-cache hit/miss
- [ ] Medir D-cache hit/miss
- [ ] Medir ocupação média do ROB
- [ ] Medir ocupação média das Reservation Stations
- [ ] Medir quantidade de instruções descartadas por misprediction


## Etapas do processador

| Etapa | Descrição |
|---|---|
| [[Fetch]] | Busca um bundle de `N` instruções por ciclo |
| [[Decode]] | Decodifica o bundle em paralelo |
| [[Register-Rename]] † | Renomeia registradores: ARF, RRF, Mapping Table, PRF, Free List |
| [[Dispatch]] † | Despacha para as filas: ROB, Reservation Station, valor vs tag |
| [[Issue]] | Espera operandos e emite para as unidades funcionais |
| [[Execute]] | Unidades funcionais e resolução de desvios |
| [[Completion]] † | Write-back do resultado |
| [[Retirement]] † | Commit na ordem do programa, exceções precisas |

## Temas transversais

| Página | Descrição |
|---|---|
| [[Branch-Prediction]] | Predição de direção e alvo dos desvios |
| [[Memory]] | Loads, stores e ordenação de acessos |
| [[Pipeline-Control]] | Stalls, flushes e recuperação de estado |

## Tutoriais

| Página | Descrição |
|---|---|
| [Verilog — trilha de estudo](Verilog) | 15 notas curtas de Verilog/SystemVerilog, dos módulos à simulação com Icarus, usando o código do RV32I-pipeline como exemplo |
| [Make — tutorial da ferramenta](Makefile) | Como usar o GNU Make: regras, dependências, variáveis, regras de padrão e opções, com exemplos em Icarus Verilog |

Cada página traz descrição e objetivo da etapa; o detalhamento é responsabilidade da equipe.
