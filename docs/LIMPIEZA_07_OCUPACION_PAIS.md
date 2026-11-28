# Limpieza de la tabla ⑦ — Viajeros y pernoctaciones según país de residencia (EOH)

**Resultado:** consulta `Fact_Ocupacion_Pais`, que es la tabla de hechos de viajeros y pernoctaciones en hoteles por país de residencia y mes.
**Consulta auxiliar:** `map_origen` (sin carga al modelo).

---

## 1. Antes y después

| | Antes (CSV del INE) | Después (Fact_Ocupacion_Pais) |
|---|---|---|
| **Filas** | 21.312 | **3.240** |
| **Registro mínimo** (1 fila =) | Mes × País × **una medida** (Viajero o Pernoctaciones) | **Mes × País**, con Viajeros y Pernoctaciones en columnas |
| **Periodo** | 1999M01 – 2026M09, en texto | **01/01/2016 – 01/12/2025**, como fecha real |
| **País** | Repartido en **dos columnas** (`RESIDENCIA/ORIGEN` y `Países`) | **Una sola columna** (`Pais_estandar`), con su `Mercado_EGATUR` |
| **Agregados** | Mezclados con los países (Total, UE27…) | Eliminados |

3.240 = 27 países × 120 meses (2016–2025).

---

## 2. Flujo de las consultas

```
map_origen.csv (GitHub)          CSV del INE (GitHub)
      │                                 │
      ▼                                 ▼
 map_origen                      Fact_Ocupacion_Pais  ✅ se carga al modelo
 (sin duplicados;   ─────────►   (combinación por nombre de país)
  no se carga)
```

---

## 3. Paso a paso y por qué

### map_origen: tabla de equivalencias de países

| # | Paso en Power BI | Qué hace | Por qué |
|---|---|---|---|
| 1 | Origen | Conexión Web a `datos/auxiliares/map_origen.csv` (UTF-8, punto y coma) | Es la tabla auxiliar común del proyecto |
| 2 | Columnas como texto | Paso automático: todo como texto | — |
| 3 | Primera fila como encabezado | Usa la fila 1 como nombres de columna | — |
| 4 | Quitar duplicados por nombre | Quita duplicados de `Nombre_en_archivo` (de 73 a 40 filas) | Un mismo nombre aparece en varios archivos ("Alemania" está en EGATUR y en la EOH). Si no se quitan, al combinar se **multiplicarían las filas** |
| — | *Carga deshabilitada* | No se carga al modelo | Solo sirve para traducir nombres en Power Query |

### Fact_Ocupacion_Pais

| # | Paso en Power BI | Qué hace | Por qué |
|---|---|---|---|
| 1 | Origen | Conexión Web al CSV en GitHub (UTF-8, tabulación, sin detectar tipos) | Misma ruta para los cuatro y actualización automática |
| 2 | Columnas como texto | Paso automático: todo como texto | Los tipos los decidimos nosotros |
| 3 | Primera fila como encabezado | Usa la fila 1 como nombres de columna | — |
| 4 | Juntar columnas de País | Columna personalizada: `if [Países] = null or [Países] = "" then [#"RESIDENCIA/ORIGEN"] else [Países]` | **El INE reparte el país en dos columnas.** Los europeos y África están en `Países`, mientras que Estados Unidos, Japón, América y Asia están en `RESIDENCIA/ORIGEN` (con `Países` vacío). Hay que unirlos en una sola columna |
| 5 | País a texto | Tipo Texto | — |
| 6 | Quitar columnas de país originales | Elimina `RESIDENCIA/ORIGEN` y `Países` | Ya están unificadas en `País` |
| 7 | Renombrar a País | Pone tilde al nombre de la columna | Coherencia de nombres |
| 8 | Reemplazar M por guion | En `Periodo`, `M` → `-` ("2025M07" → "2025-07") | Formato que Power BI reconoce como fecha. Es el **mismo método que en la tabla ③** |
| 9 | Valor a fecha | `Periodo` → Fecha (día 1 de cada mes) | Permite relacionarla con `Dim_Calendario` |
| 10 | Renombrar columna a Fecha | — | Nombre estándar de la clave temporal |
| 11 | Filtrar 2016 a 2025 | Entre 01/01/2016 y 31/12/2025 | Periodo analizado del proyecto: años completos, igual que la ① |
| 12 | Reemplazar . por null | `.` → null, **coincidiendo con toda la celda** | Es el símbolo del INE para "dato no publicado". Marcar *toda la celda* es imprescindible: si no, se borrarían los puntos de miles de **todos** los números |
| 13 | Reemplazar vacío por null | Celda vacía → null | Mismo motivo |
| 14 | Total a número | Número entero con configuración regional **Español (España)** | El INE escribe `6.890.613`. Así se lee bien el punto de miles |
| 15 | Medias a columnas | **Columna dinámica** sobre "Viajeros y pernoctaciones" (valores: Total, sin agregar) | Pasa de 1 medida por fila a **1 columna por medida** |
| 16 | Renombrar a Viajeros | "Viajero" → "Viajeros" | Nombre más claro |
| 17 | Combinar con map_origen | **Combinar consultas** (externa izquierda): `País` = `map_origen[Nombre_en_archivo]` | Traduce cada nombre del INE al **país estándar** y a su **Mercado EGATUR**, para poder compararlo con el gasto. **Coinciden las 3.840 filas** |
| 18 | Expandir país y mercado | Expande `Pais_estandar`, `Mercado_EGATUR` y `Tipo` | — |
| 19 | Quitar agregados y sin datos | Quita `Tipo = Agregado` y el país "Asia (sin Japón)" | Los agregados (Total, Residentes en el Extranjero, UE28 sin España y UE27_2020 sin España) **son sumas de otros países**: si se dejan, se cuenta dos veces. Asia (sin Japón) **no tiene ni un dato** en todo el periodo |
| 20 | Quitar columnas auxiliares | Elimina `País` (original) y `Tipo` | Ya no hacen falta |

---

## 4. Los valores que faltan: ~520 celdas sin dato del INE ⚠️

Entre 2016 y 2025, **518 celdas de la columna Total no traen número**. **No son errores nuestros: son huecos de la propia fuente.** Los convertimos en **nulo**, nunca en 0.

| Qué falta | Celdas | Por qué |
|---|---|---|
| `.` en **todos los países**, en **mayo y junio de 2020** | 112 | **Cierre de hoteles por el COVID-19.** Con tan pocos viajeros, el INE no publica el desglose por país (sí publica el total nacional: 98.561 viajeros en mayo de 2020) |
| Celdas vacías en **Rusia** desde mayo de 2020 | ~96 | Primero por el COVID y, desde 2022, por las **sanciones**, que cortan los vuelos directos. El INE deja de publicar Rusia por separado |
| Celdas vacías en **Asia (sin Japón)** en **todo el periodo** | 240 | El INE **no publica esta categoría** entre 2016 y 2025. Por eso se elimina del todo (paso 19) |
| Celdas vacías en **UE27_2020 sin España** | 78 | Es un agregado y se elimina igualmente (paso 19) |

### ¿Por qué nulo y no 0?

**Un 0 significa "no vino nadie"**, y eso es falso: los rusos de 2023 o los alemanes de mayo de 2020 existieron, pero el INE no publicó cuántos fueron. Con un 0:
- La **media mensual** de ese país saldría **más baja** de lo real.
- Un gráfico mostraría una **caída a cero** que no ocurrió.

Con **nulo**, Power BI **ignora la celda** en sumas y medias, y en los gráficos aparece como hueco, que es lo honesto.

### ¿Qué consecuencias tiene para el análisis?

Hemos comparado la **suma de los 27 países** con el **total nacional del INE**, año por año:

| Año | Total INE (viajeros) | Suma de los 27 países | Diferencia |
|---|---|---|---|
| 2016–2019 | — | — | **0 %**: cuadra exactamente |
| 2020 | 34.589.071 | 34.454.782 | 0,39 % (huecos de mayo y junio por el COVID) |
| 2021 | 60.724.132 | 60.631.407 | 0,15 % |
| 2022 | 102.882.568 | 102.609.817 | 0,27 % |
| 2023 | 111.991.772 | 111.302.579 | 0,62 % |
| 2024 | 116.166.159 | 115.038.444 | 0,97 % |
| 2025 | 118.327.077 | 117.064.002 | **1,07 %** (viajeros que el INE cuenta en el total pero no publica por país, sobre todo Rusia) |

**Conclusión:** la suma por países es **fiable** (como mucho, un 1 % por debajo del total en 2025). Los totales nacionales se toman siempre del INE y los países se usan para **comparar mercados**. Esto se indicará como **limitación** en la memoria.

---

## 5. Comprobaciones hechas

| Comprobación | Valor esperado | ✅ |
|---|---|---|
| Configuración regional (Total, diciembre de 2025) | 6.890.613 viajeros, no 6,89 | ✅ |
| Alemania, enero de 2016 | 257.698 viajeros · 1.885.204 pernoctaciones (igual que el CSV) | ✅ |
| Fechas distintas | 120 (enero de 2016 – diciembre de 2025) | ✅ |
| Países tras quitar agregados y Asia | 27 | ✅ |
| Mercados EGATUR | 7 (los 5 mercados + Resto del Mundo + Residentes en España), ninguno vacío | ✅ |
| Filas coincidentes al combinar con map_origen | 3.840 de 3.840 | ✅ |
| Errores en Viajeros y Pernoctaciones | 0 % | ✅ |
| Suma de los países frente al total del INE (2016–2019) | Diferencia del 0 % | ✅ |

---

## 6. Preguntas que nos puede hacer el profe

**¿Cuál es el registro mínimo de esta tabla?**
Una fila = un país de residencia × un mes, con dos medidas: viajeros y pernoctaciones.

**¿Por qué había que juntar dos columnas de país?**
Porque el INE organiza los orígenes en dos niveles. Los países europeos y África van en `Países`, mientras que Estados Unidos, Japón, América y Asia aparecen en `RESIDENCIA/ORIGEN` con `Países` vacío. Si solo usáramos una columna, perderíamos mercados tan importantes como Estados Unidos.

**¿Por qué quitasteis los agregados?**
Porque son **sumas de otros países**. Por ejemplo, "Residentes en el Extranjero" es la suma de todos los extranjeros. Si se dejan junto a los países, al sumar en Power BI ese volumen **se cuenta dos veces**.

**¿Por qué convertisteis los huecos en nulo y no en 0?**
Porque un 0 significaría que no vino nadie, y es falso: el INE simplemente no publicó el dato (cierre por el COVID, Rusia tras las sanciones). Con nulo, sumas y medias ignoran la celda en lugar de falsearla.

**¿Cuadra la suma de países con el total del INE?**
Sí: entre 2016 y 2019 cuadra al 100 %. Desde 2020 la suma queda ligeramente por debajo, como máximo un 1,07 % en 2025, por los datos que el INE no desglosa por país. Lo tenemos medido y documentado.

**¿Por qué no comparáis los viajeros de la EOH con los turistas de EGATUR?**
Porque miden poblaciones distintas. La EOH solo cuenta a quien se aloja en **hoteles** e incluye a los **residentes en España**. EGATUR cuenta a todos los turistas **extranjeros**, se alojen donde se alojen. Comparamos **tendencias y pesos por mercado**, no cifras absolutas.

**¿Qué aporta esta tabla que no tenga la de gasto?**
Es **mensual**, así que permite analizar la **estacionalidad** por mercado. El gasto (①) solo es anual.

**¿Qué hace "Residentes en España" en la tabla?**
Se conserva como contexto: permite comparar el turismo nacional con el internacional en los hoteles. Al comparar con el gasto de EGATUR, que solo mide extranjeros, se filtra.
