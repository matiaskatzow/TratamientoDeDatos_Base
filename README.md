# Portfolio de Analítica de Datos & Business Intelligence

Repositorio de proyectos aplicados y prácticas de análisis de datos desarrollados en **Python** y **Power BI** bajo metodología **CRISP-DM**, abarcando el ciclo completo del dato: extracción, limpieza y normalización (ETL), análisis exploratorio (EDA), modelado predictivo, modelado dimensional en estrella y visualización ejecutiva (storytelling de datos).

**Autor:** Matías Lahorca — Estudiante de Bioingeniería (UNAJ)  
**Contacto:** [LinkedIn](https://linkedin.com/in/matias-lahorca-b3b9a631b) · [GitHub](https://github.com/matiaskatzow)

---

## Proyectos Principales

| Proyecto | Enfoque | Stack Principal | Carpeta |
| :--- | :--- | :--- | :--- |
| **1. Mercado Automotor (Python & ML)** | Limpieza automatizada de 10.191 publicaciones reales (MercadoLibre Argentina), normalización ARS/USD, poda de outliers (IQR) y Regresión Lineal comparativa. | `Python` `Pandas` `NumPy` `Matplotlib` `Scikit-learn` | [proyectos/01_mercado_automotor_python_ml](proyectos/01_mercado_automotor_python_ml/) |
| **2. Dashboard de BI — Mercado Automotor** | Transformación en Power Query, modelo dimensional 1:N, medidas DAX dinámicas y tablero interactivo de dos niveles (Directivo y Analítico) con tema ejecutivo personalizado. | `Power BI` `Power Query` `DAX` | [proyectos/02_mercado_automotor_powerbi](proyectos/02_mercado_automotor_powerbi/) |

### Hallazgos Destacados

- **Impacto de la calidad del dato en ML:** La limpieza de duplicados, exclusión de vehículos 0 km y remoción de outliers por modelo (criterio IQR) estabilizó modelos inicialmente inutilizables (Volkswagen Gol pasó de `R² = -8,27%` a `R² = 14,25%`) y llevó la varianza explicada de la **Ford Ecosport** a **`R² = 62,53%`** con menor error absoluto (MAE).
- **Depreciación por kilometraje:** El valor promedio cae un **63%** entre unidades seminuevas (`< 50.000 km`, USD 14.647) y unidades de alto uso (`+150.000 km`, USD 5.447).
- **Prima de precio por canal (+38%):** Las publicaciones de concesionarias promedian **USD 11.454** frente a **USD 8.278** en particulares, reflejando el valor asociado a garantía, financiación y acondicionamiento.

---

## Prácticas Aplicadas

Además de los proyectos integradores, el repositorio organiza los datasets, modelos y consignas de prácticas específicas en [`practicas/`](practicas/):

- **Sensores de planta industrial:** Estructura inicial y diagnóstico de registros temporales (`practica_01_sensores_planta`).
- **Pozos petroleros (EDA y calidad de datos):** Detección de nulos, anomalías de presión/vibración y estadística descriptiva sobre 3.000 registros (`practica_03_pozos_petroleros_eda`).
- **Macroeconomía global (OWID):** Integración de series temporales (`merge`/`pivot`) para analizar correlación entre PBI per cápita, felicidad y expectativa de vida (`practica_04_owid_macroeconomia`).
- **BI y DAX sobre pozos petroleros:** ETL en Power Query, tabla calendario 1:N y medidas DAX comparativas (`practica_05_06_powerbi_pozos`).

---

## Estructura del Repositorio

```text
TratamientoDeDatos_Base/
├── README.md
├── .gitignore
├── proyectos/
│   ├── 01_mercado_automotor_python_ml/
│   │   ├── README.md
│   │   ├── analisis_mercado_automotor.py
│   │   └── data/
│   │       ├── raw/CarPublicactions.csv
│   │       └── processed/df_modelos_aptos_limpio.csv
│   └── 02_mercado_automotor_powerbi/
│       ├── README.md
│       ├── TFI2_ModelosDeAutosMercadoLibreArgentina.pbix
│       ├── theme/Tema_MercadoAutomotor_Ejecutivo.json
│       ├── data/df_original.csv
│       └── docs/consigna_tfi2.pdf
└── practicas/
    ├── README.md
    ├── practica_01_sensores_planta/
    ├── practica_03_pozos_petroleros_eda/
    ├── practica_04_owid_macroeconomia/
    └── practica_05_06_powerbi_pozos/
```

---

## Cómo Reproducir

- **Proyecto Python (`01_mercado_automotor_python_ml`):**
  ```bash
  pip install pandas numpy matplotlib seaborn scikit-learn
  python proyectos/01_mercado_automotor_python_ml/analisis_mercado_automotor.py
  ```
- **Tableros Power BI (`.pbix`):** Abrir directamente con **Power BI Desktop** (Windows).
