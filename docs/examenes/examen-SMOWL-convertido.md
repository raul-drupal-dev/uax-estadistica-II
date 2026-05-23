---
title: "Examen SMOWL — Estadística II (medio)"
---

Duración estimada: 60 minutos.

**Instrucciones**

- Responde marcando la opción correcta (a, b, c, d). Puede haber más de una correcta: marca todas las que correspondan.
- En las preguntas de cálculo se pide elegir la(s) opción(es) correcta(s); debajo de cada pregunta se incluye la solución desarrollada para estudiar.

---

<!-- Preguntas: convertido a formato mkdocs_quiz. Respuestas marcadas e explicación breve. -->

<quiz>
En un ANOVA de un factor, la hipótesis nula establece que:

- [x] Las medias poblacionales de todos los grupos son iguales.
- [ ] Al menos una media de grupo difiere de las demás.
- [ ] Las varianzas de todos los grupos son iguales.
- [ ] Los errores siguen una distribución uniforme.

Explicación: H₀ en ANOVA plantea igualdad de medias entre todos los grupos.
</quiz>

<quiz>
En la tabla ANOVA de un factor, el estadístico F se calcula como:

- [ ] MST dividido entre SSE.
- [x] CMT (cuadrado medio entre grupos) dividido entre CME (cuadrado medio del error).
- [ ] SSE dividido entre SST.
- [ ] SST dividido entre MSE.

Explicación: F = MS_between / MS_within (CMT/CME).
</quiz>

<quiz>
Si en un ANOVA de un factor con k=4 grupos y n=20 observaciones totales, el valor p del estadístico F es 0,032, la conclusión correcta a α=0,05 es:

- [ ] Se rechaza H₀ porque F > 0; las medias son distintas por definición.
- [ ] No se puede concluir nada porque el tamaño muestral es insuficiente.
- [ ] No se rechaza H₀; no hay diferencias significativas entre grupos.
- [x] Se rechaza H₀; existe evidencia de que al menos una media de grupo difiere.

Explicación: p=0.032 < 0.05 ⇒ rechazo de H₀.
</quiz>

<quiz>
En ANOVA de un factor, los grados de libertad del error (residual) con k grupos y N observaciones totales son:

- [x] N − k
- [ ] N − 1
- [ ] k − 1
- [ ] k

Explicación: df_error = N − k.
</quiz>

<quiz>
En un ANOVA de dos factores sin interacción, el modelo aditivo asume que:

- [ ] La varianza del error es proporcional a la media de cada celda.
- [ ] Los dos factores tienen el mismo número de niveles.
- [ ] El efecto de un factor depende del nivel del otro factor.
- [x] El efecto de cada factor sobre la respuesta es independiente del nivel del otro factor.

Explicación: Ausencia de interacción: efectos se suman.
</quiz>

<quiz>
En un ANOVA de dos factores con interacción, un efecto de interacción significativo indica que:

- [ ] Las varianzas de los grupos no son homogéneas.
- [ ] Los efectos principales de ambos factores son necesariamente significativos.
- [ ] El modelo sin interacción es preferible por ser más parsimonioso.
- [x] El efecto de un factor sobre la respuesta cambia según el nivel del otro factor.

Explicación: Interacción = efecto dependiente del otro factor.
</quiz>

<quiz>
¿Cuál de las siguientes afirmaciones describe correctamente el supuesto de homocedasticidad en ANOVA?

- [ ] Las medias de todos los grupos deben ser iguales antes del análisis.
- [ ] Los datos deben seguir una distribución uniforme en cada grupo.
- [x] La varianza del error es constante e igual en todos los grupos del factor.
- [ ] Las observaciones deben ser dependientes entre sí.

Explicación: Homocedasticidad = igualdad de varianzas del error.
</quiz>

<quiz>
En un diseño factorial 2×3 con interacción y r=2 réplicas por celda, el número total de grados de libertad del error es:

- [x] 6
- [ ] 5
- [ ] 12
- [ ] 11

Explicación: df_error = a·b·(r−1) = 2·3·1 = 6.
</quiz>

<quiz>
El test de Tukey para comparaciones múltiples post-hoc en ANOVA se aplica para:

- [ ] Calcular el estadístico F cuando hay datos faltantes.
- [x] Identificar qué pares de medias difieren significativamente tras rechazar H₀ en ANOVA.
- [ ] Determinar si la interacción entre factores es significativa.
- [ ] Verificar el supuesto de normalidad de los residuos.

Explicación: Tukey compara pares de medias controlando error tipo I.
</quiz>

<quiz>
En un ANOVA de dos factores con interacción, si el efecto de interacción NO es significativo, la estrategia más adecuada es:

- [x] Ajustar el modelo sin interacción y evaluar los efectos principales por separado.
- [ ] Mantener la interacción en el modelo para no perder información.
- [ ] Aumentar el tamaño muestral antes de sacar conclusiones.
- [ ] Rechazar el modelo y aplicar una prueba no paramétrica.

Explicación: Simplificar a modelo aditivo cuando la interacción no es significativa.
</quiz>

<quiz>
En un Diseño Completamente Aleatorio (DCA), la asignación de los tratamientos a las unidades experimentales se realiza:

- [ ] Agrupando las unidades en bloques homogéneos antes de asignar tratamientos.
- [ ] Siguiendo un cuadrado latino para controlar dos fuentes de variación.
- [x] De forma completamente aleatoria sin ninguna restricción previa.
- [ ] De forma sistemática para garantizar balance entre grupos.

Explicación: DCA = asignación aleatoria pura.
</quiz>

<quiz>
La principal ventaja del Diseño en Bloques Aleatorizados (DBA) frente al DCA es:

- [x] Controla una fuente de variación conocida (el bloque), reduciendo el error experimental.
- [ ] Elimina la necesidad de verificar el supuesto de normalidad.
- [ ] Permite analizar la interacción entre el bloque y el tratamiento.
- [ ] Requiere un menor número de unidades experimentales.

Explicación: Bloqueo reduce variabilidad por fuentes conocidas.
</quiz>

<quiz>
En un DBA con b bloques y t tratamientos, los grados de libertad del error son:

- [x] (b − 1)(t − 1)
- [ ] b × t − 1
- [ ] b + t − 1
- [ ] b × t − b − t

Explicación: df_error = (b−1)(t−1) en DBA.
</quiz>

<quiz>
En un diseño factorial $2^k$, el número total de tratamientos distintos cuando k=3 factores es:

- [ ] 12
- [ ] 9
- [ ] 6
- [x] 8

Explicación: $2^3 = 8$ tratamientos.
</quiz>

<quiz>
En la notación de un diseño $2^3$, los efectos de interacción de orden superior como ABC representan:

- [ ] El efecto principal promedio de los tres factores combinados.
- [ ] La variación explicada por el bloque en el que se aplican los factores.
- [x] La interacción triple entre los tres factores A, B y C.
- [ ] Un alias del efecto principal A cuando el diseño está fraccionado.

Explicación: ABC = interacción triple.
</quiz>

<quiz>
En un diseño $2^k$ completo con una réplica, ¿por qué no es posible estimar el error experimental?

- [ ] Porque los factores están confundidos con los bloques.
- [ ] Porque el número de observaciones es insuficiente para calcular varianzas.
- [ ] Porque el diseño no cumple el supuesto de independencia.
- [x] Porque no hay grados de libertad disponibles para el error al usar todos los términos del modelo.

Explicación: Réplica única ⇒ no quedan df para error si se estiman todos los efectos.
</quiz>

<quiz>
La eficiencia relativa de un DBA frente a un DCA se interpreta como:

- [ ] La diferencia entre los cuadrados medios del error de ambos diseños.
- [ ] La razón entre el número de bloques y el número de tratamientos.
- [ ] La proporción de variación total explicada por el factor tratamiento.
- [x] El factor por el que debería multiplicarse el tamaño muestral del DCA para obtener la misma precisión que el DBA.

Explicación: Mide el beneficio en tamaño muestral del bloqueo.
</quiz>

<quiz>
En un diseño factorial $2^3$, el contraste para estimar el efecto principal del factor A se construye:

- [ ] Dividiendo la suma de cuadrados de A entre los grados de libertad del error.
- [x] Restando el promedio de las observaciones con A en nivel bajo del promedio con A en nivel alto.
- [ ] Sumando las observaciones donde B y C están en nivel alto.
- [ ] Promediando todas las observaciones independientemente del nivel de A.

Explicación: Efecto A = promedio(A=alto) − promedio(A=bajo).
</quiz>

<quiz>
Un diseño $2^{(k-p)}$ fraccionado se utiliza principalmente cuando:

- [ ] El número de réplicas por tratamiento es mayor que k.
- [x] La interacción entre factores es despreciable a priori.
- [ ] El número de factores es grande y resulta costoso realizar todas las combinaciones del diseño completo.
- [ ] Se dispone de recursos ilimitados para realizar el experimento completo.

Explicación: Fraccionados reducen corridas cuando hay muchos factores y se asumen efectos altos despreciables.
</quiz>

<quiz>
En el análisis de un DBA, si el efecto de bloque resulta no significativo, esto implica:

- [ ] El experimento está mal diseñado y debe repetirse como DCA.
- [x] El bloqueo no fue necesario; un DCA habría sido igualmente eficiente.
- [ ] Los tratamientos no producen diferencias en la respuesta.
- [ ] La varianza del error es cero dentro de cada bloque.

Explicación: Bloque no significativo ⇒ bloqueo no aporta ventaja.
</quiz>

<quiz>
El coeficiente de determinación ajustado (R²_adj) se utiliza en regresión múltiple porque:

- [ ] Siempre produce valores más altos que R², facilitando la comparación.
- [x] Penaliza la inclusión de predictores adicionales que no mejoran sustancialmente el ajuste.
- [ ] Penaliza modelos con pocos predictores para aumentar la parsimonia.
- [ ] Corrige el sesgo del estimador MCO en muestras pequeñas.

Explicación: R² ajustado incorpora penalización por número de predictores.
</quiz>

<quiz>
La multicolinealidad en regresión lineal múltiple se produce cuando:

- [ ] El número de predictores supera el número de observaciones.
- [ ] Los residuos del modelo muestran autocorrelación.
- [ ] La variable dependiente Y está correlacionada con el error del modelo.
- [x] Dos o más variables predictoras están altamente correlacionadas entre sí.

Explicación: Multicolinealidad = alta correlación entre predictores.
</quiz>

<quiz>
El Factor de Inflación de la Varianza (FIV o VIF) se usa para detectar:

- [ ] Heterocedasticidad en los residuos del modelo.
- [ ] La falta de linealidad entre los predictores y la variable dependiente.
- [x] Multicolinealidad entre las variables predictoras del modelo.
- [ ] Valores atípicos que influyen excesivamente en los coeficientes estimados.

Explicación: VIF mide cuánto aumenta la varianza del coeficiente debido a colinealidad.
</quiz>

<quiz>
Un valor de VIF=12 para la variable X₃ en un modelo de regresión múltiple indica:

- [ ] Que el modelo tiene problemas de heterocedasticidad asociados a X₃.
- [x] Que X₃ presenta multicolinealidad severa con otras variables del modelo.
- [ ] Que el coeficiente de X₃ es estadísticamente no significativo.
- [ ] Que X₃ no contribuye significativamente al modelo.

Explicación: VIF>10 es regla empírica de multicolinealidad severa.
</quiz>

<quiz>
En regresión lineal múltiple, el contraste F global de la tabla ANOVA evalúa:

- [ ] Si todos los coeficientes del modelo son individualmente distintos de cero.
- [x] Si al menos uno de los coeficientes de regresión (excepto el intercepto) es distinto de cero.
- [ ] Si el modelo de regresión múltiple es mejor que un modelo de regresión simple.
- [ ] Si el modelo cumple los supuestos de normalidad y homocedasticidad.

Explicación: F global prueba H₀: todos los β_j = 0.
</quiz>

<quiz>
En el proceso de selección de variables por el método stepwise (paso a paso), las variables se:

- [ ] Eligen con base exclusivamente en la correlación simple con la variable dependiente.
- [ ] Seleccionan aleatoriamente para evitar sesgos en la elección del modelo.
- [x] Añaden o eliminan iterativamente según criterios estadísticos de significación o de ajuste.
- [ ] Incluyen todas en el modelo inicial y se eliminan según el criterio AIC.

Explicación: Stepwise usa criterios estadísticos para añadir/eliminar variables.
</quiz>

<quiz>
El criterio de información de Akaike (AIC) penaliza:

- [ ] Modelos con residuos que no siguen distribución normal.
- [ ] Modelos con bajo R² ajustado en la muestra de entrenamiento.
- [x] Modelos con mayor número de parámetros para favorecer la parsimonia.
- [ ] Modelos con alta correlación entre los predictores.

Explicación: AIC = −2·logL + 2k, penaliza k parámetros.
</quiz>

<quiz>
En un modelo de regresión múltiple con variables categóricas, si un factor tiene 4 categorías, el número de variables dummy necesarias es:

- [ ] 2
- [x] 3
- [ ] 4
- [ ] 1

Explicación: Se requieren k−1 dummies para k categorías.
</quiz>

<quiz>
La prueba de Durbin-Watson en regresión lineal múltiple contrasta:

- [ ] La homocedasticidad de los residuos a lo largo de los valores ajustados.
- [x] La presencia de autocorrelación de primer orden en los residuos.
- [ ] La significación conjunta de todos los coeficientes del modelo.
- [ ] La normalidad de los residuos del modelo ajustado.

Explicación: Durbin-Watson detecta autocorrelación de orden 1.
</quiz>

<quiz>
Si en un modelo de regresión múltiple se añade una variable predictora irrelevante, el R² ajustado tiende a:

- [ ] Aumentar siempre, al igual que R².
- [x] Disminuir o mantenerse igual, reflejando que la nueva variable no mejora el ajuste real.
- [ ] Hacerse negativo, indicando un deterioro grave del modelo.
- [ ] Mantenerse exactamente igual independientemente de la variable añadida.

Explicación: R² ajustado penaliza la inclusión de variables irrelevantes.
</quiz>

<quiz>
En el modelo de regresión lineal simple Ŷ = β₀ + β₁X, el coeficiente β₁ representa:

- [x] El cambio esperado en Y por cada unidad de incremento en X.
- [ ] La proporción de varianza de Y explicada por X.
- [ ] La correlación entre X e Y.
- [ ] El valor medio de Y cuando X está en la media muestral.

Explicación: β₁ es la pendiente: efecto marginal de X sobre Y.
</quiz>

<quiz>
El coeficiente de determinación R² en regresión lineal simple indica:

- [ ] Si el modelo es estadísticamente significativo a un nivel α dado.
- [x] La proporción de variabilidad total de Y explicada por el modelo de regresión.
- [ ] El número de observaciones necesarias para el modelo.
- [ ] La pendiente estandarizada de la recta de regresión.

Explicación: R² = 1 − SSE/SST.
</quiz>

<quiz>
Si en una regresión simple se obtiene R²=0,81, la interpretación correcta es:

- [ ] El coeficiente de correlación entre X e Y es 0,81.
- [ ] La pendiente es 0,81 veces la media de Y.
- [ ] El modelo predice correctamente el 81% de las observaciones.
- [x] El 81% de la variabilidad total de Y es explicada por la variable X.

Explicación: R²=0.81 ⇒ 81% de la varianza explicada.
</quiz>

<quiz>
En regresión lineal simple, los residuos deben cumplir el supuesto de normalidad principalmente para:

- [ ] Garantizar que la pendiente estimada sea positiva.
- [x] Que los contrastes de hipótesis y los intervalos de confianza sean válidos.
- [ ] Asegurar que la media de Y sea constante para todos los valores de X.
- [ ] Verificar que no existe multicolinealidad entre las variables.

Explicación: Normalidad permite usar t y F para inferencia.
</quiz>

<quiz>
En un modelo de regresión doble (dos variables predictoras), el coeficiente de regresión parcial β₁ se interpreta como:

- [x] El cambio esperado en Y por cada unidad de incremento en X₁, manteniendo X₂ constante.
- [ ] La correlación entre X₁ e Y controlando por X₂.
- [ ] El coeficiente de la recta de regresión simple de Y sobre X₁.
- [ ] El efecto total de X₁ sobre Y sin considerar X₂.

Explicación: Coeficiente parcial mide efecto marginal controlando otras variables.
</quiz>

<quiz>
¿Cuál de los siguientes gráficos es más útil para detectar heterocedasticidad en regresión lineal?

- [ ] Histograma de los valores de la variable dependiente Y.
- [x] Gráfico de residuos frente a valores ajustados (Ŷ).
- [ ] Diagrama de caja de los residuos por grupos del predictor.
- [ ] Gráfico de Y observado frente a Y predicho.

Explicación: Residuales vs fitted muestra patrones de variabilidad no constante.
</quiz>

<quiz>
Si en un modelo de regresión simple el gráfico de residuos frente a X muestra un patrón en forma de U, esto sugiere:

- [ ] Que el modelo lineal es adecuado y los residuos son aleatorios.
- [ ] La presencia de valores atípicos en los extremos de X.
- [x] Que la relación entre X e Y no es lineal y podría ser necesario incluir un término cuadrático.
- [ ] Que existe un problema de multicolinealidad.

Explicación: Patrón en U indica no linealidad; considerar términos polinómicos.
</quiz>

<quiz>
En regresión lineal simple, el intervalo de predicción para un nuevo valor x₀ es siempre más amplio que el intervalo de confianza para la media de Y en x₀ porque:

- [ ] El intervalo de predicción se calcula con la distribución F en lugar de la t.
- [x] El intervalo de predicción incluye la incertidumbre del error individual además de la incertidumbre sobre la media.
- [ ] La media de Y en x₀ tiene mayor variabilidad que una observación individual.
- [ ] El intervalo de predicción utiliza un nivel de confianza mayor.

Explicación: Intervalo de predicción incorpora var(ε) adicional.
</quiz>

<quiz>
Una serie temporal se considera estacionaria en covarianza si:

- [x] Su media, varianza y autocovarianzas no dependen del momento temporal considerado.
- [ ] Sus valores son constantes a lo largo del tiempo.
- [ ] La media aumenta de forma proporcional a la varianza.
- [ ] No presenta componente estacional de ningún tipo.

Explicación: Estacionariedad en covarianza = momentos no dependen de t.
</quiz>

<quiz>
La función de autocorrelación parcial (FACP) de un proceso AR(p) se caracteriza por:

- [ ] Decrecer de forma exponencial o sinusoidal sin cortarse bruscamente.
- [ ] Ser nula para todos los retardos mayores que cero.
- [x] Cortarse de forma brusca a partir del retardo p, siendo prácticamente cero para retardos superiores.
- [ ] Presentar el mismo patrón que la función de autocorrelación simple (FAC).

Explicación: PACF de AR(p) corta en p.
</quiz>

<quiz>
La función de autocorrelación simple (FAC) de un proceso MA(q) presenta:

- [x] Valores significativamente distintos de cero solo hasta el retardo q, cortándose después.
- [ ] Valores positivos en todos los retardos hasta el infinito.
- [ ] Un decrecimiento gradual exponencial sin corte definido.
- [ ] Un patrón estacional con picos en los múltiplos del periodo estacional.

Explicación: ACF de MA(q) corta en q.
</quiz>

<quiz>
Un proceso ARMA(1,1) combina:

- [ ] Un modelo estacional con diferenciación de primer orden.
- [ ] Dos componentes autorregresivos con un componente de media móvil de orden 2.
- [ ] Un componente integrado de orden 1 con un componente de media móvil de orden 1.
- [x] Un componente autorregresivo de orden 1 con un componente de media móvil de orden 1.

Explicación: ARMA(1,1) = AR(1) + MA(1).
</quiz>

<quiz>
Si la FAC de una serie temporal muestra un decrecimiento lento y persistente (casi geométrico), la interpretación más probable es:

- [ ] La serie es estacionaria y sigue un proceso MA de orden alto.
- [ ] La serie sigue un proceso ARMA(1,1) estacionario con parámetro AR cercano a 1.
- [ ] La serie presenta estacionalidad multiplicativa con periodo 12.
- [x] La serie es no estacionaria y probablemente necesita al menos una diferenciación.

Explicación: Decrecimiento muy lento suele indicar raíz unitaria/no estacionariedad.
</quiz>

<quiz>
El principio de parsimonia en la identificación de modelos ARIMA establece que:

- [ ] Los modelos ARIMA siempre son preferibles a los modelos ARMA por su mayor flexibilidad.
- [x] Entre modelos con ajuste similar, se prefiere el que tiene menos parámetros.
- [ ] El orden de diferenciación debe ser siempre igual a 1.
- [ ] Se debe elegir el modelo con mayor número de parámetros para maximizar el ajuste.

Explicación: Preferir modelos más simples si el ajuste es comparable.
</quiz>

<quiz>
La verificación diagnóstica de un modelo ARIMA ajustado consiste principalmente en comprobar que:

- [ ] La serie diferenciada es estrictamente estacionaria en sentido fuerte.
- [x] Los residuos del modelo se comportan como ruido blanco (media cero, varianza constante y no autocorrelacionados).
- [ ] El AIC del modelo ajustado es inferior al de la serie original sin modelar.
- [ ] Los coeficientes del modelo son todos significativamente distintos de cero.

Explicación: Diagnóstico: residuos ≈ ruido blanco.
</quiz>

<quiz>
La prueba de Ljung-Box sobre los residuos de un modelo ARIMA contrasta:

- [ ] Si los coeficientes AR y MA son estadísticamente significativos.
- [ ] Si la serie temporal original es estacionaria en varianza.
- [ ] Si la serie presenta raíz unitaria estacional.
- [x] Si existe autocorrelación significativa en los residuos hasta un cierto retardo m.

Explicación: Ljung-Box prueba ausencia de autocorrelación hasta lag m.
</quiz>

<quiz>
¿Qué paquete de R es muy utilizado para análisis y pronóstico de series temporales?

- [ ] shiny
- [ ] ggplot2
- [x] forecast
- [ ] dplyr

Explicación: `forecast` y `fable` son paquetes estándar para pronóstico.
</quiz>

<quiz>
¿Qué función se usa en R para representar gráficamente una serie temporal de forma básica?

- [ ] summary()
- [ ] hist()
- [x] plot()
- [ ] table()

Explicación: `plot()` es la función básica para visualizar series.
</quiz>

<quiz>
Al comparar dos modelos ARIMA alternativos para la misma serie, el criterio BIC (Bayesiano) en comparación con AIC:

- [x] Penaliza más el número de parámetros, tendiendo a seleccionar modelos más parsimoniosos.
- [ ] Penaliza menos el número de parámetros, favoreciendo modelos más complejos.
- [ ] Se basa en la suma de cuadrados de los residuos sin penalización por complejidad.
- [ ] Siempre selecciona el mismo modelo que AIC.

Explicación: BIC incluye penalización log(n)·k mayor cuando n grande.
</quiz>

<quiz>
Si un modelo AR(1) tiene coeficiente φ=0,95, las predicciones a largo plazo de ese modelo:

- [x] Convergen hacia la media incondicional del proceso a medida que el horizonte de predicción aumenta.
- [ ] Son exactamente iguales al último valor observado de la serie.
- [ ] Son indistinguibles de las de un paseo aleatorio (random walk).
- [ ] Divergen hacia infinito, ya que el coeficiente es próximo a 1.

Explicación: Para |φ|<1 las previsiones convergen a la media; φ=0.95 produce convergencia lenta.
</quiz>

---

<!-- mkdocs-quiz intro -->

<!-- mkdocs-quiz results -->

---

## Soluciones desarrolladas

---

???- details "Solución pregunta 1 — Hipótesis nula ANOVA"

    H₀: μ₁ = μ₂ = ... = μ_k. Explicación: ANOVA contrasta la igualdad de medias poblacionales usando F = MSB/MSE.

---

???- details "Solución pregunta 2 — Estadístico F"

    MSB = SSB/(k−1); MSE = SSE/(N−k). F = MSB/MSE. Si F grande y p pequeño ⇒ rechazar H₀.

---

???- details "Solución pregunta 3 — Interpretación p-valor"

    p=0.032 < 0.05 ⇒ rechazo de H₀: existe evidencia de diferencias entre medias.

---

???- details "Solución pregunta 4 — GL error en ANOVA"

    df_error = N − k. Ejemplo: si N=20 y k=4 ⇒ df_error=16.

---

???- details "Solución pregunta 5 — Modelo aditivo"

    Modelo aditivo: Y*{ij} = μ + α_i + β_j + ε*{ij}. No hay término αβ.

---

???- details "Solución pregunta 6 — Interacción significativa"

    Interacción: efecto de un factor depende del nivel del otro; representar con gráficas de interacción.

---

???- details "Solución pregunta 7 — Homocedasticidad"

    Supuesto: Var(ε\_{ij}) = σ^2 constante. Si no se cumple, considerar transformaciones o tests robustos.

---

???- details "Solución pregunta 8 — Cálculo df error"

    a=2, b=3, r=2 ⇒ df_error = ab(r−1) = 2·3·1 = 6.

---

???- details "Solución pregunta 9 — Test de Tukey"

    Uso: identificar pares de medias que difieren tras ANOVA; controla error tipo I en comparaciones múltiples.

---

???- details "Solución pregunta 10 — Quitar interacción"

    Si interacción no significativa se retira y se analizan efectos principales con mayor potencia.

---

???- details "Solución pregunta 11 — DCA"

    DCA: aleatorización completa en la asignación de tratamientos; ideal cuando no hay fuentes conocidas de heterogeneidad.

---

???- details "Solución pregunta 12 — DBAdvantages"

    DBA controla la variabilidad conocida por bloques; reduce error experimental y aumenta precisión en comparación a DCA.

---

???- details "Solución pregunta 13 — GL error DBA"

    En DBA: df_error = (b−1)(t−1). Ej.: si b=4, t=3 ⇒ df_error = 3·2 = 6.

---

???- details "Solución pregunta 14 — $2^3$ tratamientos"

    $2^3 = 8$ tratamientos posibles en un factorial con 3 factores binarios.

---

???- details "Solución pregunta 15 — Interacción ABC"

    ABC representa la interacción triple; su estimación requiere comparar combinaciones de niveles de los tres factores.

---

???- details "Solución pregunta 16 — Réplica única"

    Una réplica agota grados de libertad si se estiman todos los términos del modelo, impidiendo estimar el error.

---

???- details "Solución pregunta 17 — Eficiencia relativa"

    Eficiencia relativa = factor por el que multiplicar N en DCA para igualar precisión del DBA.

---

???- details "Solución pregunta 18 — Contraste A"

    Efecto de A = (media de observaciones con A alto) − (media con A bajo), promediando sobre B y C.

---

???- details "Solución pregunta 19 — Diseño fraccionado"

    Se usa cuando k grande y coste de realizar $2^k$ corridas es prohibitivo; asume que interacciones altas son despreciables.

---

???- details "Solución pregunta 20 — Bloque no significativo"

    Si bloque no significativo, bloqueo no aporta ventaja; DCA habría sido similar en eficiencia.

---

???- details "Solución pregunta 21 — R² ajustado"

    R²_adj penaliza por número de predictores: evita aumentos artificiales del R² al añadir variables irrelevantes.

---

???- details "Solución pregunta 22 — Multicolinealidad"

    Se produce cuando predictores están altamente correlacionados; afecta varianzas y estabilidad de estimadores.

---

???- details "Solución pregunta 23 — VIF"

    VIF_j = 1/(1−R_j^2). R_j^2 es R² al regredir X_j sobre otras X. VIF alto indica multicolinealidad.

---

???- details "Solución pregunta 24 — Interpretación VIF=12"

    VIF=12 >10 sugiere multicolinealidad severa; considerar eliminar o combinar variables.

---

???- details "Solución pregunta 25 — F global"

    F global prueba H₀: todos los coeficientes regresores = 0 (excepto intercepto). Rechazo ⇒ al menos uno explica Y.

---

???- details "Solución pregunta 26 — Stepwise"

    Stepwise añade/elimina variables iterativamente según p-valores o criterios (AIC); no es infalible pero práctico.

---

???- details "Solución pregunta 27 — Penalización AIC"

    AIC = −2·log(L) + 2k; penaliza k parámetros para evitar sobreajuste.

---

???- details "Solución pregunta 28 — Dummies"

    Con 4 categorías ⇒ 3 dummies (k−1) para evitar colinealidad perfecta.

---

???- details "Solución pregunta 29 — Durbin-Watson"

    DW ≈ 2(1−ρ̂); detecta autocorrelación de orden 1 en residuos (ρ̂ estimada).

---

???- details "Solución pregunta 30 — R² ajustado y variable irrelevante"

    R² ajustado puede disminuir si la nueva variable no mejora suficientemente el ajuste relativo al coste en parámetros.

---

???- details "Solución pregunta 31 — Interpretación β₁"

    β₁ = cambio esperado en Y por unidad de X (pendiente), asumiendo linealidad y demás supuestos.

---

???- details "Solución pregunta 32 — Interpretación R²"

R² = proporción de variabilidad total explicada por el modelo; R² = 1 − SSE/SST.

---

???- details "Solución pregunta 33 — R²=0.81"

    R²=0.81 ⇒ 81% de la variabilidad de Y explicada por X; no implica 81% de predicciones correctas.

---

???- details "Solución pregunta 34 — Normalidad de residuos"

    Normalidad de residuos justifica inferencia (tests e intervalos basados en t/F), especialmente en muestras pequeñas.

---

???- details "Solución pregunta 35 — Coeficiente parcial"

    β₁ en presencia de X₂ es el efecto marginal de X₁ sobre Y manteniendo X₂ constante.

---

???- details "Solución pregunta 36 — Detección heterocedasticidad"

    Gráfico residuos vs Ŷ muestra si la dispersión varía con el nivel de la predicción (funnel, patrón).

---

???- details "Solución pregunta 37 — Patrón en U"

    Patrón en U sugiere relación no lineal (p. ej. cuadrática); incluir término X² puede mejorar ajuste.

---

???- details "Solución pregunta 38 — Intervalo de predicción vs confianza"

    Intervalo de predicción = incertidumbre en la media + var(ε); por eso siempre es más amplio.

---

???- details "Solución pregunta 39 — Estacionariedad en covarianza"

    Definición: media constante, varianza constante y autocovarianzas que dependen solo del lag h.

---

???- details "Solución pregunta 40 — PACF AR(p)"

    PACF corta después del orden p en un AR(p); ayuda a identificar p en análisis empírico.

---

???- details "Solución pregunta 41 — ACF MA(q)"

    ACF corta después del orden q para un MA(q); indicador clásico para identificar q.

---

???- details "Solución pregunta 42 — ARMA(1,1)"

    ARMA(1,1): X*t = φ X*{t−1} + θ ε\_{t−1} + ε_t; combina AR(1) y MA(1).

---

???- details "Solución pregunta 43 — Decrecimiento lento FAC"

    Decrecimiento lento de la ACF sugiere persistencia larga o raíz cercana a 1; conviene realizar prueba de raíz unitaria y diferenciar si es necesario.

---

???- details "Solución pregunta 44 — Principio de parsimonia"

    Preferir modelos más simples (menos parámetros) cuando el ajuste es comparable para evitar sobreajuste.

---

???- details "Solución pregunta 45 — Diagnóstico ARIMA"

    Verificar que residuos sean ruido blanco (tests de autocorrelación, Ljung-Box, inspección gráfica) y que no queden patrones sistemáticos.

---

???- details "Solución pregunta 46 — Ljung-Box"

    Ljung-Box prueba si hay autocorrelación conjunta en residuos hasta lag m; p pequeño ⇒ rechazar ausencia de autocorrelación.

---

???- details "Solución pregunta 47 — Paquete forecast"

    `forecast` ofrece funciones como auto.arima(), forecast() y herramientas de evaluación; muy usado en pronóstico.

---

???- details "Solución pregunta 48 — plot() en R"

    `plot(ts_object)` dibuja la serie temporal; funciones más avanzadas están en ggplot2 o forecast.

---

???- details "Solución pregunta 49 — BIC vs AIC"

    BIC penaliza más la complejidad (log(n)·k) que AIC (2k), por lo que tiende a elegir modelos más parcimoniosos.

---

???- details "Solución pregunta 50 — AR(1) φ=0.95"

    Para AR(1) con |φ|<1, las predicciones a largo plazo convergen a la media incondicional μ; φ=0.95 implica convergencia lenta pero existente.

---
