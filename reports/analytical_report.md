# Informe analítico: géneros musicales en el Top 50 de Spotify Colombia 2024

| | |
|---|---|
| **Proyecto** | Géneros musicales en el Top 50 de Spotify Colombia 2024 |
| **Aprendiz** | Jeferson Estiven Vargas |
| **Ficha** | 3169901 |
| **Programa** | Tecnólogo en Análisis y Desarrollo de Software – SENA |
| **Evidencia** | GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos con apoyo de inteligencia artificial |
| **Fecha** | 2 de diciembre de 2026 |
| **Repositorio** | https://github.com/jeferson-estiven-vargas/proyecto-spotify-colombia |
| **Notebook de respaldo** | `notebooks/analytical_report.ipynb` |

---

## 1. Resumen ejecutivo

**Pregunta:** ¿Qué géneros aparecen con más frecuencia en el Top 50 de Spotify Colombia durante 2024?

**Respuesta:** el **urbano latino** domina con amplia ventaja. Concentra el **79,82 %** de las 17.300 apariciones registradas en 346 días, más de 13 veces el segundo género, el **regional mexicano (6,05 %)**. Les siguen el **pop (4,55 %)** y la **popular colombiana (2,86 %)**.

**Hallazgos principales:**
- El dominio aumenta en las primeras posiciones: **86,18 %** del Top 10 y **97,69 %** de los días en el número 1.
- Es estable todo el año: nunca baja del **75,6 %** mensual. El regional mexicano, en cambio, cae de 14,8 % en enero a un mínimo de 1,9 %.
- Las canciones de urbano latino permanecen más tiempo en el ranking: son el 54,2 % de las canciones distintas, pero el 79,82 % de las apariciones.
- Aparecer más no equivale a ser más popular: el regional mexicano tiene la mediana de popularidad más alta (87), y las características de audio no se relacionan con el éxito (|r| ≤ 0,26).

**Recomendaciones:** priorizar el urbano latino en programación y eventos masivos durante todo el año; usar la permanencia en el ranking como criterio para elegir artistas; aprovechar el regional mexicano a comienzos de año; y, para artistas de otros géneros, apostar por nichos con audiencia fiel en las franjas 11-50.

---

## 2. Contexto y pregunta analítica

### 2.1 Problema y propósito

La música que más se escucha en Colombia cambia constantemente. Las decisiones sobre qué programar, a quién contratar o qué estilo producir suelen tomarse por intuición. Este proyecto busca **identificar qué estilos musicales dominan lo que más se escucha en Colombia**, para que **artistas, emisoras y organizadores de eventos** tomen decisiones basadas en datos.

### 2.2 Pregunta analítica (EV02)

> ¿Qué géneros musicales aparecen con más frecuencia en el Top 50 diario de Spotify Colombia durante 2024?

**Tipo de análisis:** descriptivo. Se describe qué pasó (frecuencias, distribución y evolución) sin predecir ni explicar causas.

### 2.3 Subpreguntas

| # | Subpregunta | Columnas | Operación de Pandas | Gráfico |
|---|---|---|---|---|
| 1 | ¿Qué porcentaje de las apariciones del Top 50 corresponde a cada género? | `genre` | `value_counts()` | Barras horizontales |
| 2 | ¿Cambia el peso de los géneros en las posiciones altas (Top 10 y número 1)? | `genre`, `rank_band`, `daily_rank` | `crosstab()` | Barras apiladas al 100 % |
| 3 | ¿Cómo evolucionó mes a mes la participación de los géneros principales? | `month`, `genre`, `share_percentage` | `pivot_table()` | Líneas |
| 4 | ¿Qué artistas concentran más apariciones y a qué género pertenecen? | `main_artist`, `apariciones`, `genre` | `sort_values()` | Barras horizontales |
| 5 | ¿Se diferencian los géneros en popularidad y características musicales? | `genre`, `popularity`, `danceability`, `energy`, `valence` | `groupby().agg()`, `corr()` | Boxplot y dispersión |

---

## 3. Datos

### 3.1 Fuentes y confiabilidad

| Fuente | Archivo | Uso | Confiabilidad |
|---|---|---|---|
| Kaggle – *Top Spotify Songs in 73 Countries (Daily Updated)* | `universal_top_spotify_songs.csv` (no se sube al repositorio por su tamaño) | Fuente principal: Top 50 diario de Colombia en 2024, con posición, artistas, popularidad y características de audio | Fuente secundaria mantenida por la comunidad a partir de datos de Spotify. Se validó contra la fuente oficial. |
| Spotify Charts (fuente oficial) | `data/raw/regional-co-weekly-2024-01-11.csv` | Validación: Top 200 semanal de Colombia, semana del 11 de enero de 2024 | Fuente primaria oficial de Spotify. |
| Tabla de géneros por artista | `data/raw/artist_genres.csv` | Asignar un género a cada uno de los 186 artistas principales | Elaborada con apoyo de IA; **revisión detallada pendiente** (ver limitaciones). |

**Validación cruzada (EV07):** al unir Kaggle con Spotify Charts (`merge` con `validate="1:1"`) coincidieron 49 de 52 y 48 de 50 canciones. Ambas fuentes dan **80 % de urbano latino** para la semana del 5 al 11 de enero de 2024.

### 3.2 Diccionario de datos (`data/processed/top50_co_2024_clean.csv`, 17.300 filas × 30 columnas)

| Variable | Descripción | Tipo en Pandas | Tipo estadístico | Unidad |
|---|---|---|---|---|
| `snapshot_date` | Fecha del ranking diario | datetime64[us] | Ordinal (temporal) | Fecha |
| `month` | Mes de la fecha | int64 | Ordinal | Mes (1-12) |
| `daily_rank` | Posición en el Top 50 ese día | int64 | Ordinal | Posición (1-50) |
| `rank_band` | Franja de posición | str | Ordinal | Categoría |
| `daily_movement` | Cambio de posiciones frente al día anterior | int64 | Discreta | Posiciones |
| `weekly_movement` | Cambio de posiciones frente a la semana anterior | int64 | Discreta | Posiciones |
| `spotify_id` | Identificador de la canción en Spotify | str | Nominal | - |
| `name` | Nombre de la canción | str | Nominal | - |
| `artists` | Todos los artistas de la canción | str | Nominal | - |
| `main_artist` | Artista principal | str | Nominal | - |
| `artist_count` | Número de artistas | int64 | Discreta | Artistas |
| `genre` | Género del artista principal | str | Nominal | Categoría |
| `genre_confidence` | Confianza de la clasificación del género | str | Ordinal | alta/media/baja/revisar |
| `popularity` | Índice de popularidad de Spotify | int64 | Discreta | Índice (0-100) |
| `is_explicit` | Letra explícita | bool | Nominal (binaria) | Verdadero/Falso |
| `album_name` | Nombre del álbum | str | Nominal | - |
| `album_release_date` | Fecha de lanzamiento del álbum | str | Ordinal (temporal) | Fecha |
| `duration_ms` | Duración de la canción | int64 | Continua | Milisegundos |
| `danceability` | Qué tan bailable es | float64 | Continua | Índice (0-1) |
| `energy` | Intensidad percibida | float64 | Continua | Índice (0-1) |
| `key` | Tonalidad codificada | int64 | Nominal | Código (0-11) |
| `loudness` | Volumen promedio | float64 | Continua | dB |
| `mode` | Modalidad (1 mayor, 0 menor) | int64 | Nominal (binaria) | Código |
| `speechiness` | Presencia de palabra hablada | float64 | Continua | Índice (0-1) |
| `acousticness` | Probabilidad de ser acústica | float64 | Continua | Índice (0-1) |
| `instrumentalness` | Probabilidad de no tener voz | float64 | Continua | Índice (0-1) |
| `liveness` | Probabilidad de grabación en vivo | float64 | Continua | Índice (0-1) |
| `valence` | Positividad musical | float64 | Continua | Índice (0-1) |
| `tempo` | Velocidad | float64 | Continua | BPM |
| `time_signature` | Compás estimado | int64 | Discreta | Tiempos por compás |

El diccionario está definido en código en el notebook y se valida con `assert`: las 30 columnas y sus tipos coinciden con `top50.dtypes`.

### 3.3 Resumen de la preparación y limpieza (EV05 a EV07)

| Evidencia | Acción | Resultado |
|---|---|---|
| EV05/EV06 – Diagnóstico | Se identificaron fechas como texto, varios artistas por celda, `previous_rank = -1` en Charts y la ausencia de una columna de género | Tabla de hallazgos en `reports/data_quality_findings.csv` |
| EV07 – Limpieza | Filtro de Colombia y 2024; conversión de fechas con `pd.to_datetime()`; exclusión de 3 fechas con canciones repetidas y puestos vacíos (14, 16 y 18 de marzo) | 17.461 → **17.300 filas** (346 días × 50 posiciones) |
| EV07 – Estructuración | Columnas `main_artist` y `artist_count`; unión con la tabla de géneros de 186 artistas; pipeline con `pipe()` y 15 reglas `assert` | 5 datasets en `data/processed/` |
| EV09 – Verificación final | 0 nulos, 0 posiciones duplicadas por fecha, franjas que suman 17.300 | Dataset listo para el análisis |
| EV09 – Ajuste de calidad | 98 de 428 canciones (22,9 %), con 3.050 apariciones, tenían `popularity = 0`; se trataron como valor faltante disfrazado | Media de popularidad corregida: 64,62 (mediana 64,50) |

---

## 4. Metodología

### 4.1 Técnicas y herramientas

- **Python 3.12** en un entorno virtual (`venv`), con **Pandas** para la manipulación y **Matplotlib 3.11.2** para las gráficas (sin Seaborn).
- **Dos unidades de análisis:**
  - **apariciones** (17.300 filas = canción × día) para géneros y artistas, porque la pregunta trata de la frecuencia en el ranking;
  - **canciones únicas** (428, una por `spotify_id`) para las características musicales, para que una canción que estuvo muchos días no pese más en los promedios.
- **Análisis univariado:**
  - media, mediana, desviación estándar, rango, cuartiles y rango intercuartílico con `describe()`;
  - frecuencias absolutas y relativas con `value_counts()`.
- **Análisis bivariado:**
  - `crosstab()` normalizado por franja;
  - `pivot_table()` para la evolución mensual;
  - `groupby().agg()` por género;
  - correlación de Pearson con `corr()`.
- **Valores atípicos:** regla del rango intercuartílico (Q1 − 1,5·IQR, Q3 + 1,5·IQR).
- **Validaciones:** sentencias `assert` en el notebook (diccionario, suma de géneros igual a la EV07, franjas y meses que suman 100 %).
- **Versionamiento:** Git y GitHub, rama `feature/analytical-report`, con un commit por avance.

### 4.2 Uso de la inteligencia artificial

Se usó **Claude (Claude Opus 5.5, Anthropic)** como apoyo en todos los apartados. Cada prompt quedó registrado en [`prompts.md`](../prompts.md) con la técnica aplicada, la evidencia y la verificación.

- **Técnicas de prompting aplicadas (10):**
  - rol;
  - contexto estructurado;
  - delimitadores;
  - encadenamiento de prompts;
  - refinamiento iterativo;
  - generación de alternativas;
  - restricciones;
  - formato de salida;
  - few-shot;
  - autoverificación.
- **Cómo se verificó lo que generó la IA:**
  - se ejecutó todo el código (Restart + Run All);
  - se contrastó cada cifra con las salidas del notebook;
  - se comprobaron las funciones en la documentación oficial (por ejemplo, `tick_labels` en `boxplot`);
  - se revisaron las referencias en sus páginas oficiales.
- **Errores de la IA detectados y corregidos:**
  - el diccionario omitía el valor `revisar` de `genre_confidence` (391 filas);
  - el primer cálculo de popularidad incluía 98 ceros, lo que bajaba la media a 49,8.

  En ambos casos el error se detectó al revisar las salidas del notebook.
- **Uso responsable:** el dataset es público y no contiene datos personales. Las decisiones de análisis las tomó el aprendiz: tratar los ceros como faltantes, contar géneros por apariciones, elegir la Figura 4 y conservar los atípicos.

---

## 5. Resultados

### 5.1 Análisis univariado

**Medidas descriptivas de las canciones únicas** (popularidad sin valores 0, n = 330; demás variables, n = 428):

| Variable | Media | Mediana | Desv. estándar | Mínimo | Máximo | Rango | IQR |
|---|---|---|---|---|---|---|---|
| Popularidad (0-100) | 64,615 | 64,500 | 17,687 | 1,000 | 100,000 | 99,000 | 22,000 |
| Duración (min) | 3,349 | 3,196 | 0,778 | 1,510 | 9,251 | 7,741 | 0,868 |
| Danceability (0-1) | 0,728 | 0,744 | 0,108 | 0,364 | 0,924 | 0,560 | 0,129 |
| Energy (0-1) | 0,685 | 0,698 | 0,126 | 0,162 | 0,970 | 0,808 | 0,177 |
| Valence (0-1) | 0,667 | 0,690 | 0,213 | 0,039 | 0,981 | 0,942 | 0,321 |
| Tempo (BPM) | 120,910 | 107,039 | 32,623 | 74,626 | 204,474 | 129,848 | 45,827 |

Las canciones del Top 50 son muy bailables y enérgicas, con poca dispersión, lo que indica un perfil musical bastante homogéneo. La duración típica es de unos 3,2 minutos. El tempo es la variable más dispersa.

**Contenido explícito:** 164 de las 428 canciones (38,32 %) tienen letra explícita y 264 (61,68 %) no.

![Figura 1](figures/genre_share.png)

**Figura 1.** Participación de cada género en el Top 50 de Spotify Colombia (2024).
*Interpretación:* el urbano latino (79,82 %) domina la gráfica: casi 4 de cada 5 apariciones correspondieron a este género. Le siguen el regional mexicano (6,05 %), el pop (4,55 %) y la popular colombiana (2,86 %); los demás géneros tienen menos del 2 % cada uno y un 2,26 % queda sin clasificar. Esta figura responde directamente la pregunta analítica.

![Figura 2](figures/popularity_distribution.png)

**Figura 2.** Distribución de la popularidad de las canciones del Top 50 (2024, sin valores 0).
*Interpretación:* la mitad de las canciones tiene una popularidad entre 55 y 77, y la media (64,6) casi coincide con la mediana (64,5), por lo que no hay un sesgo fuerte. Antes de corregir los 98 ceros, la media era 49,8; el histograma permitió detectar ese problema de calidad.

![Figura 3](figures/top_artists.png)

**Figura 3.** Los 10 artistas con más apariciones en el Top 50 Colombia (2024).
*Interpretación:* Feid lidera con 3.041 apariciones, casi el doble que KAROL G (1.554), seguido de Blessd (1.160). Ocho de los 10 artistas son de urbano latino; las excepciones son Luis Alfonso (popular colombiana, 450) y Xavi (regional mexicano, 370). El dominio del género se apoya en varios artistas con presencia constante.

### 5.2 Análisis bivariado y por segmentos

![Figura 4](figures/genre_by_rank_band.png)

**Figura 4.** Composición por género de cada franja de posición del Top 50 Colombia (2024).
*Interpretación (subpregunta 2):* el peso del urbano latino aumenta a medida que se sube en el ranking: 97,69 % de los días en el número 1 y 86,18 % del Top 10, y menos en las franjas 11-25 y 26-50. Ninguno de los otros tres géneros principales llegó al número 1 (el 2,31 % restante corresponde a una canción sin clasificar), y todos tienen menos del 10 % en cada franja.

![Figura 5](figures/genre_monthly_trend.png)

**Figura 5.** Evolución mensual de la participación de los 4 géneros principales (2024).
*Interpretación (subpregunta 3):* el urbano latino se mantiene estable todo el año, entre 75,6 % (junio) y 82,9 % (abril), con un promedio mensual de 79,84 %. El regional mexicano baja de 14,8 % en enero a menos del 3 % desde agosto (mínimo 1,9 %). El pop alcanza su máximo (9,5 %) en noviembre y la popular colombiana el suyo (7,1 %) en junio.

**Perfil por género (subpregunta 5):** el urbano latino tiene 232 de las 428 canciones distintas (54,2 %), pero el 79,82 % de las apariciones: sus canciones permanecen más tiempo en el ranking. El tropical es el caso contrario: tiene 49 canciones, pero solo el 0,63 % de las apariciones. En bailabilidad (medias entre 0,638 y 0,744, sin contar "Otros") los géneros se parecen. La mayor diferencia está en la valencia: tropical (0,902), salsa (0,895) y vallenato (0,866) frente a urbano latino (0,610) y rap/hip hop (0,465).

![Figura 6](figures/popularity_by_genre.png)

**Figura 6.** Popularidad de las canciones por género (2024, sin valores 0; géneros con al menos 10 canciones).
*Interpretación:* el regional mexicano tiene la mediana de popularidad más alta (87) con poca dispersión, aunque solo con 15 canciones; le siguen el pop (76) y el urbano latino (72). El tropical (55) y las canciones sin clasificar (57) tienen las medianas más bajas. Que un género aparezca más no significa que cada una de sus canciones sea más popular. De las canciones de urbano latino, 79 no tienen popularidad válida, por eso n = 153.

![Figura 7](figures/danceability_vs_energy.png)

**Figura 7.** Bailabilidad frente a energía de las canciones del Top 50 (2024), r = 0,12.
*Interpretación:* todas las correlaciones entre las variables musicales son débiles (|r| ≤ 0,26). La más fuerte es negativa, entre `danceability` y `tempo` (−0,26), y la popularidad casi no se relaciona con ninguna característica (entre −0,18 y 0,10). Los puntos forman una nube sin patrón, y las canciones de urbano latino se mezclan con las de otros géneros. Las características de audio no explican por sí solas el dominio de un género.

### 5.3 Valores atípicos

Con la regla del IQR, los atípicos son pocos (entre 0 % y 3,6 % según la variable) y cambian poco las medias: la popularidad pasa de 64,615 a 66,667 y la duración de 3,349 a 3,276 minutos. La canción más larga ("VVS Switch", 9,25 minutos, sin clasificar) es un caso aislado. Como son valores posibles y no alteran las conclusiones, se conservan; por eso en la Figura 6 se compara la mediana, que es resistente a ellos.

---

## 6. Respuesta a la pregunta analítica y hallazgos clave

### 6.1 Respuesta a las subpreguntas

1. **Participación por género:** urbano latino 79,82 %, regional mexicano 6,05 %, pop 4,55 % y popular colombiana 2,86 %. Ningún otro género supera el 2 %, y un 2,26 % queda sin clasificar.
2. **Posiciones altas:** el urbano latino ocupa el 97,69 % de los días en el número 1 y el 86,18 % del Top 10. Ningún otro género principal llegó al número 1.
3. **Evolución mensual:** el urbano latino fue estable (entre 75,6 % y 82,9 %, promedio de 79,84 %). El regional mexicano bajó de 14,8 % a un mínimo de 1,9 %.
4. **Artistas:** Feid (3.041), KAROL G (1.554) y Blessd (1.160) encabezan la lista; 8 de los 10 primeros son de urbano latino.
5. **Popularidad y características:** hay pocas diferencias en bailabilidad y energía, y más en valencia. Las correlaciones son débiles (|r| ≤ 0,26), y la mediana de popularidad más alta es la del regional mexicano (87).

### 6.2 Respuesta a la pregunta analítica

**¿Qué géneros aparecen con más frecuencia en el Top 50 de Spotify Colombia durante 2024?** El **urbano latino**, con una diferencia muy amplia: concentra el **79,82 %** de las 17.300 apariciones registradas en 346 días, más de 13 veces el segundo género, el **regional mexicano (6,05 %)**, seguido del **pop (4,55 %)** y la **popular colombiana (2,86 %)**. Su dominio aumenta en las posiciones altas (**86,18 %** del Top 10 y **97,69 %** de los días en el número 1) y se mantiene todo el año, sin bajar del **75,6 %** en ningún mes. Además, sus 232 canciones (54,2 % de las 428 canciones distintas) permanecen más tiempo en el ranking que las de otros géneros.

### 6.3 Hallazgos clave

**H1. El urbano latino domina el Top 50.** Qué se encontró: casi 4 de cada 5 apariciones son de urbano latino. Evidencia: 79,82 % de las 17.300 apariciones (Figura 1). Qué implica: competir en el Top 50 de Colombia es, en la práctica, competir dentro de este género.

**H2. El dominio crece en las primeras posiciones.** Qué se encontró: cuanto más alta es la posición, mayor es el peso del urbano latino. Evidencia: 86,18 % del Top 10 y 97,69 % de los días en el número 1; ningún otro género principal llegó al número 1 (Figura 4). Qué implica: los otros géneros logran entrar al ranking, pero casi nunca llegan a la cima.

**H3. El dominio es estable, pero el regional mexicano pierde fuerza.** Qué se encontró: el urbano latino no depende de la temporada, mientras que el regional mexicano cae a lo largo del año. Evidencia: urbano latino entre 75,6 % y 82,9 % todos los meses; regional mexicano de 14,8 % en enero a un mínimo de 1,9 % (Figura 5). Qué implica: el peso del segundo género cambia durante el año, pero el del primero no.

**H4. Las canciones de urbano latino permanecen más tiempo en el ranking.** Qué se encontró: el género tiene la mitad de las canciones, pero cuatro quintas partes de las apariciones. Evidencia: 232 de 428 canciones (54,2 %) frente al 79,82 % de las apariciones; el tropical tiene 49 canciones, pero solo el 0,63 % de las apariciones; Feid suma 3.041 apariciones (Figuras 1 y 3). Qué implica: lo que hace fuerte al género es la permanencia, no solo la cantidad de lanzamientos.

**H5. Aparecer más no es lo mismo que ser más popular.** Qué se encontró: la popularidad no se relaciona con la frecuencia en el ranking ni con las características de audio. Evidencia: el regional mexicano tiene la mediana de popularidad más alta (87, con 15 canciones) frente a 72 del urbano latino (Figura 6), y todas las correlaciones son débiles (|r| ≤ 0,26; r = 0,12 en la Figura 7). Qué implica: las características de audio no explican por sí solas el éxito de un género; influyen factores que el dataset no mide.

---

## 7. Recomendaciones

Dirigidas a artistas, emisoras y organizadores de eventos, según el propósito del proyecto:

1. **Organizadores de eventos y emisoras: priorizar el urbano latino para públicos masivos durante todo el año** *(H1, H2, H3)*. Representa el 79,82 % de lo que más se escucha y su participación no baja del 75,6 % en ningún mes, así que no hace falta ajustarlo por temporada.
2. **Organizadores de eventos: usar la permanencia en el ranking como criterio para elegir artistas** *(H4)*. Artistas como Feid (3.041 apariciones), KAROL G (1.554) y Blessd (1.160) muestran presencia constante, no solo picos de un día. Las apariciones son un indicador más estable que una sola posición.
3. **Emisoras: aprovechar el regional mexicano a comienzos de año** *(H3)*. En enero tuvo su máximo (14,8 %), y desde agosto quedó por debajo del 3 %. Conviene confirmar este patrón con datos de otros años antes de convertirlo en regla.
4. **Artistas de otros géneros: apostar por nichos con audiencia fiel** *(H2, H5)*. El regional mexicano (mediana de popularidad 87) y el pop (76) tienen canciones muy populares aunque aparezcan menos. Competir por el número 1 contra el urbano latino es poco realista (97,69 % de los días), pero hay espacio en las franjas 11-50.

---

## 8. Limitaciones y próximos pasos

### 8.1 Limitaciones

- **Cobertura y sesgo de plataforma:** solo se analiza Spotify en Colombia; no incluye radio, YouTube ni otras plataformas, donde los hábitos de escucha pueden ser distintos.
- **Período:** solo 2024 y 346 días con datos confiables, no los 366 del año. No se pueden generalizar tendencias a otros años.
- **Calidad de la clasificación de géneros:** el género se asigna por artista principal y no por canción. La tabla de géneros se elaboró con apoyo de IA y su revisión está pendiente: 391 apariciones (2,26 %) quedan sin clasificar y 1.385 tienen confianza media o baja.
- **Popularidad:** 98 de las 428 canciones (22,9 %), con 3.050 apariciones, tienen popularidad 0 y se trataron como faltantes. No se conoce la causa; una hipótesis es un cambio de identificador o la falta de disponibilidad de la canción al recolectar los datos.
- **Variables faltantes:** el dataset no tiene número de reproducciones ni datos de los oyentes (edad, ciudad), así que se mide la presencia en el ranking y no el volumen de escucha.

### 8.2 Próximos pasos

1. Revisar y completar la tabla de géneros (artistas sin clasificar y con confianza media o baja) y recalcular los resultados.
2. Repetir el análisis con 2023 y 2025 para confirmar si los patrones son estables, sobre todo la caída del regional mexicano.
3. Incorporar el número de reproducciones de Spotify Charts para medir el volumen de escucha y no solo la presencia.
4. (Profundización) Probar estadísticamente si la popularidad difiere entre géneros, con una prueba no paramétrica como Kruskal-Wallis.

---

## 9. Referencias

Anthropic. (2026). *Claude* (versión Claude Opus 5.5) [Modelo de lenguaje de gran tamaño]. https://claude.ai

aasaniczka. (2024). *Top Spotify songs in 73 countries (daily updated)* [Conjunto de datos]. Kaggle. https://www.kaggle.com/datasets/asaniczka/top-spotify-songs-in-73-countries-daily-updated

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

McKinney, W. (2010). Data structures for statistical computing in Python. En S. van der Walt y J. Millman (Eds.), *Proceedings of the 9th Python in Science Conference* (pp. 56–61). https://doi.org/10.25080/Majora-92bf1922-00a

Spotify. (2024). *Weekly top songs Colombia: semana del 11 de enero de 2024* [Conjunto de datos]. Spotify Charts. https://charts.spotify.com/charts/view/regional-co-weekly/2024-01-11

Spotify for Developers. (s. f.). *Get track's audio features*. Spotify Web API Reference. https://developer.spotify.com/documentation/web-api/reference/get-audio-features
The pandas development team. (2026). *pandas-dev/pandas: Pandas* (Versión 3.1.0) [Software]. Zenodo. https://doi.org/10.5281/zenodo.3509134
