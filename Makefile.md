# Make — tutorial da ferramenta

O `make` automatiza comandos repetitivos de compilação. Você descreve **o que** cada arquivo precisa para ser gerado e **como** gerá-lo, num arquivo chamado `Makefile`. Depois, `make` executa só o necessário: se nada mudou, ele não refaz nada.

Este tutorial é sobre o GNU Make, independente de projeto. Para os comandos do Makefile deste repositório, veja o README na raiz.

## 1. A regra

Um Makefile é uma lista de regras:

```make
alvo: dependências
	receita
```

- **alvo**: normalmente o arquivo que a regra produz.
- **dependências**: os arquivos (ou outros alvos) de que o alvo precisa.
- **receita**: comandos do shell que produzem o alvo.

> **A receita começa com TAB, não com espaços.** Com espaços, o `make` responde `missing separator`. Configure o editor para não trocar TAB por espaços em Makefiles.

Exemplo com Icarus Verilog:

```make
sim.vvp: somador.v tb_somador.v
	iverilog -o sim.vvp somador.v tb_somador.v
```

- `make sim.vvp` compila.
- Rodando de novo sem mudar nada: `make: 'sim.vvp' is up to date.`
- Editando `somador.v`: o `make` compila outra vez.

## 2. Como o make decide o que refazer

O `make` compara datas de modificação. O alvo é refeito quando:

1. o arquivo do alvo não existe, ou
2. alguma dependência é mais nova que o alvo.

Antes, ele aplica a mesma verificação a cada dependência que também é alvo de outra regra. As regras formam um grafo, e o `make` percorre esse grafo:

```make
sim.vcd: sim.vvp
	vvp sim.vvp

sim.vvp: somador.v tb_somador.v
	iverilog -o sim.vvp somador.v tb_somador.v
```

`make sim.vcd` compila (se preciso) e depois simula. Se você esquecer de listar uma dependência, o `make` não sabe que ela importa e não refaz o alvo quando ela muda.

## 3. Alvo padrão e alvos falsos (`.PHONY`)

- `make` sem argumentos executa o **primeiro** alvo do arquivo. Por convenção ele se chama `all`.
- Alguns alvos não são arquivos, e sim ações: `clean`, `test`, `run`. Declare-os como `.PHONY`:

```make
.PHONY: all run clean

all: sim.vvp

run: sim.vvp
	vvp sim.vvp

clean:
	rm -f sim.vvp sim.vcd
```

Sem `.PHONY`, se existir um arquivo chamado `clean` na pasta, `make clean` diz que o alvo já está atualizado e não apaga nada.

## 4. Variáveis

```make
SRC := somador.v tb_somador.v
IVERILOG := iverilog -g2012 -Wall

sim.vvp: $(SRC)
	$(IVERILOG) -o sim.vvp $(SRC)
```

| Forma | Quando o valor é calculado |
|---|---|
| `X := valor` | Uma vez, quando a linha é lida (a mais previsível; prefira esta) |
| `X = valor` | Toda vez que `$(X)` é usado |
| `X ?= valor` | Só se `X` ainda não tiver valor |
| `X += valor` | Acrescenta ao valor atual |

Variáveis podem vir da linha de comando e têm prioridade sobre o arquivo:

```sh
make IVERILOG="iverilog -g2005"
```

Com `?=` no Makefile, esse é o jeito de ter um padrão que o usuário pode trocar.

## 5. Variáveis automáticas

Dentro da receita, o `make` define:

| Variável | Valor |
|---|---|
| `$@` | o alvo da regra |
| `$<` | a primeira dependência |
| `$^` | todas as dependências, sem repetição |
| `$*` | a parte que casou com `%` numa regra de padrão |

A regra do início fica sem nomes repetidos:

```make
sim.vvp: somador.v tb_somador.v
	iverilog -o $@ $^
```

## 6. Regras de padrão

`%` casa com qualquer texto e vale o mesmo dos dois lados:

```make
%.vvp: tb_%.v %.v
	iverilog -o $@ $^
```

`make somador.vvp` usa `tb_somador.v` e `somador.v`, e `make ula.vvp` usa `tb_ula.v` e `ula.v`. Uma regra serve para todos os módulos.

## 7. Funções úteis

| Função | Exemplo | Resultado |
|---|---|---|
| `$(wildcard padrão)` | `$(wildcard src/*.v)` | arquivos que existem e casam com o padrão |
| `$(patsubst de,para,lista)` | `$(patsubst %.v,%.vvp,a.v b.v)` | `a.vvp b.vvp` |
| `$(notdir lista)` | `$(notdir src/a.v)` | `a.v` |
| `$(basename lista)` | `$(basename a.v)` | `a` |
| `$(shell comando)` | `$(shell find src -name '*.v')` | a saída do comando |

Juntando tudo, um Makefile que compila um simulador para cada testbench `tb_*.v` da pasta:

```make
TBS  := $(wildcard tb_*.v)
SIMS := $(patsubst tb_%.v,%.vvp,$(TBS))

.PHONY: all clean
all: $(SIMS)

%.vvp: tb_%.v %.v
	iverilog -o $@ $^

clean:
	rm -f $(SIMS)
```

## 8. Detalhes das receitas

- **Cada linha roda em um shell separado.** `cd pasta` numa linha não vale para a seguinte. Para encadear, use `&&` na mesma linha ou quebre com `\`:

  ```make
  run:
  	cd build && vvp sim.vvp
  ```

- **`$$`** produz um `$` para o shell. `$x` é variável do make, `$$x` é variável do shell:

  ```make
  list:
  	for f in *.v; do echo $$f; done
  ```

- **`@`** no começo da linha esconde o comando e mostra só a saída.
- **`-`** no começo da linha ignora erro daquele comando (ex.: `-rm arquivo`).
- Se um comando falha, o `make` para e termina com código de saída diferente de zero. Scripts e CI usam isso para detectar falhas.

## 9. Dependência de ordem

O que vem depois de `|` precisa existir, mas não força a refazer o alvo quando muda:

```make
build/sim.vvp: somador.v | build
	iverilog -o $@ $<

build:
	mkdir -p build
```

Sem o `|`, a data da pasta `build` mudaria a cada arquivo criado nela e o alvo seria refeito sem necessidade.

## 10. Opções da linha de comando

| Comando | Efeito |
|---|---|
| `make -n alvo` | Mostra os comandos sem executar (ótimo para entender um Makefile) |
| `make -B alvo` | Refaz tudo, ignorando as datas |
| `make -j4` | Executa até 4 receitas em paralelo |
| `make -k` | Continua após erros, para ver todas as falhas de uma vez |
| `make -C pasta` | Roda o Makefile de outra pasta |
| `make -p` | Mostra todas as regras e variáveis, inclusive as embutidas |

## Erros comuns

Com o sistema em português, o `make` traduz as mensagens (ex.: `'x' is up to date` aparece como `Nada a ser feito para 'x'`). Para ver o texto em inglês, que é o que se encontra em buscas, use `LC_ALL=C make`.

| Mensagem | Causa |
|---|---|
| `missing separator` | Receita indentada com espaços em vez de TAB |
| `No rule to make target 'x', needed by 'y'` | Dependência `x` não existe e nenhuma regra a produz |
| `No rule to make target 'x'. Stop.` | Alvo digitado errado ou inexistente |
| `'x' is up to date` | Nada mudou; use `make -B` para forçar |
| Alvo não é refeito após editar um arquivo | O arquivo não está listado nas dependências |
| `cd` não tem efeito | Cada linha da receita roda em um shell novo |

Referência completa: [manual do GNU Make](https://www.gnu.org/software/make/manual/make.html).

Veja também: [13 - Simulação com Icarus Verilog](Verilog-13-Simulacao-com-Icarus-Verilog).
