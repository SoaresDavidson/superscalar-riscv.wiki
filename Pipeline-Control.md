# Pipeline / Control (Controle do Pipeline)

Lógica transversal que costura os estágios: stalls, flushes, recuperação de especulação e contabilidade de recursos. Não é um estágio — é o que garante que os estágios funcionem juntos.

## Decisão em aberto: execução em ordem x fora de ordem

**Ainda não foi decidido se o núcleo executará as instruções em ordem ou fora de ordem.** É a decisão de maior impacto do projeto: ela define quais estágios existem, quais estruturas precisam ser construídas e qual o esforço de verificação. As páginas das etapas descrevem a versão fora de ordem, que é a mais completa, com um aviso no topo indicando o que muda se a escolha for pela execução em ordem.

Superescalar e fora de ordem são coisas independentes. Um núcleo pode ser superescalar (buscar e emitir várias instruções por ciclo) e ainda assim executar estritamente na ordem do programa.

### As duas alternativas

| | Superescalar **em ordem** | Superescalar **fora de ordem** |
|---|---|---|
| Emissão | Em pares, na ordem do programa | Qualquer instrução pronta, em qualquer ordem |
| Dependência falsa (WAR/WAW) | Não aparece | Precisa de renomeação |
| Estruturas necessárias | Scoreboard, forwarding | RAT, banco físico, free list, issue queue, ROB |
| Estágio [[Rename-Dispatch]] | Não existe | Essencial |
| [[Completion]] x [[Retirement]] | São a mesma coisa | Separados |
| Exceções precisas | Por construção | Só com ROB |
| Custo de miss de cache | Trava o núcleo | Só trava as dependentes |
| Esforço de verificação | Próximo do pipeline escalar atual | Bem maior |

### Critérios para decidir

- **Escopo do trabalho**: o fora de ordem é o projeto inteiro; o em ordem é uma extensão incremental do [RV32I-pipeline](https://github.com/SoaresDavidson/RV32I-pipeline) já existente.
- **Ganho real**: medir, em simulação, quanto o em ordem perde por bloqueio de dependência nos binários de teste. Se o ganho do fora de ordem for pequeno nos programas de interesse, a complexidade não se paga.
- **Caminho incremental**: é possível construir o superescalar em ordem primeiro e usá-lo como base — e como modelo de referência — para o fora de ordem depois. [[Fetch]], [[Decode]], [[Branch-Prediction]] e boa parte do [[Execute]] são reaproveitados integralmente.

Enquanto a decisão não for tomada, as páginas de [[Fetch]], [[Decode]], [[Execute]], [[Branch-Prediction]] e [[Memory]] valem para as duas alternativas; [[Rename-Dispatch]], [[Issue]], [[Completion]] e [[Retirement]] descrevem só o caminho fora de ordem.

## Visão geral do fluxo

Na alternativa **fora de ordem**:

```text
[Fetch] -> fetch buffer -> [Decode] -> [Rename/Dispatch] -+-> issue queue -> [Issue] -> [Execute] -> [Completion]
                                                          |                                              |
                                                          +-> ROB ----------------------------------[Retirement]
```

- **Em ordem**: Fetch, Decode, Rename/Dispatch, Retirement.
- **Fora de ordem**: Issue, Execute, Completion.

O núcleo seria in-order nas pontas e out-of-order no meio. As pontas em ordem são o que torna o rastreamento de estado tratável.

Na alternativa **em ordem**, o fluxo é o do pipeline escalar atual replicado em largura 2:

```text
[Fetch] -> [Decode] -> [Issue em pares] -> [Execute] -> [Memory] -> [Write-back/Commit]
```

Tudo permanece na ordem do programa do começo ao fim. O resto desta página descreve o controle da alternativa fora de ordem, que é a que exige mecanismo novo.

## Stall (backpressure)

Stall se propaga **para trás**, dos estágios finais para o Fetch. Um estágio para quando o seguinte não aceita o que ele produz:

| Recurso esgotado | Quem para |
|---|---|
| ROB cheio | Rename/Dispatch, e por consequência Decode e Fetch |
| Free list vazia | Rename/Dispatch |
| Issue queue cheia | Dispatch |
| LQ/SQ cheia | Dispatch de loads/stores |
| Fetch buffer cheio | Fetch |

Regra: **stall é por bundle inteiro**, para preservar a ordem de programa nos estágios in-order. Não se despacha o slot 1 deixando o slot 0 parado.

## Flush

Flush se propaga **para frente**, e é sempre por `rob_idx`: descartar tudo estritamente mais novo que um ponto. Causas:

- Misprediction de desvio, detectada em [[Execute]].
- Exceção, detectada na [[Retirement]].

Ações do flush:

1. Invalidar entradas da issue queue, LQ, SQ e ROB mais novas que o `rob_idx` de referência.
2. Restaurar a RAT e devolver os físicos alocados à free list.
3. Restaurar histórico global e ponteiro da RAS — ver [[Branch-Prediction]].
4. Limpar o fetch buffer e redirecionar o [[Fetch]] para `redirect_pc`.

## Recuperação da RAT

Duas estratégias, com o mesmo resultado e custos opostos:

| Estratégia | Custo | Velocidade |
|---|---|---|
| Snapshot da RAT por branch especulativo | Área (uma cópia da RAT por branch em voo) | Restaura em 1 ciclo |
| Walk reverso do ROB, desfazendo mapeamentos | Quase zero | Vários ciclos |
| RAT arquitetural + flush só na retirada | Zero extra | Mais lento, mas trivialmente correto |

Decisão inicial: a terceira. Flush na retirada, com a RAT arquitetural mantida pelo commit servindo de estado de recuperação. É a versão que dá para verificar com confiança antes de otimizar.

## Contadores de recurso

Cada estrutura com capacidade finita precisa de um contador de ocupação consultado **antes** do dispatch do bundle, não durante. Alocação parcial de bundle é fonte clássica de bug: ou o bundle inteiro cabe, ou nenhum slot é alocado.

## Verificação

- Testbenches por estágio, no mesmo estilo dos `tb_IF_ID`, `tb_ID_EX` etc. do projeto escalar.
- **Comparação com modelo de referência**: rodar os mesmos binários no pipeline escalar RV32I e comparar o estado arquitetural final (banco de registradores e memória). O superescalar precisa produzir resultado idêntico — é o teste que pega erro de ordenação.
- Testes dirigidos para os casos difíceis: WAW/WAR seguidos, store-to-load forwarding, misprediction com ROB cheio, exceção depois de instrução especulativa concluída.
- Reaproveitar os binários de `testBenchs/binarios/` do projeto escalar.

## Em aberto

- **Execução em ordem x fora de ordem** — decisão principal, ainda não tomada (ver o topo desta página).
- Parâmetros globais: largura de busca/emissão/retirada e, se for fora de ordem, tamanho de ROB, PRF e filas.
- Se o núcleo terá modo in-order para depuração (facilita muito o bring-up) — e se esse modo pode virar a própria alternativa em ordem.
