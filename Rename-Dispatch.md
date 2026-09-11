# Rename / Dispatch (Renomeação e Despacho)

Elimina as dependências falsas (WAR e WAW) mapeando registradores arquiteturais em registradores físicos, e insere as micro-operações nas filas de execução e no buffer de reordenação.

> **Decisão em aberto:** este estágio **só existe se o núcleo for fora de ordem**. Em um superescalar em ordem não há renomeação, RAT, banco físico nem ROB — dependências WAR e WAW não chegam a aparecer, porque as instruções escrevem na ordem do programa. A escolha ainda não foi feita: ver [[Pipeline-Control]].

## Objetivo

Permitir execução fora de ordem sem violar a semântica do programa. Sem renomeação, um núcleo superescalar fora de ordem trava a cada reuso de registrador.

## Dependências

| Tipo | Nome | Renomeação resolve? |
|---|---|---|
| RAW | dependência verdadeira | Não — resolvida por espera no [[Issue]] |
| WAR | anti-dependência | Sim |
| WAW | dependência de saída | Sim |

## Estruturas

- **RAT (Register Alias Table)**: mapa `arquitetural -> físico`, 32 entradas. Estado especulativo do renomeador.
- **PRF (Physical Register File)**: banco físico com `P > 32` registradores. Tamanho define quantas instruções em voo cabem.
- **Free List**: fila de registradores físicos livres.
- **ROB (Reorder Buffer)**: fila circular em ordem de programa; garante retirada em ordem. Ver [[Retirement]].
- **Busy/Ready bits**: por registrador físico, indica se o valor já foi produzido.

## Fluxo por micro-operação

1. `rs1`, `rs2` são traduzidos pela RAT para físicos (`ps1`, `ps2`).
2. Se `writes_rd`, aloca `pd` da free list; o físico antigo (`p_old`) é guardado no ROB para liberação/rollback.
3. RAT é atualizada: `RAT[rd] = pd`.
4. A micro-operação é alocada no ROB e despachada para a fila de [[Issue]].

## Dependências dentro do mesmo bundle

Renomear `N` instruções no mesmo ciclo exige comparar, por slot, se `rs1`/`rs2` batem com o `rd` de um slot anterior do **mesmo** bundle. Se bater, usa-se o físico recém-alocado, não o valor da RAT. Essa rede de comparadores cresce com `N²` e é o principal custo do rename largo.

## Condições de stall

O dispatch para o bundle inteiro quando faltar qualquer recurso:

- Free list vazia (sem registrador físico).
- ROB cheio.
- Fila de issue (ou load/store queue) cheia.

Stall é por bundle e em ordem: não se despacha o slot 1 deixando o slot 0 para trás.

## Casos de borda

- **`x0`**: leitura sempre devolve zero; escrita em `x0` não aloca físico.
- **Recuperação de misprediction**: a RAT precisa voltar ao estado correto. Duas opções — snapshot da RAT por branch (rápido, caro em área) ou reconstrução a partir do ROB durante o flush (barato, lento). Ver [[Pipeline-Control]].

## Em aberto

- Número de registradores físicos `P` (ponto de partida: 64).
- Estratégia de recuperação da RAT (snapshot x walk do ROB).
