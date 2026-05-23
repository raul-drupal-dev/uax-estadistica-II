---
title: "Sumas de cuadrados, R2 y ANOVA en regresion"
slug: "ud3-sumas-cuadrados-r2-anova-regresion"
date: "2026-03-22"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud3", "anova", "r2", "scr", "sce", "sct"]
difficulty: "intermedio"
type: "definicion"
prerequisitos: ["ud3-distincion-algoritmo-modelo-mrls"]
---

# 📊 Sumas de cuadrados, R2 y tabla ANOVA

Objetivo: dominar la descomposicion de variabilidad en regresion y leer la tabla ANOVA de forma operativa para examen.

## 1. Tres sumas de cuadrados

Suma de cuadrados total:

$$
SCT = \sum_{i=1}^{n}(y_i - \bar{y})^2
$$

Suma de cuadrados explicada por regresion:

$$
SCR = \sum_{i=1}^{n}(\hat{y}_i - \bar{y})^2
$$

Suma de cuadrados residual (error):

$$
SCE = \sum_{i=1}^{n}(y_i - \hat{y}_i)^2 = \sum_{i=1}^{n}\hat{e}_i^2
$$

Relacion estructural:

$$
SCT = SCR + SCE
$$

## 2. Coeficiente de determinacion

$$
R^2 = \frac{SCR}{SCT}
$$

Interpretacion:

- $R^2$ cercano a 1: alta proporcion explicada.
- $R^2$ cercano a 0: ajuste lineal pobre.

## 3. Valores del material (1bis y 2bis)

Conjunto 1bis:

- $SCT = 47.8$
- $SCE = 45.605$
- $SCR = 2.195$
- $R^2 = 0.0459$ (aprox 4.59%)

Conjunto 2bis:

- $SCT = 47.8$
- $SCE = 5.785$
- $SCR = 42.015$
- $R^2 = 0.8789$ (aprox 87.89%)

!!! note "🔍 Lectura"

    La variabilidad total es la misma en ambos conjuntos; lo que cambia radicalmente es como se reparte entre parte explicada y residual.

## 4. Tabla ANOVA de regresion

Contraste principal:

$$
H_0: \beta_1 = 0
$$

$$
H_1: \beta_1 \neq 0
$$

Con:

$$
F = \frac{CMR}{CME}
$$

Y grados de libertad en regresion lineal simple:

- Regresion: 1
- Residual: $n-2$
- Total: $n-1$

## 5. Resultado en los dos conjuntos

Para 1bis:

- $F = 0.220$
- p-valor alto
- No se rechaza $H_0$

Para 2bis:

- $F = 21.817$
- p-valor muy pequeno
- Se rechaza $H_0$

Interpretacion: en 2bis la relacion lineal es estadisticamente significativa; en 1bis no.

## ✅ Mini-check para estudiar

- Se calcular e interpretar SCT, SCR, SCE.
- Se justificar que $R^2 = SCR/SCT$.
- Se leer una tabla ANOVA y concluir sobre $H_0: \beta_1 = 0$.
