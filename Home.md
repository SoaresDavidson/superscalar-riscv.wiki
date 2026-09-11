# Superscalar RISC-V

Documentação dos estudos e decisões de projeto do processador superescalar RISC-V.

O ponto de partida é o [RV32I-pipeline](https://github.com/SoaresDavidson/RV32I-pipeline): pipeline escalar de 5 estágios com forwarding, detecção de hazards, BTB e multiplicador pipelined. Este projeto estende aquele núcleo para **busca, emissão e retirada múltiplas por ciclo**, com execução fora de ordem.

## Etapas do processador

| Etapa | Ordem | Descrição |
|---|---|---|
| [[Fetch]] | em ordem | Busca um bundle de `N` instruções por ciclo |
| [[Decode]] | em ordem | Decodifica o bundle em paralelo, gera micro-operações |
| [[Rename-Dispatch]] | em ordem | Renomeia registradores, aloca ROB e despacha |
| [[Issue]] | **fora de ordem** | Espera operandos, seleciona e emite para as unidades |
| [[Execute]] | **fora de ordem** | Unidades funcionais, resolução de desvios |
| [[Completion]] | **fora de ordem** | Write-back no banco físico, marca ROB como concluído |
| [[Retirement]] | em ordem | Commit em ordem de programa, exceções precisas |

## Temas transversais

- [[Branch-Prediction]] — BTB, preditor de direção, RAS e recuperação de especulação
- [[Memory]] — load/store queues, forwarding, ambiguidade de memória
- [[Pipeline-Control]] — stalls, flushes, recuperação de estado e estratégia de verificação

## Ideia central

O núcleo é **in-order nas pontas e out-of-order no meio**. A renomeação remove dependências falsas para liberar o paralelismo; o ROB devolve a ordem no fim, mantendo estado arquitetural consistente e exceções precisas.

## Parâmetros iniciais

Valores de partida, revisáveis conforme a simulação:

| Parâmetro | Valor inicial |
|---|---|
| Largura de busca / emissão / retirada | 2 |
| Registradores físicos (PRF) | 64 |
| Entradas do ROB | 32 |
| Entradas da issue queue | 16 |
| Unidades funcionais | 2 ALU, 1 MUL, 1 AGU/LSU |
