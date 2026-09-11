# Retirement (Retirada / Commit)

Último estágio. Retira as instruções **em ordem de programa** pelo topo do ROB, tornando seus efeitos arquiteturalmente visíveis. É o ponto que reconstrói a ilusão de execução sequencial.

> **Decisão em aberto:** esta página descreve a retirada por ROB, que **só é necessária se o núcleo for fora de ordem**. Em um superescalar em ordem a retirada coincide com o write-back e as exceções já são precisas por construção. A escolha ainda não foi feita: ver [[Pipeline-Control]].

## Objetivo

Garantir três propriedades que a execução fora de ordem quebra:

- Estado arquitetural consistente com a ordem do programa.
- Exceções precisas (o PC reportado é exatamente o da instrução faltosa).
- Recuperação correta de especulação.

## Fluxo por ciclo

Olha as `K` entradas mais antigas do ROB (`K` = largura de retirada, inicialmente 2):

1. Se `ROB[head].done == 0`, para — nada mais retira neste ciclo.
2. Se há exceção registrada: dispara o tratamento, descarta essa instrução e **todas** as mais novas, redireciona o [[Fetch]].
3. Caso normal:
   - Atualiza a RAT arquitetural (ou apenas confirma o mapeamento especulativo).
   - Devolve `p_old` à free list — o físico que o `rd` usava antes.
   - Se for store, autoriza a escrita da store queue na memória. Ver [[Memory]].
   - Libera a entrada do ROB.

Retirada para no primeiro `done == 0`: é uma fila em ordem, não uma busca.

## Por que liberar `p_old` só agora

Enquanto a instrução não retirou, o valor antigo do registrador ainda pode ser necessário — se um branch mais antigo for mal previsto, o estado precisa voltar. Liberar cedo corromperia o rollback.

## Exceções precisas

Como nada vira estado arquitetural antes da retirada, no instante em que a instrução faltosa chega ao topo do ROB:

- Tudo mais antigo já retirou (efeitos válidos).
- Nada mais novo retirou (efeitos descartáveis).

É exatamente a definição de exceção precisa. Instruções ilegais marcadas em [[Decode]] seguem o mesmo caminho.

## Interação com flush

Misprediction detectada em [[Execute]] pode ser tratada de duas formas:

- **Imediata**: flush assim que o erro é detectado. Recupera desempenho mais cedo, exige snapshot de RAT.
- **Na retirada**: espera o branch chegar ao topo do ROB. Muito mais simples (a RAT arquitetural já é o estado correto), mas desperdiça ciclos.

Decisão inicial: **flush na retirada**, migrando para imediato depois que o núcleo estiver validado. Ver [[Pipeline-Control]].

## Em aberto

- Largura de retirada `K` e se stores contam contra ela.
- Suporte a CSRs e instruções de sistema (`ecall`, `ebreak`).
