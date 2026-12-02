# Calidad del espacio verde — Incidencias de parques y árboles en NYC (2025)

Proyecto del 3er parcial · Tópicos de Big Data · Grupo 512 · Ago–Dic 2026

**Integrantes:** José Alberto Vargas Chavez (81668) · César Alberto Cázares Chaván (82196)

## Problema

¿Qué patrones muestran las incidencias de mantenimiento de parques y árboles en Nueva York durante 2025?

## Fuentes de datos

NYC Open Data, 311 Service Requests (https://data.cityofnewyork.us/d/erm2-nwe9), registros del 01/01/2025 al 31/12/2025 de la agencia DPR, separados en dos fuentes por tipo de queja:

- **Parques:** Maintenance or Facility, Animal in a Park, Violation of Park Rules.
- **Árboles:** Damaged Tree, Overgrown Tree/Branches, Dead/Dying Tree, Root/Sewer/Sidewalk Condition, Illegal Tree Damage, Wood Pile Remaining, Uprooted Stump, New Tree Request.

## Solución

API de NYC Open Data → Databricks (Unity Catalog, capas Bronze, Silver y Gold en tablas Delta; PySpark y SQL) → CSV → Tableau.

## Dashboard

https://public.tableau.com/app/profile/sss.sss7207/viz/CalidaddelespacioverdeNYC2025/Dashboard1

![Dashboard](dashboard/dashboard.png)

## Contenido

```
ExamenFinal/
├── notebooks/        Notebook de Databricks (.ipynb y .html con resultados)
├── data/tableau/     CSV exportados de la capa Gold
├── dashboard/        Libro de Tableau (.twbx) y captura
├── presentacion/     Presentación del proyecto
└── requirements.txt  Dependencias del notebook
```

## Cómo ejecutar

1. En Databricks, clonar este repositorio como carpeta Git y abrir `ExamenFinal/notebooks/`.
2. Ejecutar el notebook completo (*Run all*). Si el cómputo no tiene salida a internet (Databricks Free Edition), subir los 24 CSV mensuales de la API al volumen `/Volumes/espacio_verde_nyc/bronze/archivos_origen/` y volver a ejecutar.
3. Los CSV para Tableau quedan en `ExamenFinal/data/tableau/`; el libro de Tableau está en `ExamenFinal/dashboard/`.
