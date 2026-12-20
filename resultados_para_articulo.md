## Resultados (CA, 2021–2023)

Tras la limpieza quedaron 709 537 accidentes (de 792 348 cargados). El 5,53 % fue de severidad alta (3–4). Distribución de la gravedad: nivel 1: 0,63 %, nivel 2: 93,84 %, nivel 3: 4,89 %, nivel 4: 0,64 %.
Hubo lluvia o precipitación en el 5,86 % de los accidentes, baja visibilidad en el 2,32 % y horario nocturno en el 33,87 %.

### Tabla 1. Análisis de contingencia (severidad alta vs. baja)

| Condición | % alta con | % alta sin | Diferencia (pp) | χ² (gl = 1) | p | V de Cramér | OR (IC 95 %) | RR (IC 95 %) |
|---|---|---|---|---|---|---|---|---|
| Lluvia / precipitación | 5,10 | 5,55 | -0,45 | 15,1 | < 0,001 | 0,005 | 0,915 (0,875–0,957) | 0,919 (0,881–0,959) |
| Visibilidad < 2 mi | 4,00 | 5,56 | -1,56 | 74,7 | < 0,001 | 0,010 | 0,708 (0,655–0,766) | 0,720 (0,668–0,776) |
| Horario nocturno | 5,53 | 5,53 | 0,00 | 0,0 | = 0,979 | 0,000 | 1,000 (0,979–1,022) | 1,000 (0,980–1,021) |
| Al menos una condición adversa | 5,40 | 5,60 | -0,20 | 12,4 | < 0,001 | 0,004 | 0,963 (0,943–0,983) | 0,965 (0,946–0,984) |

### Tabla 2. Pruebas de permutación (5 000 permutaciones, n = 100 000)

| Condición | Diferencia observada (pp) | IC 95 % bajo H0 (pp) | p unilateral | p Holm |
|---|---|---|---|---|
| Lluvia / precipitación | -0,27 | -0,607 a 0,611 | = 0,798 | = 1,000 |
| Visibilidad < 2 mi | -1,32 | -0,915 a 0,919 | = 0,998 | = 1,000 |
| Horario nocturno | -0,04 | -0,290 a 0,295 | = 0,603 | = 1,000 |
| Al menos una condición adversa | -0,20 | -0,297 a 0,297 | = 0,898 | = 1,000 |

Kruskal–Wallis (gravedad según clima): H = 201,2, p < 0,001.

### Tabla 3. Regresión logística ajustada (pseudo-R² de McFadden = 0,0428, n = 140 000)

| Variable | OR ajustado | IC 95 % | p |
|---|---|---|---|
| lluvia | 1,052 | 0,902–1,228 | = 0,516 |
| baja_visibilidad | 0,936 | 0,759–1,154 | = 0,537 |
| nocturno | 0,866 | 0,791–0,947 | = 0,002 |
| visibilidad_mi | 1,038 | 1,023–1,054 | < 0,001 |
| precipitacion_in | 227,728 | 17,090–3 034,514 | < 0,001 |
| viento_mph | 1,001 | 0,996–1,006 | = 0,801 |
| humedad_pct | 1,004 | 1,003–1,006 | < 0,001 |
| temperatura_f | 1,012 | 1,010–1,015 | < 0,001 |
| semaforo | 1,000 | 0,892–1,122 | = 0,995 |
| cruce | 0,491 | 0,419–0,577 | < 0,001 |
| interseccion | 1,487 | 1,382–1,600 | < 0,001 |

### Tabla 4. Desempeño de los modelos binarios (conjunto de prueba)

| Modelo | Exactitud | Exactitud balanceada | F1 clase alta | F1 macro | ROC-AUC |
|---|---|---|---|---|---|
| Regresión logística | 0,549 | 0,619 | 0,145 | 0,420 | 0,664 |
| Árbol de decisión | 0,532 | 0,624 | 0,146 | 0,412 | 0,665 |
| Random Forest | 0,688 | 0,648 | 0,175 | 0,492 | 0,717 |

Validación cruzada (5 pliegues, F1 macro media ± DE): Regresión logística: 0,413 ± 0,003; Árbol de decisión: 0,395 ± 0,003; Random Forest: 0,500 ± 0,004.

### Tabla 5. Modelos multinomiales (gravedad 1–4)

| Modelo | Exactitud | Exactitud balanceada | F1 macro | F1 ponderado |
|---|---|---|---|---|
| Logística multinomial | 0,321 | 0,529 | 0,171 | 0,441 |
| Random Forest (4 clases) | 0,591 | 0,580 | 0,295 | 0,700 |

Variables más importantes (Random Forest, importancia por permutación): anio (0,0193), temperatura_f (0,0049), presion_in (0,0032), hora_sin (0,0019), dia_semana (0,0009), stop (0,0009), ferrocarril (0,0009), interseccion (0,0008), estacion (0,0003), fin_semana (0,0003).