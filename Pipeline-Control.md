# Pipeline / Control (Controle do Pipeline)

Lógica transversal que costura os estágios: stalls, flushes, recuperação de especulação e contabilidade de recursos. Não é um estágio — é o que garante que os estágios funcionem juntos.

## Objetivo

Manter a ordem de programa observável e o estado do núcleo consistente enquanto vários estágios operam em paralelo: parar quando falta recurso, descartar corretamente o trabalho especulativo e restaurar o estado após um erro de predição ou uma exceção.

## Decisão em aberto: execução em ordem x fora de ordem

**Ainda não foi decidido se o núcleo executará as instruções em ordem ou fora de ordem.** Superescalar e fora de ordem são escolhas independentes: um núcleo pode buscar e emitir várias instruções por ciclo e ainda assim executar estritamente na ordem do programa.

É a decisão de maior impacto do projeto — define quais estágios existem, quais estruturas precisam ser construídas e qual o esforço de verificação.

| | Superescalar **em ordem** | Superescalar **fora de ordem** |
|---|---|---|
| Emissão | Em pares, na ordem do programa | Qualquer instrução pronta, em qualquer ordem |
| Dependência falsa (WAR/WAW) | Não aparece | Precisa de renomeação |
| Estruturas necessárias | Scoreboard, forwarding | RAT, banco físico, free list, issue queue, ROB |
| [[Rename-Dispatch]] | Não existe | Essencial |
| [[Completion]] x [[Retirement]] | São a mesma coisa | Separados |
| Exceções precisas | Por construção | Só com ROB |
| Custo de miss de cache | Trava o núcleo | Só trava as dependentes |
| Esforço de verificação | Próximo do pipeline escalar atual | Bem maior |

Critérios para decidir:

- **Escopo**: o fora de ordem é um projeto novo; o em ordem é uma extensão incremental do [RV32I-pipeline](https://github.com/SoaresDavidson/RV32I-pipeline) já existente.
- **Ganho real**: medir em simulação quanto o em ordem perde por bloqueio de dependência nos binários de teste.
- **Caminho incremental**: dá para construir o em ordem primeiro e usá-lo como base — e como modelo de referência — para o fora de ordem depois. [[Fetch]], [[Decode]], [[Branch-Prediction]] e boa parte do [[Execute]] são reaproveitados nos dois casos.

---

A documentação detalhada desta etapa será escrita pela equipe.
