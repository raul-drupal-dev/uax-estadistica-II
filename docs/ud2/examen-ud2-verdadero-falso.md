---
title: Examen UD2 - De ANOVA a DOE (Verdadero/Falso) (medio)
---

Duracion estimada: 75 minutos.

**Instrucciones**

- Responde marcando la opcion correcta: `Verdadero` o `Falso`.
- En cada pregunta se incluye una breve explicacion; al final tienes soluciones desarrolladas con contexto ampliado.

---

<quiz>
En DOE, la aleatorizacion se utiliza para reducir sesgos sistematicos en la asignacion de tratamientos.

- [x] Verdadero
- [ ] Falso

Explicacion: Aleatorizar ayuda a equilibrar factores no controlados y evita patrones de asignacion sesgados.
</quiz>

<quiz>
En DCA, la presencia de heterogeneidad fuerte entre unidades experimentales suele aumentar el termino de error.

- [x] Verdadero
- [ ] Falso

Explicacion: Si no se bloquea esa heterogeneidad, suele acabar absorbida por el error experimental.
</quiz>

<quiz>
En DBA, el bloque es siempre el factor principal de interes cientifico.

- [ ] Verdadero
- [x] Falso

Explicacion: En DBA el bloque es una variable de control; el factor de interes suele ser el tratamiento.
</quiz>

<quiz>
El modelo de DBA puede escribirse como $Y_{ij}=\mu+\tau_i+\beta_j+\epsilon_{ij}$, donde $\beta_j$ es efecto del bloque.

- [x] Verdadero
- [ ] Falso

Explicacion: Ese es el modelo aditivo estandar de bloques aleatorizados sin interaccion explicita.
</quiz>

<quiz>
En ANOVA de 1 factor, rechazar $H_0$ implica que todas las medias son distintas entre si.

- [ ] Verdadero
- [x] Falso

Explicacion: Rechazar $H_0$ solo implica que al menos una media difiere, no necesariamente todas.
</quiz>

<quiz>
Si en un experimento de IA hay varios datasets con dificultades muy diferentes, DBA suele ser mas apropiado que DCA.

- [x] Verdadero
- [ ] Falso

Explicacion: El dataset puede actuar como bloque para separar la variabilidad de dificultad.
</quiz>

<quiz>
Un diseño factorial $2^k$ permite estimar efectos principales y tambien interacciones entre factores.

- [x] Verdadero
- [ ] Falso

Explicacion: Esa es una ventaja central frente al estudio de un solo factor por vez.
</quiz>

<quiz>
En un diseno $2^3$ completo se realizan 6 corridas experimentales.

- [ ] Verdadero
- [x] Falso

Explicacion: En un $2^3$ hay $2^3=8$ combinaciones.
</quiz>

<quiz>
Si el p-valor del efecto tratamiento en ANOVA es menor que $\alpha$, se rechaza la hipotesis nula de igualdad de efectos.

- [x] Verdadero
- [ ] Falso

Explicacion: Regla de decision estandar en contrastes de hipotesis.
</quiz>

<quiz>
En DBA, si los bloques no explican variabilidad relevante, el diseno puede perder eficiencia por grados de libertad.

- [x] Verdadero
- [ ] Falso

Explicacion: Bloquear sin necesidad puede introducir coste estadistico sin beneficio real.
</quiz>

<quiz>
La replicacion en DOE es inutil si ya tenemos aleatorizacion.

- [ ] Verdadero
- [x] Falso

Explicacion: Aleatorizacion y replicacion cumplen funciones distintas; la replicacion es clave para estimar error.
</quiz>

<quiz>
En el paso de ANOVA a DOE, se mantiene la inferencia estadistica, pero cambia la calidad del diseno de recogida de datos.

- [x] Verdadero
- [ ] Falso

Explicacion: UD2 enfatiza que una buena inferencia depende tambien de como se diseña el experimento.
</quiz>

<quiz>
En ANOVA de 2 factores con interaccion significativa, interpretar solo efectos principales puede ser enganoso.

- [x] Verdadero
- [ ] Falso

Explicacion: La interaccion indica que el efecto de un factor depende del nivel del otro.
</quiz>

<quiz>
En DCA, la asignacion de tratamientos debe hacerse por bloques homogeneos.

- [ ] Verdadero
- [x] Falso

Explicacion: Eso corresponde a DBA; en DCA no hay estructura de bloques.
</quiz>

<quiz>
Si dos factores son continuos, nunca puede usarse enfoque de superficie de respuesta.

- [ ] Verdadero
- [x] Falso

Explicacion: Precisamente la superficie de respuesta es muy util con factores continuos.
</quiz>

<quiz>
Una fuente tipica de bloqueo en IA puede ser el hardware de ejecucion.

- [x] Verdadero
- [ ] Falso

Explicacion: Hardware distinto puede introducir variabilidad externa importante.
</quiz>

<quiz>
En un contraste ANOVA, un p-valor alto prueba que la hipotesis nula es verdadera.

- [ ] Verdadero
- [x] Falso

Explicacion: Un p-valor alto solo indica falta de evidencia para rechazar $H_0$.
</quiz>

<quiz>
En DBA, la aleatorizacion suele realizarse dentro de cada bloque.

- [x] Verdadero
- [ ] Falso

Explicacion: Esa es la mecanica basica del diseño en bloques aleatorizados.
</quiz>

<quiz>
En el ejemplo de clase con optimizadores y datasets, el bloqueo por dataset ayudo a aislar variabilidad externa.

- [x] Verdadero
- [ ] Falso

Explicacion: El bloque dataset explicaba una parte grande de la variabilidad total.
</quiz>

<quiz>
Si una variable puede afectar a la respuesta pero no es de interes principal, nunca debe incluirse como bloque.

- [ ] Verdadero
- [x] Falso

Explicacion: Justamente ese es un caso tipico para usar bloqueo.
</quiz>

<quiz>
El objetivo de un screening factorial inicial suele ser identificar rapidamente factores influyentes.

- [x] Verdadero
- [ ] Falso

Explicacion: En fases tempranas se prioriza detectar que factores merecen estudio fino.
</quiz>

<quiz>
En $Y_{ij}=\mu+\tau_i+\epsilon_{ij}$, el termino $\epsilon_{ij}$ representa variabilidad no explicada por tratamientos.

- [x] Verdadero
- [ ] Falso

Explicacion: Es el componente aleatorio del modelo.
</quiz>

<quiz>
Si el entorno es muy homogeneo y no hay confusores claros, DBA es siempre mejor que DCA.

- [ ] Verdadero
- [x] Falso

Explicacion: Sin heterogeneidad relevante, DCA suele ser suficiente y mas simple.
</quiz>

<quiz>
En DOE, definir la variable respuesta despues de ver los resultados mejora la objetividad.

- [ ] Verdadero
- [x] Falso

Explicacion: Debe definirse antes para evitar sesgo de confirmacion.
</quiz>

<quiz>
En ANOVA de 1 factor, el estadistico $F$ compara variacion entre tratamientos frente a variacion residual.

- [x] Verdadero
- [ ] Falso

Explicacion: Esa razon de medias cuadraticas es la base del test.
</quiz>

<quiz>
Un bloqueo bien elegido puede aumentar la potencia del contraste sobre tratamientos.

- [x] Verdadero
- [ ] Falso

Explicacion: Al reducir error residual, mejora capacidad de detectar efectos reales.
</quiz>

<quiz>
En un diseno factorial, ignorar interacciones siempre es correcto si el efecto principal de A es grande.

- [ ] Verdadero
- [x] Falso

Explicacion: Una interaccion relevante puede cambiar la interpretacion de efectos principales.
</quiz>

<quiz>
En el contexto de UD2, DCA y DBA son compatibles con el uso posterior de ANOVA para contrastar hipotesis.

- [x] Verdadero
- [ ] Falso

Explicacion: El diseno define estructura de datos y ANOVA realiza el contraste.
</quiz>

<quiz>
La superficie de respuesta busca describir regiones de rendimiento, no solo un unico punto observado.

- [x] Verdadero
- [ ] Falso

Explicacion: Se modela una relacion funcional para explorar comportamiento local y global.
</quiz>

<quiz>
Si hay interaccion fuerte entre optimizador y learning rate, la mejor decision practica puede depender de la combinacion y no de un factor aislado.

- [x] Verdadero
- [ ] Falso

Explicacion: Es la lectura tipica de una interaccion significativa en experimentos multivariable.
</quiz>

<quiz>
En DOE, aumentar replicas puede ayudar a separar mejor senal y ruido en la estimacion de efectos.

- [x] Verdadero
- [ ] Falso

Explicacion: Mas replicas mejoran precision y estabilidad de la inferencia.
</quiz>

---

<!-- mkdocs-quiz intro -->

<!-- mkdocs-quiz results -->

---

## Soluciones desarrolladas

???- details "Solucion pregunta 1 - Aleatorizacion"

    **Respuesta correcta: Verdadero.**

    La aleatorizacion distribuye de forma no sistematica factores no controlados entre tratamientos y evita sesgos de asignacion. No elimina todo el ruido, pero mejora validez interna.

???- details "Solucion pregunta 2 - Heterogeneidad en DCA"

    **Respuesta correcta: Verdadero.**

    En DCA, si existe variabilidad externa fuerte y no se modela, suele terminar en el termino residual, aumentando $MSE$ y reduciendo potencia.

???- details "Solucion pregunta 3 - Rol del bloque"

    **Respuesta correcta: Falso.**

    En DBA, el bloque es variable de control. El interes principal recae en tratamientos. Confundir esto lleva a interpretar mal objetivos del experimento.

???- details "Solucion pregunta 4 - Modelo DBA"

    **Respuesta correcta: Verdadero.**

    El modelo aditivo clasico incorpora media general, efecto de tratamiento y efecto de bloque. Es el puente entre DOE y ANOVA de dos vias sin interaccion.

???- details "Solucion pregunta 5 - Rechazo de H0"

    **Respuesta correcta: Falso.**

    Rechazar igualdad global no implica que todas difieran entre si. Solo garantiza al menos una diferencia.

???- details "Solucion pregunta 6 - Datasets como bloque"

    **Respuesta correcta: Verdadero.**

    Si datasets difieren en dificultad, bloquear por dataset evita atribuir al tratamiento una variabilidad que realmente viene del contexto.

???- details "Solucion pregunta 7 - Alcance de $2^k$"

    **Respuesta correcta: Verdadero.**

    El principal valor de un factorial completo es estimar simultaneamente efectos principales e interacciones.

???- details "Solucion pregunta 8 - Corridas en $2^3$"

    **Respuesta correcta: Falso.**

    Para $k=3$, el numero de corridas del factorial completo es $2^3=8$.

???- details "Solucion pregunta 9 - Regla p-valor"

    **Respuesta correcta: Verdadero.**

    Si $p<\alpha$, se rechaza $H_0$. Esta regla no mide tamano de efecto, solo evidencia estadistica.

???- details "Solucion pregunta 10 - Bloques irrelevantes"

    **Respuesta correcta: Verdadero.**

    Bloquear consume grados de libertad. Si el bloque no explica variabilidad, puede no compensar.

???- details "Solucion pregunta 11 - Replicacion"

    **Respuesta correcta: Falso.**

    Replicar permite estimar error experimental. Sin replicacion, la estimacion de variabilidad es debil o imposible en muchos disenos.

???- details "Solucion pregunta 12 - De ANOVA a DOE"

    **Respuesta correcta: Verdadero.**

    El contraste estadistico puede ser similar, pero DOE mejora calidad de inferencia al estructurar mejor tratamientos, bloques y aleatorizacion.

???- details "Solucion pregunta 13 - Interaccion significativa"

    **Respuesta correcta: Verdadero.**

    Con interaccion relevante, interpretar solo efectos medios puede ocultar cambios de comportamiento entre niveles.

???- details "Solucion pregunta 14 - DCA y bloques"

    **Respuesta correcta: Falso.**

    DCA no usa bloques; DBA si. Esta es una trampa clasica de examen.

???- details "Solucion pregunta 15 - Superficie de respuesta"

    **Respuesta correcta: Falso.**

    La metodologia de superficie de respuesta se usa precisamente cuando hay factores continuos y posible curvatura.

???- details "Solucion pregunta 16 - Hardware como bloque"

    **Respuesta correcta: Verdadero.**

    CPU/GPU/TPU pueden inducir variabilidad importante en tiempo o rendimiento, por lo que son candidatos naturales a bloqueo.

???- details "Solucion pregunta 17 - p-valor alto"

    **Respuesta correcta: Falso.**

    No rechazar $H_0$ no equivale a demostrar $H_0$. Puede haber falta de potencia o efecto pequeno.

???- details "Solucion pregunta 18 - Aleatorizacion en DBA"

    **Respuesta correcta: Verdadero.**

    La asignacion aleatoria se hace dentro de cada bloque para mantener comparabilidad local entre tratamientos.

???- details "Solucion pregunta 19 - Caso optimizadores/dataset"

    **Respuesta correcta: Verdadero.**

    En el ejemplo de clase, gran parte de la variabilidad provenia de dataset. Bloquear permitio comparar mejor optimizadores.

???- details "Solucion pregunta 20 - Bloqueo prohibido"

    **Respuesta correcta: Falso.**

    Si una variable no es objetivo pero influye, bloquearla puede ser una decision metodologicamente excelente.

???- details "Solucion pregunta 21 - Screening"

    **Respuesta correcta: Verdadero.**

    El screening busca detectar factores clave para luego optimizar con mas detalle.

???- details "Solucion pregunta 22 - Termino de error"

    **Respuesta correcta: Verdadero.**

    $\epsilon_{ij}$ capta variabilidad no explicada por estructura del modelo y fluctuacion aleatoria.

???- details "Solucion pregunta 23 - DBA siempre mejor"

    **Respuesta correcta: Falso.**

    No existe diseno universalmente superior; depende de heterogeneidad, coste y objetivo del estudio.

???- details "Solucion pregunta 24 - Definicion post-hoc de respuesta"

    **Respuesta correcta: Falso.**

    Definir metrica tras ver resultados introduce sesgo. En DOE serio, variable respuesta se fija antes.

???- details "Solucion pregunta 25 - Interpretacion de F"

    **Respuesta correcta: Verdadero.**

    El estadistico $F$ es cociente de variacion explicada por tratamientos frente a variacion residual.

???- details "Solucion pregunta 26 - Potencia con bloqueo"

    **Respuesta correcta: Verdadero.**

    Menor error residual implica mayor sensibilidad para detectar diferencias reales entre tratamientos.

???- details "Solucion pregunta 27 - Ignorar interacciones"

    **Respuesta correcta: Falso.**

    Una interaccion puede invertir conclusiones aparentes de efectos principales.

???- details "Solucion pregunta 28 - Compatibilidad diseno y analisis"

    **Respuesta correcta: Verdadero.**

    DCA/DBA organizan datos; ANOVA realiza contraste acorde al diseno.

???- details "Solucion pregunta 29 - Objeto de superficie"

    **Respuesta correcta: Verdadero.**

    Se busca entender region de comportamiento y sensibilidad, no solo un valor puntual observado.

???- details "Solucion pregunta 30 - Interaccion y decision"

    **Respuesta correcta: Verdadero.**

    Si optimizador y learning rate interactuan, la mejor eleccion practica es una combinacion concreta, no una recomendacion aislada por factor.
