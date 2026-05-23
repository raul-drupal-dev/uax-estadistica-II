---
title: "Recta de minimos cuadrados y residuos"
slug: "ud3-recta-minimos-cuadrados-residuos"
date: "2026-03-22"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud3", "minimos-cuadrados", "residuos", "r2"]
difficulty: "intermedio"
type: "definicion"
prerequisitos: ["ud3-de-anova-a-regresion-lineal"]
---

# 📐 Recta de minimos cuadrados y residuos

Objetivo: calcular e interpretar la recta ajustada, y entender como los residuos permiten evaluar la calidad del ajuste.

## 1. Estimacion de la recta por minimos cuadrados

La recta ajustada es:

$$
\hat{y} = \hat{\beta}_0 + \hat{\beta}_1 x
$$

Con:

$$
\hat{\beta}_1 = \frac{s_{xy}}{s_x^2}
$$

$$
\hat{\beta}_0 = \bar{y} - \hat{\beta}_1 \bar{x}
$$

## 2. Resultados trabajados en clase

Para los dos conjuntos de UD3:

- Conjunto 1bis: $\hat{y} = 6.1484 - 0.3851x$.
- Conjunto 2bis: $\hat{y} = 12.5 - 2.05x$.

Tambien se comparan correlacion y determinacion:

- Conjunto 1bis: $r \approx -0.2142$, $R^2 \approx 0.0459$.
- Conjunto 2bis: $r \approx -0.9375$, $R^2 \approx 0.8789$.

!!! warning "❗ Cuidado"

    Un cambio de un solo punto puede modificar mucho la pendiente y el R2. Esto aparece de forma explicita en los PDFs de la unidad.

## 3. Residuos: definicion y propiedad clave

El residuo en la observacion i es:

$$
\hat{e}_i = y_i - \hat{y}_i
$$

Propiedad importante en minimos cuadrados:

$$
\sum_{i=1}^n \hat{e}_i = 0
$$

## 4. Comparacion de calidad de ajuste con residuos

En los materiales:

- Para 1bis: suma de cuadrados residual alta ($\sum \hat{e}_i^2 = 45.605$).
- Para 2bis: suma de cuadrados residual baja ($\sum \hat{e}_i^2 = 5.785$).

Interpretacion: 2bis ajusta mucho mejor a una relacion lineal.

## 5. Interpretacion de la pendiente

La pendiente indica el cambio promedio esperado en $Y$ por cada unidad que aumenta $X$.

Ejemplo de lectura:

- Pendiente negativa: cuando aumenta $X$, tiende a disminuir $Y$.
- Magnitud mayor en valor absoluto: cambio mas fuerte por unidad de $X$.

## ✅ Mini-check para estudiar

- Se calcular $\hat{\beta}_1$ y $\hat{\beta}_0$ con medias, varianza y covarianza.
- Interpreto correctamente el signo de la pendiente.
- Entiendo que un residuo grande en valor absoluto indica mal ajuste local.
