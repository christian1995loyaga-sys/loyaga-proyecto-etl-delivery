# Pipeline ETL e Inteligencia de Mercado — Food Delivery

Trabajo Práctico Integrador del módulo **Python para Análisis de Datos (ETL en Databricks)**.

**Autor:** Christian Loyaga · **Docente:** Ing. Christian Condori

## Descripción

Pipeline ETL construido en Databricks para analizar la oferta de restaurantes de la competencia en Estados Unidos y apoyar la decisión de expansión de una startup de delivery.

1. **Extract:** lectura con Pandas de los archivos CSV de restaurantes y menús (10 particiones) y perfilamiento de datos.
2. **Transform:** mapeo de rangos de precio, separación de direcciones, limpieza y casteo de precios, filtros de calidad, selección de restaurantes consolidados (más de 100 calificaciones) y cruce `INNER JOIN`.
3. **Load:** conversión a Spark y publicación como tabla Delta en Unity Catalog (`cursodataacademy.curso_python.master_food_data`).
4. **BI:** consultas Spark SQL y visualizaciones con Matplotlib y Seaborn.

## Estructura del repositorio

```
├── .databricks/
│   └── commit_outputs         # Permite versionar los resultados de los notebooks
├── Notebooks/
│   ├── NB_01_02_03.ipynb      # ETL completo + preguntas 1, 2 y 3
│   └── NB_04.ipynb            # Pregunta 4 (consulta la tabla de Unity Catalog)
├── restaurants.csv/           # Catálogo de restaurantes
├── restaurant-menus.csv/      # Menús particionados en 10 archivos
└── README.md
```

## Entorno y orden de ejecución

- **Plataforma:** Databricks (cómputo Serverless, Python 3.12) con Unity Catalog.
- **Librerías:** `os`, `pandas`, `numpy`, `matplotlib` y `seaborn` (agregada como dependencia del entorno del notebook).
- **Orden:** primero `NB_01_02_03.ipynb`, que crea la tabla en Unity Catalog; luego `NB_04.ipynb`, que la consulta.

## Fuente de datos

Dataset público *Uber Eats USA Restaurants and Menus* — Kaggle:
https://www.kaggle.com/datasets/ahmedshahriarsakib/uber-eats-usa-restaurants-menus

Este proyecto usa la versión provista en el repositorio del curso: el catálogo completo de restaurantes (63,469 registros) y una muestra de los menús (836,350 ítems en 10 archivos).

## Diccionario de datos

**`restaurants.csv`**

| Columna | Descripción |
|:--|:--|
| `id` | Identificador del restaurante |
| `position` | Posición del restaurante en los resultados de búsqueda |
| `name` | Nombre del restaurante |
| `score` | Calificación promedio de los clientes (1 a 5) |
| `ratings` | Cantidad de calificaciones recibidas |
| `category` | Categorías gastronómicas del restaurante |
| `price_range` | Rango de precios: `$` Económico, `$$` Moderadamente caro, `$$$` Caro, `$$$$` Muy caro |
| `full_address` | Dirección completa: calle, ciudad, estado y código postal |
| `zip_code` | Código postal |
| `lat` / `lng` | Latitud y longitud |

**`restaurant-menus.csv`**

| Columna | Descripción |
|:--|:--|
| `restaurant_id` | Identificador del restaurante (relación con `restaurants.id`) |
| `category` | Sección del menú |
| `name` | Nombre del plato |
| `description` | Descripción del plato |
| `price` | Precio en texto con sufijo `USD` |

## Principales hallazgos

| Pregunta | Resultado |
|:--|:--|
| 1. Penetración geográfica | Milwaukee (123) y Seattle (119) concentran la mayor cantidad de restaurantes consolidados. |
| 2. Oportunidad de precio | El mercado no es caro: el 67 % de los restaurantes es Económico y menos del 1 % es Caro; ninguno Muy caro cumple el criterio de consolidación. |
| 3. Precio por ciudad | Seattle es la ciudad más cara para comer (26 % más que Milwaukee), lo que implica pedidos de mayor valor; Milwaukee favorece un mayor volumen de pedidos. |
| 4. Precio vs. calidad | Pagar más no garantiza una mejor experiencia: los restaurantes económicos tienen la misma calificación que los más caros. |

## Consideraciones

- El 8.9 % de los restaurantes consolidados no tiene rango de precios en la fuente original y se reporta como *Sin información*.
- El segmento Caro cuenta con solo 4 restaurantes consolidados, por lo que su calificación promedio debe leerse con cautela.
