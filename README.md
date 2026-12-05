# Géneros musicales en el Top 50 de Spotify Colombia 2024

Proyecto de ciencia de datos del programa **Tecnólogo en Análisis y Desarrollo de Software (SENA)**, guía GA1-220501094-01.

| | |
|---|---|
| **Aprendiz** | Jeferson Estiven Vargas |
| **Ficha** | 3169901 |
| **Evidencia final** | GA1-220501094-01-AA1-EV09 – Informe analítico con apoyo de inteligencia artificial |
| **Versión** | `v1.0.0` |

## Descripción

El proyecto identifica qué estilos musicales dominan lo que más se escucha en Colombia, para que **artistas, emisoras y organizadores de eventos** tomen decisiones basadas en datos. Se analizan las 17.300 apariciones del Top 50 diario de Spotify Colombia en 2024 (346 días × 50 posiciones), con un análisis de tipo **descriptivo**.

**Pregunta analítica:**

> ¿Qué géneros musicales aparecen con más frecuencia en el Top 50 diario de Spotify Colombia durante 2024?

## Resultados

El **urbano latino** domina con amplia ventaja: concentra el **79,82 %** de las apariciones, más de 13 veces el segundo género, el regional mexicano (6,05 %). Le siguen el pop (4,55 %) y la popular colombiana (2,86 %).

![Participación de cada género en el Top 50 de Spotify Colombia 2024](reports/figures/genre_share.png)

Su dominio aumenta en las primeras posiciones: ocupa el **86,18 %** del Top 10 y el **97,69 %** de los días en el número 1.

![Composición por género de cada franja de posición](reports/figures/genre_by_rank_band.png)

**Hallazgos principales:**
- El dominio del urbano latino es estable todo el año: entre 75,6 % y 82,9 % mensual.
- El regional mexicano cae de 14,8 % en enero a un mínimo de 1,9 %.
- Las canciones de urbano latino permanecen más tiempo en el ranking: son el 54,2 % de las canciones distintas, pero el 79,82 % de las apariciones.
- Aparecer más no equivale a ser más popular, y las características de audio no explican el éxito de un género (|r| ≤ 0,26).

El análisis completo, con las 7 figuras, los hallazgos, las recomendaciones y las limitaciones, está en el [informe analítico](reports/analytical_report.md) ([versión PDF](reports/analytical_report.pdf)).

## Estructura del repositorio

```
proyecto-spotify-colombia/
├── README.md
├── prompts.md                          ← bitácora de prompts (EV09)
├── .gitignore
├── requirements.txt
├── data/
│   ├── raw/
│   │   ├── artist_genres.csv           ← géneros de los 186 artistas principales
│   │   └── regional-co-weekly-2024-01-11.csv   ← Spotify Charts (validación)
│   └── processed/
│       ├── top50_co_2024_clean.csv     ← dataset consolidado (17.300 × 30)
│       ├── charts_co_weekly_2024-01-11_clean.csv
│       ├── genre_summary.csv
│       ├── genre_monthly_share.csv
│       └── artist_summary.csv
├── notebooks/
│   ├── data_quality.ipynb              ← EV05/EV06: diagnóstico de calidad
│   ├── data_preparation.ipynb          ← EV07: limpieza y estructuración
│   └── analytical_report.ipynb         ← EV09: análisis e informe
└── reports/
    ├── data_quality.md
    ├── data_quality_findings.csv
    ├── main_artists.csv
    ├── analytical_report.md
    ├── analytical_report.pdf
    └── figures/                        ← 7 figuras del informe
```

## Cómo reproducir el análisis

**Requisitos:** Python 3.12 y Git. Los comandos son para Git Bash en Windows.

1. Clona el repositorio y entra en la carpeta:

   ```bash
   git clone https://github.com/jeferson-estiven-vargas/proyecto-spotify-colombia.git
   cd proyecto-spotify-colombia
   ```

2. Crea y activa un entorno virtual:

   ```bash
   python -m venv venv
   source venv/Scripts/activate
   ```

   En macOS o Linux, el segundo comando es `source venv/bin/activate`.

3. Instala las dependencias:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Abre `notebooks/analytical_report.ipynb` en VS Code o Jupyter, selecciona el kernel del `venv` y ejecuta **Restart + Run All**. El notebook lee los datos de `data/processed/` con rutas relativas y vuelve a generar las figuras en `reports/figures/`.

**Nota sobre los datos originales:** el archivo de Kaggle (`universal_top_spotify_songs.csv`) no se incluye en el repositorio por su tamaño. Solo hace falta para volver a ejecutar `notebooks/data_preparation.ipynb`. Descárgalo de [Kaggle](https://www.kaggle.com/datasets/asaniczka/top-spotify-songs-in-73-countries-daily-updated) y guárdalo en `data/raw/`. El análisis final (`analytical_report.ipynb`) no lo necesita.

## Uso de inteligencia artificial

El proyecto se desarrolló con apoyo de **Claude (Claude Opus 5.5, Anthropic)**. Cada prompt quedó registrado en la [bitácora de prompts](prompts.md), con la técnica aplicada, la evidencia y la verificación. Se aplicaron las 12 técnicas del catálogo, y todo el código, las cifras y las referencias generadas con IA se verificaron contra las salidas del notebook y las fuentes oficiales.

## Fuentes de datos

- asaniczka. (2024). *Top Spotify songs in 73 countries (daily updated)* [Conjunto de datos]. Kaggle.
- Spotify. (2024). *Weekly top songs Colombia: semana del 11 de enero de 2024* [Conjunto de datos]. Spotify Charts.

## Video de presentacion del proyecto
|-- https://drive.google.com/file/d/15BG71LVTmgUoMZckLaf_CfpSAuRpEf-C/view?usp=sharing --| 
(se subio en drive porque el video era muy pesado en youtube)