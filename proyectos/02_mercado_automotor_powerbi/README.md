# Tablero de Business Intelligence — Mercado Automotor (Power BI)

Dashboard interactivo desarrollado en **Power BI Desktop** para analizar el mercado de vehículos en Argentina, combinando modelado dimensional, medidas dinámicas en **DAX** y storytelling orientado a decisiones comerciales.

## Estructura del Reporte

El archivo [`TFI2_ModelosDeAutosMercadoLibreArgentina.pbix`](TFI2_ModelosDeAutosMercadoLibreArgentina.pbix) está organizado en **dos vistas complementarias** aplicando un tema ejecutivo personalizado ([`theme/Tema_MercadoAutomotor_Ejecutivo.json`](theme/Tema_MercadoAutomotor_Ejecutivo.json)):

### 1. Vista Rápida (Nivel Directivo)
- **Tarjetas KPI:** Publicaciones totales, Volumen del Mercado (USD), Precio Promedio y Modelos activos.
- **Visualizaciones clave:** Top Marcas, evolución de publicaciones por año de fabricación, distribución por canal (*Particulares vs. Concesionarias*), treemap por región y Mapa de Argentina.
- **Interactividad:** 3 segmentadores sincronizados con filtrado cruzado sobre todo el lienzo.

### 2. Análisis (Nivel Analítico)
- Distribución de publicaciones por modelo.
- Participación por tipo de combustible.
- Distribución por rango de precio / kilometraje y tabla de detalle interactiva.
- Conclusiones estratégicas de negocio integradas en el tablero.

## Modelado y DAX

- **ETL en Power Query:** Limpieza de tipos, normalización de categorías y creación de columnas condicionales (`Tipo_Vendedor` y `Rango_KM`).
- **Modelo Estrella (1:N):** Tabla de hechos de publicaciones vinculada con tabla de dimensión (`Dim_Marcas`) en relación 1 a varios con filtro único.
- **Métricas DAX:** Totalización de mercado (`SUM`), precio y kilometraje promedio (`AVERAGE`), conteos únicos de publicaciones y modelos (`DISTINCTCOUNT`), y brechas comparativas por canal (`CALCULATE`).

## Principales Insights

1. **Curva de depreciación:** El precio promedio desciende un **63%** entre vehículos con menos de 50.000 km (`USD 14.647`) y aquellos que superan los 150.000 km (`USD 5.447`).
2. **Prima de concesionarias (+38%):** Precio promedio de `USD 11.454` en concesionarias frente a `USD 8.278` en vendedores particulares.
3. **Retención de valor:** Las marcas japonesas (Honda y Toyota) y los vehículos con transmisión automática muestran la mayor resistencia a la depreciación.

## Archivos

- [`TFI2_ModelosDeAutosMercadoLibreArgentina.pbix`](TFI2_ModelosDeAutosMercadoLibreArgentina.pbix): Reporte interactivo de Power BI.
- [`theme/Tema_MercadoAutomotor_Ejecutivo.json`](theme/Tema_MercadoAutomotor_Ejecutivo.json): Tema JSON de diseño y paleta corporativa.
- [`data/df_original.csv`](data/df_original.csv): Dataset base del tablero.
- [`docs/consigna_tfi2.pdf`](docs/consigna_tfi2.pdf): Especificación del proyecto.
