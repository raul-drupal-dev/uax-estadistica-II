---
title: "Ejercicios guia UD1"
slug: "ud1-ejercicios-guia"
date: "2026-03-11"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud1", "ejercicios", "anova"]
difficulty: "intermedio"
type: "ejercicio"
prerequisitos: ["ud1-anova-1-factor-fundamentos", "ud1-contrastes-post-hoc", "ud1-anova-2-factores-fundamentos"]
---

# 🧩 Ejercicios Guia de la UD1

Objetivo: repasar los ejercicios vistos y la lectura correcta de resultados.

## ✅ Lista de ejercicios

1. Metodos de ensenanza (ANOVA 1 factor).
2. Algoritmos A/B/C y post-hoc.
3. Optimizador y learning rate (ANOVA 2 factores).
4. Tiempo de inferencia por hardware y batch (interaccion).

???+ example "Ejercicio 1 - Metodos de ensenanza"

    **Enunciado breve:** comparar 3 metodos con ANOVA de un factor.

    ### Paso 1

    Hipotesis:

    $$
    H_0:\ \mu_1=\mu_2=\mu_3
    $$

    $$
    H_1:\ \text{al menos una media difiere}
    $$

    ### Paso 2

    Usar resultados reportados:

    $$
    SST=274,\ SS_{Entre}=190,\ SS_{Dentro}=84
    $$

    $$
    F=7.92,\ p=0.016
    $$

    **Resultado:** se rechaza $H_0$ al 5%.

???+ example "Ejercicio 2 - Post-hoc en algoritmos A/B/C"

    **Enunciado breve:** tras ANOVA significativo, identificar pares distintos.

    ### Paso 1

    Aplicar Tukey, Bonferroni y Scheffe.

    ### Paso 2

    Leer coincidencias entre metodos.

    **Resultado reportado:** diferencia significativa en el par **B-C**.

???+ example "Ejercicio 3 - ANOVA 2 factores (optimizador y learning rate)"

    **Enunciado breve:** evaluar efectos principales e interaccion.

    ### Paso 1

    Modelo:

    $$
    Y_{ijk}=\mu+\alpha_i+\beta_j+(\alpha\beta)_{ij}+\epsilon_{ijk}
    $$

    ### Paso 2

    Revisar significacion de A, B y $A\times B$.

    **Resultado reportado:** no significativos en el ejemplo mostrado.

???+ example "Ejercicio 4 - Tiempo de inferencia (hardware x batch)"

    **Enunciado breve:** interpretar una interaccion fuerte.

    ### Paso 1

    Analizar perfil de lineas por niveles.

    ### Paso 2

    Confirmar si el efecto del batch cambia segun hardware.

    **Resultado reportado:** interaccion fuerte; el batch 32 reduce mucho mas en GPU que en CPU.

## ❗ Errores comunes

- Confundir "ANOVA significativo" con "todos los pares son diferentes".
- Ignorar la interaccion en 2 factores.
- No revisar residuos antes de cerrar conclusiones.

## 🔗 Relacionado

- [Indice rapido UD1](index.md)
- [Resumen consolidado UD1](resumen.md)
