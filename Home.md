# Superscalar RISC-V

Documentação dos estudos e decisões de projeto do processador superescalar RISC-V.

O ponto de partida é o [RV32I-pipeline](https://github.com/SoaresDavidson/RV32I-pipeline): pipeline escalar de 5 estágios com forwarding, detecção de hazards, BTB e multiplicador pipelined. Este projeto estende aquele núcleo para **busca, emissão e retirada múltiplas por ciclo**.

## Decisão em aberto: em ordem x fora de ordem

**Ainda não foi decidido se as instruções serão executadas em ordem ou fora de ordem.** Superescalar e fora de ordem são escolhas independentes: dá para buscar e emitir várias instruções por ciclo mantendo a ordem estrita do programa.

A comparação entre as alternativas e os critérios de decisão estão em [[Pipeline-Control]]. As etapas marcadas com † abaixo só existem — ou só se separam das demais — se a escolha for pela execução fora de ordem.
- [ ] Quantos bits terá a arquitetura?
- Quais instruções o processador será capaz de executar
    - [ ] tipo R
    - [ ] tipo I
    - [ ] tipo B
    - [ ] tipo U
    - [ ] tipo J
    - [ ] tipo M
    - [ ] chamadas de SO
- [ ] vai ter execução fora de ordem? caso tenha:
* register rename será:
    - [ ] estrutura a parte.
    - [ ] parte do ROB
    - [ ] parte do banco de reg (pooling)
- dispatch será
    - [ ] centralizado
    - [ ] descentralizado
    - [ ] híbrido
- [ ] Os pipelines serão interconectados?
- [ ] vai ter tratamento de interrupções e/ou execeções?
- [ ] vai ter acesso hierarquia de memória(cache miss e cache hit)
- [ ] vai ter predição de desvio? se sim qual metodo:
* - [ ] history-based
* - [ ] dinamico(ler cap 9 do livro)


## Etapas do processador

| Etapa | Descrição |
|---|---|
| [[Fetch]] | Busca um bundle de `N` instruções por ciclo |
| [[Decode]] | Decodifica o bundle em paralelo |
| [[Rename-Dispatch]] † | Renomeia registradores e despacha para as filas |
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

Cada página traz descrição e objetivo da etapa; o detalhamento é responsabilidade da equipe.
