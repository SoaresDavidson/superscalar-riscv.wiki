# Retirement (Retirada / Commit)

Último estágio. Torna os efeitos das instruções arquiteturalmente visíveis, **na ordem do programa**.

## Objetivo

Manter o estado arquitetural consistente com a ordem do programa, garantir exceções precisas e descartar corretamente o trabalho especulativo.

## Flush por violação de ordem de memória

Decisão 17 em [[Decisoes-de-Projeto]]; o lado do Memory está em [[Memory]].

- O `retire_team` tem a entrada `viol_valid`/`viol_age`, ligada ao `load_buffer`. A idade vira tag por `viol_age[AGE_W-1:SHIFT]`.
- A entrada do store ganha o bit `viol`. Ele não marca a entrada como completa e é aceito mesmo com a entrada já completa ou completando no mesmo ciclo. Flush, commit da entrada ou nova alocação da linha limpam o bit.
- O store marcado faz commit como qualquer store: com `done`, `lsu_ready` e no máximo um store por ciclo. As lanes mais novas do mesmo grupo não fazem commit.
- No commit dele, o ROB faz flush total e `be_redirect_pc` recebe o PC do store + 4. Não é trap: `mepc`, `mcause` e `mtval` ficam como estavam.
- Se o store também tem exceção, vale a exceção. Entre a violação e um desvio mal previsto, o mais antigo define o flush.
- Com `DEEP2`, as saídas são registradas e o flush sai um ciclo depois, como nos outros flushes.

---

A documentação detalhada desta etapa será escrita pela equipe.
