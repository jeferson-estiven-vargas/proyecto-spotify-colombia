# Bitácora de prompts – Proyecto final de ciencia de datos

**Evidencia:** GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos

> **Instrucciones para el aprendiz**
>
> En este proyecto final debes usar asistentes de inteligencia artificial (ChatGPT, Claude, Gemini, Copilot u otros) para apoyar **cada apartado** del desarrollo. Esta bitácora es la evidencia de ese uso. Guárdala como `prompts.md` en la raíz de tu repositorio y actualízala mientras avanzas, no al final.
>
> 1. Registra **mínimo 1 y máximo 3 prompts por apartado**. Elige los más relevantes: los que generaron la versión inicial y los que corrigieron o mejoraron el resultado.
> 2. Copia cada prompt **completo y literal**, tal como lo escribiste. No lo resumas ni lo reescribas después.
> 3. Indica la o las **técnicas de prompting** que aplicaste. Usa los nombres del catálogo de la sección 0.
> 4. Enlaza la **evidencia del resultado**: el commit, la celda del notebook, la figura o la sección del informe donde quedó lo que generó la IA.
> 5. Explica cómo **verificaste y ajustaste** la respuesta. La IA se equivoca: inventa columnas, funciones, cifras y referencias. Tú eres responsable de todo lo que entregas, y en la sustentación tendrás que explicar cualquier línea de código o cifra del informe.
> 6. Si quieres, adjunta la conversación completa como enlace compartido o archivo en la carpeta `docs/ai_conversations/`.
>
> **Uso responsable:** no pegues datos personales, sensibles o con restricciones de distribución en un asistente de IA. Si tu dataset los tiene, comparte con la IA solo la estructura (nombres de columnas, tipos y unas filas de ejemplo anonimizadas o inventadas).

---

## Ficha del proyecto
| Campo | Registro |
|---|---|
| Aprendiz | Jeferson Estiven Vargas |
| Ficha | 3169901 |
| Nombre del proyecto | Proyecto Spotify Colombia: géneros en el Top 50 de 2024 |
| Pregunta analítica | ¿Qué géneros aparecen con más frecuencia en el Top 50 de Spotify de Colombia durante 2024? |
| URL del repositorio | https://github.com/jeferson-estiven-vargas/proyecto-spotify-colombia |
| Asistentes de IA usados (nombre y versión o modelo) | Claude (Claude Opus 5.5), Anthropic |

---

## Índice

0. [Catálogo de técnicas de prompting](#0-catálogo-de-técnicas-de-prompting)
1. [Planteamiento: pregunta analítica y subpreguntas](#1-planteamiento-pregunta-analítica-y-subpreguntas)
2. [Diccionario de datos y verificación del dataset](#2-diccionario-de-datos-y-verificación-del-dataset)
3. [Carga y validación de los datos](#3-carga-y-validación-de-los-datos)
4. [Análisis univariado](#4-análisis-univariado)
5. [Análisis bivariado y por segmentos](#5-análisis-bivariado-y-por-segmentos)
6. [Visualización de datos](#6-visualización-de-datos)
7. [Hallazgos, respuesta a la pregunta y recomendaciones](#7-hallazgos-respuesta-a-la-pregunta-y-recomendaciones)
8. [Informe analítico](#8-informe-analítico)
9. [Versionamiento y documentación del repositorio](#9-versionamiento-y-documentación-del-repositorio)
10. [Sustentación](#10-sustentación)
11. [Depuración y corrección de errores](#11-depuración-y-corrección-de-errores)
12. [Resumen y reflexión sobre el uso de la IA](#12-resumen-y-reflexión-sobre-el-uso-de-la-ia)

---

## 0. Catálogo de técnicas de prompting

Usa estos nombres en el campo «Técnica(s) de prompting». Un mismo prompt puede combinar varias.

| Técnica | En qué consiste | Ejemplo breve |
|---|---|---|
| **Zero-shot** | Pedir la tarea directamente, sin ejemplos. | «Explica qué mide la desviación estándar.» |
| **Few-shot** | Dar uno o varios ejemplos del resultado esperado para que la IA siga el patrón. | «Así redacté un hallazgo: […]. Redacta los demás con el mismo formato.» |
| **Rol o persona** | Asignar a la IA un rol experto. | «Actúa como analista de datos senior…» |
| **Contexto estructurado** | Dar la información necesaria: proyecto, pregunta, columnas, tipos de datos, objetivo. | «Mi dataset tiene estas columnas y tipos: […].» |
| **Formato de salida** | Indicar cómo debe ser la respuesta: tabla, lista, código comentado, Markdown, extensión. | «Responde con una tabla de 4 columnas.» |
| **Delimitadores** | Separar con marcas claras las instrucciones de los datos o el código. | «Revisa el código entre ```: […]» |
| **Restricciones** | Poner límites explícitos: librerías permitidas, longitud, lo que no debe hacer. | «Usa solo Pandas y Matplotlib; no uses bucles for.» |
| **Cadena de pensamiento (paso a paso)** | Pedir que razone o explique por etapas antes de concluir. | «Explica paso a paso por qué elegirías ese gráfico.» |
| **Descomposición o encadenamiento de prompts** | Dividir una tarea grande en varios prompts sucesivos, cada uno sobre la salida del anterior. | Prompt 1: subpreguntas → Prompt 2: análisis de cada una. |
| **Refinamiento iterativo** | Corregir o mejorar la respuesta anterior con instrucciones nuevas. | «Bien, pero agrega etiquetas a los ejes y la unidad.» |
| **Autoverificación o crítica** | Pedir que la IA revise su propia respuesta o la tuya y señale errores. | «Revisa si esta interpretación se sostiene con estos resultados.» |
| **Generación de alternativas** | Pedir varias opciones para comparar y elegir. | «Propón 3 formas de visualizar esta relación y sus ventajas.» |

---

## Cómo registrar cada prompt

Copia este bloque para cada prompt. En los apartados de abajo ya está preparado.

| Campo | Registro |
|---|---|
| Herramienta y versión | Nombre del asistente y modelo |
| Técnica(s) de prompting | Nombres del catálogo |
| Objetivo del prompt | Qué querías obtener |
| Evidencia del resultado | Enlace al commit, celda, archivo o sección |

```text
Pega aquí el prompt completo, tal como lo escribiste.
```

**Verificación y ajustes:** qué revisaste (ejecutaste el código, comparaste con la documentación, contrastaste cifras con el notebook), qué corregiste y qué descartaste de la respuesta.

---

## 1. Planteamiento: pregunta analítica y subpreguntas

*Usa la IA para revisar la pregunta analítica de la EV02 y dividirla en 3 a 5 subpreguntas que se puedan responder con tu dataset.*

> **Ejemplo de registro (bórralo y reemplázalo por el tuyo)**
>
> | Campo | Registro |
> |---|---|
> | Herramienta y versión | Claude (Sonnet) |
> | Técnica(s) de prompting | Rol, contexto estructurado, formato de salida, restricciones |
> | Objetivo del prompt | Dividir la pregunta analítica en subpreguntas medibles con mis columnas |
> | Evidencia del resultado | Sección 3 de `reports/analytical_report.md`, commit `a1b2c3d` |
>
> ```text
> Actúa como analista de datos senior. Mi proyecto analiza la deserción escolar en Colombia.
> Pregunta analítica: ¿Qué factores se asocian con la tasa de deserción en educación media
> por departamento entre 2018 y 2023?
> Mi dataset tiene estas columnas: departamento (texto), anio (entero), tasa_desercion (decimal),
> matricula_total (entero), zona (urbana/rural), cobertura_neta (decimal).
> Propón entre 3 y 5 subpreguntas que se puedan responder SOLO con estas columnas.
> Para cada una indica: las columnas que usa, la operación de Pandas sugerida y el tipo de gráfico.
> Responde en una tabla.
> ```
>
> **Verificación y ajustes:** descarté una subpregunta sobre ingresos de los hogares porque esa columna no existe en mi dataset. Cambié el gráfico sugerido para la evolución anual de barras a líneas, según la tabla de la EV08.

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Opus 5.5) |
| Técnica(s) de prompting | Contexto estructurado, Encadenamiento de prompts |
| Objetivo del prompt | Obtener de 3 a 5 subpreguntas medibles a partir de la estructura real del dataset |
| Evidencia del resultado | Celda de subpreguntas (Momento 2) de `notebooks/analytical_report.ipynb`; sección 2.3 de `reports/analytical_report.md` |

```text
[Envié la salida del comando python -c que muestra shape, dtypes, filas de ejemplo y nulos de los 4 datasets procesados. Es el mismo prompt registrado completo en el apartado 2, que generó a la vez las subpreguntas y el diccionario.]
```

**Verificación y ajustes:** comprobé que las 5 subpreguntas usaran solo columnas que existen en el dataset (`genre`, `rank_band`, `daily_rank`, `month`, `share_percentage`, `popularity`, `danceability`, `energy`, `valence`). Acepté la recomendación de usar canciones únicas (`drop_duplicates("spotify_id")`) para las características musicales, porque una canción que dura muchos días en el ranking pesaría de más en los promedios.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Opus 5.5) |
| Técnica(s) de prompting | Refinamiento iterativo |
| Objetivo del prompt | Entender qué hacer con la tabla de subpreguntas propuesta |
| Evidencia del resultado | Celda Markdown de subpreguntas en `notebooks/analytical_report.ipynb` |

```text
no entendi q tengo hacer con 1. Subpreguntas}
```

**Verificación y ajustes:** la IA aclaró que la tabla no era un archivo aparte, sino el contenido de la celda Markdown del notebook. La pegué y comprobé que se viera con formato.

```

**Verificación y ajustes:**

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 2. Diccionario de datos y verificación del dataset

*Usa la IA para construir el diccionario de datos (variable, descripción, tipo en Pandas, tipo de variable estadística y unidad) y para revisar si quedaron problemas de calidad pendientes de la EV05.*


**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Opus 5.5) |
| Técnica(s) de prompting | Contexto estructurado, Delimitadores, Encadenamiento de prompts |
| Objetivo del prompt | Obtener las subpreguntas y el diccionario de datos a partir de la estructura real del dataset procesado |
| Evidencia del resultado | Celdas 7 a 11 de `notebooks/analytical_report.ipynb` |

```text
$ python -c "
import pandas as pd
p = 'data/processed/'
top50 = pd.read_csv(p + 'top50_co_2024_clean.csv', parse_dates=['snapshot_date'])
print('top50', top50.shape)
print(top50.dtypes.to_string())
print()
print(top50.head(3).T.to_string())
print()
print('Nulos:'); print(top50.isna().sum()[top50.isna().sum() > 0].to_string())
for f in ['genre_summary', 'genre_monthly_share', 'artist_summary']:
    df = pd.read_csv(p + f + '.csv')
    print(); print('---', f, df.shape); print(df.dtypes.to_string())
"
top50 (17300, 30)
snapshot_date         datetime64[us]
month                          int64
daily_rank                     int64
rank_band                        str
daily_movement                 int64
weekly_movement                int64
spotify_id                       str
name                             str
artists                          str
main_artist                      str
artist_count                   int64
genre                            str
genre_confidence                 str
popularity                     int64
is_explicit                     bool
album_name                       str
album_release_date               str
duration_ms                    int64
danceability                 float64
energy                       float64
key                            int64
loudness                     float64
mode                           int64
speechiness                  float64
acousticness                 float64
instrumentalness             float64
liveness                     float64
valence                      float64
tempo                        float64
time_signature                 int64

                                         0                                    1                       2
snapshot_date          2024-01-01 00:00:00                  2024-01-01 00:00:00     2024-01-01 00:00:00
month                                    1                                    1                       1
daily_rank                               1                                    2                       3
rank_band                           Top 10                               Top 10                  Top 10
daily_movement                           0                                    0                       0
weekly_movement                          0                                    0                       0
spotify_id          7bywjHOc0wSjGGbj04XbVi               7iQXYTyuG13aoeHxGG28Nh  05sO6FK8E9l2cfwnEUTjHq
name                                  LUNA                          PERRO NEGRO             CUAL ES ESA
artists                    Feid, ATL Jacob                      Bad Bunny, Feid             Feid, Pirlo
main_artist                           Feid                            Bad Bunny                    Feid
artist_count                             2                                    2                       2
genre                        Urbano latino                        Urbano latino           Urbano latino
genre_confidence                      alta                                 alta                    alta
popularity                              90                                   94                      79
is_explicit                          False                                 True                    True
album_name                  FERXXOCALIPSIS  nadie sabe lo que va a pasar mañana          FERXXOCALIPSIS
album_release_date              2023-12-01                           2023-10-13              2023-12-01
duration_ms                         196800                               162767                  172506
danceability                         0.774                                0.911                   0.916
energy                                0.86                                0.778                   0.481
key                                      7                                    5                       6
loudness                            -2.888                               -2.248                  -4.483
mode                                     0                                    1                       0
speechiness                           0.13                                0.262                   0.194
acousticness                         0.131                               0.0887                  0.0179
instrumentalness                       0.0                             0.000022                     0.0
liveness                             0.116                                0.179                   0.121
valence                              0.446                                0.345                   0.714
tempo                              100.019                               96.057                  95.998
time_signature                           4                                    4                       4

Nulos:
Series([], )

--- genre_summary (10, 8)
genre                          str
apariciones                  int64
canciones                    int64
artistas                     int64
mejor_posicion               int64
posicion_promedio          float64
porcentaje                 float64
apariciones_por_cancion    float64

--- genre_monthly_share (120, 3)
month                 int64
genre                   str
share_percentage    float64

--- artist_summary (186, 10)
main_artist                 str
apariciones               int64
canciones                 int64
dias                      int64
mejor_posicion            int64
porcentaje              float64
porcentaje_acumulado    float64
genre                       str
confidence                  str
note                        str
```

**Verificación y ajustes:** validé el diccionario con `assert` (celda 9): las 30 columnas y sus tipos coinciden con `top50.dtypes`. Al ejecutar la celda 10 encontré que `genre_confidence` tiene un cuarto valor, `revisar` (391 filas), que la IA no había incluido; corregí la unidad a "alta/media/baja/revisar". Comprobé que las franjas de `rank_band` suman 17.300 y que "Sin clasificar" (2,26 %) coincide con la EV07.


**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 3. Carga y validación de los datos

*Usa la IA para generar o revisar el código que carga el dataset procesado con rutas relativas y valida `shape`, `dtypes` e `info()` frente al diccionario de datos.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Opus 5.5) |
| Técnica(s) de prompting | Encadenamiento de prompts, Refinamiento iterativo |
| Objetivo del prompt | Obtener completas las celdas de carga con rutas relativas y de validación con `shape`, `dtypes` e `info()` |
| Evidencia del resultado | Celdas 1 a 6 de `notebooks/analytical_report.ipynb` |

```text
Pega las 6 celdas que te pasé dos mensajes atrás: título, librerías y rutas, carga, `dtypes`/`info()`, `head(3).T` con los nulos, y las columnas de las tablas resumen. damelas
```

**Verificación y ajustes:** ejecuté las celdas y comprobé los tamaños: `top50 (17300, 30)`, `genre_summary (10, 8)`, `genre_monthly (120, 3)` y `artist_summary (186, 10)`, iguales a la EV07. Verifiqué que `snapshot_date` quedara como `datetime64` gracias a `parse_dates`. La ruta `RAIZ` funciona tanto desde `notebooks/` como desde la raíz del proyecto.

```

**Verificación y ajustes:**

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 4. Análisis univariado

*Usa la IA para generar el código de medidas de tendencia central, dispersión y frecuencias, y para apoyar la interpretación de cada resultado.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Opus 5.5) |
| Técnica(s) de prompting | Contexto estructurado, Encadenamiento de prompts |
| Objetivo del prompt | Revisar los resultados del análisis univariado y validar la distribución de la popularidad |
| Evidencia del resultado | Celdas del Momento 4 en `notebooks/analytical_report.ipynb`: diagnóstico y decisión sobre `popularity = 0` |

```text
+
[Captura adjunta de la salida de la celda de popularidad 0: 98 de 428 canciones, 3050 apariciones, popularidad sin ceros con media 64.62 y mediana 64.50]
```

**Verificación y ajustes:** en el histograma vi una barra aislada en 0 y la media (49,8) muy lejos de la mediana (59,0). Conté los ceros (98 canciones, 22,9 %), decidí tratarlos como valor faltante y comprobé que la media corregida (64,62) quedara casi igual a la mediana (64,50).

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Opus 5.5) |
| Técnica(s) de prompting | Refinamiento iterativo |
| Objetivo del prompt | Obtener las celdas del análisis univariado completas y corregidas, en lugar de cambios por partes |
| Evidencia del resultado | Celdas del Momento 4 en `notebooks/analytical_report.ipynb` |

```text
dame los todas otravez y ya coregidas
```

**Verificación y ajustes:** ejecuté Restart + Run All sin errores. Comprobé que `count` de popularidad fuera 330 (sin los 98 ceros), que la suma de géneros fuera 17.300 y que coincidiera con `genre_summary` de la EV07 (`assert`). Agregué `set_xlim` en la Figura 3 porque la etiqueta 3041 tocaba el borde, y corregí la interpretación al ver que Xavi (regional mexicano) también está en el top 10.



```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 5. Análisis bivariado y por segmentos

*Usa la IA para responder las subpreguntas con `groupby()`, `agg()`, `pivot_table()` y correlaciones, y para analizar valores atípicos o, si aplica, una prueba de hipótesis.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Opus 5.5) |
| Técnica(s) de prompting | Contexto estructurado, Encadenamiento de prompts |
| Objetivo del prompt | Obtener interpretaciones de las subpreguntas 2, 3 y 5 a partir de las salidas reales del análisis bivariado |
| Evidencia del resultado | Celdas del Momento 5 en `notebooks/analytical_report.ipynb` |

```text
[Envié 8 capturas de pantalla, sin texto: tablas genero_franja, participacion_mensual, perfil_genero, matriz de correlación, valores atípicos y Figuras 4, 5, 6 y 7]
```

**Verificación y ajustes:** comprobé cada cifra de las interpretaciones contra las tablas del notebook: 97,69 % del número 1 y 86,18 % del Top 10 (iguales a la EV07), mínimo 75,6 % y máximo 82,9 % mensual del urbano latino, y r = 0,12 en la Figura 7. Los `assert` confirmaron que cada franja y cada mes suman 100 %. Verifiqué que `tick_labels` existe en `boxplot` en la documentación de Matplotlib.

```

**Verificación y ajustes:**

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 6. Visualización de datos

*Usa la IA para elegir el gráfico adecuado a cada tipo de variable, generar el código con Matplotlib o Seaborn (título, ejes, unidades, leyenda) y exportar las figuras a `reports/figures/`.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Opus 5.5) |
| Técnica(s) de prompting | Rol, Contexto estructurado, Generación de alternativas, Restricciones, Formato de salida |
| Objetivo del prompt | Comparar alternativas para la Figura 4, porque las barras agrupadas no dejaban ver los géneros pequeños |
| Evidencia del resultado | Celda de la Figura 4 en `notebooks/analytical_report.ipynb` y `reports/figures/genre_by_rank_band.png` |

```text
Actúa como experto en visualización de datos. En mi proyecto tengo 7 figuras: barras horizontales de géneros, histograma de popularidad, barras de los 10 artistas principales, barras agrupadas de género por franja de posición, líneas de evolución mensual, boxplot de popularidad por género y dispersión de danceability vs energy.
Para la Figura 4 (barras agrupadas de 4 géneros × 4 franjas, donde el urbano latino tiene valores entre 75 % y 98 % y los demás menos del 10 %), propón 3 alternativas de visualización y compáralas.
Restricciones: solo Matplotlib y Pandas, sin Seaborn.
Responde con una tabla de 3 columnas: alternativa, ventaja, desventaja. Al final, recomienda una y explica por qué.
```

**Verificación y ajustes:** elegí las barras apiladas al 100 % porque responden directamente la subpregunta 2. Descarté la escala logarítmica porque el pop y la popular colombiana tienen 0 % en el Número 1 y el logaritmo de 0 no existe. Comprobé que cada barra sume 100 % y que el Número 1 del urbano latino muestre 97,7 %, igual que la tabla `genero_franja` y la EV07.

```

**Verificación y ajustes:**

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 7. Hallazgos, respuesta a la pregunta y recomendaciones

*Usa la IA para redactar hallazgos (qué se encontró, con qué evidencia y qué implica), responder la pregunta analítica, proponer recomendaciones y reconocer limitaciones. Dale tus resultados reales: no le pidas que invente cifras.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Opus 5.5) |
| Técnica(s) de prompting | Rol, Encadenamiento de prompts, Few-shot, Restricciones, Formato de salida, Autoverificación |
| Objetivo del prompt | Redactar las respuestas, los hallazgos, las recomendaciones y las limitaciones a partir de los resultados reales |
| Evidencia del resultado | Momento 6 de `notebooks/analytical_report.ipynb` |

```text
Actúa como analista de datos senior. Con los resultados reales de mi notebook que te compartí en esta conversación (Figuras 1 a 7, tablas frec_genero, genero_franja, participacion_mensual, perfil_genero, matriz de correlación y valores atípicos), redacta el Momento 6 de mi informe:

1. Respuesta a cada una de las 5 subpreguntas (1 o 2 oraciones cada una).
2. Respuesta a la pregunta analítica principal en un párrafo, citando valores y porcentajes.
3. Entre 3 y 5 hallazgos clave con este formato. Ejemplo:
"""
**H1. El urbano latino domina el Top 50.** Qué se encontró: casi 4 de cada 5 apariciones son de urbano latino. Evidencia: 79,82 % de las 17.300 apariciones (Figura 1). Qué implica: competir en el Top 50 de Colombia es, en la práctica, competir dentro de este género.
"""
4. Al menos 3 recomendaciones accionables dirigidas a [ESCRIBE AQUÍ A QUIÉN VAN DIRIGIDAS, SEGÚN TU EV02], cada una derivada de un hallazgo.
5. Limitaciones (cobertura, período, calidad de los datos, sesgos, variables faltantes) y próximos pasos.

Restricciones: usa solo cifras que aparezcan en mis resultados; no inventes datos. Responde en Markdown.
Al final, revisa tu propia respuesta: haz una lista de cada cifra que usaste e indica de qué tabla o figura sale. Si alguna no la puedes ubicar, márcala.
```

**Verificación y ajustes:** dejé sin completar a quién iban dirigidas las recomendaciones; la IA tomó el público del propósito del proyecto (artistas, emisoras y organizadores de eventos) y lo confirmé con mi EV02/EV06. En la autoverificación, la IA marcó 4 cifras calculadas que no aparecían en ninguna salida (54,2 %, "13 veces", tropical < 1 % y 346 de 366 días); agregué una celda que las calcula para que todas las cifras del informe se puedan ver en el notebook.

```

**Verificación y ajustes:**

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 8. Informe analítico

*Usa la IA para estructurar el informe, redactar o mejorar el resumen ejecutivo, la metodología y las limitaciones, y revisar el formato APA 7.ª. Comprueba que cada referencia existe: la IA suele inventar fuentes.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Opus 5.5) |
| Técnica(s) de prompting | Rol, Contexto estructurado, Encadenamiento de prompts, Restricciones, Formato de salida |
| Objetivo del prompt | Elaborar el informe analítico con las 10 secciones obligatorias y referencias APA 7 verificables |
| Evidencia del resultado | `reports/analytical_report.md` y `reports/analytical_report.pdf` |

Actúa como analista de datos senior. Con todos los resultados de mi notebook que te compartí en esta conversación y el Momento 6 ya redactado, elabora el archivo reports/analytical_report.md con esta estructura obligatoria:
1. Portada (proyecto, aprendiz Jeferson Estiven Vargas, ficha 3169901, código GA1-220501094-01-AA1-EV09, fecha).
2. Resumen ejecutivo (máximo media página).
3. Contexto y pregunta analítica.
4. Datos: fuentes y confiabilidad, diccionario de datos y resumen de la preparación (EV05 a EV07).
5. Metodología, incluido cómo usé la IA.
6. Resultados con las 7 figuras numeradas, tituladas e interpretadas (rutas relativas a reports/figures/).
7. Respuesta a la pregunta y hallazgos.
8. Recomendaciones.
9. Limitaciones y próximos pasos.
10. Referencias en APA 7.

Restricciones: usa solo cifras que aparezcan en mis salidas del notebook; no inventes referencias. Marca cada referencia que yo deba comprobar en su página oficial antes de entregar.
```

**Verificación y ajustes:** comparé las cifras del informe con las salidas del notebook (79,82 %, 97,69 %, 86,18 %, 54,2 %, 0,63 %, entre otras). La IA marcó 4 referencias para verificar: abrí cada página oficial, completé la versión de pandas (3.1.0) con el Python del proyecto y quité las marcas; comprobé con `grep -c "VERIFICAR"` que no quedara ninguna (resultado 0). En el proceso detecté que la terminal activaba un `venv` de otra carpeta, así que consulté las versiones con `./venv/Scripts/python.exe`. Exporté el informe a PDF y revisé que se vieran las 7 figuras.
```

**Verificación y ajustes:**

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 9. Versionamiento y documentación del repositorio

*Usa la IA para redactar el README (descripción, resultados, estructura e instrucciones de ejecución), revisar `requirements.txt` y `.gitignore`, o resolver dudas de Git (ramas, fusiones, etiqueta `v1.0.0`).*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Opus 5.5) |
| Técnica(s) de prompting | Contexto estructurado, Cadena de pensamiento (paso a paso), Encadenamiento de prompts |
| Objetivo del prompt | Planear la EV09 por etapas, con comandos de Git Bash para ramas y commits |
| Evidencia del resultado | Rama `feature/analytical-report`; commit `12dd169` (docs: add prompt log template) |

```text
teniendo en cuentas de todo los puntos de los EVOS que se han realizado ayudame arealizar la ultima activada ques es el EVO9 paso a paso y si es necesario con comados gitbash
```

**Verificación y ajustes:** adjunté la guía de la EV09 y la plantilla `prompts.md` como contexto. Antes de cada commit revisé `git status` y `git diff`. Detecté que un commit (`d84d4d1`) había guardado sin querer una fila de la ficha cortada, y lo corregí con un commit nuevo (`94e00c3`) en lugar de reescribir el historial ya publicado.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Opus 5.5) |
| Técnica(s) de prompting | Zero-shot |
| Objetivo del prompt | Ubicar la ficha del proyecto dentro de `prompts.md` |
| Evidencia del resultado | Ficha del proyecto en `prompts.md` (commit `12dd169`) |



**Verificación y ajustes:** encontré la tabla con Ctrl + F, la llené y la revisé en la vista previa de Markdown (Ctrl + Shift + V).

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 10. Sustentación


**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Opus 5.5) |
| Técnica(s) de prompting | Rol, Formato de salida, Restricciones, Encadenamiento de prompts |
| Objetivo del prompt | Estructurar la presentación de 8 a 10 minutos y practicar con preguntas del instructor |
| Evidencia del resultado | Presentación de la sustentación (6 diapositivas) |

Actúa como instructor del SENA que evalúa la sustentación de mi proyecto final. Mi presentación dura entre 8 y 10 minutos y debe cubrir: el problema y la pregunta, los datos y su preparación, 2 o 3 visualizaciones clave, la respuesta y las recomendaciones, las limitaciones y un ejemplo de mi bitácora de prompts.
1. Propón una estructura de 6 diapositivas con el tiempo de cada una y qué figura usar.
2. Hazme 8 preguntas que me harías sobre el código, las cifras y las decisiones del proyecto, incluidas partes generadas con IA. No me des las respuestas: primero quiero intentarlo yo.
Usa solo información de mi proyecto que está en esta conversación.

**Verificación y ajustes:** comprobé que los tiempos sumaran entre 8 y 10 minutos (9 minutos) y que las figuras propuestas existieran en `reports/figures/`. Pedí las preguntas sin respuestas para practicar sin depender de la IA; respondí cada una revisando el código y las salidas del notebook.

**Verificación y ajustes:**

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 11. Depuración y corrección de errores

*Registra aquí los prompts con los que resolviste errores de ejecución o resultados incorrectos. Incluye el mensaje de error y el código afectado dentro del prompt.*
**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Opus 5.5) |
| Técnica(s) de prompting | Contexto estructurado, Refinamiento iterativo |
| Objetivo del prompt | Resolver el error al importar Matplotlib en el notebook |
| Evidencia del resultado | Celda de librerías de `notebooks/analytical_report.ipynb`; `requirements.txt` con `matplotlib==3.11.2` |

```text
[Captura de pantalla del error, sin texto adicional:]
ModuleNotFoundError: No module named 'matplotlib'
Cell In[1], line 4
import matplotlib.pyplot as plt
```

**Verificación y ajustes:** la primera solución (instalar desde la terminal) no funcionó porque la terminal y el kernel usaban Pythons distintos. Lo comprobé con `print(sys.executable)` e instalé con `%pip install matplotlib` dentro del kernel; luego reinicié el kernel y la celda corrió sin error. Corregí `requirements.txt`, porque tenía `matplotlib==3.10.0`, un número de ejemplo de la IA, por la versión real instalada: 3.11.2.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Claude Opus 5.5) |
| Técnica(s) de prompting | Contexto estructurado |
| Objetivo del prompt | Entender por qué `pip show pandas` decía que pandas no estaba instalado |
| Evidencia del resultado | Versión de pandas (3.1.0) en las referencias de `reports/analytical_report.md` |

```text
[Captura de pantalla, sin texto adicional:]
$ python -m pip show pandas
WARNING: Package(s) not found: pandas
```

**Verificación y ajustes:** la IA identificó que el `venv` no estaba activo y, después, que el script `activate` apuntaba a un `venv` de otra carpeta (`Documents`). Consulté las versiones con el Python del proyecto, `./venv/Scripts/python.exe`: pandas 3.1.0 y matplotlib 3.11.2.



**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 12. Resumen y reflexión sobre el uso de la IA

### 12.1 Técnicas usadas por apartado

Marca con una X las técnicas que aplicaste en cada apartado.
| Apartado | Zero-shot | Few-shot | Rol | Contexto | Formato | Delimitadores | Restricciones | Paso a paso | Encadenamiento | Iterativo | Autoverificación | Alternativas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. Planteamiento | | | | X | | | | | X | X | | |
| 2. Diccionario de datos | | | | X | | X | | | X | | | |
| 3. Carga y validación | | | | | | | | | X | X | | |
| 4. Análisis univariado | | | | X | | | | | X | X | | |
| 5. Análisis bivariado | | | | X | | | | | X | | | |
| 6. Visualización | | | X | X | X | | X | | | | | X |
| 7. Hallazgos | | X | X | | X | | X | | X | | X | |
| 8. Informe | | | X | X | X | | X | | X | | | |
| 9. Repositorio | X | | | X | | | | X | X | | | |
| 10. Sustentación | | | X | | X | | X | | X | | | |
| 11. Depuración | | | | X | | | | | | X | | |

### 12.2 Errores de la IA que detectaste

| Apartado | Qué respondió mal la IA | Cómo lo detectaste | Cómo lo corregiste |

| 2. Diccionario de datos | Indicó que `genre_confidence` tenía solo los valores alta/media/baja | `value_counts()` mostró un cuarto valor: `revisar` (391 filas) | Corregí la unidad en el diccionario a alta/media/baja/revisar |
| 4. Análisis univariado | Calculó la media de popularidad incluyendo 98 canciones con valor 0 (media 49,8) | El histograma mostraba una barra aislada en 0 y la media estaba lejos de la mediana | Traté los ceros como faltantes; la media corregida (64,62) quedó casi igual a la mediana (64,50) |
| 11. Depuración | Dio `matplotlib==3.10.0` como ejemplo de versión y la copié en `requirements.txt` | `pip show` mostró que la versión instalada era 3.11.2 | Corregí `requirements.txt` con la versión real (3.11.2) |
| 9. Repositorio | Afirmó que la ficha no había quedado en el commit `12dd169` porque el archivo tenía cambios sin guardar | `git diff` mostró que la ficha sí estaba en el commit; el cambio sin guardar era una fila cortada | Corregí la fila (`Anthropic |`) con un commit nuevo (`94e00c3`) |

### 12.3 Reflexión final

**1. ¿En qué apartados te ayudó más la IA y por qué?**
En el análisis bivariado (5) y en la visualización (6), porque me ayudó a escribir código de Pandas y Matplotlib que no conocía bien, como `crosstab(normalize="columns")`, `pivot_table()` y los gráficos de barras apiladas. También en la depuración (11): el error de Matplotlib lo resolví al entender que la terminal y el notebook usaban Pythons distintos.

**2. ¿Qué técnica de prompting te dio mejores resultados? Da un ejemplo.**
La autoverificación. En el apartado 7 le pedí a la IA que al final revisara de dónde salía cada cifra; marcó 4 que no aparecían en ninguna salida del notebook (54,2 %, "13 veces", tropical < 1 % y 346 de 366 días). Sin esa revisión, el informe habría tenido cifras que yo no podía mostrar en el notebook. Agregué una celda que las calcula y así descubrí que el tropical era exactamente 0,63 %.

**3. ¿Qué decisiones del proyecto tomaste tú y no la IA?**
Tratar la popularidad 0 como valor faltante después de ver el histograma; contar los géneros por apariciones y las características musicales por canciones únicas; elegir las barras apiladas para la Figura 4 entre las 3 alternativas; conservar los valores atípicos; y a quién van dirigidas las recomendaciones, según el propósito de mi EV02.

**4. ¿Qué aprendiste sobre la forma de pedirle cosas a un asistente de IA?**
Que un prompt con contexto real (mis columnas, mis salidas) da respuestas mucho más útiles que uno general, y que siempre hay que verificar: la IA se equivocó en el diccionario, en la popularidad y en una versión de `requirements.txt`. Aprendí a pedir la respuesta completa cuando las instrucciones por partes me confundían, y que soy yo quien responde por cada cifra que entrego.
### 12.4 Conversaciones completas (opcional)

| Apartado | Enlace o archivo |
|---|---|
| | |

### 12.5 Declaración de uso responsable

Declaro que los prompts registrados en esta bitácora son los que usé realmente. Verifiqué el código, las cifras y las referencias generadas con IA, y puedo explicar cada parte del proyecto durante la sustentación.
**Nombre del aprendiz:** Jeferson Estiven Vargas
**Fecha:** 2 de diciembre de 2026

> En la lista de referencias del informe, cita el asistente de IA en formato APA 7.ª. Por ejemplo:
> OpenAI. (2025). *ChatGPT* (versión del 15 de octubre) [Modelo de lenguaje de gran tamaño]. https://chat.openai.com
