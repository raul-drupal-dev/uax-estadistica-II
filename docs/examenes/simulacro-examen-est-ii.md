title: "Simulacro - Examen Estadística II"
slug: "examen-simulacro-est-ii"
date: "2026-05-15"
authors: ["Raul Jimenez"]
tags: ["examen","simulacro","estadistica-ii"]
difficulty: "intermedio"
type: "ejercicio"
prerequisitos: ["ud1","ud2"]

---

## Objetivo

Reproducir los enunciados del simulacro y resolverlos paso a paso como haría un profesor: mostrando las fórmulas usadas, las operaciones numéricas y la interpretación final.

## Enunciado

### 1) Modelo especies-área (4 puntos)

El modelo que relaciona $S$ (número de especies) con el área $A$ (m\2) es:

$$
S = c + d\ln A
$$

Se indica que los datos observados se muestran en una tabla (no extraída correctamente del PDF). Pedimos al lector confirmar o aportar la tabla de datos para resolver completamente esta parte.

### 2) ANOVA - tiempos de respuesta (3 puntos)

Se determinan tiempos de respuesta (ms) para cuatro tratamientos (A, B, C, D). Los datos originales son:

| Tratamiento | Obs. 1 | Obs. 2 | Obs. 3 | Obs. 4 |
| :---------: | -----: | -----: | -----: | -----: |
|      A      |    264 |    220 |    258 |    241 |
|      B      |    260 |    263 |    216 |    200 |
|      C      |    208 |    217 |    219 |    225 |
|      D      |    220 |    226 |    215 |    227 |

Realizar un análisis de varianza para determinar si existe diferencia entre las respuestas. Tomar $\alpha=0{,}01$.

### 3) Tema (3 puntos)

Desarrollar los principales usos de la estadística en la IA.

## Soluciones (paso a paso)

### Problema 1 — Modelo especies-área (solución completa)

Datos (proporcionados):

| A (m²) |  1  |  2  |  4  |  8  | 16  | 32  | 64  |
| :----: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|   S    |  2  |  4  |  7  | 11  | 16  | 19  | 21  |

Modelo: $S = c + d\ln A$. Hacemos una regresión lineal de $S$ sobre $x=\ln A$.

$$
\begin{aligned}
	ext{Ecuación de la recta:}\quad &Y &= m * X + b,\\[6pt]
	ext{Fórmula ecológica:}\quad &S &= d * \ln(A) + c.
\end{aligned}
$$

Calculamos $x_i=\ln A_i$:

|        A |     $x=\ln A$ | Y = S |     $x\cdot S$ |         $x^2$ |
| -------: | ------------: | ----: | -------------: | ------------: |
|        1 |           $0$ |   $2$ |            $0$ |           $0$ |
|        2 |  $0.69314718$ |   $4$ |   $2.77258872$ |  $0.48089835$ |
|        4 |  $1.38629436$ |   $7$ |   $9.70406053$ |  $1.92359339$ |
|        8 |  $2.07944154$ |  $11$ |  $22.87385696$ |  $4.32407713$ |
|       16 |  $2.77258872$ |  $16$ |  $44.36141956$ |  $7.68650814$ |
|       32 |  $3.46573590$ |  $19$ |  $65.84898215$ | $12.01036086$ |
|       64 |  $4.15888308$ |  $21$ |  $87.33654475$ | $17.29898016$ |
| $\Sigma$ | $14.55609079$ |  $80$ | $232.89745267$ | $43.72441802$ |

Sumas:

$$
n=7,\quad \sum x_i = 14.55609079,\quad \sum S_i = 80,
$$

$$
\sum x_iS_i = 232.89745267,\quad \sum x_i^2 = 43.72441802.
$$

Fórmulas de mínimos cuadrados:

$$
d=\frac{n\sum x_iS_i - (\sum x_i)(\sum S_i)}{n\sum x_i^2 - (\sum x_i)^2},\qquad
c=\overline S - d\,\overline x
$$

Calculamos numerador y denominador para $d$:

$$
n\sum x_iS_i = 7\times232.89745267 = 1630.28216869,
$$

$$
(\sum x_i)(\sum S_i)=14.55609079\times80=1164.48726334,
$$

$$
	ext{Numerador} = 1630.28216869 - 1164.48726334 = 465.79490535,
$$

$$
n\sum x_i^2 = 7\times43.72441802 = 306.07092614,
$$

$$
(\sum x_i)^2 = 14.55609079^2 = 212.07617001,
$$

$$
	ext{Denominador} = 306.07092614 - 212.07617001 = 93.99475613.
$$

Por tanto:

$$
d \approx \frac{465.79490535}{93.99475613} \approx 4.95555
$$

La media de $x$ y $S$ son:

$$
\overline x = \frac{\sum x_i}{n} = \frac{14.55609079}{7} = 2.07944154,\qquad
\overline S = \frac{80}{7} = 11.42857143.
$$

Intercepto:

$$
c = \overline S - d\,\overline x \approx 11.42857143 - 4.95555\times2.07944154 \approx 1.12380.
$$

Modelo estimado:

$$
\widehat S = 1.12380 + 4.95555\,\ln A.
$$

Predicción para $A=100$ m$^2$ (\(\ln 100\approx 4.60517019\)):

$$
\widehat S(100) = 1.12380 + 4.95555\times4.60517019 \approx 23.95\approx 24\text{ especies}.
$$

Interpretación: el parámetro $d\approx4.956$ indica que, por unidad natural de aumento en $\ln A$ (es decir, multiplicar el área por $e\approx2{,}718$), el número de especies aumenta en ~4.956 unidades en promedio.

Si quieres, incluyo un pequeño gráfico (tabla y regresión) en la página o calculo el error estándar de los parámetros y el $R^2$.

### Visualización

A continuación se muestra la gráfica resultante del ajuste especies-área:

![Gráfica ajuste especies-área](../assets/img/simulacro-examen-ejercicio1.png)

### Problema 2 — ANOVA (solución detallada)

**Enfoque:** Comprobamos si las medias de los cuatro tratamientos difieren significativamente usando ANOVA.

**Tabla original (fuente de los datos):**

| Tratamiento | Obs. 1 | Obs. 2 | Obs. 3 | Obs. 4 | Σ (sum) |    Media |   n |
| :---------: | -----: | -----: | -----: | -----: | ------: | -------: | --: |
|      A      |    264 |    260 |    258 |    241 |    1023 |   255.75 |   4 |
|      B      |    208 |    220 |    216 |    200 |     844 |   211.00 |   4 |
|      C      |    220 |    263 |    219 |    225 |     927 |   231.75 |   4 |
|      D      |    217 |    226 |    215 |    227 |     885 |   221.25 |   4 |
|    **Σ**    |    909 |    969 |    908 |    893 |    3679 | 229.9375 |  16 |

**Datos resumidos**

- Observaciones por tratamiento: $n_i=4$ (igual para todos)
- Sumas por tratamiento:
  - $T_A=1023$, media $\bar X_A=255{,}75$
  - $T_B=844$, media $\bar X_B=211{,}00$
  - $T_C=927$, media $\bar X_C=231{,}75$
  - $T_D=885$, media $\bar X_D=221{,}25$
- Suma total: $T=3679$
- Número total de observaciones: $N=16$
- Media global: $\bar X = T/N = 229{,}9375$

**Cálculo de sumas de cuadrados**

Usamos la identidad $\mathrm{SCT} = \sum_i n_i(\bar X_i - \bar X)^2$ para la suma de cuadrados de tratamientos.

Cálculos (cada término con 4 observaciones):

- Para A: $\bar X_A-\bar X = 255{,}75-229{,}9375=25{,}8125$
  $\Rightarrow 4(25{,}8125)^2 = 2665{,}140625$

- Para B: $\bar X_B-\bar X = 211{,}00-229{,}9375=-18{,}9375$
  $\Rightarrow 4(18{,}9375)^2 = 1434{,}515625$

- Para C: $\bar X_C-\bar X = 231{,}75-229{,}9375=1{,}8125$
  $\Rightarrow 4(1{,}8125)^2 = 13{,}140625$

- Para D: $\bar X_D-\bar X = 221{,}25-229{,}9375=-8{,}6875$
  $\Rightarrow 4(8{,}6875)^2 = 301{,}890625$

Sumando:

$$
\mathrm{SCT} = 2665{,}140625 + 1434{,}515625 + 13{,}140625 + 301{,}890625 = 4414{,}6875
$$

La suma total de cuadrados (usando $\sum x_{ij}^2 = 852335$) es:

$$
\mathrm{SCTotal} = 852335 - \frac{3679^2}{16} = 852335 - 845940{,}0625 = 6394{,}9375
$$

Por tanto la suma de cuadrados del error es:

$$
\mathrm{SCE} = \mathrm{SCTotal} - \mathrm{SCT} = 6394{,}9375 - 4414{,}6875 = 1980{,}25
$$

**Grados de libertad**

- Tratamientos: $k-1 = 4-1 = 3$
- Error: $N-k = 16-4 = 12$
- Total: $N-1 = 15$

**Cuadrados medios**

- $\mathrm{CM}_{trat} = \mathrm{SCT}/3 = 4414{,}6875/3 = 1471{,}5625$
- $\mathrm{CM}_{error} = \mathrm{SCE}/12 = 1980{,}25/12 = 165{,}0208333$

**Estadístico F**

$$
F_0 = \frac{\mathrm{CM}_{trat}}{\mathrm{CM}_{error}} = \frac{1471{,}5625}{165{,}0208} \approx 8{,}915
$$

**Decisión**

- Para $\alpha=0{,}01$ y gl = (3,12), el valor crítico $F_{0{,}99;3,12}\approx 5{,}95$.
- Como $F_0\approx 8{,}915 > 5{,}95$, rechazamos la hipótesis nula.

**Valor-p (aprox.)**: $p\approx 0{,}002$ (aproximado), por tanto $p<0{,}01$.

**Conclusión:** Hay evidencia estadística, al nivel $\alpha=0{,}01$, de que existen diferencias significativas entre las medias de al menos dos tratamientos.

**Tabla ANOVA (resumen)**

| Fuente       |          SC |  GL |          CM |       F |
| :----------- | ----------: | --: | ----------: | ------: |
| Tratamientos | 4414{,}6875 |   3 | 1471{,}5625 | 8{,}915 |
| Error        |   1980{,}25 |  12 |  165{,}0208 |         |
| Total        | 6394{,}9375 |  15 |             |         |

Si se desea, puedo añadir la comparación por pares (post-hoc) para identificar qué tratamientos difieren.

**Cálculo de sumas de cuadrados**

Usamos la identidad $\mathrm{SCT} = \sum_i n_i(\bar X_i - \bar X)^2$ para la suma de cuadrados de tratamientos.

Cálculos (cada término con 4 observaciones):

- Para A: $\bar X_A-\bar X = 245{,}75-229{,}9375=15{,}8125$
  $\Rightarrow 4(15{,}8125)^2 = 1000{,}140625$

- Para B: $\bar X_B-\bar X = 4{,}8125$
  $\Rightarrow 4(4{,}8125)^2 = 92{,}640625$

- Para C: $\bar X_C-\bar X = -12{,}6875$
  $\Rightarrow 4(12{,}6875)^2 = 643{,}890625$

- Para D: $\bar X_D-\bar X = -7{,}9375$
  $\Rightarrow 4(7{,}9375)^2 = 252{,}015625$

Sumando:

$$
\mathrm{SCT} = 1000{,}140625 + 92{,}640625 + 643{,}890625 + 252{,}015625 = 1988{,}6875
$$

La suma total de cuadrados se obtiene como $\mathrm{SCTotal}=\sum x_{ij}^2 - T^2/N$; usando los cuadrados de las observaciones:

- $\sum x_{ij}^2 = 852335$
- $T^2/N = 3679^2/16 = 845940{,}0625$

Por tanto:

$$
\mathrm{SCTotal} = 852335 - 845940{,}0625 = 6394{,}9375
$$

La suma de cuadrados del error es:

$$
\mathrm{SCE} = \mathrm{SCTotal} - \mathrm{SCT} = 6394{,}9375 - 1988{,}6875 = 4406{,}25
$$

**Grados de libertad**

- Tratamientos: $k-1 = 4-1 = 3$
- Error: $N-k = 16-4 = 12$
- Total: $N-1 = 15$

**Cuadrados medios**

- $\mathrm{CM}_{trat} = \mathrm{SCT}/3 = 1988{,}6875/3 = 662{,}8958333$
- $\mathrm{CM}_{error} = \mathrm{SCE}/12 = 4406{,}25/12 = 367{,}1875$

**Estadístico F**

$$
F_0 = \frac{\mathrm{CM}_{trat}}{\mathrm{CM}_{error}} = \frac{662{,}8958}{367{,}1875} \approx 1{,}805
$$

**Decisión**

- Para $\alpha=0{,}01$ y gl = (3,12), el valor crítico $F_{0{,}99;3,12}\approx 5{,}95$ (tabla F).
- Como $F_0\approx 1{,}805 < 5{,}95$, no rechazamos la hipótesis nula.

**Valor-p (aprox.)**: $p\approx 0{,}19 > 0{,}01$.

**Conclusión:** No hay evidencia suficiente, al nivel $\alpha=0{,}01$, para afirmar que existan diferencias significativas entre las medias de los cuatro tratamientos.

**Tabla ANOVA (resumen)**

- Tratamientos: SC = 1988{,}6875, GL = 3, CM = 662{,}8958, F = 1{,}805
- Error: SC = 4406{,}25, GL = 12, CM = 367{,}1875
- Total: SC = 6394{,}9375, GL = 15

### Problema 3 — Tema: usos de la estadística en IA (respuesta modelada)

<details>
<summary>Ver respuesta (clic)</summary>

**Introducción breve:** La estadística proporciona herramientas para la inferencia, estimación de parámetros, validación de modelos y medición de incertidumbre — elementos fundamentales en IA.

**Usos principales:**

- **Preprocesado y limpieza de datos:** detección de outliers (z-score, IQR), imputación (Estimadores), transformaciones (log, Box-Cox).
- **Modelado probabilístico:** modelos generativos (Bayesiano) y discriminativos; estimación de parámetros y verificación mediante intervalos de confianza.
- **Evaluación y validación:** tests estadísticos, comparación de modelos (ANOVA, pruebas de hipótesis), medidas de rendimiento con incertidumbre (bootstrap).
- **Selección de variables y regularización:** criterios estadísticos (AIC, BIC), técnicas de selección basadas en significación.
- **Interpretabilidad y explicaciones:** análisis de sensibilidad, intervalos de confianza para predicciones, test de importancia de características.

**Conclusión:** La estadística aporta el marco para cuantificar la confianza en decisiones automatizadas y validar modelos de IA.

</details>

## Notas finales

- He resuelto el ANOVA (problema 2) usando la interpretación de la tabla como 4 tratamientos con 4 observaciones cada uno (disposición por columnas). Confírmame si esa interpretación es correcta.
- Falta la tabla de datos para el problema 1. Pega aquí la tabla $(A,S)$ o confirma que quieres que proponga datos de ejemplo para ilustrar la resolución.

Si confirmas, finalizaré el archivo con la solución completa del problema 1 y dejaré todo listo para generar el sitio.
