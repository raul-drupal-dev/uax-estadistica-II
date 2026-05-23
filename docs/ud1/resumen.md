---
title: "Resumen consolidado UD1"
slug: "ud1-resumen-consolidado"
date: "2026-03-11"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud1", "resumen", "anova"]
difficulty: "intro"
type: "definicion"
prerequisitos: []
---

# 🧾 Resumen Consolidado - UD1

Objetivo: repasar en una sola lectura los conceptos centrales de la unidad con los datos y resultados vistos en los materiales.

!!! important "📌 Fuente del contenido"
Este resumen se ha consolidado a partir de `docs/ud1/resumen.md` original y de los PDFs de `docs/ud1/pdf`.

## 1. 📘 ANOVA de un factor

### Definicion

ANOVA de un factor evalua si existen diferencias significativas entre medias de tres o mas grupos independientes.

Hipotesis:

$$
H_0:\ \mu_1=\mu_2=\cdots=\mu_k
$$

$$
H_1:\ \text{al menos una media difiere}
$$

### Modelo

$$
y_{ij}=\mu+\alpha_i+\epsilon_{ij}
$$

Con restriccion de identificabilidad usada en clase:

$$
\sum_{i=1}^{k} n_i\alpha_i=0
$$

### Descomposicion de variabilidad

$$
SST=SS_{Entre}+SS_{Dentro}
$$

Estadistico principal:

$$
F=\frac{MS_{Entre}}{MS_{Dentro}}
$$

Supuestos: independencia, normalidad de errores y homocedasticidad.

## 2. 🔍 Contrastes post-hoc

Tras ANOVA significativo, permiten identificar que grupos difieren.

Problema de comparaciones multiples:

$$
P(\text{al menos un error tipo I})=1-(1-\alpha)^m
$$

Metodos revisados:

- Tukey HSD: comparacion de todos los pares, equilibrio entre potencia y control del error.
- Bonferroni: ajuste conservador, util con pocas comparaciones planificadas.
- Scheffe: muy conservador, valido para contrastes generales.

## 3. 📗 ANOVA de dos factores (U1C)

Modelo:

$$
Y_{ijk}=\mu+\alpha_i+\beta_j+(\alpha\beta)_{ij}+\epsilon_{ijk}
$$

Descomposicion:

$$
SCT=SCA+SCB+SC_{AB}+SCE
$$

Interaccion:

- Sin interaccion: lineas paralelas.
- Con interaccion: lineas no paralelas o cruce de lineas.

Grados de libertad:

$$
(a-1)+(b-1)+(a-1)(b-1)+ab(n-1)=abn-1
$$

## 4. 🧪 Residuos y diagnostico (U1D)

Definicion de residuo:

$$
\hat{\epsilon}_{ijk}=Y_{ijk}-\bar{Y}_{ij.}
$$

Propiedad en cada celda:

$$
\sum_k \hat{\epsilon}_{ijk}=0
$$

Diagnosticos usados:

- Residuos vs ajustados: revisar homocedasticidad.
- Q-Q plot: revisar normalidad.

En el ejemplo de U1D se reporta lectura compatible con supuestos aceptables (Shapiro-Wilk con $p>0.05$ y Levene con $p>0.05$).

## 5. ✅ Casos practicos clave

1. Metodos de ensenanza (ANOVA 1 factor):
   Resultado reportado: $SST=274$, $SS_{Entre}=190$, $SS_{Dentro}=84$, $F=7.92$, $p=0.016$.

2. Algoritmos A/B/C (post-hoc):
   Resultado reportado: diferencia significativa en el par B-C.

3. Optimizador x learning rate (ANOVA 2 factores):
   Resultado reportado: sin efectos significativos en el ejemplo mostrado.

4. Tiempo de inferencia (hardware x batch):
   Resultado reportado: interaccion fuerte; el efecto del batch es mucho mayor en GPU.

## 🔗 Navegacion de la unidad

- [Plan de ruta UD1](00-plan-ruta-ud1.md)
- [Indice rapido UD1](index.md)
- [ANOVA 1 factor - fundamentos](01-anova-1-factor-fundamentos.md)
- [Contrastes post-hoc](02-contrastes-post-hoc.md)
- [ANOVA 2 factores - fundamentos](03-anova-2-factores-fundamentos.md)
- [ANOVA 2 factores - residuos y diagnostico](04-anova-2-factores-residuos.md)
- [Ejercicios guia UD1](05-ejercicios-guia-ud1.md)
