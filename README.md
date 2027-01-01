# Lista 3 - Calculadora de Operações Comerciais

Projeto escrito em **linguagem C**.

## O que o programa faz
Calculadora com menu de operações básicas entre dois números (soma, subtração,
multiplicação e divisão) e um item extra: cálculo de **desconto percentual**,
comum em aplicações comerciais.

## Menu principal
1. Adição (Soma)
2. Subtração
3. Multiplicação
4. Divisão
5. Calcular desconto percentual (desafio extra)
0. Sair

## Funções do programa
`somar`, `subtrair`, `multiplicar`, `dividir`, `calcular_desconto` - todas retornam `float`.

## Como compilar e rodar
```bash
gcc -o calc_comercial lista3_calculadora_operacoes_comerciais.c -lm
./calc_comercial
```
