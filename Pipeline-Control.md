# Pipeline / Control (Controle do Pipeline)

Lógica transversal que costura os estágios: stalls, flushes, recuperação de especulação e contabilidade de recursos. Não é um estágio — é o que garante que os estágios funcionem juntos.

## Objetivo

Manter a ordem de programa observável e o estado do núcleo consistente enquanto vários estágios operam em paralelo: parar quando falta recurso, descartar corretamente o trabalho especulativo e restaurar o estado após um erro de predição ou uma exceção.

> A escolha entre execução **em ordem** e **fora de ordem** ainda está em aberto e define boa parte desta etapa. Ver [[Decisoes-de-Projeto]].

---

A documentação detalhada desta etapa será escrita pela equipe.
