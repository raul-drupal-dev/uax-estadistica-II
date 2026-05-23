---
title: "Distincion algoritmo vs modelo MRLS"
slug: "ud3-distincion-algoritmo-modelo-mrls"
date: "2026-03-22"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud3", "mrls", "inferencia", "supuestos"]
difficulty: "intermedio"
type: "definicion"
prerequisitos: ["ud3-recta-minimos-cuadrados-residuos"]
---

# 🧠 Distincion clave: algoritmo vs modelo

Objetivo: distinguir con precision cuando estamos haciendo ajuste descriptivo y cuando estamos haciendo inferencia estadistica.

## 1. Algoritmo de regresion lineal (minimos cuadrados)

Es un procedimiento descriptivo sobre la muestra observada:

- Ajusta una recta minimizando la suma de cuadrados de residuos.
- Produce $\hat{\beta}_0$, $\hat{\beta}_1$ y predicciones $\hat{y}_i$.
- No necesita suponer una estructura probabilistica completa para calcular la recta.

## 2. Modelo de regresion lineal simple (MRLS)

Es el marco inferencial poblacional:

$$
Y_i = \beta_0 + \beta_1 X_i + \varepsilon_i, \quad i = 1,\dots,n
$$

Donde:

- $\beta_0, \beta_1$ son parametros poblacionales.
- $\varepsilon_i$ representa error aleatorio no observado.

Con MRLS podemos construir intervalos y contrastes sobre $\beta_0$ y $\beta_1$.

!!! important "📌 Mensaje de profesor"

    En la unidad se recalca que esta diferencia (algoritmo vs modelo) es punto directo de examen.

## 3. Supuestos del MRLS

Para la parte inferencial del modelo:

1. Media del error cero:

$$
E[\varepsilon_i] = 0
$$

2. Varianza constante (homocedasticidad):

$$
Var(\varepsilon_i) = \sigma^2
$$

3. Normalidad de errores:

$$
\varepsilon_i \sim N(0,\sigma^2)
$$

4. Independencia entre errores.

## 4. Que permite el MRLS y que no

Permite:

- Contrastar si existe relacion lineal significativa.
- Dar intervalos de confianza para parametros y medias.
- Hacer prediccion con su incertidumbre.

No permite:

- Ignorar supuestos cuando queremos inferir.
- Concluir causalidad por defecto.

## ✅ Mini-check para estudiar

- Distingo calculo de la recta (descriptivo) de inferencia sobre poblacion.
- Recuerdo los cuatro supuestos del MRLS.
- Se explicar por que sin supuestos la parte inferencial pierde validez.
