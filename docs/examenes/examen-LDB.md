---
title: Examen de Estadística y Diseño de Experimentos (medio)
---

Duración estimada: 75 minutos.

**Instrucciones**

- Responde marcando la opción correcta (a, b, c, d). Puede haber más de una correcta: marca todas las que correspondan.
- En las preguntas de cálculo se pide elegir la(s) opción(es) correcta(s); debajo de cada pregunta se incluye la solución desarrollada para estudiar.

---

<quiz>
En un diseño factorial $2^k$, el número total de tratamientos distintos cuando k=3 factores es:

- [ ] 9
- [x] 8
- [ ] 6
- [ ] 12

Explicación: En un factorial completo $2^k$ hay $2^k$ combinaciones; para $k=3$ son 8.
</quiz>

<quiz>
En un ANOVA de dos factores sin interacción, el modelo aditivo asume que:

- [x] El efecto de cada factor sobre la respuesta es independiente del nivel del otro factor.
- [ ] El efecto de un factor depende del nivel del otro factor.
- [ ] Los dos factores tienen el mismo número de niveles.
- [ ] La varianza del error es proporcional a la media de cada celda.

Explicación: El modelo aditivo supone ausencia de interacción entre los dos factores.
</quiz>

<quiz>
En ANOVA de un factor, los grados de libertad del error (residual) con k grupos y N observaciones totales son:

- [ ] k - 1
- [ ] N - 1
- [x] N - k
- [ ] k

Explicación: Se restan los k parámetros de grupo estimados del total de observaciones.
</quiz>

<quiz>
En el análisis de un DBA, si el efecto de bloque resulta no significativo, esto implica:

- [x] El bloqueo no fue necesario; un DCA habría sido igualmente eficiente.
- [ ] Los tratamientos no producen diferencias en la respuesta.
- [ ] La varianza del error es cero dentro de cada bloque.
- [ ] El experimento está mal diseñado y debe repetirse como DCA.

Explicación: Si el bloque no aporta variabilidad útil, su inclusión no mejora la eficiencia del diseño.
</quiz>

<quiz>
En regresión lineal simple, el intervalo de predicción para un nuevo valor $x_0$ es siempre más amplio que el intervalo de confianza para la media de Y en $x_0$, porque:

- [ ] El intervalo de predicción utiliza un nivel de confianza mayor.
- [x] El intervalo de predicción incluye la incertidumbre del error individual además de la incertidumbre sobre la media.
- [ ] La media de Y en $x_0$ tiene mayor variabilidad que una observación individual.
- [ ] El intervalo de predicción se calcula con la distribución F en lugar de la t.

Explicación: La predicción incorpora la dispersión individual del nuevo dato, no solo la de la media estimada.
</quiz>

<quiz>
El principio de parsimonia en la identificación de modelos ARIMA establece que:

- [ ] El orden de diferenciación debe ser siempre igual a 1.
- [x] Entre modelos con ajuste similar, se prefiere el que tiene menos parámetros.
- [ ] Se debe elegir el modelo con mayor número de parámetros para maximizar el ajuste.
- [ ] Los modelos ARIMA siempre son preferibles a los modelos ARMA por su mayor flexibilidad.

Explicación: La parsimonia favorece modelos más simples cuando la mejora en ajuste no compensa la complejidad adicional.
</quiz>

<quiz>
Si un modelo AR(1) tiene coeficiente $\phi=0,95$, las predicciones a largo plazo de ese modelo:

- [ ] Son exactamente iguales al último valor observado de la serie.
- [x] Convergen hacia la media incondicional del proceso a medida que el horizonte de predicción aumenta.
- [ ] Divergen hacia infinito, ya que el coeficiente es próximo a 1.
- [ ] Son indistinguibles de las de un paseo aleatorio (random walk).

Explicación: En un AR(1) estacionario, las predicciones se van acercando a la media del proceso.
</quiz>

<quiz>
La multicolinealidad en regresión lineal múltiple se produce cuando:

- [ ] El número de predictores supera el número de observaciones.
- [ ] La variable dependiente Y está correlacionada con el error del modelo.
- [x] Dos o más variables predictoras están altamente correlacionadas entre sí.
- [ ] Los residuos del modelo muestran autocorrelación.

Explicación: La multicolinealidad aparece por dependencia fuerte entre predictores, no por problemas en la respuesta o en los residuos.
</quiz>

<quiz>
En un ANOVA de dos factores con interacción, un efecto de interacción significativo indica que:

- [ ] Los efectos principales de ambos factores son necesariamente significativos.
- [ ] Las varianzas de los grupos no son homogéneas.
- [ ] El modelo sin interacción es preferible por ser más parsimonioso.
- [x] El efecto de un factor sobre la respuesta cambia según el nivel del otro factor.

Explicación: La interacción significa que el efecto de un factor depende del nivel del otro.
</quiz>

<quiz>
En un modelo de regresión doble (dos variables predictoras), el coeficiente de regresión parcial $\beta_1$ se interpreta como:

- [ ] El coeficiente de la recta de regresión simple de Y sobre $X_1$.
- [ ] La correlación entre $X_1$ e Y controlando por $X_2$.
- [x] El cambio esperado en Y por cada unidad de incremento en $X_1$, manteniendo $X_2$ constante.
- [ ] El efecto total de $X_1$ sobre Y sin considerar $X_2$.

Explicación: El coeficiente parcial mide el efecto marginal de una variable con las demás fijas.
</quiz>

<quiz>
En un ANOVA de un factor, la hipótesis nula establece que:

- [ ] Las varianzas de todos los grupos son iguales.
- [ ] Los errores siguen una distribución uniforme.
- [ ] Al menos una media de grupo difiere de las demás.
- [x] Las medias poblacionales de todos los grupos son iguales.

Explicación: La hipótesis nula del ANOVA de un factor afirma igualdad de medias poblacionales.
</quiz>

<quiz>
Si en un modelo de regresión simple el gráfico de residuos frente a X muestra un patrón en forma de U, esto sugiere:

- [ ] Que el modelo lineal es adecuado y los residuos son aleatorios.
- [ ] Que existe un problema de multicolinealidad.
- [ ] La presencia de valores atípicos en los extremos de X.
- [x] Que la relación entre X e Y no es lineal y podría ser necesario incluir un término cuadrático.

Explicación: Un patrón curvo en residuos indica falta de linealidad en el modelo.
</quiz>

<quiz>
En un DBA con b bloques y t tratamientos, los grados de libertad del error son:

- [x] (b-1)(t-1)
- [ ] b + t - 1
- [ ] b $\times$ t - 1
- [ ] b $\times$ t - b - t

Explicación: En un diseño en bloques aleatorizados, el error tiene $(b-1)(t-1)$ grados de libertad.
</quiz>

<quiz>
El coeficiente de determinación ajustado ($R^2_{adj}$) se utiliza en regresión múltiple porque:

- [ ] Corrige el sesgo del estimador MCO en muestras pequeñas.
- [x] Penaliza la inclusión de predictores adicionales que no mejoran sustancialmente el ajuste.
- [ ] Siempre produce valores más altos que $R^2$, facilitando la comparación.
- [ ] Penaliza modelos con pocos predictores para aumentar la parsimonia.

Explicación: $R^2_{adj}$ introduce una penalización por complejidad para evitar añadir variables inútiles.
</quiz>

<quiz>
Si en un modelo de regresión múltiple se añade una variable predictora irrelevante, el $R^2$ ajustado tiende a:

- [x] Disminuir o mantenerse igual, reflejando que la nueva variable no mejora el ajuste real.
- [ ] Hacerse negativo, indicando un deterioro grave del modelo.
- [ ] Mantenerse exactamente igual independientemente de la variable añadida.
- [ ] Aumentar siempre, al igual que $R^2$.

Explicación: Si la variable no aporta información, la penalización del ajuste ajustado puede hacer que baje.
</quiz>

<quiz>
¿Cuál de los siguientes gráficos es más útil para detectar heterocedasticidad en regresión lineal?

- [x] Gráfico de residuos frente a valores ajustados ($\hat{Y}$).
- [ ] Histograma de los valores de la variable dependiente Y.
- [ ] Diagrama de caja de los residuos por grupos del predictor.
- [ ] Gráfico de Y observado frente a Y predicho.

Explicación: El patrón de dispersión de residuos frente a ajustados es el diagnóstico clásico de heterocedasticidad.
</quiz>

<quiz>
Una serie temporal se considera estacionaria en covarianza si:

- [ ] No presenta componente estacional de ningún tipo.
- [ ] La media aumenta de forma proporcional a la varianza.
- [x] Su media, varianza y autocovarianzas no dependen del momento temporal considerado.
- [ ] Sus valores son constantes a lo largo del tiempo.

Explicación: La estacionariedad en covarianza exige estabilidad temporal de media, varianza y autocovarianzas.
</quiz>

<quiz>
En el proceso de selección de variables por el método stepwise (paso a paso), las variables se:

- [ ] Incluyen todas en el modelo inicial y se eliminan según el criterio AIC.
- [ ] Seleccionan aleatoriamente para evitar sesgos en la elección del modelo.
- [x] Añaden o eliminan iterativamente según criterios estadísticos de significación o de ajuste.
- [ ] Eligen con base exclusivamente en la correlación simple con la variable dependiente.

Explicación: El procedimiento stepwise va incorporando o retirando variables según una regla estadística iterativa.
</quiz>

<quiz>
En un Diseño Completamente Aleatorio (DCA), la asignación de los tratamientos a las unidades experimentales se realiza:

- [x] De forma completamente aleatoria sin ninguna restricción previa.
- [ ] De forma sistemática para garantizar balance entre grupos.
- [ ] Siguiendo un cuadrado latino para controlar dos fuentes de variación.
- [ ] Agrupando las unidades en bloques homogéneos antes de asignar tratamientos.

Explicación: La idea del DCA es asignar los tratamientos por aleatorización pura.
</quiz>

<quiz>
En regresión lineal múltiple, el contraste F global de la tabla ANOVA evalúa:

- [ ] Si todos los coeficientes del modelo son individualmente distintos de cero.
- [x] Si al menos uno de los coeficientes de regresión (excepto el intercepto) es distinto de cero.
- [ ] Si el modelo de regresión múltiple es mejor que un modelo de regresión simple.
- [ ] Si el modelo cumple los supuestos de normalidad y homocedasticidad.

Explicación: El F global contrasta si el modelo con predictores explica variabilidad frente al modelo nulo.
</quiz>

<quiz>
En la notación de un diseño $2^3$, los efectos de interacción de orden superior como ABC representan:

- [ ] La variación explicada por el bloque en el que se aplican los factores.
- [x] La interacción triple entre los tres factores A, B y C.
- [ ] Un alias del efecto principal A cuando el diseño está fraccionado.
- [ ] El efecto principal promedio de los tres factores combinados.

Explicación: ABC es la interacción de tres factores en un diseño factorial de tres variables.
</quiz>

<quiz>
En un modelo de regresión múltiple con variables categóricas, si un factor tiene 4 categorías, el número de variables dummy necesarias es:

- [ ] 1
- [ ] 4
- [ ] 2
- [x] 3

Explicación: Con 4 categorías hacen falta 3 dummies si se usa una categoría de referencia.
</quiz>

<quiz>
Un diseño $2^{k-p}$ fraccionado se utiliza principalmente cuando:

- [x] El número de factores es grande y resulta costoso realizar todas las combinaciones del diseño completo.
- [ ] La interacción entre factores es despreciable a priori.
- [ ] Se dispone de recursos ilimitados para realizar el experimento completo.
- [ ] El número de réplicas por tratamiento es mayor que k.

Explicación: El fraccionado reduce corridas cuando el factorial completo es demasiado caro o grande.
</quiz>

<quiz>
Si en una regresión simple se obtiene $R^2=0,81$, la interpretación correcta es:

- [ ] La pendiente es 0,81 veces la media de Y.
- [ ] El modelo predice correctamente el 81% de las observaciones.
- [ ] El coeficiente de correlación entre X e Y es 0,81.
- [x] El 81% de la variabilidad total de Y es explicada por la variable X.

Explicación: $R^2$ mide proporción de variabilidad explicada, no porcentaje de aciertos.
</quiz>

<quiz>
En un diseño factorial $2^3$, el contraste para estimar el efecto principal del factor A se construye:

- [ ] Promediando todas las observaciones independientemente del nivel de A.
- [ ] Dividiendo la suma de cuadrados de A entre los grados de libertad del error.
- [x] Restando el promedio de las observaciones con A en nivel bajo del promedio con A en nivel alto.
- [ ] Sumando las observaciones donde B y C están en nivel alto.

Explicación: El efecto principal de A compara el promedio en nivel alto frente al promedio en nivel bajo.
</quiz>

<quiz>
La prueba de Ljung-Box sobre los residuos de un modelo ARIMA contrasta:

- [ ] Si la serie temporal original es estacionaria en varianza.
- [ ] Si los coeficientes AR and MA son estadísticamente significativos.
- [x] Si existe autocorrelación significativa en los residuos hasta un cierto retardo m.
- [ ] Si la serie presenta raíz unitaria estacional.

Explicación: La prueba examina si los residuos pueden considerarse ruido blanco hasta un número de retardos dado.
</quiz>

<quiz>
El coeficiente de determinación $R^2$ en regresión lineal simple indica:

- [x] La proporción de variabilidad total de Y explicada por el modelo de regresión.
- [ ] La pendiente estandarizada de la recta de regresión.
- [ ] El número de observaciones necesarias para el modelo.
- [ ] Si el modelo es estadísticamente significativo a un nivel $\alpha$ dado.

Explicación: $R^2$ resume cuánta variabilidad de Y explica la recta ajustada.
</quiz>

<quiz>
En la tabla ANOVA de un factor, el estadístico F se calcula como:

- [ ] MST dividido entre SSE.
- [ ] SST dividido entre MSE.
- [ ] SSE dividido entre SST.
- [x] CMT (cuadrado medio entre grupos) dividido entre CME (cuadrado medio del error).

Explicación: El estadístico F compara la variación explicada entre grupos con el error residual.
</quiz>

<quiz>
El Factor de Inflación de la Varianza (FIV o VIF) se usa para detectar:

- [ ] Heterocedasticidad en los residuos del modelo.
- [x] Multicolinealidad entre las variables predictoras del modelo.
- [ ] La falta de linealidad entre los predictores y la variable dependiente.
- [ ] Valores atípicos que influyen excesivamente en los coeficientes estimados.

Explicación: El VIF cuantifica cuánto se infla la varianza de un coeficiente por colinealidad con otros predictores.
</quiz>

<quiz>
La principal ventaja del Diseño en Bloques Aleatorizados (DBA) frente al DCA es:

- [ ] Elimina la necesidad de verificar el supuesto de normalidad.
- [x] Controla una fuente de variación conocida (el bloque), reduciendo el error experimental.
- [ ] Requiere un menor número de unidades experimentales.
- [ ] Permite analizar la interacción entre el bloque y el tratamiento.

Explicación: Bloquear reduce la variabilidad residual cuando existe una fuente de heterogeneidad conocida.
</quiz>

<quiz>
¿Cuál de las siguientes afirmaciones describe correctamente el supuesto de homocedasticidad en ANOVA?

- [ ] Los datos deben seguir una distribución uniforme en cada grupo.
- [ ] Las observaciones deben ser dependientes entre sí.
- [ ] Las mesas de todos los grupos deben ser iguales antes del análisis.
- [x] La varianza del error es constante e igual en todos los grupos del factor.

Explicación: Homocedasticidad significa igualdad de varianzas en los grupos.
</quiz>

<quiz>
Un proceso ARMA(1,1) combina:

- [ ] Un modelo estacional con diferenciación de primer orden.
- [x] Un componente autorregresivo de orden 1 con un componente de media móvil de orden 1.
- [ ] Un componente integrado de orden 1 con un componente de media móvil de orden 1.
- [ ] Dos componentes autorregresivos con un componente de media móvil de orden 2.

Explicación: ARMA(1,1) mezcla un término AR(1) y un término MA(1).
</quiz>

<quiz>
En el modelo de regresión lineal simple $\hat{Y} = \beta_0 + \beta_1 X$, el coeficiente $\beta_1$ representa:

- [ ] La correlación entre X e Y.
- [ ] La proporción de varianza de Y explicada por X.
- [ ] El valor medio de Y cuando X está en la media muestral.
- [x] El cambio esperado en Y por cada unidad de incremento en X.

Explicación: La pendiente indica cuánto cambia Y, en promedio, al aumentar X una unidad.
</quiz>

<quiz>
Si en un ANOVA de un factor con k=4 grupos y n=20 observaciones totales, el valor p del estadístico F es 0,032, la conclusión correcta a $\alpha$=0,05 es:

- [ ] No se rechaza $H_0$, no hay diferencias significativas entre grupos.
- [ ] Se rechaza $H_0$ porque F > 0; las medias son distintas por definición.
- [x] Se rechaza $H_0$, existe evidencia de que al menos una media de grupo difiere.
- [ ] No se puede concluir nada porque el tamaño muestral es insuficiente.

Explicación: Como $p<0,05$, se rechaza la igualdad global de medias.
</quiz>

<quiz>
En un diseño factorial $2\times3$ con interacción y r=2 réplicas por celda, el número total de grados de libertad del error es:

- [ ] 12
- [x] 6
- [ ] 11
- [ ] 5

Explicación: Hay $2\times3=6$ celdas y, con $r=2$, el error tiene $ab(r-1)=6$ grados de libertad.
</quiz>

<quiz>
En un ANOVA de dos factores con interacción, si el efecto de interacción NO es significativo, la estrategia más adecuada es:

- [ ] Rechazar el modelo y aplicar una prueba no paramétrica.
- [x] Ajustar el modelo sin interacción y evaluar los efectos principales por separado.
- [ ] Aumentar el tamaño muestral antes de sacar conclusiones.
- [ ] Mantener la interacción en el modelo para no perder información.

Explicación: Si no hay interacción relevante, el modelo aditivo suele ser la opción más clara y parsimoniosa.
</quiz>

<quiz>
En regresión lineal simple, los residuos deben cumplir el supuesto de normalidad principalmente para:

- [ ] Verificar que no existe multicolinealidad entre las variables.
- [ ] Garantizar que la pendiente estimada sea positiva.
- [ ] Asegurar que la media de Y sea constante para todos los valores de X.
- [x] Que los contrastes de hipótesis y los intervalos de confianza sean válidos.

Explicación: La normalidad apoya la inferencia basada en t y F en muestras finitas.
</quiz>

<quiz>
La eficiencia relativa de un DBA frente a un DCA se interpreta como:

- [ ] La diferencia entre los cuadrados medios del error de ambos diseños.
- [x] El factor por el que debería multiplicarse el tamaño muestral del DCA para obtener la misma precisión que el DBA.
- [ ] La razón entre el número de bloques y el número de tratamientos.
- [ ] La proporción de variación total explicada por el factor tratamiento.

Explicación: La eficiencia relativa resume cuánto gana el bloqueo en precisión respecto al diseño completamente aleatorio.
</quiz>

<quiz>
La verificación diagnóstica de un modelo ARIMA ajustado consiste principalmente en comprobar que:

- [x] Los residuos del modelo se comportan como ruido blanco (media cero, varianza constante y no autocorrelacionados).
- [ ] La serie diferenciada es estrictamente estacionaria en sentido fuerte.
- [ ] El AIC del modelo ajustado es inferior al de la serie original sin modelar.
- [ ] Los coeficientes del modelo son todos significativamente distintos de cero.

Explicación: Un buen modelo ARIMA deja residuos sin estructura autocorrelada apreciable.
</quiz>

<quiz>
La función de autocorrelación simple (FAC) de un proceso MA(q) presenta:

- [ ] Valores positivos en todos los retardos hasta el infinito.
- [x] Valores significativamente distintos de cero solo hasta el retardo q, cortándose después.
- [ ] Un decrecimiento gradual exponencial sin corte definido.
- [ ] Un patrón estacional con picos en los múltiplos del periodo estacional.

Explicación: En un MA(q) la FAC se corta tras el retardo q.
</quiz>

<quiz>
El criterio de información de Akaike (AIC) penaliza:

- [x] Modelos con mayor número de parámetros para favorecer la parsimonia.
- [ ] Modelos con alta correlación entre los predictores.
- [ ] Modelos con residuos que no siguen distribución normal.
- [ ] Modelos con bajo R² ajustado en la muestra de entrenamiento.

Explicación: El AIC combina ajuste y penalización por complejidad del modelo.
</quiz>

<quiz>
Si la FAC de una serie temporal muestra un decrecimiento lento y persistentemente (casi geométrico), la interpretación más probable es:

- [x] La serie es no estacionaria y probablemente necesita al menos una diferenciación.
- [ ] La serie es estacionaria y sigue un proceso MA de orden alto.
- [ ] La serie presenta estacionalidad multiplicativa con periodo 12.
- [ ] La serie sigue un proceso ARMA(1,1) estacionario con parámetro AR cercano a 1.

Explicación: Un decaimiento muy lento de la FAC suele ser señal de no estacionariedad o de fuerte persistencia.
</quiz>

<quiz>
En un diseño $2^k$ completo con una réplica, ¿por qué no es posible estimar el error experimental?

- [x] Porque no hay grados de libertad disponibles para el error al usar todos los términos del modelo.
- [ ] Porque el número de observaciones es insuficiente para calcular varianzas.
- [ ] Porque los factores están confundidos con los bloques.
- [ ] Porque el diseño no cumple el supuesto de independencia.

Explicación: Con una sola réplica y el modelo completo, los grados de libertad quedan agotados por los efectos.
</quiz>

<quiz>
La función de autocorrelación parcial (FACP) de un proceso AR(p) se caracteriza por:

- [x] Cortarse de forma brusca a partir del retardo p, siendo prácticamente cero para retardos superiores.
- [ ] Decrecer de forma exponencial o sinusoidal sin cortarse bruscamente.
- [ ] Presentar el mismo patrón que la función de autocorrelación simple (FAC).
- [ ] Ser nula para todos los retardos mayores que cero.

Explicación: La FACP de un AR(p) se corta después de p retardos.
</quiz>

<quiz>
El test de Tukey para comparaciones múltiples post-hoc en ANOVA se aplica para:

- [x] Identificar qué pares de medias difieren significativamente tras rechazar H₀ en ANOVA.
- [ ] Calcular el estadístico F cuando hay datos faltantes.
- [ ] Determinar si la interacción entre factores es significativa.
- [ ] Verificar el supuesto de normalidad de los residuos.

Explicación: Tukey es una prueba post-hoc para comparaciones por pares controlando el error familiar.
</quiz>

<quiz>
La prueba de Durbin-Watson en regresión lineal múltiple contrasta:

- [ ] La homocedasticidad de los residuos a lo largo de los valores ajustados.
- [x] La presencia de autocorrelación de primer orden en los residuos.
- [ ] La significación conjunta de todos los coeficientes del modelo.
- [ ] La normalidad de los residuos del modelo ajustado.

Explicación: Durbin-Watson se usa como diagnóstico de autocorrelación serial de orden 1.
</quiz>

<quiz>
Un valor de VIF=12 para la variable $X_3$ en un modelo de regresión múltiple indica:

- [ ] Que el modelo tiene problemas de heterocedasticidad asociados a $X_3$.
- [x] Que $X_3$ presenta multicolinealidad severa con otras variables del modelo.
- [ ] Que $X_3$ no contribuye significativamente al modelo.
- [ ] Que el coeficiente de $X_3$ es estadísticamente no significativo.

Explicación: Un VIF alto indica que la varianza del coeficiente está muy inflada por colinealidad.
</quiz>

---

<!-- mkdocs-quiz intro -->

<!-- mkdocs-quiz results -->

---

## Soluciones desarrolladas

???- details "Solución pregunta 1 — Factorial $2^k$"

    **Respuesta correcta: b.**

    En un diseño factorial completo $2^k$, cada factor tiene 2 niveles. Por tanto, el total de combinaciones es $2^k$; si $k=3$, se obtiene $2^3=8$.

???- details "Solución pregunta 2 — Modelo aditivo"

    **Respuesta correcta: a.**

    En un ANOVA de dos factores sin interacción, el efecto de un factor no depende del nivel del otro. Eso es exactamente el supuesto aditivo.

???- details "Solución pregunta 3 — Grados de libertad del error"

    **Respuesta correcta: c.**

    En ANOVA de un factor, los grados de libertad totales son $N-1$ y los del factor son $k-1$. Por diferencia, el error queda con $N-k$ grados de libertad.

???- details "Solución pregunta 4 — Bloque no significativo"

    **Respuesta correcta: a.**

    Si el bloque no explica variabilidad relevante, su inclusión no mejora la precisión del análisis. En ese caso, un DCA habría sido suficiente desde el punto de vista práctico.

???- details "Solución pregunta 5 — Intervalo de predicción"

    **Respuesta correcta: b.**

    El intervalo de predicción incluye dos fuentes de incertidumbre: la de la media estimada y la del error individual de la nueva observación. Por eso siempre es más ancho que el de confianza para la media.

???- details "Solución pregunta 6 — Parsimonia ARIMA"

    **Respuesta correcta: b.**

    La parsimonia consiste en escoger, entre modelos con ajuste parecido, el más simple. Eso reduce sobreajuste y facilita interpretación.

???- details "Solución pregunta 7 — Predicción AR(1)"

    **Respuesta correcta: b.**

    En un AR(1) estacionario con $|\phi|<1$, las predicciones a horizontes largos convergen a la media incondicional del proceso.

???- details "Solución pregunta 8 — Multicolinealidad"

    **Respuesta correcta: c.**

    La multicolinealidad es una dependencia fuerte entre predictores. No se define por el tamaño de la muestra ni por el comportamiento de los residuos.

???- details "Solución pregunta 9 — Interacción significativa"

    **Respuesta correcta: d.**

    Una interacción significativa implica que el efecto de un factor cambia según el nivel del otro. Esa es la interpretación sustantiva del término de interacción.

???- details "Solución pregunta 10 — Beta parcial"

    **Respuesta correcta: c.**

    El coeficiente parcial $\beta_1$ mide el cambio esperado en la respuesta por una unidad adicional de $X_1$, manteniendo constantes las demás variables del modelo.

???- details "Solución pregunta 11 — Hipótesis nula ANOVA"

    **Respuesta correcta: d.**

    La hipótesis nula del ANOVA de un factor afirma igualdad de medias poblacionales entre todos los grupos.

???- details "Solución pregunta 12 — Patrón en U"

    **Respuesta correcta: d.**

    Un patrón en U en residuos frente a X indica que el modelo lineal no captura la curvatura de la relación. Un término cuadrático suele ser una primera alternativa.

???- details "Solución pregunta 13 — DBA y error"

    **Respuesta correcta: a.**

    En un DBA, el error tiene $(b-1)(t-1)$ grados de libertad. Esa cuenta proviene de separar el efecto de bloques y tratamientos del total de celdas.

???- details "Solución pregunta 14 — R2 ajustado"

    **Respuesta correcta: b.**

    El $R^2_{adj}$ penaliza la inclusión de variables que no aportan mejora real. Por eso es más útil que $R^2$ para comparar modelos de distinta complejidad.

???- details "Solución pregunta 15 — Variable irrelevante"

    **Respuesta correcta: a.**

    Si la nueva variable no mejora el ajuste de forma suficiente, el ajuste corregido puede bajar o mantenerse. Esa es precisamente la penalización por complejidad.

???- details "Solución pregunta 16 — Heterocedasticidad"

    **Respuesta correcta: a.**

    El gráfico de residuos frente a ajustados es el diagnóstico más directo para ver si la dispersión cambia con el nivel predicho.

???- details "Solución pregunta 17 — Estacionariedad"

    **Respuesta correcta: c.**

    La estacionariedad en covarianza exige que la media, la varianza y la autocovarianza dependan solo del retardo y no del instante temporal.

???- details "Solución pregunta 18 — Stepwise"

    **Respuesta correcta: c.**

    El método stepwise introduce o elimina predictores de manera iterativa según un criterio estadístico de ajuste o significación.

???- details "Solución pregunta 19 — DCA"

    **Respuesta correcta: a.**

    En un DCA los tratamientos se asignan completamente al azar, sin bloques ni restricciones adicionales.

???- details "Solución pregunta 20 — Contraste F global"

    **Respuesta correcta: b.**

    El contraste F global comprueba si el conjunto de regresores aporta explicación frente al modelo con solo intercepto; basta con que uno sea distinto de cero.

???- details "Solución pregunta 21 — Interacción ABC"

    **Respuesta correcta: b.**

    ABC representa la interacción triple entre A, B y C. No es un efecto principal ni un bloque.

???- details "Solución pregunta 22 — Dummies"

    **Respuesta correcta: d.**

    Para un factor con 4 categorías se usan 3 variables dummy, dejando una categoría de referencia.

???- details "Solución pregunta 23 — Diseño fraccionado"

    **Respuesta correcta: a.**

    Los diseños fraccionados se usan cuando el factorial completo es demasiado costoso en corridas o factores.

???- details "Solución pregunta 24 — Interpretación de R2"

    **Respuesta correcta: d.**

    Un $R^2=0,81$ significa que el modelo explica el 81% de la variabilidad de Y. No habla de porcentajes de acierto ni de la pendiente.

???- details "Solución pregunta 25 — Contraste del efecto A"

    **Respuesta correcta: c.**

    El efecto principal de A se estima comparando el promedio de las observaciones con A en nivel alto frente al promedio con A en nivel bajo.

???- details "Solución pregunta 26 — Ljung-Box"

    **Respuesta correcta: c.**

    La prueba de Ljung-Box verifica si los residuos conservan autocorrelación hasta un cierto retardo. Si la tienen, el modelo no ha absorbido toda la estructura temporal.

???- details "Solución pregunta 27 — R2 en regresión simple"

    **Respuesta correcta: a.**

    En regresión lineal simple, $R^2$ mide la proporción de variabilidad de Y explicada por X.

???- details "Solución pregunta 28 — F en ANOVA"

    **Respuesta correcta: d.**

    El estadístico F es el cociente entre el cuadrado medio entre grupos y el cuadrado medio del error.

???- details "Solución pregunta 29 — VIF"

    **Respuesta correcta: b.**

    El VIF detecta multicolinealidad entre predictores. Un valor alto indica que el coeficiente está inflado por dependencia con otras variables explicativas.

???- details "Solución pregunta 30 — Ventaja DBA"

    **Respuesta correcta: b.**

    El DBA controla una fuente conocida de variación mediante el bloqueo, lo que reduce el error experimental y mejora la precisión.

???- details "Solución pregunta 31 — Homocedasticidad"

    **Respuesta correcta: d.**

    Homocedasticidad significa varianza constante del error en todos los grupos. Es un supuesto central del ANOVA.

???- details "Solución pregunta 32 — ARMA(1,1)"

    **Respuesta correcta: b.**

    ARMA(1,1) combina un término autorregresivo de orden 1 y un término de media móvil de orden 1.

???- details "Solución pregunta 33 — Pendiente en MRLS"

    **Respuesta correcta: d.**

    En $\hat{Y}=\beta_0+\beta_1X$, la pendiente $\beta_1$ es el cambio esperado en Y cuando X aumenta una unidad.

???- details "Solución pregunta 34 — p-valor ANOVA"

    **Respuesta correcta: c.**

    Como $p=0,032<0,05$, se rechaza la hipótesis nula. La conclusión es que al menos una media difiere del resto.

???- details "Solución pregunta 35 — Grados de libertad del error"

    **Respuesta correcta: b.**

    En un diseño $2\times3$ con 2 réplicas por celda, hay 6 celdas y cada una aporta 1 grado de libertad de error. Por tanto, el error total es 6.

???- details "Solución pregunta 36 — Sin interacción"

    **Respuesta correcta: b.**

    Si la interacción no es significativa, lo apropiado es simplificar al modelo aditivo y estudiar los efectos principales por separado.

???- details "Solución pregunta 37 — Normalidad de residuos"

    **Respuesta correcta: d.**

    La normalidad no se exige para estimar la recta, sino para que los contrastes e intervalos basados en la teoría t y F sean válidos.

???- details "Solución pregunta 38 — Eficiencia relativa"

    **Respuesta correcta: b.**

    La eficiencia relativa expresa la ganancia de precisión del DBA respecto al DCA. Se puede leer como el factor de tamaño muestral equivalente necesario en un DCA para igualar la precisión.

???- details "Solución pregunta 39 — Diagnóstico ARIMA"

    **Respuesta correcta: a.**

    Un modelo ARIMA bien ajustado deja residuos similares a ruido blanco: media cero, varianza constante y sin autocorrelación apreciable.

???- details "Solución pregunta 40 — FAC de MA(q)"

    **Respuesta correcta: b.**

    En un MA(q), la FAC se corta después del retardo q. Los retardos posteriores no muestran autocorrelación significativa.

???- details "Solución pregunta 41 — AIC"

    **Respuesta correcta: a.**

    El AIC penaliza modelos demasiado complejos para favorecer la parsimonia, aunque mejoren algo el ajuste.

???- details "Solución pregunta 42 — FAC decreciente"

    **Respuesta correcta: a.**

    Una FAC que decae muy lentamente suele indicar persistencia fuerte o no estacionariedad. En la práctica, suele recomendarse diferenciar la serie.

???- details "Solución pregunta 43 — Sin error experimental"

    **Respuesta correcta: a.**

    Con una sola réplica en un factorial completo, el modelo consume los grados de libertad y no queda espacio para estimar el error experimental.

???- details "Solución pregunta 44 — FACP de AR(p)"

    **Respuesta correcta: a.**

    La FACP de un AR(p) se corta aproximadamente tras el retardo p. Ese corte es la señal clásica para identificar el orden AR.

???- details "Solución pregunta 45 — Tukey"

    **Respuesta correcta: a.**

    Tukey se usa después del ANOVA para ver qué pares de medias difieren, controlando el error por comparaciones múltiples.

???- details "Solución pregunta 46 — Durbin-Watson"

    **Respuesta correcta: b.**

    La prueba de Durbin-Watson contrasta autocorrelación de primer orden en los residuos de la regresión.

???- details "Solución pregunta 47 — VIF=12"

    **Respuesta correcta: b.**

    Un VIF de 12 es alto y apunta a multicolinealidad severa. Eso no prueba que el coeficiente sea insignificante, pero sí que su varianza está inflada.
