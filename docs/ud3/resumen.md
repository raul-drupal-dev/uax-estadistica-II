---
title: "Resumen consolidado UD3"
slug: "ud3-resumen-consolidado"
date: "2026-03-22"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud3", "resumen", "regresion", "mrls", "anova"]
difficulty: "intro"
type: "definicion"
prerequisitos: ["ud2-repaso-anova-puente-doe"]
---

# 🧾 Resumen Consolidado - UD3

Objetivo: repasar en una sola lectura el paso de ANOVA a regresion lineal simple, la diferencia entre algoritmo y modelo, y la lectura de ANOVA en regresion.

!!! important "📌 Fuente del contenido"

    Resumen consolidado a partir de los PDFs de `docs/ud3/pdf` (Parte A, Parte B y ejercicio de ventas del 11 de marzo).

## 1. 🔁 De ANOVA a regresion lineal

En ANOVA clasico:

- Variable respuesta cuantitativa.
- Variable explicativa categorica.

En regresion lineal simple:

- Variable respuesta $Y$ cuantitativa.
- Variable predictora $X$ cuantitativa.

La idea estructural se mantiene: descomponer variabilidad total en parte explicada y no explicada.

$$
SCT = SCR + SCE
$$

## 2. 🧠 Distincion central: algoritmo vs modelo

Algoritmo de minimos cuadrados:

- Ajusta recta descriptiva sobre datos observados.
- Entrega $\hat{\beta}_0$, $\hat{\beta}_1$ y predicciones.
- No es, por si solo, inferencia poblacional.

Modelo de regresion lineal simple (MRLS):

$$
Y_i = \beta_0 + \beta_1 X_i + \varepsilon_i
$$

Permite inferencia (intervalos y contrastes) con supuestos:

1. $E[\varepsilon_i]=0$.
2. $Var(\varepsilon_i)=\sigma^2$.
3. Normalidad de errores.
4. Independencia de errores.

## 3. 📈 Parametros y medidas clave

Recta ajustada:

$$
\hat{y}=\hat{\beta}_0+\hat{\beta}_1x
$$

- $\hat{\beta}_1$: cambio esperado de $Y$ por unidad de $X$.
- $\hat{\beta}_0$: valor esperado de $Y$ cuando $X=0$ (interpretar con contexto).

Correlacion lineal:

$$
r \in [-1,1]
$$

Determinacion:

$$
R^2 = \frac{SCR}{SCT} \in [0,1]
$$

Residuos:

$$
\hat{e}_i = y_i - \hat{y}_i
$$

Propiedad en minimos cuadrados con intercepto:

$$
\sum_{i=1}^{n}\hat{e}_i = 0
$$

## 4. 📊 Tabla ANOVA de regresion

Contraste principal:

$$
H_0: \beta_1 = 0
$$

$$
H_1: \beta_1 \neq 0
$$

Estadistico:

$$
F=\frac{CMR}{CME}
$$

Con gl en regresion simple:

- Regresion: 1
- Residual: $n-2$
- Total: $n-1$

## 5. ✅ Ejemplo central de clase: 1bis vs 2bis

Conjunto 1bis: $(2,8),(4,3),(6,1),(5,1.5),(7,8)$.

- Recta: $\hat{y}=6.1484-0.3851x$.
- $r\approx -0.2142$.
- $R^2\approx 0.0459$ (4.59%).
- ANOVA: $F\approx 0.220$, p-valor alto, no significativo.

Conjunto 2bis: se sustituye $(7,8)$ por $(3,8)$.

- Recta: $\hat{y}=12.5-2.05x$.
- $r\approx -0.9375$.
- $R^2\approx 0.8789$ (87.89%).
- ANOVA: $F\approx 21.817$, p-valor muy pequeno, significativo.

Lectura didactica: un punto influyente cambia de forma drastica la interpretacion del modelo.

## 6. 🧪 Ejercicio aplicado de ventas (11 marzo)

El PDF de ejercicios plantea un caso completo con meses del 1 al 12 y ventas (miles de euros), pidiendo:

1. Diagrama de dispersion.
2. Recta de regresion.
3. Interpretacion economica de pendiente.
4. Calculo e interpretacion de R2.
5. Prediccion para mes 13.
6. Adecuacion del modelo lineal.
7. Tabla ANOVA.
8. Tabla MRLS.
9. Intervalo de confianza para media en mes 13.
10. Intervalo de prediccion para una tienda en mes 13.

## 🔗 Navegacion de la unidad

- [Indice rapido UD3](index.md)
- [De ANOVA a regresion lineal](01-de-anova-a-regresion-lineal.md)
- [Recta de minimos cuadrados y residuos](02-recta-minimos-cuadrados-y-residuos.md)
- [Distincion algoritmo vs modelo MRLS](03-distincion-algoritmo-vs-modelo-mrls.md)
- [Sumas de cuadrados, R2 y ANOVA en regresion](04-sumas-cuadrados-r2-anova-regresion.md)
- [Ejercicios guia UD3](05-ejercicios-guia-ud3.md)
- [Examen UD3 - Verdadero/Falso](examen-ud3-verdadero-falso.md)
