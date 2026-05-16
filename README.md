# Reto Power BI - Ventas, Vendedores, Productos y Objetivos

## Descripción del proyecto

Este proyecto corresponde a un reto práctico de Power BI en el que se trabaja con varios ficheros Excel relacionados con ventas, vendedores, productos y objetivos comerciales.

El objetivo principal del ejercicio es cargar, transformar y preparar los datos en Power BI para construir un modelo de datos limpio, organizado y orientado al análisis.

Para ello, se ha creado una tabla principal de hechos, `Ventas`, y varias tablas de apoyo o dimensiones: `Vendedores`, `Productos` y `Objetivos`.

El proyecto se ha desarrollado aplicando transformaciones en Power Query, creación de relaciones entre tablas y medidas DAX básicas para analizar el cumplimiento de ventas frente a objetivos.

---

## Objetivos del reto

Los objetivos principales del reto son:

- Conectarse a los ficheros de datos proporcionados.
- Generar las tablas necesarias en Power BI:
  - Ventas
  - Vendedores
  - Productos
  - Objetivos
- Limpiar y transformar los datos desde Power Query.
- Eliminar campos innecesarios para construir un modelo más eficiente.
- Diferenciar entre tabla de hechos y tablas de dimensiones.
- Crear una columna de antigüedad en la tabla de vendedores.
- Sustituir el concepto de `Gerencia Comercial` por `Región`.
- Crear una columna de fecha en la tabla de objetivos a partir del mes y el año.
- Crear medidas básicas para analizar ventas, objetivos y cumplimiento.
- Guardar el archivo `.pbix` y subirlo a GitHub.

---

## Herramientas utilizadas

- Power BI Desktop
- Power Query
- DAX
- Microsoft Excel
- GitHub
- GitHub Desktop

---

## Ficheros utilizados

Los ficheros utilizados para el proyecto son:

```text
1 - Ventas.xlsx
2 - Vendedores 2017.xlsx
2 - Vendedores 2018.xlsx
2 - Vendedores 2019.xlsx
2 - Vendedores 2020.xlsx
2 - Productos.xlsx
4 - Objetivos.xlsx
```

---

## Estructura del repositorio

```text
reto-powerbi-ventas-objetivos/
│
├── README.md
│
├── powerbi/
│   └── reto_powerbi_ventas_vendedores_objetivos.pbix
│
└── data/
    ├── 1 - Ventas.xlsx
    ├── 3 - Productos.xlsx
    ├── 4 - Objetivos.xlsx
    │
    └── 2 - Vendedores/
        ├── 2 - Vendedores 2017.xlsx
        ├── 2 - Vendedores 2018.xlsx
        ├── 2 - Vendedores 2019.xlsx
        └── 2 - Vendedores 2020.xlsx
```

---

## Tablas generadas

En Power BI se han generado las siguientes tablas:

| Tabla | Tipo | Descripción |
|---|---|---|
| Ventas | Tabla de hechos | Contiene los importes de ventas por vendedor, cliente y año |
| Vendedores | Dimensión | Contiene información descriptiva de los vendedores |
| Productos | Dimensión | Contiene información descriptiva de los productos |
| Objetivos | Tabla de objetivos | Contiene los objetivos comerciales por vendedor, región, mes y año |
| Medidas | Tabla auxiliar | Contiene las medidas DAX creadas para el análisis |

---

## Transformaciones realizadas

### 1. Tabla Ventas

La tabla `Ventas` se ha utilizado como tabla de hechos del modelo.

Transformaciones realizadas:

- Carga del fichero `1 - Ventas.xlsx`.
- Eliminación de filas superiores innecesarias.
- Eliminación de columnas vacías o sin utilidad.
- Promoción de encabezados.
- Renombrado de columnas para hacerlas más descriptivas.
- Asignación de tipos de datos adecuados.

Columnas finales principales:

| Columna | Tipo de dato |
|---|---|
| ID Vendedor | Número entero |
| ID Cliente | Número entero |
| Año | Número entero |
| Venta Total | Número decimal / moneda |

La tabla de ventas solo conserva los campos necesarios para actuar como tabla de hechos, evitando incluir detalles descriptivos de vendedores, productos u objetivos.

---

### 2. Tabla Vendedores

La tabla `Vendedores` se ha construido a partir de varios ficheros correspondientes a distintos años:

```text
2 - Vendedores 2017.xlsx
2 - Vendedores 2018.xlsx
2 - Vendedores 2019.xlsx
2 - Vendedores 2020.xlsx
```

Transformaciones realizadas:

- Carga y combinación de los ficheros de vendedores.
- Extracción del año de incorporación a partir del nombre del fichero.
- Creación de la columna `Año Incorporación`.
- Creación de la columna `Antigüedad`.
- Renombrado de la columna de estructura comercial.
- Sustitución del texto `Gerencia Comercial` por `Región`.
- Eliminación de columnas no necesarias.
- Asignación de tipos de datos adecuados.

La lógica utilizada para la columna `Antigüedad` ha sido:

```text
Si el año de incorporación es menor o igual a 2019 → Vendedor Antiguo
Si el año de incorporación es mayor o igual a 2020 → Nueva Incorporación
```

Columnas finales principales:

| Columna | Descripción |
|---|---|
| ID Vendedor | Identificador único del vendedor |
| Vendedor | Nombre del vendedor |
| Región | Región comercial a la que pertenece |
| Año Incorporación | Año de incorporación del vendedor |
| Antigüedad | Clasificación del vendedor según su año de incorporación |

---

### 3. Tabla Productos

La tabla `Productos` se ha cargado desde el fichero:

```text
2 - Productos.xlsx
```

Transformaciones realizadas:

- Carga de la dimensión de productos.
- Revisión de columnas disponibles.
- Eliminación de campos técnicos o no necesarios.
- Renombrado de columnas cuando ha sido necesario.
- Asignación de tipos de datos adecuados.

Columnas principales conservadas:

| Columna | Descripción |
|---|---|
| ID Producto | Identificador del producto |
| Producto | Nombre o descripción del producto |
| Color | Color del producto |
| Marca | Marca del producto |
| Tamaño | Tamaño del producto |
| Unidad de Venta | Unidad utilizada para la venta |
| Costo Unitario | Coste unitario |
| Precio Recomendado | Precio recomendado |
| Tasa de Impuestos | Impuesto aplicado |

En este caso, la tabla de productos se ha cargado como dimensión descriptiva. No se ha forzado una relación con la tabla de ventas si no existe un campo común válido entre ambas tablas.

---

### 4. Tabla Objetivos

La tabla `Objetivos` se ha cargado desde el fichero:

```text
4 - Objetivos.xlsx
```

Esta tabla venía originalmente en formato matriz, con los meses distribuidos en columnas. Para poder analizarla correctamente en Power BI, se ha transformado a formato tabular.

Transformaciones realizadas:

- Eliminación de filas superiores innecesarias.
- Promoción de encabezados.
- Relleno hacia abajo de la columna `Región`.
- Eliminación de filas de totales.
- Eliminación de la columna `Total general`.
- Anulación de dinamización de las columnas de meses.
- Renombrado de columnas generadas.
- Separación del campo de mes y año.
- Creación de la columna `Mes Número`.
- Creación de la columna `Fecha`.
- Asignación de tipos de datos adecuados.

Columnas finales principales:

| Columna | Tipo de dato |
|---|---|
| Región | Texto |
| ID Vendedor | Número entero |
| Mes Nombre | Texto |
| Año | Número entero |
| Mes Número | Número entero |
| Fecha | Fecha |
| Objetivo | Número decimal / moneda |

La columna `Fecha` se ha creado a partir de los campos `Mes Nombre` y `Año`, asignando siempre el día 1 del mes correspondiente.

Ejemplo:

| Mes Nombre | Año | Fecha |
|---|---:|---|
| Ene | 2019 | 01/01/2019 |
| Feb | 2019 | 01/02/2019 |
| Mar | 2019 | 01/03/2019 |

---

## Modelo de datos

El modelo se ha diseñado siguiendo una estructura similar a un modelo estrella.

La tabla central del modelo es `Ventas`, que funciona como tabla de hechos.

Las tablas `Vendedores`, `Productos` y `Objetivos` funcionan como tablas de análisis o dimensiones.

Relaciones principales creadas:

```text
Vendedores[ID Vendedor] 1 ─── * Ventas[ID Vendedor]
```

```text
Vendedores[ID Vendedor] 1 ─── * Objetivos[ID Vendedor]
```

La dirección de filtro se ha dejado en dirección única desde la dimensión hacia las tablas de hechos/objetivos.

---

## Medidas DAX creadas

Se ha creado una tabla auxiliar llamada `Medidas` para organizar los cálculos DAX del modelo.

### Total Ventas

```DAX
Total Ventas = SUM(Ventas[Venta Total])
```

Esta medida calcula el importe total de ventas.

---

### Total Objetivo

```DAX
Total Objetivo = SUM(Objetivos[Objetivo])
```

Esta medida calcula el importe total de objetivos comerciales.

---

### Diferencia vs Objetivo

```DAX
Diferencia vs Objetivo = 
[Total Ventas] - [Total Objetivo]
```

Esta medida calcula la diferencia entre las ventas reales y los objetivos.

---

### Cumplimiento Objetivo

```DAX
Cumplimiento Objetivo = 
DIVIDE([Total Ventas], [Total Objetivo])
```

Esta medida calcula el porcentaje de cumplimiento del objetivo.

---

## Visualizaciones creadas

Aunque el objetivo principal del reto era la carga, transformación y modelado de datos, se ha creado una página sencilla de análisis para comprobar que el modelo funciona correctamente.

Visualizaciones utilizadas:

- Tarjeta de Total Ventas.
- Tarjeta de Total Objetivo.
- Tarjeta de Diferencia vs Objetivo.
- Tarjeta de Cumplimiento Objetivo.
- Tabla o matriz por vendedor.
- Gráfico de barras por región.
- Segmentadores por región, antigüedad, mes y año.

---

## Análisis posible con el modelo

Con el modelo construido se pueden responder preguntas como:

- ¿Cuál es el total de ventas?
- ¿Cuál es el objetivo total?
- ¿Qué vendedores han superado su objetivo?
- ¿Qué vendedores se han quedado por debajo del objetivo?
- ¿Qué regiones tienen mayor volumen de ventas?
- ¿Qué regiones presentan mayor o menor cumplimiento?
- ¿Existen diferencias entre vendedores antiguos y nuevas incorporaciones?
- ¿Cómo evolucionan los objetivos por mes?
- ¿Qué vendedores presentan mayor desviación frente al objetivo?

---

## Buenas prácticas aplicadas

Durante el desarrollo del proyecto se han aplicado las siguientes buenas prácticas:

- Separación entre tabla de hechos y tablas de dimensiones.
- Eliminación de columnas innecesarias.
- Uso de nombres descriptivos en las columnas.
- Asignación correcta de tipos de datos.
- Transformaciones realizadas desde Power Query.
- Creación de medidas DAX en una tabla específica de medidas.
- Evitar duplicar información descriptiva dentro de la tabla de hechos.
- Construcción de relaciones mediante campos identificadores.
- Uso de dirección de filtro única en las relaciones.
- Organización del archivo `.pbix` dentro del repositorio.

---

## Resultado final

El resultado final es un modelo de Power BI preparado para analizar ventas y objetivos comerciales por vendedor, región y antigüedad.

El archivo `.pbix` contiene:

- Datos cargados desde Excel.
- Transformaciones aplicadas en Power Query.
- Modelo relacional entre tablas.
- Medidas DAX básicas.
- Visualizaciones de comprobación.

---

## Entrega

La entrega del ejercicio se realiza mediante este repositorio de GitHub, incluyendo el archivo `.pbix` generado en Power BI.

El repositorio contiene tanto el archivo del proyecto como los ficheros de datos utilizados para su construcción.
