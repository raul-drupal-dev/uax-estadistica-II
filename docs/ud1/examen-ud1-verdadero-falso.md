---
title: "Examen — Comprension conceptual ANOVA (medio)"
---

# 📝 Examen — Comprension conceptual ANOVA

Duracion estimada: 35 minutos.

**Instrucciones**

- Responde marcando si cada afirmacion es verdadera o falsa.
- Este examen busca afianzar la comprension conceptual sobre ANOVA de uno y dos factores.

---

<quiz>
En ANOVA de un factor, la hipotesis nula afirma que todas las medias poblacionales son iguales.

- [x] Verdadero.
- [ ] Falso.

Explicación: En ANOVA de un factor, $H_0$ se formula como igualdad de medias entre todos los grupos.
</quiz>

<quiz>
El ANOVA de un factor es una herramienta pensada para comparar medias de tres o mas grupos independientes.

- [x] Verdadero.
- [ ] Falso.

Explicación: El enfoque de ANOVA se introduce para contrastar varias medias de grupos independientes.
</quiz>

<quiz>
Si un ANOVA sale significativo, eso ya identifica directamente que pares de grupos son distintos.

- [ ] Verdadero.
- [x] Falso.

Explicación: Un ANOVA significativo solo dice que existe alguna diferencia global; para localizar pares concretos se usan post-hoc.
</quiz>

<quiz>
En ANOVA de un factor se cumple la identidad $SST = SS_{Entre} + SS_{Dentro}$.

- [x] Verdadero.
- [ ] Falso.

Explicación: La variabilidad total se descompone en parte explicada por diferencias entre grupos y parte residual.
</quiz>

<quiz>
En ANOVA de un factor, $MS_{Dentro}$ se obtiene dividiendo $SS_{Dentro}$ entre sus grados de libertad.

- [x] Verdadero.
- [ ] Falso.

Explicación: Un cuadrado medio es una suma de cuadrados dividida por sus grados de libertad; aqui, entre $N-k$.
</quiz>

<quiz>
Un valor grande de $F$ sugiere que la variabilidad entre grupos es alta en comparacion con la variabilidad dentro de grupos.

- [x] Verdadero.
- [ ] Falso.

Explicación: $F$ compara $MS_{Entre}$ con $MS_{Dentro}$; si el cociente es grande, aumenta la evidencia contra $H_0$.
</quiz>

<quiz>
Un valor del estadistico $F$ proximo a 1 indica que la variabilidad entre grupos es notablemente superior a la variabilidad dentro de grupos.

- [ ] Verdadero.
- [x] Falso.

Explicación: Un $F$ proximo a 1 refleja que $MS_{Entre}$ y $MS_{Dentro}$ son del mismo orden, es decir, no hay evidencia de diferencias reales entre medias. Para rechazar $H_0$, el valor de $F$ debe superar claramente el umbral critico de la distribucion $F$ de Snedecor.
</quiz>

<quiz>
Los supuestos clave del ANOVA clasico incluyen independencia, homocedasticidad e igualdad de medias entre grupos.

- [ ] Verdadero.
- [x] Falso.

Explicación: La igualdad de medias entre grupos no es un supuesto del modelo sino el contenido de la hipotesis nula $H_0$. Los supuestos del modelo son independencia, normalidad de los errores y homocedasticidad (igualdad de varianzas).
</quiz>

<quiz>
El problema del multiple testing consiste en que, al hacer muchas comparaciones, aumenta la probabilidad de cometer al menos un error tipo I.

- [x] Verdadero.
- [ ] Falso.

Explicación: Esa es la razon por la que se aplican correcciones post-hoc tras un ANOVA significativo.
</quiz>

<quiz>
Tukey HSD es el metodo mas natural cuando queremos comparar todos los pares de grupos.

- [x] Verdadero.
- [ ] Falso.

Explicación: En la unidad se presenta Tukey como el estandar para comparaciones por pares.
</quiz>

<quiz>
En un ANOVA de un factor con $k$ grupos y $N$ observaciones totales, los grados de libertad del factor (entre grupos) son $N-k$.

- [ ] Verdadero.
- [x] Falso.

Explicación: Los grados de libertad del factor son $k-1$ (numero de grupos menos uno). Los $N-k$ grados de libertad corresponden al error (dentro de grupos). Confundir ambos es un error frecuente al construir la tabla ANOVA.
</quiz>

<quiz>
Scheffe permite estudiar contrastes mas generales que una simple comparacion por pares.

- [x] Verdadero.
- [ ] Falso.

Explicación: Scheffe es mas flexible porque permite contrastes lineales mas generales, aunque a costa de ser mas conservador.
</quiz>

<quiz>
Si el intervalo de confianza post-hoc de una diferencia de medias incluye el valor 0, esa diferencia se considera estadisticamente significativa al nivel elegido.

- [ ] Verdadero.
- [x] Falso.

Explicación: Si el 0 cae dentro del intervalo, la hipotesis de igualdad de medias sigue siendo compatible con los datos, por lo que la diferencia no se declara significativa. Solo se declara significativa cuando el intervalo excluye el 0 por completo.
</quiz>

<quiz>
El metodo de Bonferroni resulta mas potente que Tukey HSD cuando se realizan todas las comparaciones posibles entre pares de grupos.

- [ ] Verdadero.
- [x] Falso.

Explicación: Bonferroni es mas conservador que Tukey para comparaciones por pares: divide $\alpha$ entre el numero de contrastes, lo que endurece el criterio mas de lo necesario y reduce la potencia respecto a Tukey, que aprovecha la estructura del rango estudentizado.
</quiz>

<quiz>
En ANOVA de dos factores aparece un termino adicional que representa la interaccion entre ambos factores.

- [x] Verdadero.
- [ ] Falso.

Explicación: El modelo de dos factores añade el efecto del segundo factor y el termino $A\times B$.
</quiz>

<quiz>
Decir que hay interaccion significa que el efecto de un factor depende del nivel del otro factor.

- [x] Verdadero.
- [ ] Falso.

Explicación: Esa es la idea central de interaccion: el efecto no se mantiene constante entre niveles del otro factor.
</quiz>

<quiz>
En un grafico de perfiles, lineas paralelas sugieren ausencia de interaccion.

- [x] Verdadero.
- [ ] Falso.

Explicación: Si las lineas son paralelas, el cambio de un factor es similar en todos los niveles del otro.
</quiz>

<quiz>
Si hay una interaccion fuerte, interpretar los efectos principales de forma aislada puede ser enganoso.

- [x] Verdadero.
- [ ] Falso.

Explicación: Una interaccion fuerte puede hacer que las medias marginales oculten comportamientos opuestos o dependientes del contexto.
</quiz>

<quiz>
En ANOVA de dos factores, la variabilidad total se descompone en cuatro componentes: factor A, factor B, interaccion $A\times B$ y error residual.

- [x] Verdadero.
- [ ] Falso.

Explicación: Esa es la descomposicion central del modelo de dos factores: $SST = SS_A + SS_B + SS_{A\times B} + SS_{Error}$. Cada componente tiene sus propios grados de libertad y origina un estadistico $F$ independiente.
</quiz>

<quiz>
El nivel de significacion $\alpha$ en ANOVA representa la probabilidad de cometer un error tipo II, es decir, no detectar diferencias cuando en realidad existen.

- [ ] Verdadero.
- [x] Falso.

Explicación: $\alpha$ es la probabilidad del error tipo I: rechazar $H_0$ cuando en realidad es cierta. La probabilidad del error tipo II se denota $\beta$, y la potencia del contraste es $1-\beta$.
</quiz>

<quiz>
Una interaccion des-ordinal se produce cuando las lineas del grafico de perfiles tienen distinta pendiente pero no llegan a cruzarse.

- [ ] Verdadero.
- [x] Falso.

Explicación: La interaccion des-ordinal (o disordinal) implica que las lineas se cruzan, invirtiendo el orden relativo entre grupos. Si las lineas no se cruzan pero tienen distinta pendiente, hablamos de interaccion ordinal.
</quiz>

<quiz>
En ANOVA de dos factores se contrastan tres hipotesis principales: efecto de A, efecto de B e interaccion $A\times B$.

- [x] Verdadero.
- [ ] Falso.

Explicación: La tabla ANOVA de dos factores produce tres contrastes principales, cada uno con su propio estadistico $F$.
</quiz>

<quiz>
En ANOVA de dos factores, el residuo de una observacion se obtiene restando la media de su celda (combinacion concreta de los niveles de ambos factores) al valor observado.

- [x] Verdadero.
- [ ] Falso.

Explicación: El residuo se define como $\hat\epsilon_{ijk}=Y_{ijk}-\bar Y_{ij.}$: la diferencia respecto a la media de la celda que combina el nivel $i$ del factor A con el nivel $j$ del factor B.
</quiz>

<quiz>
Dentro de cada celda, la suma de residuos es 0.

- [x] Verdadero.
- [ ] Falso.

Explicación: Al centrar las observaciones respecto a su media de celda, los residuos se compensan y suman 0.
</quiz>

<quiz>
El grafico de residuos frente a valores ajustados se usa principalmente para evaluar si los residuos siguen una distribucion normal.

- [ ] Verdadero.
- [x] Falso.

Explicación: Ese grafico sirve para diagnosticar la homocedasticidad: si la dispersion de los residuos cambia sistematicamente con el nivel ajustado, hay indicios de varianzas desiguales. Para evaluar la normalidad se usa el grafico Q-Q.
</quiz>

<quiz>
El grafico Q-Q de residuos se usa para valorar si la normalidad de los residuos es razonable.

- [x] Verdadero.
- [ ] Falso.

Explicación: En el Q-Q plot se comparan cuantiles muestrales con cuantiles normales teoricos.
</quiz>

<quiz>
La independencia suele justificarse sobre todo por el diseno experimental y no por un unico test estadistico automatico.

- [x] Verdadero.
- [ ] Falso.

Explicación: La independencia depende principalmente de como se obtienen las replicas y del diseno del experimento.
</quiz>

<quiz>
La prueba de Levene es una herramienta habitual para contrastar formalmente el supuesto de homocedasticidad en ANOVA.

- [x] Verdadero.
- [ ] Falso.

Explicación: La prueba de Levene contrasta si las varianzas de los grupos son iguales. Evalua las desviaciones absolutas respecto a la mediana de cada grupo, lo que la hace robusta frente a la falta de normalidad.
</quiz>

<quiz>
El test de Shapiro-Wilk, cuando se aplica a los residuos de un ANOVA, contrasta si dichos residuos siguen una distribucion uniforme.

- [ ] Verdadero.
- [x] Falso.

Explicación: Shapiro-Wilk contrasta normalidad, no uniformidad. Un p-valor pequeno indica evidencia contra la normalidad de los residuos. Para explorar visualmente la normalidad se complementa con el grafico Q-Q.
</quiz>

<quiz>
En un diseno factorial de dos factores, es posible estudiar el efecto de la interaccion aunque solo haya una observacion por combinacion de niveles (diseno sin replicas).

- [ ] Verdadero.
- [x] Falso.

Explicación: Sin replicas dentro de cada celda no hay grados de libertad para estimar el error puro y, por tanto, el termino de interaccion no puede contrastarse. Se necesita $n \geq 2$ observaciones por celda para identificar la interaccion.
</quiz>

---

<!-- mkdocs-quiz intro -->

<!-- mkdocs-quiz results -->

---

## Soluciones desarrolladas

???- details "Solución pregunta 1 — Hipotesis nula en ANOVA"

    En ANOVA de un factor, la hipotesis nula se escribe como $H_0: \mu_1=\mu_2=\cdots=\mu_k$. La idea es partir de igualdad de medias y comprobar si los datos aportan evidencia suficiente para rechazarla.

???- details "Solución pregunta 2 — Para que sirve ANOVA de un factor"

    El enfoque de ANOVA se introduce para comparar medias de varios grupos independientes. Conceptualmente responde a la pregunta de si todas las medias pueden considerarse iguales o no.

???- details "Solución pregunta 3 — Que concluye un ANOVA significativo"

    Un ANOVA significativo responde a una pregunta global: si existe alguna diferencia entre medias. No identifica automaticamente el par responsable; para eso se aplican contrastes post-hoc.

???- details "Solución pregunta 4 — Descomposicion de la variabilidad"

    La variabilidad total se separa en variabilidad explicada por diferencias entre grupos y variabilidad residual dentro de ellos. Por eso en un factor se usa $SST=SS_{Entre}+SS_{Dentro}$.

???- details "Solución pregunta 5 — Significado de un cuadrado medio"

    Un cuadrado medio se obtiene dividiendo una suma de cuadrados por sus grados de libertad. En el caso residual, $MS_{Dentro}=SS_{Dentro}/(N-k)$.

???- details "Solución pregunta 6 — Lectura del estadistico F"

    El cociente $F=MS_{Entre}/MS_{Dentro}$ mide cuanta variabilidad entre grupos hay respecto a la variabilidad interna. Cuanto mayor es ese cociente, mas plausible resulta que haya diferencias reales entre medias.

???- details "Solución pregunta 7 — Lectura del estadistico F"

    Un $F$ proximo a 1 refleja que $MS_{Entre}$ y $MS_{Dentro}$ son del mismo orden: las diferencias entre grupos no destacan sobre la variabilidad interna. Para rechazar $H_0$ se necesita un $F$ claramente superior a 1, es decir, que supere el valor critico de la distribucion $F$ de Snedecor con $k-1$ y $N-k$ grados de libertad.

???- details "Solución pregunta 8 — Supuestos del ANOVA clasico"

    Los supuestos del modelo ANOVA son independencia, normalidad de los errores y homocedasticidad (igualdad de varianzas). La igualdad de medias entre grupos no es un supuesto: es el contenido de la hipotesis nula que se quiere contrastar. Confundir ambos conceptos es un error conceptual relevante.

???- details "Solución pregunta 9 — Multiple testing"

    Si se hacen muchas comparaciones, sube la probabilidad de cometer al menos un falso positivo. Los post-hoc corrigen precisamente ese crecimiento del error tipo I familiar.

???- details "Solución pregunta 10 — Tukey HSD"

    Tukey HSD esta pensado para comparar todos los pares de medias. En la unidad se presenta como una opcion natural y muy habitual cuando el interes recae en comparaciones por pares.

???- details "Solución pregunta 11 — Grados de libertad en ANOVA de un factor"

    Los grados de libertad del factor son $k-1$, donde $k$ es el numero de grupos. Los grados de libertad del error son $N-k$, donde $N$ es el total de observaciones. Cada componente divide su suma de cuadrados por sus propios grados de libertad para obtener el cuadrado medio.

???- details "Solución pregunta 12 — Scheffe"

    Scheffe destaca porque permite contrastes mas generales que simples pares de medias. Esa flexibilidad extra lo hace especialmente conservador.

???- details "Solución pregunta 13 — Intervalos que incluyen 0"

    La logica es la contraria: si el intervalo incluye el 0, la hipotesis de igualdad ($\mu_i = \mu_j$) es compatible con los datos y la diferencia no se declara significativa. Solo cuando el intervalo excluye el 0 completamente se concluye que la diferencia es significativa.

???- details "Solución pregunta 14 — Potencia de Bonferroni frente a Tukey"

    Tukey HSD esta optimizado especificamente para comparaciones por pares, lo que lo hace mas potente que Bonferroni en ese contexto. Bonferroni aplica una correccion generica ($\alpha^* = \alpha / m$) sin explotar la estructura del rango estudentizado, resultando en un criterio mas restrictivo y menor potencia.

???- details "Solución pregunta 15 — Modelo de dos factores"

    Al pasar a dos factores se anaden el efecto del segundo factor y la interaccion. El modelo se escribe como $Y_{ijk}=\mu+\alpha_i+\beta_j+(\alpha\beta)_{ij}+\epsilon_{ijk}$.

???- details "Solución pregunta 16 — Significado de interaccion"

    La interaccion significa que el efecto de un factor cambia segun el nivel del otro. No basta con que ambos influyan; deben hacerlo de manera dependiente.

???- details "Solución pregunta 17 — Lineas paralelas"

    En un grafico de perfiles, lineas paralelas sugieren que el cambio de un factor se mantiene estable a traves de los niveles del otro. Eso es compatible con ausencia de interaccion.

???- details "Solución pregunta 18 — Interaccion y efectos principales"

    Si la interaccion es fuerte, una media marginal puede mezclar situaciones muy distintas. Por eso interpretar solo efectos principales puede llevar a conclusiones simplistas o incluso enganadoras.

???- details "Solución pregunta 19 — Descomposicion en ANOVA de dos factores"

    En el modelo de dos factores con replicas, $SST = SS_A + SS_B + SS_{A\times B} + SS_{Error}$. Cada componente tiene sus grados de libertad propios y permite construir un estadistico $F$ para probar cada hipotesis por separado: efecto de A, efecto de B e interaccion.

???- details "Solución pregunta 20 — Tipos de error en inferencia"

    $\alpha$ (nivel de significacion) es la probabilidad del error tipo I: rechazar $H_0$ cuando es verdadera. $\beta$ es la probabilidad del error tipo II: no rechazar $H_0$ cuando es falsa. La potencia del contraste es $1-\beta$. Invertir estos conceptos es uno de los errores mas frecuentes en inferencia estadistica.

???- details "Solución pregunta 21 — Interaccion ordinal frente a des-ordinal"

    La interaccion des-ordinal (disordinal) se caracteriza porque las lineas del grafico de perfiles se cruzan, invirtiendo el orden relativo entre grupos. La interaccion ordinal mantiene el mismo orden pero con pendientes distintas. La diferencia es critica: en la des-ordinal, cual factor "gana" depende del nivel del otro.

???- details "Solución pregunta 22 — Tres hipotesis en ANOVA 2 factores"

    En un ANOVA de dos factores se evalua el efecto de A, el efecto de B y la interaccion $A\times B$. Cada uno tiene su propio estadistico $F$ y su propia decision.

???- details "Solución pregunta 23 — Definicion de residuo"

    El residuo se define como $\hat\epsilon_{ijk}=Y_{ijk}-\bar Y_{ij.}$: la diferencia entre la observacion y la media de la celda que combina el nivel $i$ del factor A con el nivel $j$ del factor B. Representa la variabilidad no explicada por los efectos del modelo.

???- details "Solución pregunta 24 — Suma de residuos por celda"

    Al restar la media de la celda a cada observacion de esa misma celda, los residuos quedan centrados en 0. Por eso su suma dentro de cada celda es siempre 0.

???- details "Solución pregunta 25 — Residuos frente a ajustados"

    El grafico de residuos frente a ajustados sirve para diagnosticar la homocedasticidad, no la normalidad. Si la dispersion de los residuos aumenta o disminuye con el nivel ajustado, hay indicios de heterocedasticidad. Para evaluar la normalidad se usa el grafico Q-Q.

???- details "Solución pregunta 26 — Q-Q plot"

    El Q-Q plot contrasta cuantiles muestrales de los residuos con cuantiles teoricos normales. Si los puntos siguen aproximadamente la diagonal, la normalidad es razonable.

???- details "Solución pregunta 27 — Independencia y diseno experimental"

    La independencia no se garantiza con una sola prueba automatica. Se apoya principalmente en como se disenaron y obtuvieron las replicas del experimento.

???- details "Solución pregunta 28 — Prueba de Levene"

    La prueba de Levene contrasta $H_0$: igualdad de varianzas entre grupos. Calcula las desviaciones absolutas de cada observacion respecto a la mediana de su grupo y aplica un ANOVA sobre esas desviaciones. Al usar medianas en lugar de medias es robusta frente a la falta de normalidad.

???- details "Solución pregunta 29 — Test de Shapiro-Wilk"

    Shapiro-Wilk contrasta normalidad, no uniformidad. Se aplica sobre los residuos del modelo ANOVA y un p-valor pequeno indica evidencia contra la normalidad. Para explorar visualmente el mismo supuesto se usa el grafico Q-Q: si los puntos siguen la diagonal, la normalidad es razonable.

???- details "Solución pregunta 30 — Replicas y contrastabilidad de la interaccion"

    Para contrastar la interaccion se necesitan grados de libertad propios del error puro, lo que exige $n \geq 2$ observaciones por celda. Con una sola observacion por celda (diseno sin replicas), el termino de interaccion se confunde con el error y solo se pueden testar los efectos principales bajo el supuesto de que no hay interaccion.
