# Practica-PowerBI-Transformacion-Datos
Alumna: Adriana Elena Pardo Cadenas

# Conectividad y Transformación de Datos en Power BI

## 1. Introducción

El objetivo de esta práctica fue importar, limpiar y transformar un conjunto de datos de ventas utilizando Power BI Desktop y el Editor de Power Query.

El archivo original contenía información de clientes, productos y transacciones comerciales en una misma tabla. Por este motivo, fue necesario realizar diferentes transformaciones para mejorar la calidad de los datos y organizar la información antes de su análisis.

El trabajo se centró en las etapas de extracción y transformación de datos (ETL), sin abordar todavía la construcción de visualizaciones.

## 2. Origen de los datos

Se utilizó el archivo de ventas proporcionado por el curso de Análisis de Datos.

**Fuente de datos:**

[https://docs.google.com/spreadsheets/d/1LkzC7vEzLyRcCeh9dZmZ1a2ICghKd64M/edit](https://docs.google.com/spreadsheets/d/1LkzC7vEzLyRcCeh9dZmZ1a2ICghKd64M/edit?rtpof=true&sd=true&gid=56187959#gid=56187959
)

El archivo se descargó en formato Excel y se importó a Power BI Desktop mediante el conector correspondiente.

Posteriormente, se seleccionó la opción **Transformar datos** para acceder al Editor de Power Query.

El conjunto de datos original contenía 20 columnas con información de clientes, productos y operaciones comerciales.

## 3. Transformaciones realizadas

### 3.1. Renombrado de columnas

En primer lugar, se modificaron los nombres técnicos de las columnas originales para reemplazarlos por nombres más descriptivos.

Se utilizó la convención **snake_case**, que consiste en escribir los nombres en minúsculas y separar las palabras mediante guiones bajos.

Algunos ejemplos de los cambios realizados fueron:

- `COD_OP` → `id_venta`
- `SEG_CLI` → `segmento_cliente`
- `FLG_ACT` → `activo`

Esta transformación facilita la comprensión de los datos y permite identificar rápidamente qué información contiene cada columna.

### 3.2. Corrección de tipos de datos

Posteriormente, se revisaron y corrigieron los tipos de datos según las características de cada variable.

Se utilizaron los siguientes criterios:

**Texto**

Se utilizó el tipo Texto para los identificadores alfanuméricos, como `id_venta` e `id_cliente`, ya que representan códigos y no cantidades numéricas.

También se utilizó para nombres, correos electrónicos, teléfonos, ubicaciones y categorías.

**Número entero**

La columna `cantidad` se configuró como número entero porque representa la cantidad de unidades vendidas.

**Número decimal**

Las columnas `precio`, `descuento` y `total_venta` se configuraron como números decimales, ya que contienen valores que pueden incluir decimales y requieren operaciones matemáticas.

**Fecha**

Las columnas `fecha_venta` y `fecha_alta` se configuraron como tipo Fecha.

Esto permite realizar posteriormente análisis temporales, aplicar filtros por períodos y calcular diferencias entre fechas.

La corrección de los tipos de datos es importante para evitar errores en los cálculos y garantizar que Power BI interprete correctamente la información.

### 3.3. Eliminación de filas vacías

Se aplicó la herramienta **Quitar filas en blanco** de Power Query para eliminar registros completamente vacíos.

Esta transformación permite evitar que filas sin información permanezcan en el conjunto de datos.

Se diferenciaron las filas completamente vacías de aquellas que presentaban valores nulos solamente en algunas columnas.

Estas últimas se conservaron cuando contenían información válida, evitando la pérdida innecesaria de registros.

### 3.4. Eliminación de duplicados

Se utilizó la herramienta **Quitar duplicados** para eliminar registros repetidos.

Para realizar esta transformación, se consideró importante distinguir entre registros duplicados y operaciones legítimas realizadas por un mismo cliente.

Un cliente puede aparecer varias veces en la tabla de ventas porque puede realizar diferentes compras.

Por este motivo, la repetición de un identificador de cliente no se consideró automáticamente un duplicado.

En la tabla de clientes, el objetivo fue conservar un registro por cada identificador único, mientras que en la tabla de ventas se buscó mantener las operaciones comerciales correspondientes.

### 3.5. Tratamiento de valores nulos

Durante la revisión de los datos se identificaron valores nulos en algunas columnas, especialmente en los datos de contacto de los clientes.

En las columnas `email` y `telefono`, los valores faltantes se reemplazaron por **"Sin informar"**.

Esta decisión permitió conservar los registros sin inventar información de contacto.

Se consideró que eliminar una venta por la ausencia de un correo electrónico o teléfono implicaría perder información comercial válida.

Para las variables numéricas, fechas e identificadores, se evitó asignar valores arbitrarios que pudieran alterar los resultados del análisis.

## 4. Normalización de los datos

El archivo original contenía información de clientes y transacciones comerciales en una misma tabla.

Para mejorar la organización de los datos, se utilizaron consultas de referencia en Power Query y se separó la información en dos tablas independientes.

### 4.1. Tabla clientes

Se creó una tabla denominada `clientes`, destinada a almacenar la información descriptiva de los clientes.

Se conservaron las siguientes columnas:

- `id_cliente`
- `nombre`
- `email`
- `telefono`
- `ciudad`
- `provincia`
- `segmento_cliente`
- `activo`
- `fecha_alta`

Estas variables describen características de los clientes, como su identificación, información de contacto, ubicación y segmento comercial.

El campo `id_cliente` permite identificar a cada cliente y funciona como referencia para vincular esta tabla con las operaciones de venta.

### 4.2. Tabla ventas

Se creó una segunda tabla denominada `ventas`, destinada a almacenar la información de las operaciones comerciales.

Se conservaron las siguientes columnas:

- `id_venta`
- `id_cliente`
- `fecha_venta`
- `id_producto`
- `nombre_producto`
- `categoria`
- `cantidad`
- `precio`
- `descuento`
- `total_venta`
- `moneda`
- `canal`

Estas variables permiten identificar las operaciones, los productos vendidos, las cantidades, los importes y los canales de venta.

Se mantuvo `id_cliente` para permitir una futura relación entre las tablas.

### 4.3. Justificación de la separación

La separación de los datos se realizó para reducir la repetición innecesaria de información y facilitar la construcción de un modelo de datos.

La tabla `clientes` contiene información descriptiva que permite identificar y caracterizar a cada cliente.

Por otro lado, la tabla `ventas` contiene los registros de las operaciones comerciales y los valores necesarios para analizar las ventas.

Esta organización permite mantener la información más ordenada y facilita la creación posterior de relaciones, medidas y visualizaciones en Power BI.

## 5. Evidencias de las transformaciones

A continuación, se presentan capturas del Editor de Power Query que documentan las transformaciones realizadas.

### 5.1. Datos originales

Vista inicial del conjunto de datos importado a Power Query, antes de realizar las transformaciones.

![Datos originales](imagenes/01_datos_originales.png)

### 5.2. Renombrado de columnas y tipos de datos

Se muestran los nombres descriptivos de las columnas y los tipos de datos asignados.

![Renombrado y tipos de datos](imagenes/02_nombres_y_tipos1.png)
![Renombrado y tipos de datos](imagenes/02_nombres_y_tipos2.png)
![Renombrado y tipos de datos](imagenes/02_nombres_y_tipos3.png)
![Renombrado y tipos de datos](imagenes/02_nombres_y_tipos4.png)

### 5.3. Limpieza de datos

Captura del panel de pasos aplicados donde se registran las operaciones de limpieza, incluyendo el tratamiento de filas vacías, duplicados y valores nulos.

![Limpieza de datos](imagenes/03_limpieza_datos.png)

### 5.4. Tabla clientes

Resultado de la separación de los datos correspondientes a los clientes.

![Tabla clientes](imagenes/04_tabla_clientes.png)

### 5.5. Tabla ventas

Resultado de la separación de los datos correspondientes a las operaciones comerciales.

![Tabla ventas](imagenes/05_tabla_ventas.png)

## 6. Conclusión

A través de esta práctica se aplicaron diferentes herramientas de Power Query para preparar un conjunto de datos de ventas antes de su análisis.

Las principales transformaciones realizadas fueron el renombrado de columnas, la corrección de tipos de datos, la eliminación de registros duplicados y el tratamiento de valores faltantes.

Además, se reorganizó la estructura original mediante la separación de la información en dos tablas: clientes y ventas.

Este procedimiento permitió mejorar la organización y consistencia de los datos, estableciendo una base para las siguientes etapas de modelado y visualización en Power BI.
