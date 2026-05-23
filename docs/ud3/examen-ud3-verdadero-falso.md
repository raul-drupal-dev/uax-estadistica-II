---
title: Examen UD3 - Regresion Lineal Simple (Verdadero/Falso) (medio)
---

Duracion estimada: 75 minutos.

**Instrucciones**

- Responde marcando la opcion correcta: Verdadero o Falso.
- En cada pregunta se incluye una breve explicacion; al final tienes soluciones desarrolladas para estudio.

---

<quiz>
En regresion lineal simple, tanto la variable respuesta Y como la predictora X son cuantitativas.

- [x] Verdadero
- [ ] Falso

Explicacion: Ese es el cambio central frente al ANOVA clasico con variable explicativa categorica.
</quiz>

<quiz>
En ANOVA de regresion lineal simple se contrasta la hipotesis nula $H_0: \beta_1 = 0$.

- [x] Verdadero
- [ ] Falso

Explicacion: El contraste evalua si la pendiente poblacional es nula o no.
</quiz>

<quiz>
La ecuacion $SCT = SCR + SCE$ expresa la descomposicion de variabilidad en regresion.

- [x] Verdadero
- [ ] Falso

Explicacion: Es la identidad estructural entre variabilidad total, explicada y residual.
</quiz>

<quiz>
Un valor de $R^2$ cercano a 0 indica que el modelo explica gran parte de la variabilidad de Y.

- [ ] Verdadero
- [x] Falso

Explicacion: Un R2 bajo significa que la proporcion explicada es pequena.
</quiz>

<quiz>
En los conjuntos 1bis y 2bis de clase, un solo cambio de punto modifico fuertemente la pendiente y el R2.

- [x] Verdadero
- [ ] Falso

Explicacion: Ese ejemplo se uso para mostrar sensibilidad a puntos influyentes.
</quiz>

<quiz>
Si en una muestra se obtiene $\sum \hat{e}_i = 0$, eso contradice minimos cuadrados.

- [ ] Verdadero
- [x] Falso

Explicacion: Esa suma igual a cero es una propiedad esperada en minimos cuadrados con intercepto.
</quiz>

<quiz>
El algoritmo de minimos cuadrados permite, por si solo, inferencia poblacional valida sin supuestos.

- [ ] Verdadero
- [x] Falso

Explicacion: Para inferencia hace falta el marco del modelo y sus supuestos.
</quiz>

<quiz>
En el MRLS, uno de los supuestos es homocedasticidad de errores.

- [x] Verdadero
- [ ] Falso

Explicacion: Se asume varianza constante de los errores.
</quiz>

<quiz>
La normalidad de errores es irrelevante cuando queremos construir intervalos en MRLS.

- [ ] Verdadero
- [x] Falso

Explicacion: Para inferencia clasica, la normalidad es un supuesto importante.
</quiz>

<quiz>
En 1bis, el valor aproximado de R2 trabajado en clase fue cercano a 4.59%.

- [x] Verdadero
- [ ] Falso

Explicacion: El ajuste en 1bis fue muy pobre segun ese valor.
</quiz>

<quiz>
En 2bis, el valor aproximado de R2 trabajado en clase fue cercano a 87.89%.

- [x] Verdadero
- [ ] Falso

Explicacion: En 2bis la nube quedo mucho mas alineada con la recta.
</quiz>

<quiz>
Un p-valor muy pequeno en la tabla ANOVA de regresion apoya rechazar $H_0: \beta_1=0$.

- [x] Verdadero
- [ ] Falso

Explicacion: Esa es la regla de decision habitual en contrastes.
</quiz>

<quiz>
En 1bis, con $F\approx 0.220$, la relacion lineal resulto no significativa.

- [x] Verdadero
- [ ] Falso

Explicacion: Se reporta p-valor alto y no rechazo de H0.
</quiz>

<quiz>
En 2bis, con $F\approx 21.817$, la relacion lineal resulto significativa.

- [x] Verdadero
- [ ] Falso

Explicacion: Se reporta p-valor muy pequeno y rechazo de H0.
</quiz>

<quiz>
El coeficiente de correlacion r y el coeficiente de determinacion R2 siempre tienen el mismo signo.

- [ ] Verdadero
- [x] Falso

Explicacion: R2 no puede ser negativo.
</quiz>

<quiz>
Una pendiente negativa implica que, en promedio, Y disminuye cuando X aumenta.

- [x] Verdadero
- [ ] Falso

Explicacion: Esa es la interpretacion directa del signo de la pendiente.
</quiz>

<quiz>
Interpretar la ordenada en el origen fuera del rango observado de X puede requerir cautela.

- [x] Verdadero
- [ ] Falso

Explicacion: Puede carecer de sentido practico en algunos contextos.
</quiz>

<quiz>
El problema de ventas por meses de UD3 incluye estimacion para el mes 13.

- [x] Verdadero
- [ ] Falso

Explicacion: Es uno de los apartados explicitos del ejercicio de 11 de marzo.
</quiz>

<quiz>
En el ejercicio de ventas, solo se pide la recta y no se pide ni ANOVA ni intervalos.

- [ ] Verdadero
- [x] Falso

Explicacion: Tambien se pide tabla ANOVA, tabla MRLS e intervalos.
</quiz>

<quiz>
El intervalo de prediccion para una observacion individual suele ser mas ancho que el de la media en el mismo $x_0$.

- [x] Verdadero
- [ ] Falso

Explicacion: Prediccion individual incorpora mas incertidumbre.
</quiz>

<quiz>
Un R2 alto garantiza automaticamente que se cumplen normalidad, independencia y homocedasticidad.

- [ ] Verdadero
- [x] Falso

Explicacion: R2 mide explicacion, no verificacion de supuestos.
</quiz>

<quiz>
El residuo se define como $\hat{e}_i = y_i - \hat{y}_i$.

- [x] Verdadero
- [ ] Falso

Explicacion: Es la diferencia entre observado y predicho.
</quiz>

<quiz>
En minimos cuadrados, minimizar $\sum \hat{e}_i^2$ busca ajustar la recta a los datos observados.

- [x] Verdadero
- [ ] Falso

Explicacion: Ese es el criterio de ajuste del algoritmo.
</quiz>

<quiz>
Si no rechazamos H0 en ANOVA de regresion, podemos afirmar que no existe ninguna relacion posible entre X e Y.

- [ ] Verdadero
- [x] Falso

Explicacion: Solo indica falta de evidencia suficiente bajo el modelo y muestra disponible.
</quiz>

<quiz>
La tabla ANOVA en regresion conserva la misma logica conceptual que en ANOVA clasico.

- [x] Verdadero
- [ ] Falso

Explicacion: En ambos casos se compara variabilidad explicada frente a residual con estadistico F.
</quiz>

---

<!-- mkdocs-quiz intro -->

<!-- mkdocs-quiz results -->

---

## Soluciones desarrolladas

???- details "Solucion pregunta 1 - Naturaleza de variables"

    **Respuesta correcta: Verdadero.**

    En regresion lineal simple se modela la relacion entre dos variables cuantitativas. Esto diferencia el enfoque de ANOVA de un factor con variable explicativa categorica.

???- details "Solucion pregunta 2 - Hipotesis sobre pendiente"

    **Respuesta correcta: Verdadero.**

    El contraste central de la ANOVA de regresion lineal simple es:

    $$
    H_0: \beta_1 = 0
    $$

    frente a alternativa de pendiente no nula.

???- details "Solucion pregunta 3 - Descomposicion"

    **Respuesta correcta: Verdadero.**

    La identidad

    $$
    SCT = SCR + SCE
    $$

    separa variabilidad total en parte explicada y parte residual.

???- details "Solucion pregunta 4 - Lectura de R2 bajo"

    **Respuesta correcta: Falso.**

    Un R2 cercano a 0 implica que el modelo lineal explica poco de la variabilidad de Y.

???- details "Solucion pregunta 5 - Punto influyente"

    **Respuesta correcta: Verdadero.**

    El paso de 1bis a 2bis, cambiando un solo punto, incrementa claramente magnitud de pendiente y ajuste global.

???- details "Solucion pregunta 6 - Suma de residuos"

    **Respuesta correcta: Falso.**

    Con intercepto, en minimos cuadrados se cumple la propiedad:

    $$
    \sum \hat{e}_i = 0
    $$

???- details "Solucion pregunta 7 - Algoritmo e inferencia"

    **Respuesta correcta: Falso.**

    El algoritmo calcula estimaciones, pero para inferir sobre poblacion se necesita el modelo probabilistico y sus supuestos.

???- details "Solucion pregunta 8 - Homocedasticidad"

    **Respuesta correcta: Verdadero.**

    En MRLS se asume varianza constante de errores.

???- details "Solucion pregunta 9 - Normalidad"

    **Respuesta correcta: Falso.**

    La normalidad es relevante para la inferencia clasica en muestras pequenas y para procedimientos t/F.

???- details "Solucion pregunta 10 - R2 de 1bis"

    **Respuesta correcta: Verdadero.**

    En clase se trabajo aproximadamente $R^2=0.0459$ (4.59%).

???- details "Solucion pregunta 11 - R2 de 2bis"

    **Respuesta correcta: Verdadero.**

    En clase se trabajo aproximadamente $R^2=0.8789$ (87.89%).

???- details "Solucion pregunta 12 - Regla del p-valor"

    **Respuesta correcta: Verdadero.**

    Si el p-valor es muy pequeno respecto a $\alpha$, se rechaza $H_0$.

???- details "Solucion pregunta 13 - F en 1bis"

    **Respuesta correcta: Verdadero.**

    Con $F$ bajo, la evidencia a favor de pendiente distinta de cero fue insuficiente.

???- details "Solucion pregunta 14 - F en 2bis"

    **Respuesta correcta: Verdadero.**

    Con $F$ alto y p-valor pequeno, el ajuste lineal resulto significativo.

???- details "Solucion pregunta 15 - Signo de r y R2"

    **Respuesta correcta: Falso.**

    $r$ puede ser negativo o positivo; $R^2$ es siempre no negativo.

???- details "Solucion pregunta 16 - Signo de pendiente"

    **Respuesta correcta: Verdadero.**

    Pendiente negativa implica relacion inversa promedio entre X e Y.

???- details "Solucion pregunta 17 - Intercepto"

    **Respuesta correcta: Verdadero.**

    El valor en $X=0$ puede ser puramente teorico segun el contexto del problema.

???- details "Solucion pregunta 18 - Problema de ventas"

    **Respuesta correcta: Verdadero.**

    En el enunciado de UD3 se pide explicitamente estimacion para el mes 13.

???- details "Solucion pregunta 19 - Alcance del ejercicio"

    **Respuesta correcta: Falso.**

    El ejercicio incluye recta, R2, ANOVA, tabla MRLS e intervalos.

???- details "Solucion pregunta 20 - IC media vs IP individual"

    **Respuesta correcta: Verdadero.**

    El intervalo para una observacion individual incorpora mas variabilidad que el de la media en ese punto.

???- details "Solucion pregunta 21 - R2 y supuestos"

    **Respuesta correcta: Falso.**

    Un ajuste explicativo alto no sustituye el analisis de residuos ni valida automaticamente supuestos.

???- details "Solucion pregunta 22 - Definicion de residuo"

    **Respuesta correcta: Verdadero.**

    Es la diferencia observado menos predicho.

???- details "Solucion pregunta 23 - Criterio de minimos cuadrados"

    **Respuesta correcta: Verdadero.**

    El algoritmo elige los parametros que minimizan la suma de cuadrados de errores.

???- details "Solucion pregunta 24 - No rechazo de H0"

    **Respuesta correcta: Falso.**

    No rechazar $H_0$ no demuestra ausencia absoluta de relacion; puede haber limitaciones de muestra o modelo.

???- details "Solucion pregunta 25 - ANOVA clasico y regresion"

    **Respuesta correcta: Verdadero.**

    La logica de comparar variabilidad explicada frente a residual mediante F se mantiene en ambos marcos.
