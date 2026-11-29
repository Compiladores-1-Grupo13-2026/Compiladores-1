# MiniPy — Equipe 13

O **MiniPy** é um interpretador educacional que implementa um subconjunto da linguagem Python. Ele foi desenvolvido em C, com Flex e Bison, como projeto da disciplina **FGA0003 — Compiladores 1**, da Universidade de Brasília (UnB).

O objetivo do projeto é demonstrar, de forma integrada, as principais etapas de um interpretador: análise léxica e sintática, construção da árvore sintática (AST), análise semântica, otimização e execução do programa.

## Funcionalidades

O MiniPy oferece:

- Operações aritméticas, valores numéricos, textos, booleanos e `None`.
- Condicionais (`if`, `elif` e `else`) e operadores lógicos.
- Laços `while` e `for`, com `break` e `continue`.
- Listas, incluindo concatenação, repetição, indexação e alteração de elementos.
- Textos com concatenação, repetição e indexação para leitura.
- Funções definidas pelo usuário, parâmetros, retornos e recursão.
- Funções embutidas `print`, `range` e `len`.
- Dobramento de constantes e modos para inspecionar a AST e os tipos inferidos.

O MiniPy não tem como objetivo reproduzir toda a linguagem Python. Entre suas limitações estão a ausência de fatiamento e de métodos de listas como `append`. A indexação e a iteração de textos operam por bytes, sem decodificação de caracteres UTF-8.

## Como compilar e executar

### Requisitos

Em Linux, são necessários GCC, GNU Make, Flex, Bison e as bibliotecas de desenvolvimento `libfl` e `libm`.

Em Debian ou Ubuntu, instale as dependências e compile o projeto:

```sh
sudo apt update
sudo apt install build-essential flex bison libfl-dev
make
```

### Executar um programa

Com o executável `parser` compilado, informe o arquivo MiniPy pela entrada padrão:

```sh
./parser < caminho/do/programa.mpy ou caminho/do/programa.txt
```

Também é possível usar o alvo auxiliar do Makefile:

```sh
make run ARQ=caminho/do/programa.mpy ou caminho/do/programa.txt
```

Para consultar os comandos disponíveis, use `--ast` para visualizar a árvore sintática, `--ast-otimizada` para visualizar a árvore após a otimização e `--ast-tipos` para visualizar os tipos inferidos. O executável `tokens`, gerado com `make tokens`, permite inspecionar os tokens reconhecidos pelo scanner.

No Windows, consulte as instruções específicas para MSYS2 na [documentação de compilação](docs/src.md).

## Documentação

A documentação técnica apresenta com mais detalhes a linguagem, sua arquitetura, a AST, o interpretador, a otimização e os testes.

**[Acessar a documentação do MiniPy](https://compiladores-1-grupo13-2026.github.io/Compiladores-1/)**


## Membros

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/navicg">
        <img src="https://github.com/navicg.png" width="100" alt="Ana Victória"/><br />
        <sub><b>Ana Victória</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/Gabriel-Sayd">
        <img src="https://github.com/Gabriel-Sayd.png" width="100" alt="Gabriel Sayd"/><br />
        <sub><b>Gabriel Sayd</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/Jauzimm">
        <img src="https://github.com/Jauzimm.png" width="100" alt="João Vitor"/><br />
        <sub><b>João Vitor</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/KarolineLuz">
        <img src="https://github.com/KarolineLuz.png" width="100" alt="Karoline Luz"/><br />
        <sub><b>Karoline Luz</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/LeonardoRodriguesMarrtinns99">
        <img src="https://github.com/LeonardoRodriguesMarrtinns99.png" width="100" alt="Leonardo"/><br />
        <sub><b>Leonardo</b></sub>
      </a>
    </td>
  </tr>
</table>
