---
title: "Diseno en bloques aleatorizados (DBA)"
slug: "ud2-dba"
date: "2026-03-15"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud2", "doe", "dba", "anova"]
difficulty: "intermedio"
type: "definicion"
prerequisitos: ["ud2-fundamentos-doe"]
---

# 🧩 DBA - Diseno en Bloques Aleatorizados

Objetivo: aprender a usar bloques para reducir variabilidad extrana y aumentar potencia estadistica.

## 1. Definicion

En DBA agrupamos unidades en bloques homogeneos y aleatorizamos tratamientos dentro de cada bloque.

Modelo:

$$
Y_{ij}=\mu+\tau_i+\beta_j+\epsilon_{ij}
$$

Donde $\beta_j$ representa el efecto del bloque.

## 2. Idea central

El bloque es una variable de control, no de interes principal.

!!! important "📌 Regla de oro"

    Si existe una fuente conocida de heterogeneidad (dataset, hardware, semillas), bloquea.

## 3. Ejemplo visto en clase (optimizadores por dataset)

Tratamientos: SGD, Adam, RMSprop.

Bloques: MNIST, CIFAR-10, ImageNet.

Resultados reportados en el material:

- SS optimizador: 61.6
- SS dataset (bloque): 1322.2
- SSE: 8.0

Interpretacion: el bloqueo separa la variabilidad debida al dataset y deja mas limpio el contraste de optimizadores.

## 4. Ventajas y limites

### Ventajas

- Reduce error experimental.
- Mayor potencia si los bloques son realmente distintos.
- Controla confusores conocidos.

### Limites

- Exige identificar bien el bloque.
- Si el bloqueo es irrelevante, se pierden grados de libertad.
- Se asume ausencia de interaccion tratamiento x bloque en el modelo basico.

## 5. DCA vs DBA (decision rapida)

- DCA: entorno homogeneo y diseno simple.
- DBA: entorno heterogeneo con fuente de variabilidad identificable.

## 6. Resumen

Aquí tienes el resumen visual. Imagina que comparas $k$ algoritmos con $n$ repeticiones en $b$ bloques (DBA).

2. Tabla ANOVA para DBA (Bloques)
Se usa cuando agrupas por algo que "molesta" (ej. GPUs o Datasets) para limpiar el error.

| Fuente de Variación | Suma de Cuadrados (SS) | Grados de Libertad (df) | Cuadrado Medio (MS) | F de prueba |
|---|---|---|---|---|
| Algoritmos | $SS_{Trat}$ | $k - 1$ | $MS_{Trat} = \frac{SS_{Trat}}{df}$ | $F = \frac{MS_{Trat}}{MS_{Error}}$ |
| Bloques | $SS_{Bloq}$ | $b - 1$ | $MS_{Bloq} = \frac{SS_{Bloq}}{df}$ | (Opcional) |
| Error | $SS_{Error}$ | $(k-1)(b-1)$ | $MS_{Error} = \frac{SS_{Error}}{df}$ | |
| Total | $SS_{Total}$ | $N - 1$ | | |




