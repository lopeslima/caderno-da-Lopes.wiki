# Caderno Python
Este é um exemplo de código em Python

## 1 - Olá Mundo

`print("olá mundo")`

Nenhum sistema operacional Windows ou interpretador Python deve ser instalado para que possa ser utilizado, nos sistemas operacionais derivados de Linux na sua maioria já vem com o interpretador Python instalado por padrão, no macOS também. Para saber se o interpretador Python está instalado e qual sua versão utilize o comando a seguir:

`python --version `

Caso não tenha o interpretador Python instalado, faça a instalação, é um pré-requisito para poder construir programas e scripts em Python.

Para entrar no prompt de comando do windows devo digitar cmd na barra de pesquisa do windows:

`cmd`

Para entrar no prompt do python digite python:

`python`

Para sair do prompt do python digite:

`exit()`

Identação no python(TAB) significa um bloco de código, em outras linguagens de programação use-se {} em python a indentação
`(TAB)`

## 2 - Exercicios de programação

1 - Faça um programa que receba a como entrada dois números inteiros e faça a multiplicação entre esses dois números

Resposta: https://github.com/lopeslima/cadpython/blob/main/multiplicador.py

2-  Faça um programa que pergunte ao usuário sua idade, o programa responde se ele é de maior ou menor de idade

https://github.com/lopeslima/cadpython/blob/main/idade.py

## 3 - Jogo RENPY

Questões:

3.1 - O que é RENPY?

R: Renpy é uma Engine(biblioteca) para criação de games do tipo visual novel, utiliza a linguagem python

3.2 - Como Fazemos para instalar e criar um novo jogo no RENPY?

R: acessamos o site oficial do renpy, realizamos o download, em seguida, descompactamos a pasta zip do jogo, e instalamos, , descompactada e mandamos a pasta game para um pasta vazia em seguida, entramos na pasta renpy.exe e passamos pelas configurações iniciais, clicamos em criar novo projeto e seguimos os passos que é pedido um dos passos é selecionar uma pasta ( no caso a que criamos e jogamos a pasta game dentro), abrimos a pasta criada no vs code estúdio, lá é possível fazer as mudanças e os acréscimos no game.

3.3 - Qual o comando para criar um novo personagem?

R:` define i = Character('nome')`

` define s = Character('nome')`

3.4 - Como exibir a fala do personagem?

R: é preciso anunciar qual personagem vai falar usando comando:

`show` 
 nome do personagem
em seguida digitar o "Character " que define o personagem e na mesma linha escrever dentro de aspas a fala

## 4 - Menu interativo RENPY
4.1 - Como Criar um menu interativo na Engine RENPY?

R: A menu declaração permite apresentar uma escolha ao jogador:

s "Sure, but what's a "visual novel?""

menu:

`"It's a videogame.":`
    `jump game`

`"It's an interactive book.":`
    `jump book`

label game:

`m "It's a kind of videogame you can play on your computer or a console."`

`jump marry`

label book:

`m "It's like an interactive book that you can read on a computer or a console."`

`jump marry`

label marry:

`"And so, we become a visual novel creating` duo."

## 5 - Exercícios Python
5.1 - Faça um programa que pergunte o nome do usuário e responda o usuário com: Seja bem vindo[nome do usuário].

R: `nome=input("Qual seu nome?")` `print("Seja bem vindo",nome)`

5.2 - Faça um Programa que peça a temperatura em graus Fahrenheit, transforme e mostre a temperatura em graus Celsius.

C = 5 * ((F-32) / 9).

`f=input("Qual a temperatura em graus Fahrenheit? ")`

`x=float(f)`

`print(x)`

`c = 5 * ((x-32) / 9)`

`print(c)`

5.3 - Faça um programa que peça para o usuario digitar uma letra e verifique se a letra é vogal ou consoante

R: C:/Users/JULIALOPESDASILVA/AppData/Local/Microsoft/WindowsApps/python3.11.exe