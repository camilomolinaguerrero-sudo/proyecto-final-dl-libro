# Evaluación ampliada

Capítulo 8 del cuadro 7. Los conjuntos se eligieron antes de correr cualquier modelo en ellos; su fuente, licencia, versión, hash, selección y partición están en `preregistro/conjuntos_adicionales.md`.

| Conjunto | Corridas | Semillas | Mejor modelo (MAE medio) | MAE del original |
| --- | --- | --- | --- | --- |
| M4 semanal | 160 | 10 | PatchTST (0,0142) | 0,0148 (puesto 4 de 16) |
| ILINet por estado | 160 | 10 | TFT (0,0727) | 0,0750 (puesto 3 de 16) |
| Dominick | *excluido* (sección 9 del preregistro) | | | |

Fuente: `resultados/conjuntos_adicionales/<conjunto>/metricas_por_corrida.csv` (rivales, en T4) y `resultados/conjuntos_adicionales_original/<conjunto>/` (el original, con las mismas tres tasas y semillas 1 a 10; en ILINet corrió en MPS y en M4 en T4).

La condición 4 de R3 se decide dentro de cada conjunto, con contrastes por semillas y Holm (`consistencia_por_conjunto`). La prueba entre conjuntos (Friedman con Iman–Davenport y la prueba bayesiana de rangos con signo) se informa, pero con tres conjuntos tiene potencia muy limitada.

## Condición 4 y comparación entre conjuntos

Con Dominick fuera, la condición 4 exige que el original tenga el menor MAE medio en los dos conjuntos adicionales y que no sea significativamente peor que ningún rival en ninguno (t pareada por semillas, con Holm dentro de cada conjunto). Código: `src/analisis_conjuntos_e3.py`, que usa `consistencia_por_conjunto` y `entre_conjuntos` de `estadistica/ejecutar_e3.py`.

| Conjunto | Puesto del original | Mejor modelo | Rivales significativamente mejores |
| --- | --- | --- | --- |
| M4 semanal | 4 de 16 | PatchTST | PatchTST (+0,00062, p de Holm 0,0068) |
| ILINet por estado | 3 de 16 | TFT | ninguno |

**Condición 4: no se cumple.** Entre SIPSA, M4 e ILINet (MAE de cada modelo dividido por el de la mediana del entrenamiento), Friedman con Iman–Davenport da F = 3,31, p = 0,0025. Con tres conjuntos, ningún Wilcoxon por pares puede bajar de p = 0,25, así que esa prueba no separa modelos. Fuente: `resultados/conjuntos_adicionales/analisis_e3/`.
