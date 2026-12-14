# Pipeline ETL e Inteligencia de Mercado — Food Delivery

Trabajo Práctico Integrador del módulo **Python para Análisis de Datos (ETL en Databricks)**.

**Autor:** Christian Loyaga · **Docente:** Ing. Christian Condori

## Descripción

Pipeline ETL construido en Databricks para analizar la oferta de restaurantes de la competencia en Estados Unidos y apoyar la decisión de expansión de una startup de delivery.

1. **Extract:** lectura con Pandas de los archivos CSV de restaurantes y menús (10 particiones).
2. **Transform:** perfilamiento, mapeo de rangos de precio, separación de direcciones, limpieza y casteo de precios, filtros de calidad y cruce `INNER JOIN`.
3. **Load:** conversión a Spark y publicación como tabla Delta en Unity Catalog (`cursodataacademy.curso_python.master_food_data`).
4. **BI:** consultas Spark SQL y visualizaciones con Matplotlib y Seaborn.

## Estructura del repositorio

```
├── Notebooks/
│   ├── NB_01_02_03.ipynb      # ETL completo + preguntas 1, 2 y 3
│   └── NB_04.ipynb            # Pregunta 4 (consulta la tabla de Unity Catalog)
├── restaurants.csv/           # Catálogo de restaurantes
├── restaurant-menus.csv/      # Menús particionados en 10 archivos
└── README.md
```

## Ejecución

1. Clonar el repositorio en Databricks como *Git folder*.
2. Ejecutar `Notebooks/NB_01_02_03.ipynb` (crea la tabla en Unity Catalog).
3. Ejecutar `Notebooks/NB_04.ipynb`.

## Principales hallazgos

| Pregunta | Resultado |
|:--|:--|
| Penetración geográfica | Milwaukee y Seattle concentran la mayor cantidad de restaurantes consolidados. |
| Oportunidad de precio | El 90 % de los restaurantes es Económico o Moderadamente caro. |
| Precio por ciudad | Seattle tiene el precio promedio por plato más alto (USD 11.98). |
| Precio vs. calidad | Un mayor precio no se traduce en mejor calificación. |

## Fuente de datos

Dataset público *Uber Eats USA Restaurants & Menus* — Kaggle:
https://www.kaggle.com/datasets/ahmedshahriarsakib/uber-eats-usa-restaurants-menus
