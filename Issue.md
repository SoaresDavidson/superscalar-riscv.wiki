# Issue (Emissão)

Guarda as micro-operações despachadas até que seus operandos fiquem prontos e uma unidade funcional esteja livre, e então as envia para o [[Execute]] — possivelmente fora da ordem do programa.

> **Decisão em aberto:** o conteúdo desta página descreve a emissão **fora de ordem**, que ainda não foi decidida. Em um superescalar em ordem não há issue queue nem wakeup-select: as instruções são emitidas em pares, na ordem do programa, e o par inteiro espera se algum operando não estiver pronto (scoreboard simples). Ver [[Pipeline-Control]].

## Objetivo

Extrair paralelismo em nível de instrução: assim que uma micro-operação fica pronta, ela executa, independente de instruções mais antigas ainda bloqueadas.

## Estruturas

- **Issue Queue / Reservation Stations**: entradas com `{op, fu_type, ps1, ps1_ready, ps2, ps2_ready, imm, pd, rob_idx}`.
- **Wakeup logic**: quando o [[Execute]] transmite uma tag de destino (`pd`), toda entrada esperando aquela tag marca o operando como pronto.
- **Select logic**: entre as entradas prontas, escolhe quais emitir neste ciclo respeitando o número de unidades funcionais de cada tipo.

## Ciclo wakeup-select

O laço `wakeup -> select -> execute -> broadcast` é o caminho crítico clássico de um núcleo fora de ordem. Para que operações dependentes executem em ciclos consecutivos (back-to-back), o broadcast da tag precisa acontecer antes do resultado existir — é especulação sobre a latência da unidade funcional.

## Decisões de projeto

- **Fila unificada x distribuída**: começar com fila **unificada** (uma estrutura, todas as unidades). Mais simples de validar; particionar por tipo de unidade só se a seleção virar caminho crítico.
- **Política de seleção**: `oldest-first` (menor `rob_idx` pronto). Evita inanição e costuma render melhor que seleção por posição.
- **Leitura de operandos após o select**: valores são lidos do PRF depois da emissão, não guardados na entrada da fila. Reduz drasticamente a área da fila.

## Especulação de load

Uma operação dependente de um load é acordada assumindo acerto na cache. Se o load falhar (miss ou conflito de endereço), as dependentes já emitidas precisam ser **repetidas** (replay). Isso exige manter a entrada na fila até a confirmação do load. Ver [[Memory]].

## Casos de borda

- **Fila cheia**: sinaliza stall para [[Rename-Dispatch]].
- **Flush**: entradas com `rob_idx` posterior ao branch mal previsto são invalidadas em massa. Ver [[Pipeline-Control]].
- **Stores**: entram na fila de issue para calcular o endereço, mas a escrita só ocorre na retirada.

## Em aberto

- Profundidade da fila de issue (ponto de partida: 16 entradas).
- Quantidade e mix de unidades funcionais — decidido junto com [[Execute]].
