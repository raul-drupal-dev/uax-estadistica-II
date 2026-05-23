---
title: "Ejercicios guia UD3"
slug: "ud3-ejercicios-guia"
date: "2026-03-22"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud3", "ejercicios", "regresion", "anova", "mrls"]
difficulty: "intermedio"
type: "ejercicio"
prerequisitos: ["ud3-de-anova-a-regresion-lineal", "ud3-recta-minimos-cuadrados-residuos", "ud3-distincion-algoritmo-modelo-mrls", "ud3-sumas-cuadrados-r2-anova-regresion"]
---

# 🧪 Ejercicios guia - UD3

Objetivo: practicar los tipos de ejercicios exactos de la unidad (conjuntos 1bis/2bis y problema de ventas), con resolucion clara para estudio.

## Lista de ejercicios

1. Recta y comparacion 1bis vs 2bis.
2. Residuos y calidad del ajuste.
3. Sumas de cuadrados y R2.
4. Tabla ANOVA de regresion.
5. Ejercicio de ventas por mes (esquema completo MRLS).
6. Interpretacion inferencial y supuestos.

???+ example "Ejercicio 1 - Recta en 1bis y 2bis"

    Usando los resultados de clase:

    - 1bis: $\hat{y}=6.1484-0.3851x$
    - 2bis: $\hat{y}=12.5-2.05x$

    1) Compara pendientes.
    2) Explica que implica para la relacion entre X e Y.

    <details>
    <summary>Ver solucion</summary>

    En ambos casos la pendiente es negativa, por tanto al aumentar $X$ tiende a bajar $Y$.

    En 2bis la pendiente tiene mayor magnitud absoluta ($2.05 > 0.3851$), asi que la caida esperada de $Y$ por unidad de $X$ es mucho mas intensa.

    </details>

???+ example "Ejercicio 2 - Residuos"

    Se tienen las sumas de cuadrados residuales:

    - 1bis: $\sum \hat{e}_i^2 = 45.605$
    - 2bis: $\sum \hat{e}_i^2 = 5.785$

    1) Que conjunto ajusta mejor linealmente.
    2) Justifica en una frase.

    <details>
    <summary>Ver solucion</summary>

    Ajusta mejor 2bis, porque su variabilidad no explicada es mucho menor.

    Menor suma de cuadrados residual implica que los datos quedan mas cerca de la recta ajustada.

    </details>

???+ example "Ejercicio 3 - Sumas de cuadrados y R2"

    Dado para 1bis:

    - $SCT=47.8$
    - $SCE=45.605$

    1) Calcula $SCR$.
    2) Calcula $R^2$.

    <details>
    <summary>Ver solucion</summary>

    Por descomposicion:

    $$
    SCR = SCT - SCE = 47.8 - 45.605 = 2.195
    $$

    Luego:

    $$
    R^2 = \frac{SCR}{SCT}=\frac{2.195}{47.8}=0.0459\approx 4.59\%
    $$

    El modelo explica una proporcion pequena de variabilidad.

    </details>

???+ example "Ejercicio 4 - Tabla ANOVA de regresion"

    Para 2bis, se tiene:

    - $SCR=42.015$ con 1 gl
    - $SCE=5.785$ con 3 gl

    1) Calcula $CMR$ y $CME$.
    2) Calcula $F$.
    3) Concluye sobre $H_0: \beta_1=0$ sabiendo que el p-valor es muy pequeno.

    <details>
    <summary>Ver solucion</summary>

    $$
    CMR=\frac{42.015}{1}=42.015
    $$

    $$
    CME=\frac{5.785}{3}=1.928\text{ (aprox)}
    $$

    $$
    F=\frac{CMR}{CME}=\frac{42.015}{1.928}=21.817\text{ (aprox)}
    $$

    Como el p-valor es muy pequeno, se rechaza $H_0$ y concluimos que existe relacion lineal significativa.

    </details>

???+ example "Ejercicio 5 - Problema de ventas (UD3 11 marzo)"

    Datos (x=mes, y=ventas en miles de euros):

    $(1,18),(2,25),(3,27),(4,40),(5,45),(6,48),(7,52),(8,60),(9,63),(10,75),(11,78),(12,90)$.

    Tareas de estudio:

    1) Escribir la recta $y=a+bx$.
    2) Interpretar economicamente la pendiente.
    3) Estimar venta para mes 13.
    4) Plantear tabla ANOVA y tabla MRLS (estructura, no solo numerico).

    <details>
    <summary>Ver orientacion de solucion</summary>

    Este ejercicio en clase se usa como caso completo de flujo MRLS:

    - Ajuste de recta por minimos cuadrados.
    - Interpretacion de parametros.
    - Calidad de ajuste con R2.
    - Contraste global con ANOVA de regresion.
    - Intervalo de confianza para media en $x_0=13$.
    - Intervalo de prediccion para nueva observacion en $x_0=13$.

    Para estudiar examen, lo mas importante es que sepas justificar cada bloque del proceso y no solo calcular mecanicamente.

    </details>

???+ example "Ejercicio 6 - Algoritmo vs modelo"

    Marca en cada afirmacion si habla de algoritmo descriptivo o de modelo inferencial:

    1) "No requiere supuestos para obtener $\hat{\beta}_0,\hat{\beta}_1$."
    2) "Permite contrastar hipotesis sobre $\beta_1$."
    3) "Necesita supuestos sobre errores para inferencia valida."

    <details>
    <summary>Ver solucion</summary>

    1) Algoritmo descriptivo (minimos cuadrados).

    2) Modelo inferencial (MRLS).

    3) Modelo inferencial (MRLS).

    </details>

## ✅ Errores tipicos que debes evitar

- Confundir correlacion con causalidad.
- Interpretar p-valor alto como prueba de que no hay relacion.
- Olvidar que el contraste ANOVA en regresion prueba $H_0: \beta_1=0$.
- Usar R2 sin mirar residuos y supuestos cuando haces inferencia.
