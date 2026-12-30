# 🧮 Calculadora de Média em C

Programa simples de terminal que lê três números e calcula a média aritmética entre eles.

## 📋 Funcionalidades

- Lê três números, inteiros ou decimais
- Calcula a média aritmética
- Mostra o resultado no terminal

## 🧠 Como funciona

1. Declara as variáveis `x`, `y`, `z` e `media` do tipo `float`.
2. Pede cada número com `printf` e lê com `scanf`.
3. Calcula a média:

```c
media = (x + y + z) / 3;
```

4. Exibe o resultado com `printf`.

## 🚀 Como executar

Você precisa de um compilador C, como o GCC ou o Clang. Salve o código como `media.c` e rode:

```bash
gcc media.c -o media
./media
```

No Windows, execute com `media.exe`.

## 💻 Exemplo de uso

```text
digite o primeiro numero:7
digite o segundo numero:8
digite o terceiro numero:10
o valor calculado foi: 8.333333
```

Use ponto para decimais, como `7.5`.

## 📚 Conceitos praticados

- Variáveis do tipo `float`
- Entrada e saída com `scanf` e `printf`
- Operadores aritméticos e precedência com parênteses

## 🔧 Melhorias futuras

- [ ] Validar a entrada (verificar o retorno do `scanf`)
- [ ] Mostrar o resultado com duas casas decimais (`%.2f`)
- [ ] Permitir calcular a média de uma quantidade qualquer de números

## 👤 Autor

**Walter Lavorat**: [@JoniLavorat](https://github.com/JoniLavorat)
