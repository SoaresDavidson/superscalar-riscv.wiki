# Pipeline / Control (Controle do Pipeline)

Lógica transversal que costura os estágios: stalls, flushes, recuperação de especulação e contabilidade de recursos. Não é um estágio — é o que garante que os estágios funcionem juntos.

## Objetivo

Manter a ordem de programa observável e o estado do núcleo consistente enquanto vários estágios operam em paralelo: parar quando falta recurso, descartar corretamente o trabalho especulativo e restaurar o estado após um erro de predição ou uma exceção.

> A escolha entre execução **em ordem** e **fora de ordem** ainda está em aberto e define boa parte desta etapa. Ver [[Decisoes-de-Projeto]].

---

## Buffers entre estágios

Fetch -> Decode e Decode -> Dispatch usam duas instâncias de `PipeFifo` (`rtl/buffer/README.md`): FIFO circular com handshake `valid`/`ready`. Buffer cheio gera back-pressure para o estágio anterior. O livro (Shen & Lipasti, cap. 4) chama esses buffers de Instruction Buffer e Dispatch Buffer.

## Flush: provisório

Hoje o `flush` da `PipeFifo` descarta todo o conteúdo, o que equivale à recuperação **global no retire** do desvio mal predito: o desvio segue até a cabeça do ROB e só então limpa todos os buffers.

**Em aberto:** como o núcleo trata desvios. A alternativa é a recuperação **seletiva por tag** (branch mask): cada entrada de FIFO, RS e ROB guarda a máscara dos desvios de que depende, e o mispredict invalida só as entradas marcadas, sem esperar o retire. Isso exige também checkpoint do mapa de rename. A escolha define o formato das entradas dos buffers, então o `flush` atual deve ser lido como provisório até essa decisão.

A documentação detalhada do restante desta etapa será escrita pela equipe.
