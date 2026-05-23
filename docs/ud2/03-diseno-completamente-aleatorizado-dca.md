---
title: "Diseno completamente aleatorizado (DCA)"
slug: "ud2-dca"
date: "2026-03-15"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud2", "doe", "dca", "anova"]
difficulty: "intermedio"
type: "definicion"
prerequisitos: ["ud2-fundamentos-doe"]
---

# 🎲 DCA - Diseno Completamente Aleatorizado

Objetivo: entender cuando usar DCA, como se estructura y como se analiza con ANOVA de 1 factor.

## 1. Definicion

En un DCA las unidades experimentales se asignan aleatoriamente a los tratamientos.

Es el diseno mas sencillo dentro del DOE:

- Un solo factor de interes.
- Sin restricciones adicionales.
- Analisis estadistico mediante ANOVA de 1 factor.

La idea central es que las diferencias entre grupos se atribuyen al tratamiento, mientras que la variabilidad no explicada queda recogida en el error experimental.

!!! tip "🧭 Regla practica"
    
    Usa DCA cuando el entorno experimental sea razonablemente homogeneo.

## 2. Estructura general

| Elemento | Notacion |
| --- | --- |
| Tratamientos | $k$ |
| Replicas por tratamiento | $n$ |
| Total de observaciones | $N = kn$ |

En su forma mas basica, cada tratamiento tiene el mismo numero de replicas. Aun asi, el DCA tambien puede manejar numeros desiguales de observaciones por tratamiento.

## 3. Esquema del diseno

Un DCA puede visualizarse como un proceso de aleatorizacion simple de unidades comparables hacia los distintos tratamientos.

```mermaid
flowchart LR
    A[Unidades experimentales] --> B[Aleatorizacion]
    B --> C[Tratamiento 1]
    B --> D[Tratamiento 2]
    B --> E[Tratamiento k]
    C --> F[Respuesta]
    D --> F
    E --> F
    F --> G[ANOVA de 1 factor]
```

## 4. Modelo estadistico asociado

$$
Y_{ij}=\mu+\tau_i+\epsilon_{ij}
$$

Con ANOVA de 1 factor:

$$
F=\frac{MSTr}{MSE}
$$

Donde:

- $\mu$ es la media global.
- $\tau_i$ es el efecto del tratamiento $i$.
- $\epsilon_{ij}$ es el error aleatorio.

## 5. Ventajas y limitaciones

| Ventajas | Limitaciones |
| --- | --- |
| Diseno mas simple de implementar. | Todo el error experimental se acumula en $SSE$; si hay variabilidad extrana, el error puede ser grande. |
| Analisis estadistico directo con ANOVA de 1 factor. | Puede ser ineficiente si los datasets o entornos difieren mucho entre si. |
| Flexible: puede admitir numero desigual de replicas. | Requiere homogeneidad razonable de las unidades experimentales. |
| Maximiza los grados de libertad del error cuando no se introducen bloques. | Si existe una fuente clara de heterogeneidad, suele ser preferible un DBA. |

## 6. Ejemplo visto en clase (algoritmos de clasificacion)

Se comparan SVM, Random Forest y Red Neuronal en 3 datasets.

### Datos observados

| Replica | SVM | RF | NN |
| ------: | --: | -: | -: |
| 1 | 82 | 88 | 91 |
| 2 | 79 | 85 | 93 |
| 3 | 84 | 87 | 89 |

### Resumen por algoritmo

| Estadistico | SVM | RF | NN |
| --- | ---: | ---: | ---: |
| Media $\bar{y}$ | 81.7 | 86.7 | 91.0 |
| Desviacion tipica $s$ | 2.5 | 1.5 | 2.0 |

Este ejemplo encaja en un DCA porque el unico factor de interes es el algoritmo y las replicas se analizan sin introducir bloques.

### Tabla ANOVA

| Fuente | SS | gl | MS | F |
| --- | ---: | ---: | ---: | ---: |
| Algoritmo | 129.9 | 2 | 64.95 | 14.99 |
| Error | 26.0 | 6 | 4.33 | - |
| Total | 155.9 | 8 | - | - |

Resultado del contraste:

$$
p = 0.005 < 0.05
$$

Conclusion: existen diferencias significativas entre algoritmos y, en este caso, la red neuronal presenta el mejor rendimiento medio.

## 7. Cuando usarlo en IA

- Comparacion rapida de modelos en entorno controlado.
- Fase de exploracion inicial.
- Casos donde no hay fuente clara de bloqueo.

Si aparece una fuente conocida de variabilidad, como dataset, hardware o lote, conviene plantear un DBA en lugar de mantener todo ese efecto dentro del error residual.

## 8. Resumen

Aquí tienes el resumen visual. Imagina que comparas $k$ algoritmos con $n$ repeticiones (DCA).

1. Tabla ANOVA para DCA (Un solo factor)
Se usa cuando todo el entorno es igual y solo cambias el algoritmo.

| Fuente de Variación | Suma de Cuadrados (SS) | Grados de Libertad (df) | Cuadrado Medio (MS) | F de prueba |
|---|---|---|---|---|
| Algoritmos | $SS_{Trat}$ | $k - 1$ | $MS_{Trat} = \frac{SS_{Trat}}{df}$ | $F = \frac{MS_{Trat}}{MS_{Error}}$ |
| Error | $SS_{Error}$ | $N - k$ | $MS_{Error} = \frac{SS_{Error}}{df}$ | |
| Total | $SS_{Total}$ | $N - 1$ | | |




