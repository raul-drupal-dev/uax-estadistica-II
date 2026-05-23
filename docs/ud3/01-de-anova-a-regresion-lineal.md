---
title: "De ANOVA a regresion lineal"
slug: "ud3-de-anova-a-regresion-lineal"
date: "2026-03-22"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud3", "anova", "regresion", "introduccion"]
difficulty: "intro"
type: "definicion"
prerequisitos: ["ud1-anova-1-factor-fundamentos", "ud2-repaso-anova-puente-doe"]
---

# 🔁 De ANOVA a regresion lineal simple

Objetivo: entender el cambio de enfoque entre comparar medias de grupos (ANOVA) y modelar la relacion entre dos variables cuantitativas (regresion lineal).

!!! important "📌 Idea central"

    En ANOVA, la variable explicativa es categorica. En regresion lineal simple, tanto X como Y son cuantitativas.

## 1. Que cambia respecto a ANOVA

En ANOVA clasico, trabajamos con:

- Variable respuesta cuantitativa.
- Variable explicativa categorica (grupos).
- Pregunta: si hay diferencias de medias entre grupos.

En regresion lineal simple, trabajamos con:

- Variable respuesta $Y$ cuantitativa.
- Variable predictora $X$ cuantitativa.
- Pregunta: como cambia $Y$ cuando cambia $X$.

## 2. Conexion conceptual entre ANOVA y regresion

En ambos casos descomponemos variabilidad.

En ANOVA se piensa en variabilidad entre grupos y dentro de grupos.

En regresion se piensa en variabilidad explicada por el modelo y variabilidad residual.

$$
SCT = SCR + SCE
$$

## 3. Ejemplo de clase: conjuntos 1bis y 2bis

Los materiales de UD3 comparan dos conjuntos casi iguales:

- Conjunto 1bis: $(2,8), (4,3), (6,1), (5,1.5), (7,8)$.
- Conjunto 2bis: se cambia $(7,8)$ por $(3,8)$.

Ese cambio de un punto altera mucho la alineacion visual y la calidad del ajuste lineal.

!!! note "🧠 Lectura para examen"

    En UD3 se insiste en que un punto influyente puede modificar pendiente, correlacion y R2 de forma muy fuerte.

## 4. Formulacion basica de la recta ajustada

La recta que ajustamos sobre la muestra tiene forma:

$$
\hat{y} = \hat{\beta}_0 + \hat{\beta}_1 x
$$

Donde:

- $\hat{\beta}_1$ es la pendiente estimada.
- $\hat{\beta}_0$ es la ordenada en el origen estimada.

## ✅ Mini-check para estudiar

- Entiendo por que ANOVA y regresion son parte de la misma familia de ideas.
- Distingo variable categorica vs variable cuantitativa como explicativa.
- Puedo explicar con palabras que significa "variabilidad explicada" y "residual".
