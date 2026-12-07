# Análisis del Mercado Automotor: Limpieza, EDA y Regresión Lineal

Pipeline reproducible en **Python** para el saneamiento, exploración estadística y modelado predictivo de precios de vehículos usados publicados en **MercadoLibre Argentina**.

## Objetivo e Hipótesis

1. **Relación inversa kilometraje–precio:** Evaluar si existe una correlación lineal negativa y significativa entre el desgaste medido por kilometraje (`km`) y el precio unificado en dólares (`price_usd`).
2. **Sensibilidad por segmento:** Contrastar el poder explicativo del kilometraje en modelos de distintos segmentos (Volkswagen Gol, Ford Ecosport y Volkswagen Vento).

## Pipeline de Tratamiento de Datos

1. **Ingesta:** Carga de **10.191 publicaciones** y 25 columnas desde `data/raw/CarPublicactions.csv`.
2. **Estandarización monetaria y tipado:** Conversión unificada de precios `ARS → USD` (tipo de cambio de referencia del portal de origen: `$1.175 ARS/USD`) y extracción numérica de `km` mediante expresiones regulares (`Regex`).
3. **Auditoría de calidad:** Verificación de valores nulos, eliminación de **9 registros duplicados** por `id`, reglas de negocio temporales (`1970 ≤ car_year ≤ 2024`), normalización textual y exclusión de vehículos 0 km (`condition == 'Usado'`).
4. **Representatividad y outliers:** Selección de **25 modelos representativos** (> 200 observaciones por modelo) y remoción de valores atípicos mediante criterio **IQR (Tukey)** aplicado de forma independiente por modelo.
5. **Modelado y evaluación:** Partición Train/Test (`80/20`) y entrenamiento de modelos de **Regresión Lineal Simple** con y sin outliers, evaluados con correlación de Pearson, **R²** y **MAE**.
6. **Exportación:** Generación del dataset saneado en `data/processed/df_modelos_aptos_limpio.csv` listo para análisis en Business Intelligence.

## Resultados Clave

| Indicador | Dataset Inicial (Crudo) | Dataset Final (Saneado) |
| :--- | :--- | :--- |
| **Volumen** | 10.191 filas · 25 columnas | 6.022 publicaciones únicas saneadas |
| **Cobertura de modelos** | 62 modelos (muchos con baja muestra) | 25 modelos representativos |
| **Desempeño Gol (R²)** | `-8,27%` (con outliers) | `14,25%` (sin outliers) |
| **Desempeño Ecosport (R²)** | Distorsionado por valores extremos | **`62,53%`** (sin outliers) |

## Archivos

- [`analisis_mercado_automotor.py`](analisis_mercado_automotor.py): Script completo del pipeline (compatible con ejecución local y Google Colab).
- [`data/raw/CarPublicactions.csv`](data/raw/CarPublicactions.csv): Dataset original crudo.
- [`data/processed/df_modelos_aptos_limpio.csv`](data/processed/df_modelos_aptos_limpio.csv): Dataset limpio exportado.
