Inicialmente para implementar el diseño del diagrama ladder en OpenPLC se inicializaron las variables como se muestra en la siguiente imágen:

![image](https://github.com/Dap20040812/Workshop-4-Guevara-Prado/assets/78441763/e84f2ad3-fa03-43a9-a4e5-7e06dcca2275)

Luego se puso las bobinas y contactos asignando sus respectivas variables como se habia planteado inicialmente en el digrama.

![image](https://github.com/Dap20040812/Workshop-4-Guevara-Prado/assets/78441763/8849d79c-dda4-4b66-863f-4bd09de5bf88)

Se corrió la simulación para verificar que todo estuviera funcionando como debería.

![image](https://github.com/Dap20040812/Workshop-4-Guevara-Prado/assets/78441763/a795c5d3-a3dd-4180-89cf-2ba2866139fc)
![image](https://github.com/Dap20040812/Workshop-4-Guevara-Prado/assets/78441763/b4a3a464-eed7-4c3a-ba46-f6f59028daac)
![image](https://github.com/Dap20040812/Workshop-4-Guevara-Prado/assets/78441763/95bde0da-ed0f-4dd8-9a5c-f72c5a16f6be)
![image](https://github.com/Dap20040812/Workshop-4-Guevara-Prado/assets/78441763/7abe720a-f409-44db-b1ab-3caa89713424)

Cuando se estuvó seguro de que todo funcionara correctamente se prosiguió a asignar los pines de salida y de entrada del arduino, tal como se ve en la siguiente imágen:

![image](https://github.com/Dap20040812/Workshop-4-Guevara-Prado/assets/78441763/ede72ea3-eaf7-44ec-9d51-f9d5097fd4dc)

Además la siguiente tabla muestra el mapeo de los pines con su respectiva nomenclatura.

| Varible | Ubicación | Tipo | Pin |
|-----------|-----------|-----------|-----------|
| A | %IX0.0  | Entrada  | 2 |
| B | %IX0.1  | Entrada  | 3 |
| C | %IX0.2  | Entrada  | 4 |
| H<sub>1</sub> | %QX0.0  | Salida | 7 |
| H<sub>2</sub>  | %QX0.1  | Salida  | 8 |
| H<sub>3</sub>  | %QX0.2  | Salida  | 12 |
| H<sub>4</sub>  | %QX0.3  | Salida  | 13 |
| H<sub>5</sub>  | %QX0.4  | Salida  | 6 |

