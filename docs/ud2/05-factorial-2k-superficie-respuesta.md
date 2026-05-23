---
title: "Diseno factorial 2^k y superficie de respuesta"
slug: "ud2-factorial-2k-superficie-respuesta"
date: "2026-03-15"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud2", "factorial", "2k", "superficie-respuesta"]
difficulty: "intermedio"
type: "definicion"
prerequisitos: ["ud2-dca", "ud2-dba"]
---

# ⚙️ Disenos factoriales 2^k y superficie de respuesta

Objetivo: entender como pasar de estudiar un factor a estudiar combinaciones e interacciones de varios factores.

## 1. Diseno factorial 2^k

Si tenemos $k$ factores y cada uno tiene 2 niveles, el diseno completo incluye:

$$
2^k\ \text{combinaciones}
$$

Ejemplo con 3 factores ($A$, $B$, $C$):

$$
2^3=8\ \text{corridas}
$$

### Que aporta frente a DCA/DBA

- Estima efectos principales.
- Estima interacciones entre factores.
- Es util para screening inicial de hiperparametros.

!!! note "🧠 Conexion con ANOVA"
    
    El analisis de un diseno factorial tambien se basa en descomposicion de variabilidad y contraste de efectos.

## 2. Ejemplo de IA (idea de clase)

Factores binarios posibles:

- Optimizador: Adam/SGD
- Learning rate: bajo/alto
- Batch size: pequeno/grande

Con este diseno podemos detectar no solo que factor influye mas, sino que combinacion puede potenciar o empeorar el rendimiento.

## 3. Superficie de respuesta

Cuando un factor es continuo (por ejemplo, learning rate), modelamos la respuesta con funciones polinomicas para estudiar curvatura y region optima.

Forma general de segundo orden:

$$
Y=\beta_0+\sum_i \beta_i x_i + \sum_i \beta_{ii} x_i^2 + \sum_{i<j} \beta_{ij}x_ix_j+\epsilon
$$

## 4. Lectura practica

- Curvas de nivel juntas: alta sensibilidad del rendimiento.
- Curvas suaves: zona estable.
- Punto optimo local: equilibrio entre factores.

## ✅ Para que te debe servir

Saber justificar por que en optimizacion de modelos no basta con variar un hiperparametro de uno en uno.
