## DECLARE AS NUMBER LETTER PUT IN IF THEN ELSE FOREACH DO FOR FROM TO RESIZE READ PRINT ,. [ ] + - * / % ( ) < > <= >= = <>

### **Separadores**

Separadores são caracteres que indicam o fim de uma possível sequência de caracteres que formam um único elemento. Além dos tradicionais espaço em branco, tab e quebra de linha, existem vários outros possíveis separadores.

São considerados separadores os seguintes caracteres que ocorrem na linguagem: ,. [ ] + - * / % ( ) = < > ' “

Além disso, todo caractere que não faz parte de nenhuma palavra ou símbolo reservado também é considerado um separador.

OBS: O caracter '<' não é um separador quando seguido de '>' ou '='. O caracter '>' não é um separador quando seguido de '='. Nestes casos, ambos os caracteres ('<>', '<=' ou '>=') formam um único token que é um separador.

OBS2: Aspa simples e aspas duplas são um tipo especial de separadores. Elas apenas separam o que vem antes ou depois de uma constante do tipo caractere [(ver item 2.3)](https://github.com/mmsdivino/c-compilers/wiki/Constantes-e-Identificadores#constante-do-tipo-caractere) ou do tipo string [(ver item 2.4)](https://github.com/mmsdivino/c-compilers/wiki/Constantes-e-Identificadores#constante-do-tipo-string), mas não são separadas da constante em si.