# Actividad 2 — Análisis de datos con Pandas

**Curso:** TC5053 — Ciencia y analítica de datos
**Programa:** Maestría en Inteligencia Artificial Aplicada (MNA), Tecnológico de Monterrey
**Profesora:** Grettel Barceló Alonso
**Autor:** Jorge Hernández Montero (A01733616)

## Descripción

Análisis exploratorio de datos meteorológicos registrados cada 10 minutos durante todo el año 2020 en una estación del Instituto *Max Planck* (Alemania). El objetivo es aplicar los principios y operaciones fundamentales de los `DataFrames` de pandas: carga y limpieza, conversión de tipos, detección de duplicados y huecos temporales, agregaciones diarias y mensuales, estadísticas descriptivas, visualización con histogramas y transformaciones de estructura (`groupby`, `pivot_table`, `melt`, `stack`).

## Contenido del repositorio

```
Actividad2-AnalisisPandas/
├── Actividad2AnalisisPandas.ipynb   # Libreta resuelta y ejecutada
├── cleaned_weather.csv              # Dataset (52 696 mediciones × 13 columnas)
├── requirements.txt                 # Dependencias mínimas
├── .gitignore
└── README.md
```

## Cómo ejecutar

1. Clonar el repositorio y entrar a la carpeta.
2. (Opcional) Crear un entorno virtual:
   ```bash
   python -m venv .venv
   source .venv/bin/activate      # Linux / macOS
   .venv\Scripts\activate         # Windows
   ```
3. Instalar dependencias:
   ```bash
   pip install -r requirements.txt
   ```
4. Abrir la libreta:
   ```bash
   jupyter notebook Actividad2AnalisisPandas.ipynb
   ```
   Y ejecutar todas las celdas en orden (`Cell ▸ Run All`).

> La libreta lee `cleaned_weather.csv` con ruta relativa, por lo que el archivo debe permanecer en la misma carpeta que la libreta.

## Estructura del análisis

| # | Tema | Resultado clave |
|---|------|-----------------|
| 1 | Carga y exploración inicial | 52 696 × 13, sin valores `NaN` |
| 2 | Tipos de datos y datetime | `medicion` → `datetime64`, columnas auxiliares `fecha` y `hora` |
| 3 | Valores únicos y duplicados | Registro duplicado en `2020-05-12 06:00:00` (eliminado) |
| 4 | Mediciones faltantes | Huecos en `2020-01-01` (1) y `2020-05-29` (9). Se descarta `2021-01-01` |
| 5 | Indicadores diarios (máx) | Máx. precipitación 11.2 mm el 16-jun-2020; tres días más ventosos en febrero; 5 días con HR > 90 % y T > 30 °C |
| 6 | Estadísticas descriptivas | σ vapor ≈ 4.57; mediana presión = 993.3 mbar; Q3 duración_lluvia = 600 s |
| 7 | Histogramas | Distribuciones de los 12 indicadores diarios |
| 8 | Indicadores mensuales (`groupby`) | Promedios mensuales de humedad, temperatura y viento |
| 9 | Mensuales con `pivot_table` + Thom | Índice de calor máximo en agosto (~48.9), mínimo en febrero (~28.0) |
| 10 | `melt()` vs `stack()` | `melt` → `DataFrame` plano controlado; `stack` → `Series` con `MultiIndex` |

## Fuente de los datos

Subconjunto del dataset **Weather: Long-term Time Series Forecasting** publicado en Kaggle
([alistairking/weather-long-term-time-series-forecasting](https://www.kaggle.com/datasets/alistairking/weather-long-term-time-series-forecasting)),
proveniente de las mediciones del *Max-Planck-Institut für Biogeochemie* en Jena, Alemania.

## Declaración de uso de IA

Anthropic. (2026). *Claude Opus 4.7* [Modelo de lenguaje grande], utilizado únicamente para resolver dudas puntuales durante el desarrollo de la actividad. https://www.anthropic.com/
