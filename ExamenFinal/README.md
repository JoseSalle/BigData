# Calidad del espacio verde — Incidencias de parques y árboles en NYC (2025)

Proyecto del 3er parcial · Tópicos de Big Data · Grupo 512 · Ago–Dic 2026
Área: Clima y ambiente

## Integrantes

| Nombre | Matrícula | Rol |
|---|---|---|
| José Alberto Vargas Chavez | 81668 | Presentación, dashboard y repositorio |
| César Alberto Cázares Chaván | 82196 | Notebook en Databricks |

## Problema

¿Qué patrones muestran las incidencias de mantenimiento de parques y árboles durante 2025?

Periodo: registros con `created_date` del 01/01/2025 al 31/12/2025.

## Fuentes de datos

| Fuente | Enlace | Filtro |
|---|---|---|
| NYC 311 Service Requests — Parques | https://data.cityofnewyork.us/d/erm2-nwe9 | `agency = 'DPR'` y tipo *Maintenance or Facility*, *Animal in a Park* o *Violation of Park Rules* |
| NYC 311 Service Requests — Árboles | https://data.cityofnewyork.us/d/erm2-nwe9 | `agency = 'DPR'` y tipo *Damaged Tree*, *Overgrown Tree/Branches*, *Dead/Dying Tree*, *Root/Sewer/Sidewalk Condition*, *Illegal Tree Damage*, *Wood Pile Remaining*, *Uprooted Stump* o *New Tree Request* |

## Visualizaciones

1. Reportes mensuales
2. Reportes por distrito
3. Principales categorías
4. Comparación parques frente a árboles

## Dashboard

- Tableau Public: https://public.tableau.com/app/profile/sss.sss7207/viz/CalidaddelespacioverdeNYC2025/Dashboard1
- Libro de Tableau: `dashboard/CalidadEspacioVerde_NYC2025.twbx` · Captura: `dashboard/dashboard.png`
- Construido con `data/tableau/hechos_incidencias.csv`. Filtros de fuente, borough y mes aplicados a las 4 gráficas; al hacer clic en un borough se filtra todo el dashboard.
- El filtro de borough excluye por defecto los 37 reportes sin borough especificado (110,818 de 110,855).

![Dashboard](dashboard/dashboard.png)

## Arquitectura

API de NYC Open Data → Databricks (Unity Catalog: capas Bronze, Silver y Gold en tablas Delta; PySpark y SQL) → CSV exportados → Tableau.

## Estructura

```
ExamenFinal/
├── notebooks/        Notebook de Databricks con todo el flujo
├── data/tableau/     CSV exportados desde Databricks para Tableau
├── dashboard/        Libro de Tableau (.twbx) y captura del dashboard
├── presentacion/     Presentación del proyecto (PDF)
├── requirements.txt  Dependencias del notebook
└── README.md
```

## Cómo ejecutar

1. En Databricks, clonar este repositorio como carpeta Git (*Workspace → Create → Git folder*).
2. Abrir `ExamenFinal/notebooks/` y ejecutar el notebook completo (*Run all*).
3. Si el cómputo no tiene salida a internet (Databricks Free Edition), el notebook usa el plan B: subir los 24 CSV mensuales de la API (`parques_2025_MM.csv` y `arboles_2025_MM.csv`, descargados con el código de la sección 4) a la raíz del volumen `/Volumes/espacio_verde_nyc/bronze/archivos_origen/` (*Catalog → Upload to this volume*) y volver a ejecutar *Run all*. El volumen lo crea el propio notebook en la sección 3.
4. Los CSV para Tableau quedan en `ExamenFinal/data/tableau/`.
5. Abrir `ExamenFinal/dashboard/` en Tableau Public o Tableau Desktop.
