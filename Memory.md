# Memory (Subsistema de Memória)

Trata loads e stores: cálculo de endereço, acesso à cache de dados e ordenação entre acessos.

## Objetivo

Atender os acessos à memória na largura do núcleo, respeitando as dependências entre loads e stores, que, ao contrário das dependências de registrador, só são conhecidas em tempo de execução.

Referência principal: Shen & Lipasti, seção 5.3 (*Memory Data Flow Techniques*, págs. 262–279). Estado atual no código: a [AGU](Execute#agu), o `store_buffer`, o `load_buffer`, o `load_pipe` e a memória de dados (`data_mem`, e `data_mem_sram` sobre as macros do sky130) estão implementados em `rtl/memory/`. O `core` instancia o `store_buffer`, o `load_buffer` e o `load_pipe`; a memória de dados fica fora, nas portas `dmem_*` (seção [Memory no core](#memory-no-core)). O ROB faz o flush de violação (decisão 17, [[Retirement]]).

## Sumário

- [Trabalhos da unidade de memória](#trabalhos-da-unidade-de-memória)
  - [Load escreve no rename ou no ROB](#load-escreve-no-rename-ou-no-rob)
  - [Buffer de stores (FIFO)](#buffer-de-stores-fifo)
    - [Ciclo de vida de uma entrada](#ciclo-de-vida-de-uma-entrada)
    - [Load buffer](#load-buffer)
    - [Dá prioridade ao load](#dá-prioridade-ao-load)
  - [Dependências](#dependências)
    - [AGU para gerar endereços de memória](#agu-para-gerar-endereços-de-memória)
    - [Tradução pela TLB (não será implementada)](#tradução-pela-tlb-não-implementada)
    - [Acesso à memória](#acesso-à-memória)
      - [Cache e hierarquia](#cache-e-hierarquia)
- [Otimizações da unidade de memória](#otimizações-da-unidade-de-memória)
  - [Load bypassing](#load-bypassing)
  - [Load forwarding](#load-forwarding)
  - [Emissão fora de ordem](#emissão-fora-de-ordem)
    - [O que isso exige do projeto](#o-que-isso-exige-do-projeto)
  - [Outras](#outras)
    - [Mais banda](#mais-banda)
    - [Cache não bloqueante](#cache-não-bloqueante)
    - [Prefetching](#prefetching)
- [Alocação no dispatch: interface](#alocação-no-dispatch-interface)
  - [Memory e Dispatch](#memory-e-dispatch)
  - [Índice e cor de cada slot](#índice-e-cor-de-cada-slot)
  - [Do dispatch à AGU: o índice viaja com a uop](#do-dispatch-à-agu-o-índice-viaja-com-a-uop)
  - [AGU e Memory](#agu-e-memory)
  - [Commit e flush](#commit-e-flush)
- [Tipos das ligações (`memory_pkg`)](#tipos-das-ligações-memory_pkg)
- [Store buffer: interface do bloco](#store-buffer-interface-do-bloco)
- [Load buffer: interface do bloco](#load-buffer-interface-do-bloco)
- [Caminho do load e memória de dados](#caminho-do-load-e-memória-de-dados)
  - [Memória de dados síncrona](#memória-de-dados-síncrona)
  - [Caminho do load: `load_pipe`](#caminho-do-load-load_pipe)
  - [Por que o load não perde um store](#por-que-o-load-não-perde-um-store)
  - [Testes](#testes)
- [Memory no core](#memory-no-core)
- [Caminho de dados](#caminho-de-dados)
- [Unidades e tamanhos](#unidades-e-tamanhos)
  - [Uma AGU para loads e stores](#uma-agu-para-loads-e-stores-decisão-17)
  - [Tamanho dos buffers](#tamanho-dos-buffers-decisão-17)

---

## Trabalhos da unidade de memória

### Load escreve no rename ou no ROB

No livro, o load termina (*finish*) quando o dado sai da cache e é escrito no registrador renomeado ou na entrada do ROB. O registrador arquitetural só é atualizado no commit, na ordem do ROB.

Neste núcleo o rename usa o PRF unificado (decisão 14), então o "registrador renomeado" é o registrador físico do load. O caminho é:

1. A AGU calcula o endereço. Para um load, a resposta da AGU **não** vai ao ROB (`agu_is_load = 1`), porque o load ainda não terminou.
2. O Memory lê o dado, aplica a extensão de sinal ou de zero e devolve `lsu_resp` com os metadados da resposta da AGU (`dst_tag`, `age`).
3. O `completion` escreve o dado no PRF pelo barramento de write-back, acorda as RS que esperam aquela tag e avisa o ROB que o load terminou.
4. No commit, o ROB sinaliza `ld_commit`.

Um load nunca altera a memória. Se for descartado num flush, não deixa efeito colateral.

### Buffer de stores (FIFO)

O store se comporta de outro jeito: termina na geração do endereço, mas **só escreve na memória depois do commit**. Escrever antes estragaria a memória caso o store estivesse no caminho errado de um desvio ou depois de uma instrução que gera exceção.

Enquanto isso, o store fica numa fila em ordem de programa, o store buffer, dividida em duas partes:

| Parte | Conteúdo | Num flush |
|---|---|---|
| **Finished** | stores com endereço (e dado) prontos, ainda especulativos | descartados |
| **Completed** | stores que o ROB já fez commit, esperando para escrever na memória | mantidos; precisam ser escritos |

- A divisão entre as partes é um ponteiro ou um bit de estado por entrada.
- O `st_commit` do ROB move o store de *finished* para *completed*. Isso é o *completion* do store.
- Quando o store sai da fila e escreve na cache, ele foi *retired*.
- Numa exceção, a parte *completed* precisa ser escrita na memória antes do trap.
- A proposta da decisão 9 (ainda em aberto) é que `fence` espere o store buffer esvaziar antes de deixar as instruções seguintes avançarem.

#### Ciclo de vida de uma entrada

O store buffer guarda os stores que **ainda não escreveram na memória**, e não os que ainda não executaram. Executar (calcular o endereço e ter o dado) acontece cedo, fora de ordem e de forma especulativa; escrever na cache só acontece depois do commit, em ordem. O store mora no store buffer entre esses dois eventos. Como nenhum store ali dentro gravou na cache ainda, o load precisa consultar o store buffer: lendo só a cache, pegaria o valor velho.

Com a emissão fora de ordem (decisão 17), a entrada é reservada no dispatch, como no Intel P6. Por isso existe o estado *reservada*, que a versão em ordem do livro (5.3.3) não tem: lá o store só entra no store buffer depois de executar.

| # | Estado | Como entra | O que a entrada tem | O load enxerga? | Num flush |
|---|---|---|---|---|---|
| 1 | **Livre** | | nada | não | |
| 2 | **Reservada** | o [[Dispatch]] aloca a entrada no `tail`, em ordem de programa | só o lugar, sem endereço nem dado | não dá para comparar: o load especula que não há conflito, e o load buffer confere depois | liberada se o store for mais novo que o flush |
| 3 | **Finished** (especulativa) | o store executa: a AGU escreve endereço e dado (etapa 1 do item 3 de [Emissão fora de ordem](#o-que-isso-exige-do-projeto)) | endereço, dado e tamanho | sim: compara e pode fazer forwarding | liberada se o store for mais novo que o flush |
| 4 | **Completed** | o ROB faz commit do store (`st_commit`) | o mesmo, agora estado arquitetural | sim | **fica**: o store já é oficial |
| 5 | **Retired** (volta a livre) | a entrada do `head` escreve na cache quando a porta está livre; o `head` avança | | | |

Na fila, em ordem de programa:

```
head                                                       tail
 [ completed ][ completed ][ finished ][ reservada ][ finished ][ livre ]
   ↑ sai para a cache       (fora de ordem: uma pode executar antes da outra)
```

- As entradas *completed* ficam sempre no começo, perto do `head`, porque o commit é em ordem. A fronteira entre *completed* e o resto pode ser um ponteiro.
- Depois vêm *finished* e *reservada* misturadas, porque a execução é fora de ordem. Essa diferença precisa de um bit por entrada (endereço e dado prontos).
- Endereço, dado e tamanho ficam guardados na forma que a busca e a escrita na memória usam: o número da palavra de 64 bits (`dw`), a máscara dos bytes gravados (`mask`) e o dado já deslocado para esses bytes (`lane`). A AGU calcula os três uma vez, ao preencher a entrada, e assim o buffer tem um deslocador e um decodificador de máscara na porta de escrita, não um por entrada.

**Ponteiros:**

- `head` aponta para a entrada mais antiga ainda na fila: o próximo store a escrever na cache. Avança a cada store *retired*.
- `tail` aponta para a primeira entrada livre, uma posição depois do store mais novo: onde o próximo store será alocado. Avança a cada alocação no dispatch.
- As entradas válidas vão de `head` até `tail - 1`, dando a volta.
- Com `head == tail` a fila pode estar vazia ou cheia. Os índices ganham um bit de volta, que troca a cada volta completa: vazia quando o bit é igual, cheia quando é diferente. Fila cheia para o dispatch.
- A cor de um load é o `tail - 1` no momento em que ele passa pelo dispatch.

#### Load buffer

Os loads têm uma fila equivalente, o **load buffer**. O *finished load buffer* do livro (fig. 5.36) é essa mesma estrutura, vista na fase em que o load já executou; o P6 chama tudo de LB. Cada load reserva a sua entrada no [[Dispatch]], em ordem de programa (decisão 17).

| # | Estado | Como entra | Para que serve |
|---|---|---|---|
| 1 | **Livre** | | |
| 2 | **Reservada** | o [[Dispatch]] aloca a entrada no `tail`, em ordem; o load guarda o índice dela e a cor | o load ainda não executou |
| 3 | **Esperando** | o load executou mas não pôde terminar: store mais antigo com o mesmo endereço e sem dado (etapa 2), cobertura parcial de bytes, ou cache miss | o load é emitido de novo quando o bloqueio some, como no LB do P6 |
| 4 | **Finished** | o load leu o dado, da cache ou por forwarding, e devolveu `lsu_resp` | guarda o endereço e o tamanho lidos, para a checagem de violação |
| 5 | volta a **Livre** | o ROB faz commit do load (`ld_commit`), em ordem; o `head` avança | |

**O que cada entrada guarda.** O load buffer não guarda o dado lido, que vai direto para o PRF. Guarda o necessário para conferir depois se esse dado estava certo.

| Campo | Para que serve |
|---|---|
| `state` | livre, reservada, esperando ou finished |
| `addr` | endereço lido, preenchido quando o load executa |
| `size` (ou máscara de bytes) | bytes lidos, para checar sobreposição e não só igualdade de endereço |
| `color` | índice do último store alocado antes do load: delimita a busca no store buffer |
| `age` | posição em ordem de programa, para o flush |
| `dst_tag`, `op` | só para loads esperando: tag de destino, tamanho e sinal, para tentar de novo e devolver o `lsu_resp` certo |
| motivo da espera | só para loads esperando: qual store ou qual miss o load aguarda, para saber quando acordar |

**Trabalhos do load buffer:**

1. **Detectar violação de ordem de memória** (o principal). Quando um store executa (o endereço entra no store buffer), endereço e tamanho do store são comparados com as entradas *finished* mais novas que ele; havendo sobreposição, o **load buffer** envia ao ROB o sinal de violação com a idade do store, a entrada do store no ROB é marcada, e no commit dele o ROB faz flush e o Fetch recomeça em `pc_store + 4` (item 5 de [Emissão fora de ordem](#o-que-isso-exige-do-projeto)).
2. **Manter a ordem de programa dos loads.** Aloca no dispatch, pelo `tail`, e libera em ordem no `ld_commit`, pelo `head`. Cheio, para o dispatch: o tamanho do load buffer limita quantos loads ficam em voo.
3. **Segurar loads que não puderam terminar (decisão 17, como no LB do P6)**: cobertura parcial de bytes (`SB` seguido de `LD`), store mais antigo com o mesmo endereço e dado ainda não pronto (só na etapa 2) ou cache miss (só quando houver cache). O load fica na sua entrada, no estado *esperando*, com `dst_tag`, `op` e o motivo da espera, e o load buffer o reemite quando o motivo some. Ele não volta para a `rs_mem`.

   Para acordar os loads, o load buffer tem uma **segunda busca associativa**, em outro momento:

   | | Checagem de violação | Acordar loads esperando |
   |---|---|---|
   | Quando | a AGU executa um store | um store sai do store buffer (*retired*) |
   | Compara | endereço e tamanho do store × dos loads | índice do store que saiu × motivo da espera de cada load |
   | Entradas | *finished* | *esperando* |
   | Resultado | sinal de violação para o ROB | os loads com match são reemitidos e leem a memória de novo |

   **Buscas em paralelo.** Cada busca compara todas as entradas no mesmo ciclo, e as buscas são circuitos separados, disparados por eventos diferentes: a busca de forwarding no store buffer (um load executa no `load_pipe`), a checagem de violação (a AGU executa um store), a de acordar (store sai do store buffer) e o comparador de load e store no mesmo ciclo. Todas podem acontecer no mesmo ciclo. Como há um caminho de load, uma AGU e uma porta de escrita, cada uma acontece no máximo uma vez por ciclo e cada CAM precisa de uma só porta de busca. Dois cuidados:

   - **Load que decide esperar no ciclo em que o store sai.** A busca de acordar daquele ciclo só vê loads que já estavam esperando; o load que entra em *esperando* no mesmo ciclo esperaria por um store que nunca mais sai e ficaria travado. Ao decidir esperar, o load compara o motivo com o store que sai naquele ciclo; se for o mesmo, não espera e já pode ser reemitido.
   - **Load reemitido disputa o caminho do load** (`load_pipe`) com os loads novos que saem da AGU. Um árbitro dá prioridade ao mais antigo, em geral o reemitido, para garantir que ele avance.
4. **Ser limpo no flush**: toda entrada sem commit é liberada.

O que ele não faz: não fornece dado (quem faz forwarding é o store buffer) e não escreve na memória. No P6, o LB também vigia escritas de outros processadores (*snoop*); aqui não é preciso, porque há um só núcleo e não há dispositivos mapeados em memória.

Diferenças em relação ao store buffer:

- Não guarda dado: o valor já foi para o PRF. Guarda só o necessário para detectar violação.
- Não tem fase *completed*: a entrada acaba no commit, porque o load não escreve na memória.
- Num flush, todas as entradas que não fizeram commit são liberadas.

**Checagem de violação.** Só há violação para um load que executou **antes** de o store ter endereço no store buffer: nesse momento a busca do load não tinha com que comparar, e ele leu da cache, ou de um store mais antigo, um valor velho. Um load que executa **depois** encontra o store na busca e faz forwarding. Por isso basta uma checagem, no momento em que o store executa:

- compara o endereço e o tamanho do store com as entradas *finished* do load buffer **mais novas que o store** (pela idade, ou pela cor: loads com cor igual ou posterior ao índice do store). Loads mais antigos que o store podem ainda estar no buffer e não contam;
- entradas *reservadas* não contam: esses loads ainda não leram e vão encontrar o store quando lerem.

A checagem não é feita no commit do store, como no livro, porque o ROB faz commit de até `W` instruções por ciclo: um load com violação no mesmo grupo de commit que o store faria commit no mesmo ciclo, antes do flush, a menos que o resultado da busca voltasse ao ROB no mesmo ciclo (caminho combinacional ROB, load buffer, ROB).

#### Dá prioridade ao load

O store buffer só escreve na cache quando a porta está livre. Os loads têm prioridade, porque costumam estar no início de cadeias de dependência e atrasá-los atrasa as instruções que dependem deles. Os stores raramente estão no caminho crítico.

### Dependências

Um acesso à memória passa por três etapas, uma por estágio (Shen & Lipasti, 5.3.1, fig. 5.30). As duas primeiras são iguais para load e store; a terceira é diferente.

#### AGU para gerar endereços de memória

`endereço = src1 + imm`, em `XLEN` bits, único modo de endereçamento do RV64I (decisão 8). A AGU também detecta acesso desalinhado e gera a exceção (`CAUSE_LOAD_MISALIGNED` ou `CAUSE_STORE_MISALIGNED`). Detalhes em [[Execute]].

- Um load pode ir para a AGU assim que `src1` está pronto.
- Um store precisa de `src1` (endereço) e `src2` (dado). Na etapa 1, a AGU repassa o dado por `agu_store_data`; na etapa 2, o dado deixa de passar pela AGU (STA/STD). Ver [Emissão fora de ordem](#o-que-isso-exige-do-projeto), item 3.

#### Tradução pela TLB (não implementada)

Com memória virtual, o endereço gerado é virtual e a TLB o traduz para físico. Uma falta na TLB obriga a ler a tabela de páginas; se a página não estiver mapeada, ocorre *page fault*.

Este núcleo não tem memória virtual: o endereço da AGU já é o endereço físico, e essa etapa não existe.

#### Acesso à memória

- **Load**: lê a cache e termina com o dado.
- **Store**: não acessa a memória nessa etapa; vai para o store buffer e só escreve depois do commit.

##### Cache e hierarquia

A cache de dados L1 é pequena e rápida, de 1 ciclo quando acerta. Uma falta busca a linha inteira no nível seguinte (L2 e depois DRAM), que é maior e mais lento. A expectativa é que a maior parte dos acessos acerte na L1.

Atenção à nomenclatura: Hennessy & Patterson chamam de *upper level* o nível perto do processador; Smith & Sohi (*The Microarchitecture of Superscalar Processors*) chamam esse mesmo nível de *lower level*. Nesta wiki, use "L1" ou "nível mais próximo do núcleo".

**Neste núcleo, por enquanto, não há cache** (decisão 17): a memória de dados é uma memória simples, **síncrona** (o dado sai pelo menos um ciclo depois do endereço), como se todo acesso fosse um hit. Requisitos para trocar por uma cache depois sem reescrever o Memory:

- **Uma porta de leitura e uma de escrita (1R1W).** Load e store só disputam o mesmo doubleword no mesmo ciclo; nesse caso a escrita espera um ciclo (ver [Memória de dados síncrona](#memória-de-dados-síncrona)).
- **Palavra de 64 bits com *byte enable* na escrita.** Uma máscara de 8 bits (`wr.strb`), calculada de `addr[2:0]` e do tamanho, diz quais bytes mudam (`SB`, `SH`, `SW`, `SD`). A leitura devolve a palavra inteira; a extensão de sinal ou de zero escolhe os bytes. Little-endian (decisão 8).
- **Interface com handshake** (`rd_valid`/`rd_ready` e `rd_resp_valid`), sem o Memory contar ciclos fixos. Uma cache entra depois no mesmo lugar, com hit em 1 ciclo e miss em N.
- **Conteúdo inicial** carregado com `$readmemh`, só na simulação: na síntese para ASIC o `initial` é ignorado.

Sem cache, não existem hit e miss, missed load queue nem L2, e um load nunca espera por miss.

---

## Otimizações da unidade de memória

Executar todos os loads e stores em ordem garante a correção, mas serializa trechos independentes (o exemplo DAXPY, Shen & Lipasti 5.3.2). Como os stores escrevem a memória em ordem de programa, as dependências WAR e WAW entre acessos já ficam respeitadas e **só a RAW (store seguido de load no mesmo endereço) precisa de tratamento**. As técnicas abaixo deixam o load sair antes sem violar a RAW.

A organização de referência é a do livro (fig. 5.33): uma RS compartilhada por loads e stores que emite em ordem, uma unidade de store, uma unidade de load e o store buffer. Com emissão em ordem, todo store mais antigo que o load já está no store buffer quando o load executa. Este núcleo emite fora de ordem, o que exige o mecanismo da seção [Emissão fora de ordem](#emissão-fora-de-ordem).

### Load bypassing

O load passa à frente de stores mais antigos que ainda não escreveram na memória, desde que nenhum deles tenha o mesmo endereço.

- Cada entrada do store buffer guarda o endereço do store.
- No estágio de acesso, enquanto lê a cache, o load faz uma busca associativa nas partes *finished* e *completed*.
- Sem match: o load termina com o dado da cache.
- Com match: o dado da cache é descartado e o load volta para a RS para ser emitido de novo.
- Pode-se comparar só parte dos bits do endereço. Isso gera falsos matches (o load espera sem precisar), mas continua correto.

Ganho citado pelo livro: 11% a 19% (Johnson, 1991).

### Load forwarding

Estende o bypassing: no match, em vez de esperar, o load recebe o dado direto da entrada do store buffer, sem acessar a cache.

Custos adicionais:

1. A comparação tem que usar o endereço inteiro. Aqui um falso match produziria um valor errado.
2. Vários stores podem ter o mesmo endereço do load. Um codificador de prioridade escolhe o mais novo entre os mais antigos que o load.
3. O store buffer precisa de mais uma porta de leitura, para o forwarding não disputar com a escrita na cache.
4. **Tamanhos diferentes (decisão 17).** O store pode ter tamanho diferente do load (`SB` seguido de `LD`, por exemplo). O forwarding só acontece quando o store mais novo com match **cobre todos os bytes do load**. Em qualquer outra sobreposição (cobertura parcial, ou vários stores cobrindo pedaços), o load **espera o store sair do store buffer** e lê a memória:
   - `match` = os bytes do load e do store se sobrepõem;
   - `pode_forward` = os bytes do load estão contidos nos bytes do store mais novo com match;
   - `match && !pode_forward` = o load espera.

   Base na literatura: o forwarding exige detecção exata, senão gera "semantic incorrectness" (Shen & Lipasti, 5.3.3); o MOB do P6 checa endereço e tamanho para decidir se o load continua ou bloqueia, e o load bloqueado "will wait until the conflicting store has left the store buffer" (7.6); sem forwarding, o load fica retido "until all matching store-buffer entries are committed to the data cache" (Johnson, *Super-Scalar Processor Design*, 6.3). Forwarding por byte, montando o valor com pedaços de vários stores e da memória, é possível, mas custa comparação e mux por byte; não será feito.

Ganho citado pelo livro: mais 1% a 4% sobre o bypassing.

**Exemplo:**

```mermaid
flowchart TD
    A["I1: SD x5, 0(x10)"] --> B["AGU: endereço = x10 + 0"]
    B --> C["store buffer (finished): endereço, dado de x5"]

    D["I2: LD x6, 0(x10)"] --> E["AGU: endereço = x10 + 0"]
    E --> F{"Busca associativa: algum store mais antigo com o mesmo endereço?"}
    C --> F
    F -->|"sim (I1)"| G["forwarding: x6 recebe o dado de I1"]
    F -->|não| H["x6 recebe o dado da cache"]

    I["I3: LD x7, 8(x10)"] --> J["AGU: endereço = x10 + 8"]
    J --> K{"Busca associativa"}
    C --> K
    K -->|"não (bypassing)"| L["x7 recebe o dado da cache, antes de I1 escrever na memória"]

    M["ROB faz commit de I1"] --> N["st_commit: I1 passa para completed"]
    N --> O["I1 escreve na cache quando a porta está livre"]
```

### Emissão fora de ordem

**Decisão: o núcleo emite loads e stores fora de ordem.** A emissão em ordem da organização de referência fica só como ponto de partida da explicação.

Com a RS emitindo em ordem, um store parado (esperando o dado, por exemplo) segura loads que não dependem dele. Emitir loads e stores fora de ordem resolve isso, mas cria outro problema: quando o load executa, alguns stores mais antigos podem ainda estar na RS ou na AGU, sem endereço calculado, e a busca no store buffer não os enxerga.

A solução do livro (fig. 5.36) é especular:

- O load executa supondo que não há conflito com esses stores e fica num **finished load buffer** até o commit. Neste núcleo é o próprio [load buffer](#load-buffer), no estado *finished*.
- No commit de cada store, o endereço dele é comparado com os loads do finished load buffer. Neste núcleo a comparação é feita quando o store executa (item 5 abaixo).
- Se houver match, o load leu um valor velho: ele e todas as instruções mais novas são descartados e executados de novo.
- Para reduzir esses descartes, usa-se predição de dependência de memória (Moshovos, 1998; *store sets*, Chrysos e Emer, 1998).

#### O que isso exige do projeto

1. **Alocação no dispatch, em ordem de programa.** Com emissão fora de ordem, os stores chegam ao Memory fora de ordem, mas o store buffer precisa continuar em ordem de programa. Por isso cada store reserva a sua entrada no store buffer, e cada load a sua entrada no load buffer, já no [[Dispatch]], e carrega o índice dela (no P6, o *MOB ID*). Store buffer ou load buffer cheio para o dispatch (back-pressure).
2. **Cor do store (*store coloring*, P6).** Cada load guarda o índice do último store alocado antes dele. Na busca associativa, o load compara só com os stores da cabeça do store buffer até essa cor, que são os mais antigos que ele, e ignora os mais novos.
3. **Dado do store: em duas etapas.**
   - **Etapa 1 (implementar primeiro): dado junto com o endereço.** O store é uma uop e ocupa uma entrada na `rs_mem`, que só o emite com `src1` e `src2` prontos. A AGU calcula o endereço e repassa o `src2` (o dado) por uma porta própria, `agu_store_data`, sem mudar o `fu_resp_t`. O store buffer recebe endereço e dado numa escrita só, e o ROB recebe uma resposta só, como hoje. Custo: 64 flip-flops a mais no registrador de saída da AGU.
   - **Medir:** contar nos testes quantas violações (item 5) acontecem.
   - **Etapa 2 (se as violações pesarem): STA/STD, como no Intel P6, separado no Dispatch.** O Decode continua gerando uma uop por store; o [[Dispatch]] cria duas entradas de RS. O endereço (*store address*, STA) sai pela AGU quando `src1` fica pronto; o dado (*store data*, STD) sai da RS direto para a entrada reservada do store buffer quando `src2` fica pronto. A entrada do store buffer ganha os bits `addr_ready` e `data_ready`, e a entrada do ROB ganha `addr_done` e `data_done`: o commit só acontece com as duas metades prontas. O ganho é que o endereço fica conhecido mais cedo, e um load que conflita com o store passa a esperar o dado em vez de virar violação. A passagem da etapa 1 para a 2 muda só a RS, o ROB e as escritas do store buffer; o resto do Memory fica igual.
   - Separar o store em duas uops já no Decode (como o P6 faz) foi descartado: com bundle de largura fixa, um bundle com store passaria a ter mais uops que slots, e cada store ocuparia dois slots de rename, dispatch e commit.
4. **Load que encontra um store mais antigo com endereço igual e dado ainda não pronto** não pode fazer forwarding: espera no load buffer até o dado chegar. Só acontece na etapa 2 do item 3; na etapa 1, endereço e dado chegam juntos.
5. **Recuperação de uma violação.** A checagem acontece quando o store executa (ver [Load buffer](#load-buffer)), e é o **load buffer** que gera o sinal de violação para o ROB, numa porta própria, junto com a idade do store; o ROB marca a entrada desse store com um bit de violação, do mesmo jeito que uma exceção é marcada. O load com violação é mais novo que o store e o commit é em ordem, então ele não fez commit: o ROB vê o bit quando o store chega ao commit e nada depois do store faz commit naquele ciclo. O flush do núcleo é total (descarta tudo que não fez commit), então a recuperação é:
   1. o store faz commit normalmente e vai para a parte *completed* do store buffer, que o flush não toca;
   2. no mesmo ciclo, o ROB descarta tudo o que está atrás do store;
   3. o Fetch recomeça em `pc_do_store + 4`, a instrução seguinte ao store;
   4. o load é buscado de novo e lê o valor certo, do store buffer ou da cache.

   Recomeçar no PC do load estaria errado com flush total: as instruções entre o store e o load também são descartadas e seriam puladas. O ROB não precisa saber qual load falhou, só que algum falhou. O `retire_team` recebe o sinal na porta `viol_valid`/`viol_age` e faz esse flush sem trap. Depois, com flush seletivo por idade (o mesmo que a Branch Unit vai precisar), dá para descartar só o load e os mais novos e recomeçar no PC do load, sem refazer as instruções corretas entre os dois; isso exige guardar o PC do load no load buffer.
6. **Flush.** As entradas mais novas que a instrução do flush saem do load buffer e da parte *finished* do store buffer; a parte *completed* fica.

### Outras

Técnicas da seção 5.3.4, todas opcionais.

#### Mais banda

- Várias unidades de load com cache de várias portas (*multiported*), ou cache dividida em bancos. Dois acessos a bancos diferentes acontecem no mesmo ciclo; ao mesmo banco, um espera o outro (*bank conflict*).
- Só a L1 precisa de várias portas: a maioria dos acessos acerta nela, e a L2 entrega linhas inteiras de uma vez.

#### Cache não bloqueante

Um load que falha na cache vai para uma *missed load queue* e os loads seguintes continuam sendo atendidos. A penalidade da falta fica sobreposta à execução de instruções independentes. O livro cita cerca de 15% a menos de penalidade. É preciso decidir se vale buscar a linha para um load que está no caminho errado de um desvio.

#### Prefetching

Uma tabela indexada pelo PC do load guarda o último endereço e o *stride* (diferença entre os dois últimos endereços). Uma fila de prefetch acessa a cache antes de o load chegar, para a falta acontecer mais cedo. Funciona bem para percorrer vetores e mal para listas ligadas.

---

## Alocação no dispatch: interface

Concretiza o item 1 de [O que isso exige do projeto](#o-que-isso-exige-do-projeto). Duas escolhas fixam a forma da interface:

- **O índice da entrada viaja com a uop** até a AGU, por portas laterais, no mesmo padrão do `resp_is_load` e do `agu_store_data`. O `fu_req_t` e o `fu_resp_t` não mudam, e o Memory não precisa procurar a entrada pela idade.
- **Tudo o que a entrada precisa vem da AGU**: endereço, dado, `op` (tamanho, sinal e direção), índice e cor. Na alocação, o Dispatch só reserva o lugar. Por isso a entrada *reservada* não tem conteúdo (tabelas do [store buffer](#ciclo-de-vida-de-uma-entrada) e do [load buffer](#load-buffer)).

### Memory e Dispatch

| Sinal | Direção | Largura | Significado |
|---|---|---|---|
| `sb_free` | Memory → Dispatch | `$clog2(SB_ENTRIES + 1)` | entradas livres no store buffer |
| `sb_tail` | Memory → Dispatch | `SB_PTR_W` | próxima entrada a alocar, com o bit de volta |
| `lb_free` | Memory → Dispatch | `$clog2(LB_ENTRIES + 1)` | entradas livres no load buffer |
| `lb_tail` | Memory → Dispatch | `LB_PTR_W` | próxima entrada a alocar, com o bit de volta |
| `sb_alloc` | Dispatch → Memory | `W` | slot `s` aloca uma entrada no store buffer neste ciclo |
| `lb_alloc` | Dispatch → Memory | `W` | slot `s` aloca uma entrada no load buffer neste ciclo |

`SB_PTR_W = $clog2(SB_ENTRIES) + 1` e `LB_PTR_W = $clog2(LB_ENTRIES) + 1`: o índice mais o bit de volta. Com `SB_ENTRIES = 12`, o índice conta módulo 12, e o bit de volta troca quando ele passa de 11 para 0.

No Dispatch:

- `n_st` e `n_ld` contam os slots válidos com `op` de store (`AGU_S*`) e de load (`AGU_L*`).
- O bundle só entra com `sb_free >= n_st` e `lb_free >= n_ld`, somados às condições de ROB, RS e tags (tudo ou nada, decisão 15).
- As duas condições também entram no sinal que libera o rename (`ren_rob_ready`/`ren_rs_ready`, ou um terceiro `ren_*_ready`). O rename só aloca tags com esses sinais altos; se o buffer cheio ficasse de fora, o rename alocaria tags para um bundle que não entra, e elas vazariam.
- `sb_alloc[s]` e `lb_alloc[s]` só sobem no ciclo em que o bundle é aceito, como o `rob_alloc`. Um slot morto (`uop.valid = 0`) não aloca.

No Memory, o `tail` avança pelo número de bits altos de `sb_alloc` (e de `lb_alloc`). O Memory não precisa saber qual slot alocou qual entrada: o índice de cada slot é calculado pelo Dispatch com a mesma regra.

### Índice e cor de cada slot

Os slots do bundle alocam em ordem de programa: o slot 0 primeiro. Para um slot `s`:

```
sb_idx[s] = sb_tail + (número de stores nos slots < s)      -- módulo SB_ENTRIES, com o bit de volta
lb_idx[s] = lb_tail + (número de loads nos slots < s)       -- módulo LB_ENTRIES, com o bit de volta
color[s]  = sb_tail + (número de stores nos slots < s) - 1  -- só para loads
```

A cor é o índice do último store alocado antes do load, que pode estar no mesmo bundle. Com nenhum store em voo antes do load, a cor aponta a entrada anterior ao `head` do store buffer, e a busca do load não compara com ninguém.

O Dispatch faz a conta, e não o Memory. Se o Memory calculasse os índices, ele precisaria receber os tipos dos slots e devolver os índices no mesmo ciclo, um caminho combinacional Dispatch → Memory → Dispatch.

### Do dispatch à AGU: o índice viaja com a uop

O `rs_mem_entry_t` (`rtl/dispatch/dispatch_pkg.sv`) ganha dois campos:

| Campo | Largura | Store | Load |
|---|---|---|---|
| `lsq_idx` | `max(SB_PTR_W, LB_PTR_W)` | `sb_idx` | `lb_idx` |
| `color` | `SB_PTR_W` | não usado | `color` |

Um campo só serve aos dois buffers, porque o `op` já diz se a uop é load ou store.

A `rs_mem` entrega `lsq_idx` e `color` junto com a requisição, em portas próprias ao lado do `fu_req_t`, e a AGU os recebe nas entradas `req_lsq_idx` e `req_color`.

### AGU e Memory

A AGU registra os campos laterais junto com a resposta, como já faz com o `resp_is_load`, e os entrega ao Memory no mesmo ciclo do `resp_valid`:

| Saída da AGU | No core | Conteúdo |
|---|---|---|
| `resp` (`fu_resp_t`) | `agu_resp` | endereço em `result`, `dst_tag`, `age`, exceção |
| `resp_is_load` | `agu_is_load` | já existe |
| `resp_store_data` | `agu_store_data` | `src2`, só para store (etapa 1 do item 3) |
| `resp_op` | `agu_op` | `op` da uop: tamanho, sinal e direção |
| `resp_lsq_idx` | `agu_lsq_idx` | índice da entrada no store buffer ou no load buffer |
| `resp_color` | `agu_color` | cor do load |

A AGU é uma só, para loads e stores (decisão 17): `resp_store_data` só vale num store, e `resp_color` só num load.

Ao receber a resposta, o Memory escreve endereço, dado e `op` na entrada `lsq_idx`, que passa de *reservada* a *finished* (store) ou executa o load (load). Uma resposta com exceção não preenche a entrada: ela fica *reservada* até o flush do trap.

### Commit e flush

- `st_commit` (por slot, do `retire_team`) avança a fronteira entre *completed* e o resto do store buffer pelo número de bits altos.
- `ld_commit` avança o `head` do load buffer pelo número de bits altos: a entrada volta a *livre*.
- O flush do núcleo é total: o `tail` do store buffer volta para a fronteira *completed*, e o load buffer esvazia (`tail = head`), porque nenhum load sem commit sobrevive.
- **Ordem dentro do ciclo.** No flush de violação, o store faz commit no mesmo ciclo do flush (item 5 de [O que isso exige do projeto](#o-que-isso-exige-do-projeto)). O Memory aplica o `st_commit` antes de recuar o `tail`; na ordem inversa, o próprio store seria descartado.
- No ciclo do flush, `sb_alloc` e `lb_alloc` ficam em 0, porque o Dispatch não aceita bundle com `flush` alto.

---

## Tipos das ligações (`memory_pkg`)

As ligações entre os blocos do Memory usam structs do `memory_pkg`. Cada struct leva só a carga útil: `valid` e `ready` continuam portas separadas, como no `fu_resp_t`.

| Tipo | Campos | Ligação |
|---|---|---|
| `ld_info_t` | `idx`, `addr`, `op`, `color`, `dst_tag`, `age` | `load_buffer` → `load_pipe` (reemissão) |
| `fw_req_t` | `addr`, `op`, `color` | `load_pipe` → `store_buffer` (busca) |
| `fw_resp_t` | `match`, `full`, `data`, `idx` | `store_buffer` → `load_pipe` (resposta) |
| `ld_ex_t` | `ld` (`ld_info_t`), `fw` (`fw_resp_t`) | `load_pipe` → `load_buffer` (execução do load) |
| `st_chk_t` | `addr`, `op`, `age` | AGU → `load_buffer` (checagem de violação) |
| `dmem_wr_t` | `addr`, `data`, `strb` | `store_buffer` → memória de dados (portas `dmem_wr*` do `core`) |

---

## Store buffer: interface do bloco

Módulo `store_buffer` (`rtl/memory/`), com `SB_ENTRIES = 12` entradas. Cada entrada tem um estado (*livre*, *reservada*, *finished*, *completed*), o endereço, o dado e o `op`. Três ponteiros com bit de volta, contados módulo 12:

- `tail`: próxima entrada a reservar;
- `commit_ptr`: fronteira entre as *completed* e o resto;
- `head`: próxima entrada a gravar na memória.

| Grupo | Sinal | Direção | Comportamento |
|---|---|---|---|
| Dispatch | `sb_alloc[W]` | entrada | as entradas a partir do `tail` passam a *reservada*; o `tail` avança pelo número de bits altos |
| | `sb_free`, `sb_tail` | saída | entradas livres e `tail` do começo do ciclo |
| AGU (store) | `st_valid`, `st_resp`, `st_data`, `st_op`, `st_idx` | entrada | grava endereço (`result`), dado e `op` na entrada `st_idx`, que passa a *finished*. Com exceção, nada é gravado. Sem `ready`: a reserva garante o lugar |
| ROB | `st_commit[W]` | entrada | o `commit_ptr` avança pelo número de bits altos; as entradas passam a *completed*. O `retire_team` faz commit de no máximo um store por ciclo |
| | `lsu_ready` | saída | sempre 1: o commit só move um ponteiro |
| Memória de dados | `wr_valid`, `wr_ready` | saída, entrada | a entrada *completed* do `head` grava quando `wr_ready = 1`, uma por ciclo; o `head` avança e a entrada volta a *livre* |
| | `wr` (`dmem_wr_t`) | saída | `addr`: palavra alinhada em 8 bytes; `data`: dado deslocado para a posição dos bytes; `strb` (8 bits): de `addr[2:0]` e do tamanho |
| Load buffer | `ret_valid`, `ret_idx` | saída | o store `ret_idx` saiu neste ciclo (acorda os loads que esperavam por ele) |
| Busca do load | `fw_req` (`fw_req_t`) | entrada | `addr`, `op` e `color` do load: endereço, tamanho e cor |
| | `fw_resp` (`fw_resp_t`) | saída | combinacional. Considera as entradas *finished* e *completed* do `head` até a cor. `match`: algum store se sobrepõe ao load. `idx`: o mais novo deles. `full`: esse store cobre todos os bytes do load, e `data` é o dado dele na posição dos bytes, como a memória devolveria a palavra |
| `fence` | `sb_empty` | saída | não há store no buffer (decisão 9, em aberto) |
| Controle | `flush` | entrada | as entradas *reservada* e *finished* voltam a *livre* e o `tail` recua para o `commit_ptr`; as *completed* ficam. Um `st_commit` do mesmo ciclo é aplicado antes |

Uma cor que aponta para um store que já saiu do buffer (o `head` passou dela) não seleciona nenhuma entrada: todos os stores mais antigos que o load já estão na memória. Uma entrada *reservada* não entra na busca: o load especula e o load buffer confere depois.

---

## Load buffer: interface do bloco

Módulo `load_buffer` (`rtl/memory/`), com `LB_ENTRIES = 16` entradas. Cada entrada tem um estado (*livre*, *reservada*, *esperando*, *finished*) e, depois que o load executa, o endereço, o `op`, a cor, o `dst_tag`, o `age` e, se estiver esperando, o índice do store que o bloqueia. Dois ponteiros com bit de volta: `tail` (próxima entrada a reservar) e `head` (o load mais antigo, o próximo a fazer commit).

O load buffer não lê a memória nem devolve o dado. Ele recebe o resultado de cada execução de load (já com a resposta da busca no store buffer), decide se o load termina ou espera, guarda o necessário para a checagem de violação e oferece de volta os loads que podem ser reemitidos. Quem lê a memória, escolhe entre o dado da memória e o do forwarding e devolve o `lsu_resp` é o caminho do load (card de memória 6).

| Grupo | Sinal | Direção | Comportamento |
|---|---|---|---|
| Dispatch | `lb_alloc[W]` | entrada | as entradas a partir do `tail` passam a *reservada*; o `tail` avança pelo número de bits altos |
| | `lb_free`, `lb_tail` | saída | entradas livres e `tail` do começo do ciclo |
| Execução do load | `ex_valid`, `ex.ld` (`ld_info_t`) | entrada | um load (sem exceção) executou neste ciclo: da AGU ou reemitido pelo próprio load buffer |
| | `ex.fw` (`fw_resp_t`) | entrada | a resposta da busca no store buffer para esse load. O load buffer não lê `ex.fw.data` |
| | `ex_done` | saída | o load termina neste ciclo: sem store mais antigo que se sobreponha (lê a memória) ou com um que o cobre inteiro (forwarding). A entrada passa a *finished* |
| | | | com cobertura parcial (`ex.fw.match && !ex.fw.full`), `ex_done = 0`: a entrada passa a *esperando*, com `ex.fw.idx` como o store que a bloqueia |
| Store que saiu | `ret_valid`, `ret_idx` | entrada | do store buffer. Toda entrada *esperando* por `ret_idx` fica pronta para reemissão. Um load que decide esperar no mesmo ciclo em que o seu store sai já fica pronto |
| Reemissão | `reissue_valid`, `reissue_ready` | saída, entrada | o load pronto mais antigo (pela ordem de reserva, com a matriz de idade descrita abaixo da tabela) é oferecido; com `reissue_ready = 1` ele volta a *reservada* até executar de novo pela porta de execução |
| | `reissue` (`ld_info_t`) | saída | o que o load precisa para executar de novo |
| Execução do store | `sx_valid`, `sx` (`st_chk_t`) | entrada | a AGU executou um store (sem exceção) neste ciclo: `addr`, `op` e `age` dele |
| Violação | `viol_valid`, `viol_age` | saída | combinacional. Algum load *finished* mais novo que o store (pelo `age`) se sobrepõe a ele, ou o load que termina neste mesmo ciclo pela porta de execução. `viol_age` é a idade do store, para o ROB marcar a entrada dele |
| ROB | `ld_commit[W]` | entrada | o `head` avança pelo número de bits altos; as entradas voltam a *livre* |
| Controle | `flush` | entrada | todas as entradas sem commit voltam a *livre* (`tail` = `head`, depois do `ld_commit` do mesmo ciclo) |

A escolha do load reemitido usa uma matriz de idade, como a de Sassone et al., [*Matrix Scheduler Reloaded*](https://www.eecg.utoronto.ca/~moshovos/ACA07/lecturenotes/2007_SASSONE_ISCA.pdf) (ISCA 2007, seção 3.1 e fig. 7). Para cada par de entradas, um bit diz qual delas foi reservada primeiro. As reservas seguem a ordem de programa, então a entrada reservada primeiro guarda o load mais antigo e a seleção não lê o `age`. Uma entrada reservada fica mais nova que todas as já ocupadas; entre as reservadas no mesmo ciclo, a do slot menor é a mais antiga. Vence a entrada pronta mais antiga que todas as outras prontas, sem comparador de idade, e o `ld_info_t` dela sai por um mux AND-OR. Como `older[i][j] = !older[j][i]`, o bloco guarda só os N·(N-1)/2 bits com `i < j` (`ent_older`), enquanto o artigo guarda a matriz inteira. A matriz de dependência do wakeup, em que o bit `[i][j]` diz que a instrução i espera um resultado da j, é outra estrutura; no load buffer, o wakeup usa o índice do store que bloqueia cada entrada *esperando*.

Uma entrada *esperando* ou *reservada* não entra na checagem de violação: o load ainda não leu nada, e quando ler vai encontrar o store na busca. No `core`, a porta `viol_*` vai ao `retire_team`.

---

## Caminho do load e memória de dados

Card de memória 6. Dois módulos novos em `rtl/memory/`:

- `data_mem`: a memória de dados, 1R1W, síncrona;
- `load_pipe`: o caminho do load. Escolhe o load que executa, consulta o store buffer, lê a memória, monta o dado e devolve o `lsu_resp`.

A ligação dos blocos entre si e no `core` está em [Memory no core](#memory-no-core).

### Memória de dados síncrona

A leitura é registrada: o endereço aceito no ciclo N devolve o dado no ciclo N + L, com L ≥ 1. É a forma da SRAM que a síntese pode usar. No fluxo do LibreLane (ASIC, sky130), o Yosys não gera SRAM: um array em SystemVerilog vira um flip-flop por bit e um mux de leitura (4 KB dariam 32768 flip-flops). A memória de verdade vem de uma macro pronta, e as macros do sky130 (geradas pelo OpenRAM) são síncronas.

| Grupo | Sinal | Direção | Comportamento |
|---|---|---|---|
| Leitura | `rd_valid`, `rd_ready` | entrada, saída | pedido de leitura; aceito quando os dois estão altos |
| | `rd_addr` | entrada | endereço alinhado em 8 bytes |
| | `rd_resp_valid`, `rd_resp_data` | saída | a palavra de 64 bits lida, L ciclos depois do aceite. Sem `ready`: quem pediu precisa guardar a resposta |
| Escrita | `wr_valid`, `wr_ready` | entrada, saída | as mesmas portas do `store_buffer` |
| | `wr` (`dmem_wr_t`) | entrada | `addr` alinhado, `data` na posição dos bytes, `strb` de 8 bits |

Contrato:

1. As respostas de leitura saem na ordem em que os pedidos foram aceitos.
2. Uma escrita aceita no ciclo N é vista por toda leitura aceita no ciclo N + 1 ou depois.
3. **Leitura e escrita no mesmo doubleword, no mesmo ciclo: a escrita espera** (`wr_ready = 0`) e a leitura passa, que é a prioridade ao load de [Dá prioridade ao load](#dá-prioridade-ao-load). A macro devolve um valor indefinido quando as duas portas usam o mesmo endereço no mesmo ciclo (o modelo do OpenRAM avisa o conflito). Ler o valor antigo é correto: se o store muda algum byte que o load lê, a busca no store buffer já tratou o caso (forwarding ou espera), e o load nem pede a leitura.
4. O flush não chega à memória: uma leitura aceita sempre responde, e quem pediu descarta a resposta.

Duas implementações com as mesmas portas:

| Arquivo | Uso | Latência e `rd_ready` | Conteúdo inicial |
|---|---|---|---|
| `data_mem.sv` | simulação | parâmetro `LAT` ≥ 1; nos testes, `rd_ready` pode cair ao acaso | `$readmemh` |
| `data_mem_sram.sv` | síntese (LibreLane) | L = 1; `rd_ready` sempre 1 | nenhum |

O `data_mem_sram` usa duas macros `sky130_sram_2kbyte_1rw1r_32x512_8` lado a lado, a primeira com os bytes 0 a 3 da palavra e a segunda com os bytes 4 a 7. Total: 512 doublewords (4 KB), endereço `addr[11:3]`. Cada macro tem uma porta de leitura e escrita e uma só de leitura:

- porta 0 (RW) só escreve: `web0 = 0`, `csb0 = !(wr_valid && wr_ready)`, `wmask0` = metade de `wr.strb`;
- porta 1 (R) é a leitura do load: `csb1 = !(rd_valid && rd_ready)`.

Os arquivos da macro (GDS, LEF, `.lib`, modelo Verilog) estão no PDK, em `sky130A/libs.ref/sky130_sram_macros/`. A configuração do LibreLane (`MACROS`, posição das instâncias, `PDN_MACRO_CONNECTIONS`) entra com a síntese do Memory, não neste card.

O `data_mem` de simulação usa só os bits de endereço que cabem na profundidade (parâmetro `DEPTH`, 512 por padrão, igual à macro).

### Caminho do load: `load_pipe`

Dois estágios.

**E1: escolha e decisão** (combinacional, no ciclo em que o load chega). O load em E1 é um `ld_info_t e1` com `e1_valid`: o `reissue` inteiro, ou o load da AGU montado no mesmo formato (`agu_ld`, com `addr`, `dst_tag` e `age` do `agu_resp`). O resto de E1 lê só `e1`.

1. **Fonte.** Um load reemitido pelo load buffer (`reissue`) ou um load novo da AGU. Com os dois, entra o mais antigo pelo `age`; o outro recebe `ready = 0` e tenta de novo no ciclo seguinte. Um load da AGU com exceção não entra no caminho: recebe `ready = 1` e é ignorado, porque a exceção vai ao ROB pela porta 2 do `completion`.
2. **Busca no store buffer** com o endereço, o `op` e a cor do load (`fw_req`, tirado de `e1`).
3. **Decisão**, pela resposta da busca:

   | Busca | Caminho | O load é aceito quando |
   |---|---|---|
   | `fw_resp.match = 0` | pede a leitura (`rd_valid`) | `rd_ready = 1` e E2 livre |
   | `fw_resp.full = 1` | não lê a memória; E2 recebe `fw_resp.data` | E2 livre |
   | `fw_resp.match && !fw_resp.full` | não lê nem ocupa E2; o load buffer põe a entrada em *esperando* | sempre |

4. **No ciclo do aceite**, e só nele: `ex_valid` vai ao load buffer com a resposta da busca, e o `ready` da fonte sobe. Assim a busca e o pedido de leitura usam o mesmo estado do store buffer. Enquanto o load não é aceito, a AGU o segura (back-pressure) e a busca se repete a cada ciclo.

`rd_valid` depende só do load em E1 e da busca, nunca de `rd_ready`.

**E2: espera e resposta.** Um registrador `e2_t e2`, struct local do `load_pipe`:

| Campo | Conteúdo |
|---|---|
| `valid` | há um load em E2 |
| `have` | o dado já está em `data` (forwarding, ou resposta da memória guardada) |
| `data` | palavra de 64 bits com os bytes na posição |
| `op` | operação do load (`AGU_LB` ... `AGU_LD`) |
| `off` | `addr[2:0]`, o byte do load dentro da palavra |
| `dst_tag`, `age` | vão para o `lsu_resp` |

No aceite, E2 recebe a struct inteira de uma vez: `have = fw_resp.full`, `data = fw_resp.data` e o resto de `e1`. O reset e o flush zeram só `valid` e `have`.

- O dado chega por `rd_resp_valid` (memória) ou já está lá (forwarding). Uma resposta da memória que chega com `lsu_resp_ready = 0` fica guardada no registrador.
- A montagem desloca a palavra por `8 * addr[2:0]`, corta pelo tamanho e estende o sinal (`LB`, `LH`, `LW`) ou completa com zeros (`LBU`, `LHU`, `LWU`); `LD` usa a palavra inteira. O `fw_resp.data` já vem na posição dos bytes, como a memória devolveria, e passa pela mesma montagem. A função (`load_extract`) fica no `memory_pkg`.
- `lsu_resp_valid` sobe com o dado pronto. `lsu_resp` leva o dado em `result`, o `dst_tag`, o `age`, `wr_en = 1` e `exception = 0`.
- E2 libera quando `lsu_resp_valid && lsu_resp_ready`; E1 pode ocupá-lo no mesmo ciclo.

**Uma leitura por vez.** E2 fica ocupado até responder. Com L = 1 e `lsu_resp_ready = 1`, sai um load por ciclo, porque E1 aceita no ciclo em que E2 libera. Com L maior, os loads esperam em E1. Várias leituras em voo são o caso da cache não bloqueante, fora deste card.

**Flush.**

- E1 não aceita nada (`ex_valid = 0`) e E2 esvazia; `lsu_resp_valid` fica em 0 no ciclo do flush.
- Uma leitura aceita antes do flush ainda vai responder (contrato 4). Um bit `drop` marca isso: a próxima `rd_resp_valid` é descartada, e E1 não pede leitura enquanto `drop = 1`. Como as respostas vêm em ordem e só há uma leitura em voo, a resposta descartada é sempre a do load cancelado.

| Grupo | Sinal | Direção | Comportamento |
|---|---|---|---|
| AGU (load) | `agu_valid`, `agu_ready` | entrada, saída | resposta da AGU com um load. No `core`, o `resp_ready` da AGU é o `ready` do `completion` (porta 2, exceção) E, num load, este `agu_ready` |
| | `agu_resp`, `agu_op`, `agu_lsq_idx`, `agu_color` | entrada | endereço em `result`, `dst_tag`, `age`, exceção; tamanho e sinal; entrada no load buffer; cor |
| Reemissão | `reissue_valid`, `reissue_ready`, `reissue` (`ld_info_t`) | entrada, saída | as portas de reemissão do load buffer |
| Store buffer | `fw_req` (`fw_req_t`) | saída | o load em E1 |
| | `fw_resp` (`fw_resp_t`) | entrada | resposta da busca, no mesmo ciclo |
| Load buffer | `ex_valid`, `ex` (`ld_ex_t`) | saída | o load aceito neste ciclo e a resposta da busca para ele. O `ex_done` do load buffer segue a mesma regra da tabela de decisão e não volta para o `load_pipe` |
| Memória | `rd_valid`, `rd_ready`, `rd_addr` | saída, entrada, saída | pedido de leitura |
| | `rd_resp_valid`, `rd_resp_data` | entrada | resposta da leitura |
| Completion | `lsu_resp_valid`, `lsu_resp_ready`, `lsu_resp` | saída, entrada, saída | porta 3 do ROB e write-back do load |
| Controle | `flush` | entrada | descarta E1, E2 e a leitura em voo |

### Por que o load não perde um store

A leitura é aceita num ciclo e o dado chega depois. No meio, stores podem sair do store buffer e escrever na memória. Para cada store que escreve no doubleword do load:

- **Mais antigo que o load, ainda no store buffer no ciclo do aceite, com bytes em comum.** A busca o encontra: forwarding (cobre tudo) ou espera (cobre parte). O load nem pede a leitura.
- **Mais antigo, já fora do store buffer antes do aceite.** Escreveu num ciclo anterior, e a leitura vê a escrita (contrato 2).
- **Mais antigo, saindo no ciclo do aceite.** Com bytes em comum, a busca ainda o vê nesse ciclo; se o load decide esperar por ele, o load buffer já o deixa pronto para reemissão (`ex_wake_now`). Sem bytes em comum e no mesmo doubleword, a escrita espera um ciclo (contrato 3), e os bytes do load são iguais antes e depois dela.
- **Mais antigo, ainda sem endereço.** A busca não o vê, e o load especula. Quando o store executar, o load buffer detecta a violação.
- **Mais novo que o load.** Só escreve depois do próprio commit, que vem depois do commit do load, que vem depois da resposta.

### Testes

`tb/unit/data_mem_tb.sv` e `tb/unit/load_pipe_tb.sv`, a partir do card 6:

- todos os tamanhos e sinais (`LB`, `LBU`, `LH`, `LHU`, `LW`, `LWU`, `LD`), em cada posição do doubleword;
- byte enable em cada posição na escrita;
- load e store no mesmo ciclo, no mesmo doubleword e em doublewords diferentes (contrato 3);
- os três casos da decisão: sem match, forwarding, cobertura parcial;
- reemissão e load novo no mesmo ciclo: entra o mais antigo;
- `lsu_resp_ready = 0` com a resposta da memória chegando;
- flush com leitura em voo e com load em E2;
- o mesmo teste com `LAT = 1` e com uma latência maior, com `rd_ready` caindo ao acaso, e o mesmo resultado nos dois.

---

## Memory no core

O `core` (`rtl/core/core.sv`) instancia o `store_buffer`, o `load_buffer` e o `load_pipe`. A memória de dados fica fora, como a de instruções: o `core` expõe as portas do `data_mem` com o prefixo `dmem_` (leitura do `load_pipe`, escrita do `store_buffer`). Na simulação, o testbench liga ali um `data_mem`; na síntese, entra o `data_mem_sram`.

| Origem | Destino | Sinais |
|---|---|---|
| Dispatch | `store_buffer`, `load_buffer` | `sb_alloc`, `lb_alloc`; de volta, `sb_free`, `sb_tail`, `lb_free`, `lb_tail` |
| AGU, store | `store_buffer` | `st_valid` = resposta da AGU aceita, não é load e não há flush; `st_resp`, `st_data`, `st_op`, `st_idx` |
| AGU, store sem exceção | `load_buffer` | `sx_valid`, `sx` (`st_chk_t`, montado do `agu_resp` e do `agu_op`; checagem de violação) |
| AGU, load | `load_pipe` | `agu_valid` = resposta da AGU com load; `agu_resp`, `agu_op`, `agu_lsq_idx`, `agu_color` |
| `load_pipe` | AGU | `resp_ready` da AGU = `!agu_is_load` ou `agu_ready` do `load_pipe` (o `completion` está sempre pronto) |
| `load_pipe` | `store_buffer` | busca `fw_req`; resposta `fw_resp` |
| `load_pipe` | `load_buffer` | `ex_valid`, `ex`: o load aceito no ciclo e a resposta da busca |
| `load_buffer` | `load_pipe` | `reissue_valid`, `reissue`; de volta, `reissue_ready` |
| `store_buffer` | `load_buffer` | `ret_valid`, `ret_idx` |
| `load_pipe` | `completion` | `lsu_resp_valid`, `lsu_resp` (porta 3 do ROB, barramento de write-back 2) |
| ROB | `store_buffer`, `load_buffer` | `st_commit`, `ld_commit`, `flush`; de volta, `lsu_ready` do `store_buffer` |
| `load_buffer` | `retire_team` | `viol_valid`, `viol_age` (copiados em `mem_viol_valid`, `mem_viol_age`, só para observação) |

O `ex_done` do `load_buffer` e o `sb_empty` do `store_buffer` ficam desligados: o `load_pipe` toma a mesma decisão pela busca, e o `fence` segue em aberto (decisão 9).

**Load para `x0`.** O `load_pipe` responde sempre com `wr_en = 1` e conta com `dst_tag = 0` num load para `x0`. Para isso o `PRFRename` dá a tag 0 a todo slot que não aloca tag (sem destino ou `rd = x0`). Antes ele entregava a próxima tag livre, que depois ia para outro registrador, e o valor do load caía nela.

**Violação.** O ROB marca o store e, no commit dele, faz flush e recomeça em `pc_do_store + 4`. Os testbenches contam as violações em vez de tratá-las como falha. O `core_tb` força uma e confere o valor relido, e o `store_then_load` do `core_isa_tb` passa.

### Teste de integração

`tb/integration/core_tb.sv`, com `DEEP2` = 0 e 1 e latência de leitura `MEM_LAT` = 1, 5 e 50 (o `data_mem` não tem latência 0). O programa tem loads de todos os tamanhos e sinais, load para `x0`, load com endereço vindo de outro load, store seguido de load no mesmo endereço (forwarding e cobertura parcial com reemissão), 15 loads esperando um `SB` (load buffer cheio), 14 stores (store buffer cheio) e um `LD` desalinhado com loads em voo atrás dele (flush). Para o store executar antes do load do mesmo endereço, a base do load vem de contas sobre o dado do store. O testbench confere o fluxo de commit e a memória de dados final contra um modelo de referência, e exige que forwarding, reemissão, os dois buffers cheios e uma leitura em voo no flush tenham acontecido. Os buffers cheios e a leitura no flush só são exigidos com `MEM_LAT >= 20`: com memória rápida, os loads terminam antes de encher o buffer.

---

## Caminho de dados

![Caminho de dados — pipeline de acesso à memória](https://github.com/SoaresDavidson/superscalar-riscv/blob/main/docs/desenho_caminho_dados/memory_datapath/memory.drawio.svg)

Linhas tracejadas: não implementado (TLB) ou opcional (missed load queue). Fonte editável: `docs/desenho_caminho_dados/memory_datapath/memory.drawio`.

---

## Unidades e tamanhos

### Uma AGU para loads e stores (decisão 17)

O núcleo tem uma AGU só, para loads e stores, por recomendação do professor Ivan. Antes eram duas, uma para cada tipo, como no P6.

- A `rs_mem` emite um acesso por ciclo: **loads primeiro** e, entre dois loads (ou entre dois stores), o mais antigo pelo `age`. Loads costumam abrir cadeias de dependência; um store parado não atrasa ninguém, porque só escreve na memória depois do commit.
- A AGU usa duas portas de leitura do PRF (`src1` e `src2`; num load, `src2` é `x0`), e `READ_N` fica em 6.
- A AGU responde ao ROB pela porta 2 da `completion` por todo store e por um load com exceção de desalinhamento; o `resp_is_load` diz qual é o caso. Não há disputa pela porta.
- Vazão: um acesso à memória por ciclo. Com largura 3, a média de instruções de memória por ciclo costuma ficar perto de 1, mas rajadas de loads e stores passam a esperar na `rs_mem`.

**Load e store executando no mesmo ciclo.** Com uma AGU, um store e um load novo nunca saem dela no mesmo ciclo, mas um load **reemitido** pelo load buffer pode executar no `load_pipe` no ciclo em que a AGU executa um store. Nesse caso nenhuma das duas buscas vê a outra: o store ainda não está *finished* no store buffer quando o load procura, e o load ainda não está *finished* no load buffer quando o store faz a checagem de violação. A checagem do store também compara com o load que executa no mesmo ciclo (o `ex_viol` do `load_buffer`); havendo sobreposição e o load sendo mais novo, conta como violação.

### Tamanho dos buffers (decisão 17)

Valores do Intel P6 (Shen & Lipasti, 7.6), como parâmetros dos módulos:

| Estrutura | Entradas | Parâmetro sugerido |
|---|---|---|
| Store buffer | 12 | `SB_ENTRIES = 12` |
| Load buffer | 16 | `LB_ENTRIES = 16` |

Buffer cheio para o dispatch. Como 12 não é potência de 2, os índices com bit de volta precisam de contagem módulo 12, e não do estouro natural do contador.
