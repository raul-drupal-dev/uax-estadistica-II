title: "Ejercicio: Ventas mensuales — Regresión lineal"
slug: "examen-ventas-regresion"
date: "2026-05-16"
authors: ["Profesor Nombre","Raul Jimenez"]
tags: ["examen","regresion","ud3"]
difficulty: "intermedio"
type: "ejercicio"
prerequisitos: ["ud3-recta-minimos-cuadrados"]

---

Objetivo: Resolver paso a paso el ejercicio sobre ventas mensuales y análisis de regresión lineal.

Descripción del problema

Una empresa desea analizar si existe una relación entre el número de mes del año y sus ventas mensuales (en unidades de venta). Disponemos de los datos de un año:

| Mes (x) | Ventas (y) |
| ------: | ---------: |
|       1 |         18 |
|       2 |         25 |
|       3 |         27 |
|       4 |         40 |
|       5 |         45 |
|       6 |         48 |
|       7 |         52 |
|       8 |         60 |
|       9 |         63 |
|      10 |         75 |
|      11 |         78 |
|      12 |         90 |

Lista de ejercicios

1. Representar el diagrama de dispersión de las ventas en función del mes.
2. Calcular la recta de regresión lineal que explica las ventas en función del mes: y = a + bx.
3. Interpretar económicamente el significado de la pendiente b.
4. Calcular el coeficiente de determinación R² e interpretar su significado.
5. Estimar, utilizando la recta de regresión obtenida, las ventas correspondientes al mes 13.
6. Comentar si el modelo lineal parece adecuado para explicar las ventas de la empresa.
7. Construir la tabla ANOVA.
8. Construir la tabla del MRLS.
9. Calcular el intervalo de confianza para las ventas medias en el mes 13.
10. Calcular el intervalo de predicción para las ventas de una tienda en el mes 13.

## Ejercicio 1 — Diagrama de dispersión

A continuación se muestra el diagrama de dispersión de las ventas (puntos) respecto al mes y una línea guía.

![Diagrama de dispersión](../assets/examenes/ejercicio-ventas-diagrama-dispersion.svg)

**Observación:** El diagrama muestra una tendencia creciente en las ventas a lo largo de los meses; visualmente parece existir una relación aproximadamente lineal positiva entre el mes y las ventas.

<details>
<summary>Comentario breve sobre el gráfico (clic para expandir)</summary>

- Los puntos aumentan de forma bastante regular; no se aprecian valores atípicos extremos.
- La dispersión alrededor de una posible recta es moderada, sugiriendo que un modelo lineal puede ser razonable como primera aproximación.

</details>

---

## Ejercicio 2 — Cálculo de la recta de regresión ✨

Objetivo: calcular la recta de regresión lineal por mínimos cuadrados
$$\hat{y} = a + b x$$
y mostrar paso a paso cómo se obtienen los coeficientes $a$ y $b$ a partir de los datos.

### Paso 1 — Definiciones y fórmulas

- Número de observaciones: $n$.
- Sumatorios necesarios:
  - $\displaystyle \sum x_i,\; \sum y_i,\; \sum x_i^2,\; \sum x_i y_i$.

Las fórmulas para la pendiente $b$ y la ordenada en el origen $a$ son:

$$
b = \frac{n\sum x_i y_i - (\sum x_i)(\sum y_i)}{n\sum x_i^2 - (\sum x_i)^2},
\qquad
a = \bar{y} - b\,\bar{x}.
$$

### Paso 2 — Cálculo de sumatorios (valores numéricos)

De los datos (meses 1..12 y ventas en unidades de venta) obtenemos:

- $n = 12$
- $\displaystyle \sum x_i = 78$
- $\displaystyle \sum y_i = 621$
- $\displaystyle \sum x_i^2 = 650$
- $\displaystyle \sum x_i y_i = 4921$
- $\bar{x} = \dfrac{\sum x_i}{n} = 6.5$
- $\bar{y} = \dfrac{\sum y_i}{n} = 51.75$

### Paso 3 — Cálculo de $b$ y $a$ con sustitución numérica

Calculamos el numerador y denominador de $b$:

$$\text{num} = n\sum x_i y_i - (\sum x_i)(\sum y_i) = 12\cdot4921 - 78\cdot621 = 10614,$$

$$\text{den} = n\sum x_i^2 - (\sum x_i)^2 = 12\cdot650 - 78^2 = 1716.$$

Por tanto

$$
b = \frac{10614}{1716} = 6.1853146853\approx 6.185315.
$$

Y la ordenada en el origen

$$
a = \bar{y} - b\,\bar{x} = 51.75 - 6.1853146853\cdot 6.5 = 11.5454545455\approx 11.545455.
$$

Así, la recta de regresión (valores redondeados) es:

$$\boxed{\;\hat{y} = 11.545455 + 6.185315\,x\; }$$

### Paso 4 — Tabla de cálculos intermedios

A continuación mostramos, para cada observación, los cálculos utilizados: $x$, $y$, $x^2$, $x\,y$, la predicción $\hat{y}$ y el residuo $e_i = y_i - \hat{y}_i$.

|     x | y (unidades de venta) |    $x^2$ |   $x\,y$ | $\hat{y}=a+bx$ | residuo $y-\hat{y}$ |
| ----: | --------------------: | -------: | -------: | -------------: | ------------------: |
|     1 |                    18 |        1 |       18 |         17.731 |               0.269 |
|     2 |                    25 |        4 |       50 |         23.916 |               1.084 |
|     3 |                    27 |        9 |       81 |         30.101 |              -3.101 |
|     4 |                    40 |       16 |      160 |         36.287 |               3.713 |
|     5 |                    45 |       25 |      225 |         42.472 |               2.528 |
|     6 |                    48 |       36 |      288 |         48.657 |              -0.657 |
|     7 |                    52 |       49 |      364 |         54.843 |              -2.843 |
|     8 |                    60 |       64 |      480 |         61.028 |              -1.028 |
|     9 |                    63 |       81 |      567 |         67.213 |              -4.213 |
|    10 |                    75 |      100 |      750 |         73.399 |               1.601 |
|    11 |                    78 |      121 |      858 |         79.584 |              -1.584 |
|    12 |                    90 |      144 |     1080 |         85.769 |               4.231 |
| Σx=78 |                Σy=621 | Σx^2=650 | Σxy=4921 |     Σŷ=621.000 |      Σ(resid)=0.000 |

> **Observación:** las columnas $x^2$ y $x\,y$ son las que alimentan los sumatorios usados en las fórmulas anteriores; la suma de la columna $x\,y$ es $4921$ y la de $x^2$ es $650$ (comprobación).

## Ejercicio 3 — Interpretación económica de la pendiente (b)

La pendiente calculada es

$$b \approx 6.185315\;\text{(unidades de venta por mes)}.$$

Interpretación:

- En promedio, y según el modelo lineal ajustado, **cada mes adicional se asocia con un incremento de aproximadamente 6.185 unidades de venta** en la empresa. Esto quiere decir que la previsión media de ventas para el mes $x+1$ se incrementa en unas 6.185 unidades respecto al mes $x$.
- Unidades y escala: la pendiente tiene unidades "unidades de venta por mes"; por ejemplo, pasar de mes 6 a mes 7 incrementa la venta esperada en ~6.185 unidades.
- Consideraciones económicas y prácticas:
  - Es una estimación promedio basada en los datos observados: no implica causalidad (el mes no "causa" ventas), sino que describe una tendencia temporal.
  - Puede reflejar factores como crecimiento estacional, efecto promocional acumulado o expansión del mercado; conviene investigar causas externas antes de tomar decisiones basadas solo en la pendiente.
  - Al ser un valor medio, hay variabilidad: algunos meses concretos pueden quedar por encima o por debajo (ver residuos en la tabla).

## Ejercicio 4 — Coeficiente de determinación $R^2$ y su interpretación

Definición y fórmulas:

$$
\text{SST} = \sum_{i=1}^n (y_i - \bar{y})^2,\qquad
	ext{SSR} = \sum_{i=1}^n (\hat{y}_i - \bar{y})^2,\qquad
	ext{SSE} = \sum_{i=1}^n (y_i - \hat{y}_i)^2.
$$

El coeficiente de determinación se define como

$$R^2 = \frac{\text{SSR}}{\text{SST}} = 1 - \frac{\text{SSE}}{\text{SST}}.$$

Valores numéricos (ya calculados):

- $\text{SST} = 5552.25$
- $\text{SSR} = 5470.910839$
- $\text{SSE} = 81.339161$

Líneas con los términos usados para el cálculo:

- $\displaystyle \text{SST} = \sum_{i=1}^{12}(y_i-\bar{y})^2 = (18-51.75)^2 + (25-51.75)^2 + \dots + (90-51.75)^2 = 5552.25$.

- $\displaystyle \text{SSR} = \sum_{i=1}^{12}(\hat{y}_i-\bar{y})^2 = (17.731-51.75)^2 + (23.916-51.75)^2 + \dots + (85.769-51.75)^2 = 5470.910839$.

- $\displaystyle \text{SSE} = \sum_{i=1}^{12}(y_i-\hat{y}_i)^2 = (18-17.731)^2 + (25-23.916)^2 + \dots + (90-85.769)^2 = 81.339161$.

Por tanto:

$$R^2 = \frac{5470.910839}{5552.25} \approx 0.985350 \; (98.535\%).$$

Interpretación:

- El modelo lineal explica aproximadamente el 98.5% de la variabilidad total de las ventas observadas. Es un ajuste muy alto: la recta captura casi toda la tendencia de los datos.
- En términos prácticos, esto indica que el mes (variable explicativa) es un buen predictor lineal de las ventas en este conjunto de datos.
- Precauciones:
  - Un R² elevado no garantiza causalidad ni que el modelo sea correcto fuera del rango de los datos (extrapolación peligrosa).
  - Posibles fuentes de un R² alto: verdadera relación lineal, pocos puntos atípicos, o datos con fuerte tendencia temporal.
  - Conviene analizar residuos y realizar pruebas de significación del coeficiente (p-valor para la pendiente) para confirmar que la pendiente es significativamente distinta de cero.

Valor ajustado (R² ajustado) para una regresión lineal simple:

$$R^2_{adj} = 1 - (1-R^2)\frac{n-1}{n-2} \approx 1 - (1-0.98535)\frac{11}{10} \approx 0.9839.$$

Esto confirma que el ajuste sigue siendo muy alto tras penalizar por el número de parámetros.

## Ejercicio 5 — Estimación para el mes 13

Usamos la recta estimada

$$\hat{y} = 11.545454545454547 + 6.185314685314685\,x.$$

Para $x=13$:

$$\hat{y}_{13} = 11.545454545454547 + 6.185314685314685\cdot13 = 91.95454545454545.$$

Interpretación: la predicción puntual para el mes 13 es aproximadamente **91.95 unidades de venta**.

> Nota: el valor exacto racional es $\hat{y}_{13}=\dfrac{26299}{286}\approx91.9545$.

## Ejercicio 6 — ¿El modelo lineal es adecuado?

Números clave que ayudan a juzgar la adecuación:

- $\text{SSE} = 81.33916083916093$ (suma de cuadrados de los residuos).
- Error estándar de la estimación: $s_e = \sqrt{\text{SSE}/(n-2)} = \sqrt{81.33916083916093/10} \approx 2.8520$ unidades.
- Residuo medio (suma): aproximadamente $0$ (numéricamente 1.07e-14), mínimo $-4.2133$, máximo $4.2308$ (ver tabla de residuos).

Evaluación cualitativa y recomendaciones:

- El ajuste es excelente en términos de $R^2$ (≈98.5%) y la dispersión de residuos es pequeña (error típico ≈ 2.85 unidades) comparada con la media de ventas (≈51.75). Esto sugiere que el modelo lineal explica bien la tendencia observada.
- No obstante, antes de aceptar el modelo definitivamente conviene:
  - Comprobar gráficamente los residuos (residuo vs $x$ y QQ-plot) para detectar heterocedasticidad o desviaciones de normalidad.
  - Ver si hay autocorrelación (series temporales): aplicar Durbin–Watson u otras pruebas si los datos son serie temporal.
  - Considerar efectos estacionales o no lineales (p. ej. polinomios, transformaciones o términos estacionales) si se identifican patrones en los residuos.
- Con los datos disponibles y como herramienta de predicción a corto plazo, el modelo lineal parece adecuado y razonable.

## Ejercicio 7 — Tabla ANOVA (análisis de varianza) paso a paso

Objetivo: construir la tabla ANOVA que descompone la variabilidad total en componente explicada por la regresión (SSR) y componente residual (SSE), y calcular el estadístico F para probar la significancia del modelo.

Recordemos sumas ya calculadas:

- $\text{SST} = 5552.25$ (total, df = $n-1 = 11$)
- $\text{SSR} = 5470.910839$ (regresión, df = 1)
- $\text{SSE} = 81.33916083916093$ (residuos, df = $n-2 = 10$)

Paso a paso:

1. Grados de libertad
   - Regresión: $df_{reg}=1$ (un predictor)
   - Residuos: $df_{res}=n-2=10$
   - Total: $df_{tot}=n-1=11$

2. Medias cuadráticas (Mean Squares)
   - $\displaystyle MSR = \frac{SSR}{df_{reg}} = \frac{5470.910839}{1} = 5470.910839.$
   - $\displaystyle MSE = \frac{SSE}{df_{res}} = \frac{81.33916083916093}{10} = 8.133916083916093.$

3. Estadístico F
   - $\displaystyle F = \frac{MSR}{MSE} = \frac{5470.910839}{8.133916083916093} \approx 672.60478.$

4. p-valor y decisión
   - Con $df_1=1, df_2=10$ y $F\approx672.60$, el p-valor es extremadamente pequeño (p \ll 0.001). El valor crítico para $\alpha=0.05$ es aproximadamente $F_{0.95,1,10}\approx 4.96$, por tanto $F\gg F_{crit}$ y rechazamos la hipótesis nula $H_0:$ "la pendiente es 0".

   **Hipótesis (claras para examen)**
   - $H_0$: $\beta_1 = 0$ — la pendiente poblacional es cero, es decir, el mes no tiene efecto lineal sobre las ventas (no hay relación lineal).
   - $H_1$: $\beta_1 \neq 0$ — la pendiente poblacional no es cero; existe una relación lineal entre mes y ventas.

   En términos de sumas de cuadrados: bajo $H_0$ la variabilidad explicada por la regresión sería nula (SSR cercana a 0) y por tanto $F$ no sería grande. Rechazar $H_0$ (como aquí) indica evidencia estadística de que $\beta_1\neq0$.

5. Tabla ANOVA resumen

| Fuente    |          SS |  df |          MS |         F | p-valor |
| --------- | ----------: | --: | ----------: | --------: | ------: |
| Regresión | 5470.910839 |   1 | 5470.910839 | 672.60478 | < 0.001 |
| Residuos  |   81.339161 |  10 |    8.133916 |           |         |
| Total     |     5552.25 |  11 |             |           |         |

Explicación de los números en la tabla:

- La columna SS contiene las sumas de cuadrados ya calculadas.
- MS = SS/df: el MSR es muy grande porque SSR recoge casi toda la variabilidad total; MSE es pequeño porque los residuos son reducidos.
- El estadístico F compara la varianza explicada (MSR) con la varianza residual (MSE); un F tan alto indica que la variable explicativa (mes) añade información estadísticamente significativa al modelo.

Conclusión: la regresión es altamente significativa; la pendiente es significativamente distinta de cero y el modelo lineal explica la mayor parte de la variabilidad observada.

---

## Ejercicio 8 — Tabla de coeficientes (MRLS) y prueba t para los coeficientes

Objetivo: presentar la tabla de estimadores del modelo (coeficientes), sus errores estándar, el estadístico t y el p-valor para la prueba de que cada coeficiente sea 0.

Fórmulas relevantes:

- Error estándar de la pendiente:
  $$
  SE_{\hat{b}} = \frac{s_e}{\sqrt{\sum_{i=1}^n (x_i-\bar{x})^2}} = \frac{s_e}{\sqrt{S_{xx}}}.
  $$
- Error estándar del intercepto:
  $$
  SE_{\hat{a}} = s_e\sqrt{\frac{1}{n} + \frac{\bar{x}^2}{S_{xx}}}.
  $$
- Estadístico t para cada coeficiente: $t = \dfrac{\hat{\beta}}{SE_{\hat{\beta}}}$ con $df=n-2$.

Sustituyendo los valores calculados:

- $n=12$, $\bar{x}=6.5$, $S_{xx}=\sum (x_i-\bar{x})^2 = 143$.
- Error estándar de la estimación: $s_e = 2.8520021185$.
- $\hat{b} = 6.1853146853$, $\hat{a} = 11.5454545455$.

Calculamos:

- $SE_{\hat{b}} = \dfrac{2.8520021185}{\sqrt{143}} \approx 0.2384964.$
- $SE_{\hat{a}} = 2.8520021185\sqrt{\dfrac{1}{12} + \dfrac{6.5^2}{143}} \approx 1.7552860.$
- Estadístico t para la pendiente: $t_{b} = \dfrac{6.1853146853}{0.2384964} \approx 25.9346$ (con $df=10$).

Relación con ANOVA: observe que $t_b^2 \approx F$ (aquí $25.9346^2 \approx 672.60$), por tanto la prueba t y la prueba F son equivalentes para evaluar la significancia de la pendiente en regresión simple.

Tabla MRLS (resumida):

| Coeficiente    | Estimador |       SE |       t | p-valor |
| -------------- | --------: | -------: | ------: | ------: |
| Intercepto $a$ | 11.545455 | 1.755286 |   6.576 | < 0.001 |
| Pendiente $b$  |  6.185315 | 0.238496 | 25.9346 | < 0.001 |

Notas sobre p-valores: con $df=10$ ambos p-valores son mucho menores que 0.001; la pendiente es altamente significativa.

---

## Ejercicio 9 — Intervalo de confianza para la media en $x=13$

Queremos un intervalo del $95\%$ para la media poblacional de $y$ cuando $x=13$.

Fórmula:

$$\hat{y}(x_0) \pm t_{\alpha/2,n-2}\; s_e\sqrt{\frac{1}{n} + \frac{(x_0-\bar{x})^2}{S_{xx}} }.$$

Sustituyendo (con $t_{0.975,10}\approx 2.228$):

- $\hat{y}_{13} = 91.9545454545$.
- $s_e = 2.8520021185$.
- $\sqrt{\dfrac{1}{n} + \dfrac{(13-6.5)^2}{S_{xx}}} = \dfrac{SE_{\hat{a}}}{s_e} \approx 0.6159$ (numérico: $SE_{\text{mean}} = 1.7552859652$).

Intervalo $95\%$ para la media en $x=13$:

$$91.9545 \pm 2.228\cdot 1.755286 \Rightarrow [88.0438,\;95.8653].$$

Explicación práctica: con un $95\%$ de confianza, la media de ventas para el mes 13 (poblacional) se sitúa entre aproximadamente 88.04 y 95.87 unidades.

---

## Ejercicio 10 — Intervalo de predicción para una observación individual en $x=13$

Queremos un intervalo que contenga una nueva observación individual $y_{new}$ con un nivel de confianza del $95\%$.

Fórmula:

$$\hat{y}(x_0) \pm t_{\alpha/2,n-2}\; s_e\sqrt{1 + \frac{1}{n} + \frac{(x_0-\bar{x})^2}{S_{xx}} }.$$

Sustituyendo:

- $SE_{\text{pred}} = s_e\sqrt{1 + \dfrac{1}{n} + \dfrac{(13-6.5)^2}{S_{xx}}} \approx 3.3488721838.$
- Intervalo $95\%$ de predicción:

$$91.9545 \pm 2.228\cdot 3.348872 \Rightarrow [84.4933,\;99.4158].$$

Interpretación: una única tienda en el mes 13 tendrá con $95\%$ de confianza ventas entre aproximadamente 84.49 y 99.42 unidades.

---

## Código R reproducible — Análisis completo (copiar/pegar)

El siguiente bloque es código R listo para copiar y pegar en una sesión R o en un R Markdown. Cada bloque tiene comentarios que explican qué hace y cómo interpretar los resultados.

```r
# -----------------------------
# Datos
# -----------------------------
x <- 1:12
y <- c(18,25,27,40,45,48,52,60,63,75,78,90)

# -----------------------------
# Ajuste de la regresión lineal
# -----------------------------
model <- lm(y ~ x)

# 1) Resumen del modelo: coeficientes, errores estándar, t, p-valores y R^2
summary(model) # (Intercept) ~ a, x ~ b; R-squared informa la fracción de varianza explicada

# 2) Tabla de coeficientes (MRLS)
coef_table <- coef(summary(model))
print(coef_table) # Estimate, Std. Error, t value, Pr(>|t|)

# 3) Coeficiente de determinación (R^2) y R^2 ajustado
summary(model)$r.squared
summary(model)$adj.r.squared

# 4) Tabla ANOVA (descomposición de la varianza)
anova(model) # SS, df, MS, F

# 5) Sumas de cuadrados manuales (comprobación)
yhat <- predict(model)
SSE <- sum((y - yhat)^2)
SST <- sum((y - mean(y))^2)
SSR <- SST - SSE
print(c(SST=SST, SSR=SSR, SSE=SSE))

# 6) Estimación puntual y intervalos para x=13
newdata <- data.frame(x = 13)
# Intervalo para la media (confidence interval)
predict(model, newdata, interval = "confidence", level = 0.95)
# Intervalo de predicción para una nueva observación (prediction interval)
predict(model, newdata, interval = "prediction", level = 0.95)

# -----------------------------
# Gráfico con recta de regresión y cuadro informativo
# -----------------------------
# Calculamos valores para el cuadro informativo
intercept <- coef(model)[1]
slope <- coef(model)[2]
r2 <- summary(model)$r.squared
pval_slope <- coef_table["x","Pr(>|t|)"]

# Mostrar en pantalla (interactivo)
plot(x, y, pch=19, col="blue", xlab="Mes", ylab="Ventas (unidades)", main="Ventas vs Mes — Regresión lineal")
abline(model, col="red", lwd=2)
legend("topleft", legend = c(
  paste0("Intercept = ", round(intercept,4)),
  paste0("Slope = ", round(slope,4)),
  paste0("R² = ", round(r2,4)),
  paste0("p(slope) = ", format.pval(pval_slope, digits=3))
), bty = "o", cex = 0.9)

# 7) Errores estándar y estadísticos t calculados explícitamente
se_model <- sqrt(SSE / (length(y) - 2))
Sxx <- sum((x - mean(x))^2)
SE_b <- se_model / sqrt(Sxx)
SE_a <- se_model * sqrt(1/length(x) + mean(x)^2 / Sxx)
tb <- coef_table["x","t value"]
ta <- coef_table["(Intercept)","t value"]
list(se_model = se_model, SE_a = SE_a, SE_b = SE_b, t_a = ta, t_b = tb)

# 8) Guardar resultados en lista para uso posterior
results <- list(
  model_summary = summary(model),
  anova = anova(model),
  coef_table = coef_table,
  sums = c(SST = SST, SSR = SSR, SSE = SSE),
  predict_mean_13 = predict(model, newdata, interval = "confidence"),
  predict_ind_13 = predict(model, newdata, interval = "prediction")
)

# 9) Interpretación rápida (comentada):
# - Si Pr(>|t|) para x es pequeña (p << 0.05) rechazamos H0: beta1 = 0.
# - R-squared cercano a 1 indica buen ajuste; comparar SSE y SSR para ver si la mayor parte
#   de la variabilidad está explicada por la regresión.
# - El intervalo de confianza para la media es más estrecho que el intervalo de predicción.

```

## Notas de interpretación y uso

- Ejecuta el bloque en R o RStudio; los resultados numéricos deben coincidir con los cálculos del documento (a ≈ 11.5455, b ≈ 6.1853, R^2 ≈ 0.98535).
- `summary(model)` te da la tabla MRLS: utiliza las columnas `Estimate` y `Std. Error` para construir intervalos de confianza si quieres valores distintos de los predeterminados.
- `anova(model)` muestra la tabla ANOVA usada en el examen: SS (sums of squares), df (grados de libertad), MS (mean squares) y F (estadístico).
- `predict(..., interval = "confidence")` devuelve el intervalo para la media poblacional en `x=13`; `interval = "prediction"` devuelve el intervalo para una observación individual.

Si quieres, puedo generar también un pequeño R Markdown (_.Rmd_) completo listo para renderizar con `rmarkdown::render()` que incluya los gráficos de residuos (residuals vs fitted y QQ-plot) y los resultados tabulados automáticamente.
