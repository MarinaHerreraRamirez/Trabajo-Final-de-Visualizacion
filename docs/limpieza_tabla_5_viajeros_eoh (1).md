# Limpieza de la tabla ⑤ — Viajeros entrados por provincias, país de residencia y meses (EOH)

**Resultado:** consulta `Fact_Viajeros_EGATUR`, que es la tabla de hechos de viajeros internacionales entrados en establecimientos hoteleros agregada a nivel de **Región EGATUR** y mercado emisor (foto fija 2025).
**Archivo:** `Turismo_Internacional_Espana_v02.pbix`

## 1. Antes y después

| | Antes (CSV del INE) | Después (`Fact_Viajeros_EGATUR`) |
|---|---|---|
| **Filas** | 18.928 | **2.016** |
| **Registro mínimo** (1 fila =) | Provincia × País de residencia × Mes | **Fecha (mes) × Región EGATUR × País** |
| **Ámbito geográfico** | 52 provincias (50 provincias + Ceuta y Melilla) | **7 regiones EGATUR** (`Región_EGATUR`, sin totales) |
| **Orígenes / Mercados** | 28 categorías (25 orígenes + 3 subtotales) | **24 mercados internacionales** (sin residentes en España) |
| **Periodo** | Texto del mes sin año (`Enero` – `Diciembre` + `Total`) | **Fecha** (`01/01/2025` – `01/12/2025`) |
| **Métrica** | Texto con puntos de miles y `..` / `.` | **`Viajeros`** (Número entero sumado por región) |

2.016 = 7 regiones EGATUR × 24 mercados internacionales × 12 meses (año completo 2025). *(Antes de agrupar por región, la tabla limpia provincial cuenta con 14.976 filas = 52 provincias × 24 mercados internacionales × 12 meses).*

## 2. Flujo de la consulta

```
CSV del INE (enlace raw de GitHub)
      │
      ▼
Filtrar totales y "Residentes en España" (24 mercados)
      │
      ▼
Limpieza numérica de Viajeros (.. / . → null y sin puntos de miles)
      │
      ▼
Mapeo 52 Provincias → 7 Regiones EGATUR
      │
      ▼
Agrupar por Región, País y Mes (Suma de Viajeros)
      │
      ▼
Conversión de Meses a Fecha (01/MM/2025)
      │
      ▼
Fact_Viajeros_EGATUR   ✅ se carga al modelo
(7 regiones EGATUR × 24 mercados × 12 meses = 2.016 filas)
```

**¿Por qué se excluye el turismo nacional, se limpian los errores como `null` y se agrupa a Región EGATUR?**

1. **Alineación de alcance internacional:** dado que EGATUR mide exclusivamente turismo internacional (no residentes en España), excluir `"Residentes en España"` garantiza que esta tabla cubra exactamente los mismos 24 mercados emisores que `Fact_Pernoctaciones_EGATUR` y las tablas de gasto, evitando filas sin gasto al cruzar métricas.
2. **Tratamiento del secreto estadístico:** las `1.933` celdas con `..` y `.` representan secreto estadístico del INE, no cero viajeros. Convertirlas a `null` evita errores de conversión numérica y permite sumar sin distorsionar los promedios.
3. **Granularidad común del modelo:** mientras la EOH publica los viajeros por provincia (52), EGATUR trabaja por regiones turísticas (las 6 comunidades autónomas principales más `Resto de CC. AA.`). Mapear y agrupar las provincias en `Región_EGATUR` permite relacionar todas las tablas de hechos (`1 → *`) con `Dim_Region_EGATUR` sin generar relaciones muchos-a-muchos.

## 3. Paso a paso y por qué

La columna **Paso en Power BI** recoge el nombre exacto de cada paso en *Pasos aplicados* dentro del Editor de Power Query para que cualquiera del equipo pueda auditar la transformación sin abrir cada paso.

### `Fact_Viajeros_EGATUR`: limpieza, agrupación regional y conversión de fecha

| # | Paso en Power BI | Qué hace | Por qué |
|---|---|---|---|
| 1 | `Origen` | Conexión al CSV de viajeros del INE (`UTF-8`, delimitador `Tabulador`) | Carga los 18.928 registros brutos manteniendo intactas las tildes y eñes |
| 2 | `Primera fila como encabezado` | Sube la fila 1 como nombres de columna (`Provincias`, `País de residencia`, `Meses`, `Total`) | El CSV ya viene en formato vertical (largo), por lo que no requiere anular dinamización |
| 3 | `Quitar totales y Residentes en España` | Filtra `Meses <> "Total"` y desmarca `"Total"`, `"No residentes en España"`, `"Unión Europea27 (sin España)"` y `"Residentes en España"` (baja de 18.928 a `14.976` filas provinciales) | Elimina los acumulados del INE para no duplicar cifras y acota la tabla a los **24 mercados internacionales** |
| 4 | `Renombrar Total a Viajeros` | Cambia el nombre de la columna métrica `Total` a `Viajeros` | Identifica claramente la métrica antes de iniciar la limpieza numérica |
| 5 | `Reemplazar .. por null` | Sustituye `".."` por `null` en `Viajeros` marcando **Coincidir con el contenido de toda la celda** | Limpia los datos protegidos por secreto estadístico sin afectar a los puntos de miles |
| 6 | `Reemplazar . aislado por null` | Sustituye `"."` por `null` en `Viajeros` marcando **Coincidir con el contenido de toda la celda** | Completa la limpieza de celdas sin dato publicado (`67` filas con punto simple) |
| 7 | `Quitar puntos de miles` | Reemplaza `"."` por vacío `""` **desmarcando** *"Coincidir con el contenido de toda la celda"* | Elimina los separadores de miles (`4.909` → `4909`) antes de convertir a entero |
| 8 | `Viajeros a entero` | Convierte `Viajeros` a **Número entero** | Interpreta las cifras limpias como enteros y deja `0 %` de errores con nulos nativos |
| 9 | `Crear columna Región_EGATUR` | Crea una **Columna condicional** que mapea las 52 provincias a las 7 regiones EGATUR (`Andalucía`, `Balears, Illes`, `Canarias`, `Cataluña`, `Comunitat Valenciana`, `Madrid, Comunidad de` y `Resto de CC. AA.`) | Homologa la división provincial de la EOH con las regiones de publicación de EGATUR |
| 10 | `Agrupar por Región, País y Mes` | **Agrupar por** `Región_EGATUR`, `País de residencia` y `Meses` calculando la **Suma** de `Viajeros` | Eleva la granularidad de 52 provincias a 7 regiones EGATUR (**2.016 filas finales**) y descarta `Provincias` |
| 11 | `Renombrar País de residencia` | Renombra la columna de mercado emisor para alinearla con el esquema del modelo | Estandariza los nombres de columna entre tablas de hechos |
| 12 | `Crear columna Fecha` | Agrega columna personalizada `Date.FromText("01/" & [Meses] & "/2025", "es-ES")` | Asigna el día 1 de cada mes de 2025 a los 12 textos de mes (`"Enero"` a `"Diciembre"`) |
| 13 | `Fecha a tipo Fecha` | Cambia el tipo de dato de la nueva columna `Fecha` a **Fecha** | Permite relacionar la tabla `1 → *` con `Dim_Calendario[Fecha]` |
| 14 | `Quitar Meses` | Elimina la columna de texto `Meses` | La información temporal ya queda recogida en `Fecha` |

#### Tabla de equivalencia aplicada en el paso 9 (`Provincias` → `Región_EGATUR`)

| Región EGATUR | Provincias agrupadas |
|---|---|
| **`Andalucía`** | `Almería`, `Cádiz`, `Córdoba`, `Granada`, `Huelva`, `Jaén`, `Málaga`, `Sevilla` |
| **`Balears, Illes`** | `Balears, Illes` |
| **`Canarias`** | `Palmas, Las`, `Santa Cruz de Tenerife` |
| **`Cataluña`** | `Barcelona`, `Girona`, `Lleida`, `Tarragona` |
| **`Comunitat Valenciana`** | `Alicante/Alacant`, `Castellón/Castelló`, `Valencia/València` |
| **`Madrid, Comunidad de`** | `Madrid` |
| **`Resto de CC. AA.`** | Las 33 provincias restantes + `Ceuta` y `Melilla` (cláusula *De lo contrario*) |

## 4. Comprobaciones hechas

| Comprobación | Valor esperado | ✅ |
|---|---|---|
| Dimensiones finales de la tabla | **4 columnas, 2.016 filas** (`Región_EGATUR`, `Pais_estandar`, `Fecha`, `Viajeros`) | ✅ |
| Cobertura geográfica | **7 regiones EGATUR** sin totales ni nulos (`Andalucía`, `Balears, Illes`, `Canarias`, `Cataluña`, `Comunitat Valenciana`, `Madrid, Comunidad de`, `Resto de CC. AA.`) | ✅ |
| Cobertura de mercados | **24 mercados internacionales** (sin turismo nacional) | ✅ |
| Calidad de `Viajeros` | **`0 %` de errores** tras limpiar los `1.933` registros de secreto estadístico (`..` y `.`) | ✅ |
| Rango temporal | **12 meses completos de 2025** (`01/01/2025` – `01/12/2025`) | ✅ |

## 5. Preguntas que nos puede hacer el profe

**¿Cuál es el registro mínimo de esta tabla?**
Una fila = un mes (`Fecha`, como día 1 de cada mes de 2025) × una región turística (`Región_EGATUR`) × un mercado emisor internacional (`Pais_estandar`), con el total de viajeros entrados en establecimientos hoteleros (`Viajeros`).

**¿Por qué convertisteis `Meses` a `Fecha` después de agrupar por región?**
Como existe una equivalencia exacta de uno a uno entre los 12 textos de mes (`"Enero"` a `"Diciembre"`) y las 12 fechas de 2025 (`01/01/2025` a `01/12/2025`), agrupar primero por `Meses` y sustituirlo después por `Fecha` genera exactamente las mismas `2.016` filas y las mismas sumas de viajeros, permitiendo conectar la tabla `1 → *` con `Dim_Calendario[Fecha]`.

**¿Por qué agrupasteis las 52 provincias en 7 regiones EGATUR y excluisteis `"Residentes en España"`?**
Para que todas las tablas de hechos del modelo compartan exactamente la misma granularidad geográfica (**7 regiones EGATUR**) y el mismo perímetro de mercados (**24 mercados internacionales**). De este modo, las dimensiones `Dim_Region_EGATUR`, `Dim_Pais` y `Dim_Calendario` filtran simultáneamente viajeros, pernoctaciones y gasto turístico sin generar relaciones muchos-a-muchos ni valores en blanco.

**¿Qué ocurre con los puntos (`..` y `.`) de secreto estadístico al sumar provincias dentro de una región?**
En el archivo original del INE hay `1.933` celdas ocultas por secreto estadístico (`1.866` con `..` y `67` con `.`), concentradas en provincias pequeñas y meses de temporada baja. Al convertirlas en `null` antes de agrupar, Power Query las ignora en la suma sin generar errores. Metodológicamente conviene tener en cuenta que, en regiones multiprovinciales (especialmente `Resto de CC. AA.`), la suma de las provincias publicadas puede ser ligeramente inferior al dato agregado por comunidad autónoma del INE.

**¿Qué aporta esta tabla al modelo frente a `Fact_Pernoctaciones_EGATUR` y frente a EGATUR?**
Mientras que `Fact_Pernoctaciones_EGATUR` mide noches consumidas en hoteles, esta tabla mide **personas alojadas (`Viajeros`)**, lo que permite calcular en DAX la **estancia media hotelera** ($\text{Pernoctaciones} / \text{Viajeros}$) por región y mercado. Además, al compararla con EGATUR y FRONTUR (que miden el total de turistas internacionales por cualquier tipo de alojamiento), permite analizar qué cuota del turismo internacional elige establecimientos hoteleros en cada región.