# Verilog — trilha de estudo

Trilha baseada no projeto [RV32I-pipeline](https://github.com/SoaresDavidson/RV32I-pipeline) (processador RISC-V pipelined em Verilog + Icarus), o núcleo escalar que este projeto estende. Cada nota é uma leitura de 2–3 minutos, na ordem abaixo.

## Fundamentos
1. [01 - Módulos e portas](Verilog-01-Modulos-e-portas)
2. [02 - wire vs reg](Verilog-02-wire-vs-reg)
3. [03 - Vetores, literais e bits](Verilog-03-Vetores-literais-e-bits)

## Descrevendo hardware
4. [04 - Lógica combinacional](Verilog-04-Logica-combinacional)
5. [05 - Lógica sequencial e reset](Verilog-05-Logica-sequencial-e-reset)
6. [06 - Blocking vs Non-blocking](Verilog-06-Blocking-vs-Non-blocking)
7. [07 - case, if e latches acidentais](Verilog-07-case-if-e-latches-acidentais)

## Operadores e dados
8. [08 - Operadores](Verilog-08-Operadores)
9. [09 - Concatenação e extensão de sinal](Verilog-09-Concatenacao-e-extensao-de-sinal)
10. [10 - Memórias e arrays](Verilog-10-Memorias-e-arrays)

## Montando o sistema
11. [11 - Instanciação de módulos](Verilog-11-Instanciacao-de-modulos)
12. [12 - Testbench](Verilog-12-Testbench)
13. [13 - Simulação com Icarus Verilog](Verilog-13-Simulacao-com-Icarus-Verilog)

## Fechamento
14. [14 - Erros comuns](Verilog-14-Erros-comuns)
15. [15 - SystemVerilog e diferenças para Verilog](Verilog-15-SystemVerilog-e-diferencas-para-Verilog)

> Regra de ouro: em Verilog você **descreve hardware**, não escreve um programa. Tudo que você declara vira fio, registrador ou porta lógica.

## Repositório de referência

Todos os exemplos citados nas notas (`RV32i.v`, `IF_ID.v`, `ULA.v`, `BTB.v`, `main_memory.v`, os testbenches e o Makefile) vêm do repositório original: **[SoaresDavidson/RV32I-pipeline](https://github.com/SoaresDavidson/RV32I-pipeline)**.
