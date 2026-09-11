# Superscalar RISC-V

Documentação dos estudos e decisões de projeto do processador superescalar RISC-V.

O ponto de partida é o [RV32I-pipeline](https://github.com/SoaresDavidson/RV32I-pipeline): pipeline escalar de 5 estágios com forwarding, detecção de hazards, BTB e multiplicador pipelined. Este projeto estende aquele núcleo para **busca, emissão e retirada múltiplas por ciclo**.

## Decisão em aberto: em ordem x fora de ordem

**Ainda não foi decidido se as instruções serão executadas em ordem ou fora de ordem.** Superescalar e fora de ordem são escolhas independentes: dá para buscar e emitir várias instruções por ciclo mantendo a ordem estrita do programa.

As páginas abaixo descrevem a versão **fora de ordem**, que é a mais completa, e cada uma começa com um aviso do que muda caso a escolha seja pela execução em ordem. A comparação entre as alternativas, os critérios de decisão e o caminho incremental estão em [[Pipeline-Control]].

## Etapas do processador

A coluna "Ordem" vale para a alternativa fora de ordem. Na alternativa em ordem, tudo permanece na ordem do programa e as etapas marcadas com † deixam de existir ou se fundem a outras.

| Etapa | Ordem | Descrição |
|---|---|---|
| [[Fetch]] | em ordem | Busca um bundle de `N` instruções por ciclo |
| [[Decode]] | em ordem | Decodifica o bundle em paralelo, gera micro-operações |
| [[Rename-Dispatch]] † | em ordem | Renomeia registradores, aloca ROB e despacha |
| [[Issue]] | **fora de ordem** | Espera operandos, seleciona e emite para as unidades |
| [[Execute]] | **fora de ordem** | Unidades funcionais, resolução de desvios |
| [[Completion]] † | **fora de ordem** | Write-back no banco físico, marca ROB como concluído |
| [[Retirement]] † | em ordem | Commit em ordem de programa, exceções precisas |

## Temas transversais

- [[Branch-Prediction]] — BTB, preditor de direção, RAS e recuperação de especulação
- [[Memory]] — load/store queues, forwarding, ambiguidade de memória
- [[Pipeline-Control]] — stalls, flushes, recuperação de estado e estratégia de verificação

## Ideia central de cada alternativa

- **Fora de ordem**: o núcleo é *in-order nas pontas e out-of-order no meio*. A renomeação remove dependências falsas para liberar o paralelismo; o ROB devolve a ordem no fim, mantendo estado arquitetural consistente e exceções precisas.
- **Em ordem**: o pipeline escalar atual replicado em largura 2, com emissão em pares. Sem renomeação e sem ROB; um par para inteiro quando qualquer operando não está pronto.

## Parâmetros iniciais

Valores de partida, revisáveis conforme a simulação. Os três últimos só se aplicam à alternativa fora de ordem:

| Parâmetro | Valor inicial |
|---|---|
| Largura de busca / emissão / retirada | 2 |
| Unidades funcionais | 2 ALU, 1 MUL, 1 AGU/LSU |
| Registradores físicos (PRF) | 64 |
| Entradas do ROB | 32 |
| Entradas da issue queue | 16 |
