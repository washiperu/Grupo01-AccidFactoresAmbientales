# Factores ambientales y severidad de accidentes de tránsito
## Grupo 1:
- **Washington Huallpamaita Quispe.**
- **Eduardo Periche Yarlequé.**

Proyecto del curso **Programación, estadística y analítica de datos** (Maestría en IA y Ciencia de Datos, UNAC) · Tema 6 · Grupo 1.

## Objetivo
Evaluar el impacto de las condiciones climáticas y viales sobre la gravedad de los accidentes de tránsito en **CA**, entre **2021 y 2023**, con el dataset *US Accidents (2016–2023)* de [Kaggle].

## Estructura del repositorio
```
├── Documentos/Articulo_FA_severidad_accidentes_v1   # documento del articulo en formato doc.
├── Documentos/PPT_FA_severidad_accidentes_v1        # documento PPT del artículo .
├── Documentos/Accidentes_Severidad_Clima.ipynb      # cuaderno ejecutable en Google Colab
├── diccionario_datos.md / .csv                      # descripción de las 46 columnas y variables derivadas
├── html/                                            # gráficos interactivos y dashboards (Plotly, Bokeh)
├── figuras/                                         # figuras científicas PNG 300 DPI y PDF
├── tablas/                                          # tablas de resultados en CSV
├── resultados_resumen.json                          # todos los números de la ejecución
├── resultados_para_articulo.md                      # tablas de resultados para el artículo IMRyD
└── requirements.txt
```
> El archivo de datos (≈ 3 GB) no se sube al repositorio: se descarga de Kaggle y se convierte a Parquet (ver cuaderno).

## Metodología
1. **Ingesta:** el CSV se convirtió a Parquet y se consultó con DuckDB, filtrando estado y años para trabajar en Colab (709,537 accidentes tras la limpieza).
2. **Limpieza:** eliminación de duplicados (ID y parciales), reglas de negocio (rangos físicos), casteo seguro, Regex (código postal, agrupación de 140 condiciones climáticas en 7 grupos), imputación por mediana de grupo (mes × clima) con criterios específicos para precipitación y viento, y winsorización P1–P99 de outliers detectados con IQR y Z-Score.
3. **Variables:** condiciones adversas — lluvia/precipitación, visibilidad < 2 mi y horario nocturno —; respuesta binaria severidad alta (3–4) vs. baja (1–2).
4. **EDA:** descriptivos robustos, Shapiro-Wilk, correlación de Spearman, VIF, GroupBy/pivot/crosstab/melt y gráficos Seaborn/Plotly.
5. **Inferencia:** tablas de contingencia (χ², V de Cramér, OR y RR con IC 95 %, residuos ajustados), Kruskal–Wallis, Mann–Whitney y pruebas de permutación (5,000 permutaciones) con corrección de Holm.
6. **Modelado:** regresión logística binaria (OR ajustados con statsmodels) y multinomial, comparadas con árbol de decisión y Random Forest; división 70/30 estratificada, validación cruzada de 5 pliegues, `class_weight='balanced'`, matrices de confusión y F1.
7. **Visualización:** figuras científicas exportadas en PNG 300 DPI y PDF; dashboard Plotly autocontenido, dashboard Bokeh con pestañas y aplicación Dash con callbacks.

## Decisiones analíticas
- Se excluyen de los modelos `Distancia(mi)`, la duración y la descripción porque se miden **después** del accidente (fuga de información).
- `SensacionTermica` se descarta en los modelos por colinealidad con la temperatura (VIF ≥ 5) cuando corresponde.
- Con muestras grandes cualquier diferencia es significativa: se priorizan tamaños de efecto (V de Cramér, OR, diferencia en puntos porcentuales).
- La gravedad 1 es muy poco frecuente: se usan pesos balanceados y F1 macro.

## Resultados principales
- Severidad alta: 5,53 % de los accidentes.
- Lluvia / precipitación: 5,10 % vs. 5,55 % de severidad alta (diferencia -0,45 pp; OR = 0,915; V de Cramér = 0,005).
- Visibilidad < 2 mi: 4,00 % vs. 5,56 % de severidad alta (diferencia -1,56 pp; OR = 0,708; V de Cramér = 0,010).
- Horario nocturno: 5,53 % vs. 5,53 % de severidad alta (diferencia 0,00 pp; OR = 1,000; V de Cramér = 0,000).
- Al menos una condición adversa: 5,40 % vs. 5,60 % de severidad alta (diferencia -0,20 pp; OR = 0,963; V de Cramér = 0,004).
- Mejor modelo binario (F1 macro): **Random Forest** — F1 macro = 0,492, F1 clase alta = 0,175, ROC-AUC = 0,717.

## Conclusiones
Completar con la interpretación del grupo (ver sección Discusión del artículo).

## Reproducir
1. Descargar `US_Accidents_March23.csv` de Kaggle y convertirlo a Parquet con DuckDB.
2. Abrir el cuaderno en Google Colab, ajustar `CONFIG` (estado, años) y ejecutar todo (*Entorno de ejecución → Ejecutar todas*).

## Requisitos
Ver `requirements.txt`. Semilla aleatoria: 42.
