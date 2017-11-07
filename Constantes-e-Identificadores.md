## **Identificador:**

1 letra [a-zA-Z] seguida por 0 ou mais letras ou números [0-9].

Ex:
```
a
abCD
x
a0B1c
```

## **Constante numérica:**

1 ou mais números [0-9] até um limite de 10 digitos.

Ex:
```
0123
1234567890
```

## **Constante do tipo caractere:**

1 caractere imprimível entre aspas simples. São exceções o tab, a quebra de linha, a contra-barra, a aspa simples e as aspas duplas, que são respectivamente representados por '\t', '\n', '\\', '\'' e '\”'. Não podem existir caracteres com os códigos 9 ou 10 entre aspas simples (os mesmos são representados por \t e \n, respectivamente). Se um destes caracteres for encontrado (ou o final de arquivo for alcançado) antes da aspa de fechamento, deve-se considerar que este caracter é o fechamento.

Ex:
```
'a'
'A'
'-'
'\\'
'\n'
'\''
```

## **Constante do tipo string:**

Sequência de até 256 caracteres imprimíveis entre aspas duplas. As mesmas exceções apresentadas no item 2.3 são válidas aqui, e contam como um único caractere. Novamente, não podem existir caracteres com os códigos 9 ou 10 entre aspas duplas. Se um destes caracteres for encontrado (ou o final de arquivo for alcançado) antes das aspas de fechamento, deve-se considerar que este caracter é o fechamento.

Ex:
```
“abc\n”
“A saida esperada eh:\t”
“\\o/”
```