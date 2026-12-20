# Diccionario de datos

| Variable | Columna original | Tipo | Descripción |
|---|---|---|---|
| id | ID | texto | Identificador único del accidente |
| fuente | Fuente | categórica | API de origen del registro (Source1–3) |
| gravedad | Gravedad | ordinal 1–4 | Severidad según impacto en el tráfico (1 = menor, 4 = mayor) |
| hora_inicio | Hora_Inicio | fecha-hora | Inicio del accidente (hora local) |
| hora_fin | Hora_Fin | fecha-hora | Fin del impacto en el flujo vehicular |
| lat / lon | Inicio_Latitud / Inicio_Longitud | numérica | Coordenadas GPS del punto de inicio |
| distancia_mi | Distancia(mi) | numérica (mi) | Longitud de vía afectada (no se usa en modelos: posterior al evento) |
| descripcion | Descripcion | texto | Descripción en lenguaje natural (se extraen banderas con Regex) |
| ciudad, condado, estado, codigo_postal | Ciudad, Condado, Estado, CodePostal | categórica | Ubicación administrativa |
| temperatura_f | Temperatura(F) | numérica (°F) | Temperatura del aire |
| sensacion_f | SensacionTermica(F) | numérica (°F) | Sensación térmica |
| humedad_pct | Humedad(%) | numérica (%) | Humedad relativa |
| presion_in | Presion(in) | numérica (inHg) | Presión atmosférica |
| visibilidad_mi | Visibilidad(mi) | numérica (mi) | Visibilidad |
| dir_viento | DireccionViento | categórica | Dirección del viento |
| viento_mph | VelocidadViento(mph) | numérica (mph) | Velocidad del viento |
| precipitacion_in | Precipitacion(in) | numérica (in) | Precipitación acumulada |
| condicion_clima | CondicionMetereologica | categórica | Condición meteorológica reportada (≈140 etiquetas) |
| comodidad … bucle_giro | Comodidad, Bache, Cruce, CederPaso, InterseccionVial, SinSalida, Ferrocarril, Rotonda, Estacion, Stop, BadenReductor, Semaforo, BucleGiro_RetVial | booleana | Presencia de elementos viales cerca del accidente (POI de OpenStreetMap) |
| dia_noche | Dia_Noche | categórica | Período del día según salida/puesta del sol |
| — | CrepusculoCivil / Nautico / Astronomico | categórica | Día/noche según crepúsculos (no usadas: redundantes con Dia_Noche) |
| — | Fin_Latitud, Fin_Longitud, Pais, ZoneHoraria, AirportCode, MarcaTemporalClima, Calle | varias | No usadas en el análisis |
| clima_grupo | derivada | categórica | Condición climática agrupada con Regex (7 categorías) |
| lluvia | derivada | booleana | Lluvia/tormenta o precipitación > 0 |
| baja_visibilidad | derivada | booleana | Visibilidad < 2 millas |
| nocturno | derivada | booleana | Dia_Noche = Night |
| n_adversas / alguna_adversa | derivada | entera / booleana | Número de condiciones adversas presentes / al menos una |
| severidad_alta | derivada | binaria | Variable respuesta: 1 si gravedad ∈ {3, 4} |
| hora, dia_semana, mes, anio, fin_semana, hora_sin, hora_cos | derivada | temporal | Variables de tiempo (hora codificada de forma cíclica) |
| duracion_min | derivada | numérica (min) | Hora_Fin − Hora_Inicio (descriptiva; no se usa en modelos) |
| precip_imputada | derivada | booleana | Bandera: la precipitación fue imputada |
| desc_carril_bloqueado / desc_via_cerrada | derivada (Regex) | booleana | Banderas de texto de la descripción (descriptivas) |
