Inicialmente para el diseño lógico del sistema, lo que se hizo fue plantear cuantas salidas y entradas tenía el sistema. En cuanto a las entradas tuvimos que hay tres las cuales son los 3 sensores, entradas las cuales denominamos como A, B y C. Siendo A el sensor más abajo, B siendo el sensor del medio y C el sensor de arriba del tanque. Por el lado de las salidas definimos que hay 5, las cuales denominamos H1, H2, H3, H4 y H5. H1 siendo el led que indica cuando el tanque esta lleno correctamente, H2 el led que indica que el tanque esta muy poco lleno, H3 indica que el tanque esta demasiado lleno, H4 indica que el tanque esta lleno correctamente, y finalmente H5 que indica que hay un error en el sistema.

Una vez sabiendo cuantas entradsa y salidas tenemos, se procedio a hacer una tabla de verdad, indicando que salidas se iban a activar con todas las combinaciones diferentes de entradas. La dabla de verdad quedo de siguiente manera.

| A | B | C | H<sub>1</sub> | H<sub>2</sub> | H<sub>3</sub> | H<sub>4</sub> | H<sub>5</sub> |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1 |
| 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 |

Ahora bien, teniendo la tabla de verdad se pudó obtener las ecuaciones del mapa de karnaugh. Gracias a la página referenciada en la bibliografia (1), obtivimos las ecuaciones las cuales son las siguientes.

`H_1 = AB`
`H_2 = AC' + AB`
`H_3 = ABC`
`H_4 = A'B'C'`
`H_5 = B'C + A'B`
