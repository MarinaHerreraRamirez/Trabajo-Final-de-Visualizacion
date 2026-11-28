# Limpieza de la tabla ⑥ — Viajeros y pernoctaciones por comunidades autónomas (EOH y alojamientos extrahoteleros)

**Resultado:** consulta `Fact_Ocupacion_CCAA`, que es la tabla de hechos de viajeros y pernoctaciones por tipo de alojamiento, comunidad autónoma, residencia y mes.
**Dimensión creada:** `Dim_CCAA` (una fila por comunidad, con su Región EGATUR).
**Consulta auxiliar:** `dim_geografia` (sin carga al modelo).
**Archivo:** `powerbi/Turismo_Internacional_Espana_v05.pbix` (v04 + tabla ⑥)

---

## 1. Antes y después

| | Antes (CSV del INE) | Después (Fact_Ocupacion_CCAA) |
|---|---|---|
| **Filas** | 91.800 | **22.800** |
| **Registro mínimo** (1 fila =) | Tipo de alojamiento × Ámbito (nacional o CCAA) × Residencia (total, España o extranjero) × Mes × **una medida** | **Tipo de alojamiento × CCAA × Residencia × Mes**, con Viajeros y Pernoctaciones en columnas |
| **Tipos de alojamiento** | 5: hoteles, campings, apartamentos turísticos, turismo rural y albergues | Los mismos 5 |
| **Geografía** | Total nacional + 19 CCAA (el total nacional va en filas con la comunidad vacía) | **19 CCAA**, sin el total nacional |
| **Residencia** | Total + Residentes en España + Residentes en el Extranjero | **España y Extranjero**, sin el total |
| **Periodo** | 2014M01 – 2026M09, en texto | **01/01/2016 – 01/12/2025**, como fecha real |
| **Medidas** | En filas (Viajero o Pernoctaciones) | En columnas: **Viajeros** y **Pernoctaciones** (número entero) |

22.800 = 5 tipos de alojamiento × 19 CCAA × 2 residencias × 120 meses (2016–2025).

---

## 2. Las tres consultas

```
CSV ⑥ del INE (enlace de GitHub)  ──►  Fact_Ocupacion_CCAA   ✅ se carga (tabla de hechos)

dim_geografia.csv (enlace de GitHub)
      │
      ▼
 dim_geografia ──────────────────────►  Dim_CCAA             ✅ se carga (dimensión)
 (52 provincias; no se carga)            (19 comunidades)
```

**¿Por qué no se combina la tabla ⑥ directamente con dim_geografia?** Porque dim_geografia tiene **una fila por provincia**: "01 Andalucía" aparece 8 veces. Combinarlas multiplicaría cada fila de la ⑥ por el número de provincias de su comunidad. Por eso se crea `Dim_CCAA`, con **una sola fila por comunidad**, y en el modelo se relaciona con la tabla de hechos por `CCAA` (1 → *). La Región EGATUR llega a la ⑥ a través de esa relación, sin repetirla en la tabla de hechos.

---

## 3. Paso a paso y por qué

La columna **Paso en Power BI** es el nombre exacto que aparece en *Pasos aplicados*. El primer paso, **Origen**, no se puede renombrar: su explicación va en la descripción del paso (clic derecho → *Propiedades*).

### Fact_Ocupacion_CCAA

| # | Paso en Power BI | Qué hace | Por qué |
|---|---|---|---|
| 1 | Origen | Conexión **Web** al enlace "raw" del CSV en GitHub (UTF-8, tabulación, sin detectar tipos) | La misma ruta funciona en el ordenador de los cuatro, y el .pbix se actualiza en cualquier sitio |
| 2 | Columnas como texto | Todas las columnas como texto | Los tipos los decidimos nosotros más adelante |
| 3 | Primera fila como encabezado | Usa la fila 1 como nombres de columna | Los nombres venían en la primera fila |
| 4 | Quitar totales (nacional y residentes) | Quita las filas con la comunidad vacía y las de residencia vacía | La comunidad vacía es el **total nacional** y la residencia vacía es el **total de residentes** (España + Extranjero). Si se dejan, todo se cuenta dos veces |
| 5 | Quitar Total Nacional y Residencia Nivel 1 | Elimina dos columnas | Cada una tiene un único valor ("Total Nacional" y "Total"), así que no aportan nada |
| 6 | Renombrar columnas | Operación → `Tipo_Alojamiento`, Comunidades y Ciudades Autónomas → `CCAA`, Viajeros y pernoctaciones → `Medida`, Residencia: Nivel 2 → `Residencia` | Nombres cortos. `CCAA` coincide con la columna de `Dim_CCAA`, con la que se relaciona |
| 7 | Crear Fecha desde Periodo | Columna `Fecha = #date(año, mes, 1)` a partir de "2025M12" | El INE da el mes como texto. Una fecha real (día 1 de cada mes) se puede relacionar con el calendario del modelo |
| 8 | Fecha a tipo fecha | Tipo Fecha | Las columnas personalizadas salen sin tipo |
| 9 | Periodo 2016-2025 | Filtra Fecha entre 01/01/2016 y 01/12/2025 | Es el **periodo analizado** del proyecto. 2026 está incompleto (solo hasta septiembre) |
| 10 | Quitar Periodo | Elimina la columna de texto | La Fecha ya contiene esa información |
| 11 | Reemplazar ".." por null | `..` → null (toda la celda) | Signo del INE para dato no disponible. Como texto impediría convertir a número |
| 12 | Reemplazar "." por null | `.` → null (toda la celda) | Otro signo del INE para dato no disponible. Se marca **toda la celda** para no borrar los puntos de miles de "1.021.488" |
| 13 | Total a número | `Total` → Número entero con **configuración regional Español (España)** | El INE escribe `1.021.488`. Con configuración inglesa el punto se leería como decimal |
| 14 | Viajeros y Pernoctaciones en Columnas | **Columna dinámica** sobre `Medida` (valores: Total, sin agregar) | Pasa de 1 medida por fila a **1 columna por medida**. "Sin agregar" hace que una fila duplicada dé error en vez de sumarse sin avisar |
| 15 | Renombrar a Viajeros | Viajero → `Viajeros` | Nombre en plural, como en la tabla ⑦ |

### dim_geografia

| # | Paso en Power BI | Qué hace | Por qué |
|---|---|---|---|
| 1 | Origen | Conexión **Web** al CSV auxiliar del repositorio (UTF-8, **punto y coma**, sin detectar tipos) | Es la tabla auxiliar del grupo: provincia → CCAA → Región EGATUR |
| 2 | Cambiar tipo | Todas las columnas como texto | `Cod_CCAA` es un **código** ("01"), no una cantidad. Como número perdería el cero inicial |
| 3 | Encabezados promovidos | Usa la fila 1 como nombres de columna | — |

Tiene la **carga deshabilitada** (aparece en cursiva): solo sirve de base para `Dim_CCAA`.

### Dim_CCAA

| # | Paso en Power BI | Qué hace | Por qué |
|---|---|---|---|
| 1 | Origen | Referencia a `dim_geografia` | Parte de la tabla auxiliar y se actualiza sola |
| 2 | Columnas quitadas | Elimina la columna Provincia | La tabla ⑥ llega solo a nivel de comunidad |
| 3 | Duplicados quitados | **Quitar duplicados** sobre las 4 columnas | De 52 filas (una por provincia) a **19** (una por comunidad). Así la relación con la tabla de hechos es 1 → * y no de varios a varios |

---

## 4. Comprobaciones hechas

| Comprobación | Valor esperado | ✅ |
|---|---|---|
| Filas tras quitar los totales | 5 × 19 × 2 medidas × 2 residencias × 153 meses = **58.140** | ✅ |
| Filas tras el periodo 2016–2025 | 58.140 × 120 / 153 = **45.600** | ✅ |
| Celdas sin dato del INE | 2.888 vacías + 380 ".." + 2.900 "." = **6.168** (13,5 %), y **0 errores** tras convertir | ✅ |
| Dato concreto (hoteles, Andalucía, residentes en España, enero 2016) | **480.886** viajeros y **1.015.322** pernoctaciones, igual que el CSV | ✅ |
| Dato concreto (hoteles, Andalucía, residentes en España, diciembre 2025) | **680.437** viajeros y **1.297.464** pernoctaciones | ✅ |
| Las 19 CCAA suman el total nacional que se quitó (hoteles, extranjeros, 2025) | 63.689.047 frente a 63.689.042 del total nacional: diferencia de **5 viajeros**, por redondeos del INE | ✅ |
| Filas finales | **22.800** | ✅ |
| Dim_CCAA | **19 filas**; Region_EGATUR con **7 valores** (6 comunidades EGATUR + "Otras Comunidades Autónomas") | ✅ |

---

## 5. Preguntas que nos puede hacer el profe

**¿Cuál es el registro mínimo de esta tabla?**
Una fila = un tipo de alojamiento × una comunidad autónoma × una residencia (España o extranjero) × un mes, con 2 medidas: viajeros y pernoctaciones.

**¿Por qué esta tabla no es solo "EOH"?**
Porque junta cinco encuestas del INE: hoteles (EOH) y las cuatro de alojamientos extrahoteleros (campings, apartamentos turísticos, turismo rural y albergues). Por eso añade una dimensión nueva, **Tipo de alojamiento**.

**¿Por qué quitasteis el total nacional y el total de residentes?**
Porque son sumas de otras filas de la misma tabla. Si se dejan, al sumar en Power BI todo sale duplicado. El total nacional se obtiene sumando las 19 comunidades, y lo hemos comprobado (diferencia de 5 viajeros por redondeos del INE).

**¿Por qué mantenéis los residentes en España, si EGATUR solo mide extranjeros?**
Porque esta tabla también sirve para el análisis complementario "residentes frente a extranjeros". Para cruzarla con el gasto de EGATUR se filtra **Residentes en el Extranjero**, en la medida DAX o en el visual.

**¿Qué hicisteis con los ".." y los "."?**
Son signos del INE para datos que no se publican. Se pasan a **null**, nunca a cero: un cero diría que no vino nadie, y un null dice que no hay dato. Las medidas de Power BI ignoran los null al sumar.

**¿Por qué hay tantos datos vacíos?**
Son 3.082 de las 22.800 filas (13,5 %), casi todos de albergues (1.160), campings (808), turismo rural (582) y apartamentos (524) en comunidades pequeñas como Ceuta, Melilla, Murcia o Baleares. En hoteles solo faltan 8 filas. El análisis principal se apoya sobre todo en hoteles, que están prácticamente completos.

**¿Por qué no combinasteis la tabla con dim_geografia para añadir la región?**
Porque dim_geografia tiene una fila por provincia y duplicaría los datos. Creamos `Dim_CCAA` (una fila por comunidad) y la relacionamos en el modelo. Así la región está en un solo sitio y la relación es 1 → *.

**¿Por qué la fecha es el día 1 de cada mes?**
Porque el dato es mensual. Poner el día 1 permite relacionar la tabla con el calendario del modelo. No significa que todos los viajeros llegaran ese día.

**¿Qué riesgos o limitaciones tiene esta tabla?**
Los huecos de los alojamientos extrahoteleros en comunidades pequeñas. La EOH cuenta a quien se aloja en establecimientos reglados, no a todos los turistas (no incluye viviendas de alquiler turístico ni casas de familiares), así que sus viajeros **no** sirven como denominador del gasto de EGATUR. Y 2020 y 2021 son años atípicos por el COVID.
