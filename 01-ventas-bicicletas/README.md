# 01 · Rentabilidad de una empresa de venta de bicicletas

> Estado: en construcción · ✅ Limpieza de datos · ⏳ Análisis · ⏳ Conclusiones

**Herramientas:** Python (pandas, matplotlib) · Excel

## Pregunta de negocio
¿Dónde gana dinero realmente la empresa y qué debería priorizar, el volumen de bicicletas o el margen de los accesorios, según país y segmento de clientes?

## Datos
- **Fuente:** conjunto de datos público y ficticio de ventas de bicicletas (Kaggle), tomado de [este repositorio](https://github.com/ine-rmotr-curriculum/FreeCodeCamp-Pandas-Real-Life-Example). Una muestra de este mismo conjunto se usó en el curso *Data Analytics Essentials* de Cisco Networking Academy.
- **Tamaño:** 113.036 ventas entre 2011 y 2016, en 6 países, 3 categorías, 17 subcategorías y 130 productos.
- **Archivos:**
  - `data/raw/sales_data.csv`: datos originales, sin modificar.
  - `data/processed/ventas_limpias.csv`: datos limpios, generados por el notebook 01.

## Metodología
1. **Limpieza y preparación** → [`notebooks/01_limpieza_datos.ipynb`](notebooks/01_limpieza_datos.ipynb)
2. Análisis de rentabilidad por categoría, país y segmento de clientes *(próximamente)*
3. Conclusiones y recomendaciones *(próximamente)*

## Hallazgos de la limpieza
- Se eliminaron **1.000 filas duplicadas**, que cambiaban los totales en un 0,5%.
- El ingreso real es igual o menor que el precio de lista: hay **descuentos de 0% a 27%**. Se agregaron las columnas `Ingreso_Lista` y `Descuento_Pct`.
- **58 ventas tienen pérdida** por descuentos que dejaron el precio por debajo del costo. Se conservan.
- **2011 y 2012 solo tienen bicicletas**; los accesorios y la ropa empiezan en 2013.
- **2015 y 2016 son copias de 2013 y 2014** en más del 99% de las ventas, con las cantidades modificadas. Además, 2014 y 2016 solo llegan hasta julio.

## Limitaciones
- Los datos son ficticios, y parte de ellos fueron duplicados artificialmente. Por eso **no se sacan conclusiones sobre crecimiento en el tiempo**.
- El análisis compara categorías, países y segmentos con las ventas de **2013 en adelante**, cuando ya existen las tres categorías.

## Resultados y conclusiones
_Por completar._

## Estructura de la carpeta
```
01-ventas-bicicletas/
├── data/
│   ├── raw/         datos originales
│   └── processed/   datos limpios
├── notebooks/       análisis en Python
└── reportes/        gráficos y archivos finales
```
