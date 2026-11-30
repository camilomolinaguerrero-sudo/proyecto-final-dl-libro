# Protocolo y validación estadística

Capítulo 7 del cuadro 7. El estándar está en [Estándar](estandar.md) y el protocolo completo en [Protocolo](protocolo.md).

**Etiqueta del protocolo:** `protocolo-e3` existe.

## 7.1 Potencia

Con las 10 semillas de los rivales (`resultados/semillas_e3/diez_semillas_por_corrida.csv`), el mayor σd entre pares es 0,00192 (N-HiTS frente a TFT) y la mediana 0,00097. Con α/m = 0,00333 (m = 15) y δ = 0,0032:

| Caso | σd | Semillas para 0,90 | Potencia con 10 | Potencia con 12 | Conjunta con 12 | MDE con 12 |
| --- | --- | --- | --- | --- | --- | --- |
| Peor caso | 0,00192 | 11 | 0,85 | 0,95 | 0,48 | 0,0029 |
| Mediana | 0,00097 | 6 | 1,00 | 1,00 | 1,00 | 0,0015 |

Fuente: `experiments/potencia_e3.json`. En el peor caso, 10 semillas dan 0,85 por contraste, por debajo del 0,90 del estándar. Por eso el protocolo pide 12. La potencia conjunta de los 15 contrastes es baja aun con 12, y se informa así: un resultado no concluyente no es equivalencia, y para eso están TOST y ROPE con ±δ.

## 7.2 Contrastes confirmatorios (tabla A.4)

| Contraste | Prueba | Diferencia e IC 95 % | Tamaño de efecto | p | p Holm | Decisión frente a δ |
| --- | --- | --- | --- | --- | --- | --- |
| Original frente a PatchTST | t pareada (semillas) | -0,00098 (-0,00135 a -0,00062) | Cliff -0,56; dz -0,87 | 0,022 | 0,066 | equivalente |
| Original frente a PatchTST | Diebold–Mariano HLN | -0,00098 (-0,00135 a -0,00062) | Cliff -0,56; dz -0,87 | 1,5e-6 | 6,0e-6 | equivalente |
| Original frente a PatchTST | Bootstrap por bloques | -0,00098 (-0,00135 a -0,00062) | Cliff -0,56; dz -0,87 | 0,0002 | 0,003 | equivalente |
| Original frente a TFT | t pareada (semillas) | +0,00019 (-0,00025 a +0,00069) | Cliff +0,30; dz +0,14 | 0,666 | 0,666 | equivalente |
| Original frente a TFT | Diebold–Mariano HLN | +0,00019 (-0,00025 a +0,00069) | Cliff +0,30; dz +0,14 | 0,355 | 0,355 | equivalente |
| Original frente a TFT | Bootstrap por bloques | +0,00019 (-0,00025 a +0,00069) | Cliff +0,30; dz +0,14 | 0,414 | 0,414 | equivalente |
| Original frente a iTransformer | t pareada (semillas) | -0,00251 (-0,00302 a -0,00200) | Cliff -1,00; dz -2,82 | 9,3e-6 | 0,00011 | equivalente |
| Original frente a iTransformer | Diebold–Mariano HLN | -0,00251 (-0,00302 a -0,00200) | Cliff -1,00; dz -2,82 | 2,9e-11 | 2,3e-10 | equivalente |
| Original frente a iTransformer | Bootstrap por bloques | -0,00251 (-0,00302 a -0,00200) | Cliff -1,00; dz -2,82 | 0,0002 | 0,003 | equivalente |
| Original frente a DLinear | t pareada (semillas) | -0,00187 (-0,00224 a -0,00150) | Cliff -1,00; dz -4,16 | 3,5e-7 | 5,0e-6 | equivalente |
| Original frente a DLinear | Diebold–Mariano HLN | -0,00187 (-0,00224 a -0,00150) | Cliff -1,00; dz -4,16 | 1,3e-15 | 1,5e-14 | equivalente |
| Original frente a DLinear | Bootstrap por bloques | -0,00187 (-0,00224 a -0,00150) | Cliff -1,00; dz -4,16 | 0,0002 | 0,003 | equivalente |
| Original frente a N-BEATS | t pareada (semillas) | -0,00208 (-0,00252 a -0,00166) | Cliff -1,00; dz -2,98 | 5,8e-6 | 7,5e-5 | equivalente |
| Original frente a N-BEATS | Diebold–Mariano HLN | -0,00208 (-0,00252 a -0,00166) | Cliff -1,00; dz -2,98 | 1,3e-15 | 1,5e-14 | equivalente |
| Original frente a N-BEATS | Bootstrap por bloques | -0,00208 (-0,00252 a -0,00166) | Cliff -1,00; dz -2,98 | 0,0002 | 0,003 | equivalente |
| Original frente a N-HiTS | t pareada (semillas) | -0,00237 (-0,00279 a -0,00196) | Cliff -1,00; dz -1,88 | 0,00021 | 0,0019 | equivalente |
| Original frente a N-HiTS | Diebold–Mariano HLN | -0,00237 (-0,00279 a -0,00196) | Cliff -1,00; dz -1,88 | 4,8e-16 | 6,2e-15 | equivalente |
| Original frente a N-HiTS | Bootstrap por bloques | -0,00237 (-0,00279 a -0,00196) | Cliff -1,00; dz -1,88 | 0,0002 | 0,003 | equivalente |
| Original frente a Transformer | t pareada (semillas) | -0,00044 (-0,00081 a -0,00008) | Cliff -0,42; dz -0,47 | 0,171 | 0,342 | equivalente |
| Original frente a Transformer | Diebold–Mariano HLN | -0,00044 (-0,00081 a -0,00008) | Cliff -0,42; dz -0,47 | 0,022 | 0,043 | equivalente |
| Original frente a Transformer | Bootstrap por bloques | -0,00044 (-0,00081 a -0,00008) | Cliff -0,42; dz -0,47 | 0,019 | 0,038 | equivalente |
| Original frente a TCN | t pareada (semillas) | -0,00232 (-0,00279 a -0,00184) | Cliff -1,00; dz -2,82 | 9,3e-6 | 0,00011 | equivalente |
| Original frente a TCN | Diebold–Mariano HLN | -0,00232 (-0,00279 a -0,00184) | Cliff -1,00; dz -2,82 | 3,1e-16 | 4,3e-15 | equivalente |
| Original frente a TCN | Bootstrap por bloques | -0,00232 (-0,00279 a -0,00184) | Cliff -1,00; dz -2,82 | 0,0002 | 0,003 | equivalente |
| Original frente a GRU | t pareada (semillas) | -0,00145 (-0,00175 a -0,00113) | Cliff -0,94; dz -1,61 | 0,00065 | 0,0045 | equivalente |
| Original frente a GRU | Diebold–Mariano HLN | -0,00145 (-0,00175 a -0,00113) | Cliff -0,94; dz -1,61 | 8,9e-13 | 8,0e-12 | equivalente |
| Original frente a GRU | Bootstrap por bloques | -0,00145 (-0,00175 a -0,00113) | Cliff -0,94; dz -1,61 | 0,0002 | 0,003 | equivalente |
| Original frente a RNN simple | t pareada (semillas) | -0,00127 (-0,00161 a -0,00094) | Cliff -0,90; dz -1,60 | 0,00069 | 0,0045 | equivalente |
| Original frente a RNN simple | Diebold–Mariano HLN | -0,00127 (-0,00161 a -0,00094) | Cliff -0,90; dz -1,60 | 7,7e-11 | 5,4e-10 | equivalente |
| Original frente a RNN simple | Bootstrap por bloques | -0,00127 (-0,00161 a -0,00094) | Cliff -0,90; dz -1,60 | 0,0002 | 0,003 | equivalente |
| Original frente a MLP (E1) | t pareada (semillas) | -0,00087 (-0,00119 a -0,00056) | Cliff -0,82; dz -1,21 | 0,004 | 0,016 | equivalente |
| Original frente a MLP (E1) | Diebold–Mariano HLN | -0,00087 (-0,00119 a -0,00056) | Cliff -0,82; dz -1,21 | 6,7e-6 | 2,0e-5 | equivalente |
| Original frente a MLP (E1) | Bootstrap por bloques | -0,00087 (-0,00119 a -0,00056) | Cliff -0,82; dz -1,21 | 0,0002 | 0,003 | equivalente |
| Original frente a CNN (E1) | t pareada (semillas) | -0,00075 (-0,00095 a -0,00057) | Cliff -0,78; dz -1,46 | 0,0013 | 0,0064 | equivalente |
| Original frente a CNN (E1) | Diebold–Mariano HLN | -0,00075 (-0,00095 a -0,00057) | Cliff -0,78; dz -1,46 | 2,3e-10 | 1,4e-9 | equivalente |
| Original frente a CNN (E1) | Bootstrap por bloques | -0,00075 (-0,00095 a -0,00057) | Cliff -0,78; dz -1,46 | 0,0002 | 0,003 | equivalente |
| Original frente a LSTM (E1) | t pareada (semillas) | -0,00127 (-0,00165 a -0,00092) | Cliff -0,86; dz -1,65 | 0,00054 | 0,0043 | equivalente |
| Original frente a LSTM (E1) | Diebold–Mariano HLN | -0,00127 (-0,00165 a -0,00092) | Cliff -0,86; dz -1,65 | 1,4e-8 | 7,2e-8 | equivalente |
| Original frente a LSTM (E1) | Bootstrap por bloques | -0,00127 (-0,00165 a -0,00092) | Cliff -0,86; dz -1,65 | 0,0002 | 0,003 | equivalente |
| Original frente a MLP (E2) | t pareada (semillas) | -0,00159 (-0,00192 a -0,00129) | Cliff -0,98; dz -2,46 | 2,8e-5 | 0,00028 | equivalente |
| Original frente a MLP (E2) | Diebold–Mariano HLN | -0,00159 (-0,00192 a -0,00129) | Cliff -0,98; dz -2,46 | 6,9e-14 | 6,9e-13 | equivalente |
| Original frente a MLP (E2) | Bootstrap por bloques | -0,00159 (-0,00192 a -0,00129) | Cliff -0,98; dz -2,46 | 0,0002 | 0,003 | equivalente |
| Original frente a Referencia lineal | t pareada (semillas) | -0,00976 (-0,01065 a -0,00887) | Cliff -1,00; dz -16,02 | 2,3e-12 | 3,4e-11 | significativa y relevante |
| Original frente a Referencia lineal | Diebold–Mariano HLN | -0,00976 (-0,01065 a -0,00887) | Cliff -1,00; dz -16,02 | 1,0e-28 | 1,6e-27 | significativa y relevante |
| Original frente a Referencia lineal | Bootstrap por bloques | -0,00976 (-0,01065 a -0,00887) | Cliff -1,00; dz -16,02 | 0,0002 | 0,003 | significativa y relevante |

Contrastes superados: 1 de 15. R3 en el panel principal: no.

## 7.3 Regla de decisión

Cada contraste decide con la prueba que menos rechaza (el mayor de los tres p de Holm), exige que la cota superior del IC 95 % quede por debajo de −δ y un tamaño de efecto no despreciable (|Cliff| ≥ 0,147 o |dz| ≥ 0,2). La condición 6 repite la decisión con Wilcoxon por semillas, con Nadeau–Bengio y con las semillas 1 a 8. El análisis falla si los modelos no tienen las mismas semillas. Código: `estadistica/ejecutar_e3.py`.
