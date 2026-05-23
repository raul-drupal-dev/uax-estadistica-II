---
title: "Resumen consolidado UD2"
slug: "ud2-resumen-consolidado"
date: "2026-03-15"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud2", "resumen", "doe", "dca", "dba"]
difficulty: "intro"
type: "definicion"
prerequisitos: ["ud2-repaso-anova-puente-doe", "ud2-fundamentos-doe"]
---

# 🧾 Resumen Consolidado - UD2

Objetivo: repasar en una sola lectura el paso de ANOVA clasico a diseno de experimentos (DOE), con foco en DCA, DBA y extension factorial.

## 1. 🔁 Repaso ANOVA para UD2

ANOVA de 1 factor:

$$
Y_{ij}=\mu+\tau_i+\epsilon_{ij}
$$

Hipotesis:

$$
H_0:\tau_1=\tau_2=\cdots=\tau_k=0
$$

$$
H_1:\text{al menos un }\tau_i\neq 0
$$

Descomposicion:

$$
SST=SSTr+SSE
$$

ANOVA de 2 factores (sin interaccion):

$$
Y_{ijk}=\mu+\tau_i+\beta_j+\epsilon_{ijk}
$$

Con interaccion:

$$
Y_{ijk}=\mu+\tau_i+\beta_j+(\tau\beta)_{ij}+\epsilon_{ijk}
$$

## 2. 🧱 Fundamentos DOE

Elementos base:

- Factor
- Nivel
- Tratamiento
- Replica
- Bloque
- Respuesta

Principios:

1. Replicacion.
2. Aleatorizacion.
3. Bloqueo.

Interpretacion practica: DOE no solo analiza resultados, sino que planifica el experimento para que la inferencia sea valida y robusta.

## 3. 🎲 DCA (diseno completamente aleatorizado)

Uso recomendado: unidades experimentales homogeneas.

Modelo asociado:

$$
Y_{ij}=\mu+\tau_i+\epsilon_{ij}
$$

Ejemplo de clase (algoritmos):

- Medias: SVM 81.7, RF 86.7, NN 91.0.
- Resultado reportado: $F=14.99$, $p=0.0046$.

Conclusion: existen diferencias significativas entre algoritmos.

## 4. 🧩 DBA (diseno en bloques aleatorizados)

Uso recomendado: existe heterogeneidad conocida (datasets, hardware, semillas).

Modelo:

$$
Y_{ij}=\mu+\tau_i+\beta_j+\epsilon_{ij}
$$

Regla de oro del bloque:

- Si la variabilidad entre bloques es grande, DBA suele superar a DCA en potencia.

Ejemplo de clase (optimizadores por dataset):

- Bloques: MNIST, CIFAR-10, ImageNet.
- El bloque explica mucha variabilidad (SS bloque alta).
- Adam resulta mejor bajo el control de bloqueo.

## 5. ⚙️ Factorial $2^k$ y superficie de respuesta

Diseno factorial completo:

$$
2^k
$$

Permite estimar:

- Efectos principales.
- Interacciones.

Superficie de respuesta: modela curvatura y ayuda a encontrar regiones optimas cuando hay factores continuos.

Forma cuadratica general:

$$
Y=\beta_0+\sum_i \beta_i x_i+\sum_i \beta_{ii}x_i^2+\sum_{i<j}\beta_{ij}x_ix_j+\epsilon
$$

## 6. ✅ Ideas fuerza para examen

- ANOVA es el motor de contraste; DOE es el marco de diseno.
- DCA: simple y util con homogeneidad.
- DBA: clave cuando hay variabilidad externa conocida.
- Bloquear bien mejora precision; bloquear mal puede penalizar.
- En optimizacion real, interacciones importan: por eso aparece el enfoque factorial $2^k$.

## 🔗 Navegacion de la unidad

- [Indice rapido UD2](index.md)
- [Repaso ANOVA y conexion con DOE](01-repaso-anova-puente-doe.md)
- [Fundamentos de DOE](02-fundamentos-doe.md)
- [DCA](03-diseno-completamente-aleatorizado-dca.md)
- [DBA](04-diseno-bloques-aleatorizados-dba.md)
- [Factorial $2^k$ y superficie de respuesta](05-factorial-2k-superficie-respuesta.md)
- [Ejercicios guia UD2](06-ejercicios-guia-ud2.md)
- [Examen UD2 - Verdadero/Falso](examen-ud2-verdadero-falso.md)
