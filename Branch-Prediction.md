# Branch Prediction (Predição de Desvios)

Prevê direção e alvo dos desvios já no [[Fetch]], para que a busca nunca pare esperando a resolução em [[Execute]].

> **Decisão em aberto:** ainda não está definido se o núcleo executará as instruções **em ordem** ou **fora de ordem**. A predição é necessária nas duas alternativas; o que muda é a penalidade do erro e a complexidade de restaurar o estado especulativo. Ver [[Pipeline-Control]].

## Por que fica mais crítico no superescalar

No pipeline escalar de 5 estágios, um erro custa poucos ciclos. Em um núcleo superescalar fora de ordem, o erro custa **largura × profundidade**: todas as instruções especulativas emitidas depois do desvio são descartadas. A penalidade é multiplicada, e a precisão do preditor vira o fator dominante de desempenho.

## Componentes

- **BTB (Branch Target Buffer)**: mapeia PC para alvo previsto. Já existe no projeto escalar e é reaproveitado.
- **Preditor de direção**: tabela de contadores saturados de 2 bits indexada pelo PC (bimodal). Evolução natural: gshare, que indexa com XOR entre PC e histórico global.
- **RAS (Return Address Stack)**: pilha para `jalr` de retorno. Chamadas/retornos são muito frequentes e o BTB sozinho erra neles, já que o alvo muda a cada chamador.

## Contador saturado de 2 bits

```text
00 strongly not taken -> 01 weakly not taken -> 10 weakly taken -> 11 strongly taken
```

Incrementa quando tomado, decrementa quando não tomado, satura nas pontas. Os 2 bits evitam que um desvio de laço, tomado quase sempre, mude de predição por causa de uma única saída.

## Predição por bundle

Buscar `N` instruções por ciclo significa que pode haver mais de um desvio no mesmo bundle. Simplificação adotada: prever **o primeiro desvio do bundle**; se previsto como tomado, invalida os slots seguintes do bundle. Perde slots, mas mantém o preditor com uma única consulta por ciclo.

## Atualização especulativa x arquitetural

- **Histórico global**: atualizado especulativamente na predição (senão o histórico chega atrasado e perde valor), com restauração no flush.
- **Contadores e BTB**: atualizados na resolução em [[Execute]], quando a direção real é conhecida.

## Recuperação

Na misprediction, além de restaurar o histórico, é preciso restaurar o topo da RAS — que pode ter sido empurrado/retirado especulativamente. Guardar o ponteiro da RAS junto com a predição no `uop` resolve. Ver [[Pipeline-Control]].

## Métricas a instrumentar na simulação

- Taxa de acerto de direção e de alvo, separadas.
- Ciclos perdidos por misprediction.
- Acerto específico de retornos (mede utilidade da RAS).

## Em aberto

- Bimodal x gshare como preditor inicial.
- Tamanho das tabelas (BTB, PHT) e profundidade da RAS.
