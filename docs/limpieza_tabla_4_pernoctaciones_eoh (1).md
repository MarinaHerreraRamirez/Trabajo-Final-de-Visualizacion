# Limpieza de la tabla ④ — Pernoctaciones por provincias, país de residencia y meses (EOH)

**Resultado:** consulta `Fact_Pernoctaciones_EGATUR`, que es la tabla de hechos de pernoctaciones hoteleras internacionales agregada a nivel de **Región EGATUR** y mercado emisor (foto fija 2025).
**Archivo:** `Turismo_Internacional_Espana_v02.pbix`

## 1. Antes y después

|  | Antes (CSV del INE) | Después (`Fact_Pernoctaciones_EGATUR`) | 
| ----- | ----- | ----- | 
| **Filas** | 18.928 | **2.016** | 
| **Registro mínimo** (1 fila =) | Provincia × País de residencia × Mes | **Fecha (mes) × Región EGATUR × País** | 
| **Ámbito geográfico** | 52 provincias (50 provincias + Ceuta y Melilla) | **7 regiones EGATUR** (`Región_EGATUR`, sin totales) | 
| **Orígenes / Mercados** | 28 categorías (25 orígenes + 3 subtotales) | **24 mercados internacionales** (`Pais_estandar`, sin residentes en España) | 
| **Periodo** | Texto del mes sin año (`Enero` – `Diciembre` + `Total`) | **Fecha** (`01/01/2025` – `01/12/2025`) | 
| **Métrica** | Texto con puntos de miles y `..` / `.` | **`Pernoctaciones`** (Número entero sumado por región) | 

2.016 = 7 regiones EGATUR × 24 mercados internacionales × 12 meses (año completo 2025). *(Antes de agrupar por región, la tabla limpia provincial cuenta con 14.976 filas = 52 provincias × 24 mercados internacionales × 12 meses).*

## 2. Flujo de la consulta

```
CSV del INE (enlace raw de GitHub)           map_origen.csv (GitHub)
      │                                              │
      │                                       [Habilitar carga ❌]
      │                                       [Quitar duplicados]
      └───────────────► Combinar ◄───────────────────┘
                           │
                           ▼
             Limpieza numérica y Fecha (2025)
                           │
                           ▼
             Excluir "Residentes en España" (24 mercados)
                           │
                           ▼
             Mapeo 52 Provincias → 7 Regiones EGATUR
                           │
                           ▼
             Agrupar por (Suma de Pernoctaciones)
                           │
                           ▼
             Fact_Pernoctaciones_EGATUR   ✅ se carga al modelo
             (7 regiones EGATUR × 24 mercados × 12 meses = 2.016 filas)


```

**¿Por qué se cruza con `map_origen`, se excluye el turismo nacional y se agrupa a Región EGATUR?**

1. **Homologación de mercados:** el INE nombra algunos mercados de forma distinta a EGATUR/FRONTUR (por ejemplo, `"República China"`). Cruzar con `map_origen.csv` (deshabilitando su carga al modelo) traduce todos los orígenes a una clave única (`Pais_estandar`).

2. **Alineación de alcance internacional:** dado que EGATUR mide exclusivamente turismo internacional (no residentes en España), excluir `"Residentes en España"` garantiza que ambas fuentes cubran exactamente los mismos 24 mercados emisores y evita filas con gasto en blanco al cruzar métricas.

3. **Granularidad común del modelo:** mientras la EOH publica las pernoctaciones por provincia (52), EGATUR trabaja por regiones turísticas (las 6 comunidades autónomas principales más `Resto de CC. AA.`). Mapear y agrupar las provincias en `Región_EGATUR` permite relacionar todas las tablas de hechos (`1 → *`) con `Dim_Region_EGATUR` sin generar relaciones muchos-a-muchos.

## 3. Paso a paso y por qué

La columna **Paso en Power BI** recoge el nombre exacto de cada paso en *Pasos aplicados* dentro del Editor de Power Query para que cualquiera del equipo pueda auditar la transformación sin abrir cada paso.

### Consulta auxiliar `map_origen` (sin carga al modelo)

| \# | Paso en Power BI | Qué hace | Por qué | 
| ----- | ----- | ----- | ----- | 
| 1 | `Origen` + `Encabezados` | Conecta `map_origen.csv` desde GitHub (`UTF-8`) y promueve encabezados | Centraliza el diccionario de equivalencias de países del proyecto | 
| 2 | `Quitar duplicados` | Elimina duplicados sobre la columna `Nombre_en_archivo` | `map_origen` reúne etiquetas de varios ficheros (EGATUR, EOH...); quitar duplicados garantiza una relación `1:1` y evita multiplicar filas al expandir | 
| 3 | `Deshabilitar carga` | Clic derecho sobre la consulta → desmarcar **Habilitar carga** | Evita que la tabla auxiliar aparezca en la vista de modelo de Power BI | 

### `Fact_Pernoctaciones_EGATUR`: limpieza, filtro internacional y agrupación regional

| \# | Paso en Power BI | Qué hace | Por qué | 
| ----- | ----- | ----- | ----- | 
| 1 | `Origen` | Conexión **Web** al enlace *raw* del CSV en GitHub (`UTF-8`, delimitador `Tabulador`) | Garantiza que el `.pbix` sea reproducible desde los ordenadores de los cuatro sin depender de rutas locales | 
| 2 | `Columnas como texto` | Mantiene todas las columnas importadas en formato texto | Evita errores de lectura inicial por los puntos de miles y los símbolos `..` / `.` | 
| 3 | `Primera fila como encabezado` | Sube la fila 1 como nombres de columna (`Provincias`, `País de residencia`, `Meses`, `Total`) | El CSV ya viene en formato vertical (largo), por lo que no requiere anular dinamización | 
| 4 | `Tipos iniciales como texto` | Confirma el tipo texto tras promover los encabezados | Protege la columna `Total` antes de filtrar y limpiar caracteres del INE | 
| 5 | `Quitar totales Mes y País` | Filtra `Meses <> "Total"` y elimina `"Total"`, `"No residentes en España"` y `"Unión Europea27 (sin España)"` (baja de 18.928 a 15.600 filas) | Elimina los acumulados y subtotales del INE para no duplicar las cifras mensuales | 
| 6 | `Combinar con map_origen` | **Combinar consultas** (*Externa izquierda*) emparejando `País de residencia` con `map_origen[Nombre_en_archivo]` | Traduce cada mercado del INE al nombre estandarizado del proyecto (**100 % de filas coincidentes**) | 
| 7 | `Expandir Pais_estandar` | Expande únicamente la columna `Pais_estandar` desmarcando *"Usar el nombre de columna original como prefijo"* | Incorpora el nombre normalizado del país directamente como columna limpia | 
| 8 | `Quitar País de residencia` | Elimina la columna original `País de residencia` | Evita redundancia tras haber traído `Pais_estandar` | 
| 9 | `Reemplazar .. por null` | Sustituye `".."` por `null` en `Total` marcando **Coincidir con el contenido de toda la celda** | Limpia los datos protegidos por secreto estadístico sin afectar a los puntos de miles | 
| 10 | `Reemplazar . aislado por null` | Sustituye `"."` por `null` en `Total` marcando **Coincidir con el contenido de toda la celda** | Completa la limpieza de celdas sin dato publicado (`67` filas con punto simple) | 
| 11 | `Quitar puntos de miles` | Reemplaza `"."` por vacío `""` **desmarcando** *"Coincidir con el contenido de toda la celda"* | Elimina los separadores de miles (`868.963` → `868963`) antes de convertir a entero | 
| 12 | `Pernoctaciones a entero` | Convierte `Total` a **Número entero** | Interpreta las cifras limpias como enteros y mantiene los `1.925` nulos sin errores | 
| 13 | `Crear columna Fecha` | Agrega columna personalizada `Date.FromText("01/" & [Meses] & "/2025", "es-ES")` con tipo **Fecha** | Asigna el día 1 de cada mes de 2025 para permitir la relación `1 → *` con `Dim_Calendario[Fecha]` | 
| 14 | `Quitar Meses` | Elimina la columna de texto `Meses` | La información temporal ya queda recogida en `Fecha` | 
| 15 | `Renombrar Provincia y Pernoctaciones` | Renombra `Provincias` → `Provincia` y `Total` → `Pernoctaciones` | Deja nombres claros antes de aplicar los filtros y agrupaciones regionales | 
| 16 | `Excluir Residentes en España` | Filtra `Pais_estandar` desmarcando `"Residentes en España"` (baja de 15.600 a **14.976 filas provinciales**) | Homologa el perímetro de mercados con EGATUR, dejando exclusivamente los **24 mercados internacionales** | 
| 17 | `Crear columna Región_EGATUR` | Mapea las 52 provincias a las 7 regiones EGATUR (`Andalucía`, `Balears, Illes`, `Canarias`, `Cataluña`, `Comunitat Valenciana`, `Madrid, Comunidad de` y `Resto de CC. AA.`) | Homologa la división provincial de la EOH con las regiones de publicación de EGATUR | 
| 18 | `Renombrar columna Región_EGATUR` | Ajusta el nombre exacto de la nueva columna condicional a `Región_EGATUR` | Garantiza coincidencia exacta con `Dim_Region_EGATUR` | 
| 19 | `Región_EGATUR a texto` | Asigna el tipo de dato **Texto** a `Región_EGATUR` | Asegura compatibilidad de tipo para agrupar y relacionar | 
| 20 | `Agrupar por Región, País y Fecha` | **Agrupar por** `Región_EGATUR`, `Pais_estandar` y `Fecha` calculando la **Suma** de `Pernoctaciones` | Eleva la granularidad de 52 provincias a 7 regiones EGATUR (**2.016 filas finales**) y descarta `Provincia` | 
| 21 | `Verificar tipo Pernoctaciones` | Confirma el tipo **Número entero** en la columna agregada `Pernoctaciones` | Garantiza el tipo numérico óptimo para medidas DAX | 
| 22 | `Renombrar columnas finales` | Estandariza los nombres finales de las 4 columnas del esquema | Deja la tabla lista para cargarse en el modelo estrella | 

#### Tabla de equivalencia aplicada en el paso 17 (`Provincia` → `Región_EGATUR`)

| Región EGATUR | Provincias agrupadas | 
| ----- | ----- | 
| **`Andalucía`** | `Almería`, `Cádiz`, `Córdoba`, `Granada`, `Huelva`, `Jaén`, `Málaga`, `Sevilla` | 
| **`Balears, Illes`** | `Balears, Illes` | 
| **`Canarias`** | `Palmas, Las`, `Santa Cruz de Tenerife` | 
| **`Cataluña`** | `Barcelona`, `Girona`, `Lleida`, `Tarragona` | 
| **`Comunitat Valenciana`** | `Alicante/Alacant`, `Castellón/Castelló`, `Valencia/València` | 
| **`Madrid, Comunidad de`** | `Madrid` | 
| **`Resto de CC. AA.`** | Las 33 provincias restantes + `Ceuta` y `Melilla` (cláusula *De lo contrario*) | 

## 4. Comprobaciones hechas

| Comprobación | Valor esperado | ✅ | 
| ----- | ----- | ----- | 
| Dimensiones finales de la tabla | **4 columnas, 2.016 filas** (`Región_EGATUR`, `Pais_estandar`, `Fecha`, `Pernoctaciones`) | ✅ | 
| Cobertura geográfica | **7 regiones EGATUR** sin totales ni nulos (`Andalucía`, `Balears, Illes`, `Canarias`, `Cataluña`, `Comunitat Valenciana`, `Madrid, Comunidad de`, `Resto de CC. AA.`) | ✅ | 
| Cobertura de mercados | **24 mercados internacionales** (`0` nulos en `Pais_estandar`, sin turismo nacional) | ✅ | 
| Calidad de `Pernoctaciones` | **`0%` de errores** tras limpiar los `1.925` registros de secreto estadístico (`..` y `.`) | ✅ | 
| Rango temporal | **12 meses completos de 2025** (`01/01/2025` – `01/12/2025`) | ✅ | 

## 5. Preguntas que nos puede hacer el profe

**¿Cuál es el registro mínimo de esta tabla?**
Una fila = un mes (`Fecha`, como día 1 de cada mes de 2025) × una región turística (`Región_EGATUR`) × un mercado emisor internacional (`Pais_estandar`), con el volumen total de noches de hotel consumidas (`Pernoctaciones`).

**¿Por qué pasasteis de tenerla por 52 provincias a agruparla en 7 regiones EGATUR?**
Porque definimos **Región EGATUR** como la granularidad común de todo nuestro modelo estrella. Las estadísticas de gasto turístico (EGATUR) se publican únicamente para las 6 principales comunidades receptoras y `Resto de CC. AA.`; al agrupar tanto las pernoctaciones como los viajeros de la EOH a esas mismas 7 regiones, todas las tablas de hechos se conectan de uno a muchos (`1 → *`) con `Dim_Region_EGATUR` y permiten cruzar métricas regionales sin relaciones muchos-a-muchos ni valores en blanco.

**¿Por qué excluisteis `"Residentes en España"` en el paso 16 si en la extracción original del INE sí venía?**
Porque el foco de nuestro proyecto y de las tablas de EGATUR/FRONTUR es el **turismo internacional**. Si mantuviéramos los residentes en España en las tablas de la EOH, al cruzar pernoctaciones o viajeros con gasto turístico en un mismo gráfico aparecería una categoría nacional sin dato de gasto. Al dejar los mismos 24 mercados internacionales en todas las tablas de hechos, los filtros cruzados son 100 % consistentes.

**¿Qué ocurre con los puntos (`..` y `.`) de secreto estadístico al sumar provincias dentro de una región?**
En el archivo original del INE hay `1.925` celdas ocultas por secreto estadístico (`..` y `.`), concentradas en provincias pequeñas y meses de temporada baja. Al convertirlas en `null` antes de agrupar, Power Query las ignora en la suma sin generar errores. Metodológicamente sabemos que, en regiones multiprovinciales (especialmente `Resto de CC. AA.`), la suma de las provincias publicadas puede ser ligeramente inferior al total autonómico agregado del INE.

**¿Qué aporta esta tabla al modelo frente a `Fact_Viajeros_Region` y frente a EGATUR?**
Mientras que `Fact_Viajeros_Region` mide personas alojadas en hoteles, esta tabla mide **noches consumidas (`Pernoctaciones`)**, lo que permite calcular en DAX la **estancia media hotelera** ($\text{Pernoctaciones} / \text{Viajeros}$) por región y mercado, y compararla con el gasto medio diario y total procedente de EGATUR.