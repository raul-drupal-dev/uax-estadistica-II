---
title: "Fundamentos de diseno de experimentos (DOE)"
slug: "ud2-fundamentos-doe"
date: "2026-03-15"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud2", "doe", "fundamentos"]
difficulty: "intro"
type: "definicion"
prerequisitos: ["ud2-repaso-anova-puente-doe"]
---

# 🧱 Fundamentos de DOE

Objetivo: dominar el lenguaje base del diseno de experimentos para construir estudios validos en IA y computacion.

## 1. Definiciones esenciales

- **Factor**: variable cuyo efecto queremos estudiar.
- **Nivel**: valor concreto del factor.
- **Tratamiento**: combinacion de niveles aplicada en una unidad experimental.
- **Replica**: repeticion independiente para estimar el error.
- **Bloque**: agrupacion homogenea para controlar variabilidad externa.
- **Respuesta**: variable final que medimos.

## 2. Principios fundamentales

### Replicacion

Permite estimar variabilidad aleatoria y ganar precision.

### Aleatorizacion

Reduce sesgos sistematicos de asignacion.

### Bloqueo

Controla fuentes de variabilidad conocidas que no son el objetivo principal.

!!! warning "❗ Error comun"

    Bloquear por costumbre puede empeorar el analisis si los bloques realmente no difieren. Siempre hay que justificar la variable de bloqueo.

## 3. Flujo practico en IA

1. Definir pregunta experimental.
2. Elegir metrica de respuesta (accuracy, F1, tiempo, etc.).
3. Definir factores y niveles.
4. Estimar presupuesto de replicas.
5. Elegir diseno (DCA, DBA, factorial).
6. Ejecutar y analizar con ANOVA.
7. Documentar decisiones y limites.

## 4. Caso corto de contexto

Queremos comparar optimizadores SGD, Adam y RMSprop.

Si cada ejecucion se hace sobre datasets muy distintos, conviene bloquear por dataset para no confundir efecto de optimizador con dificultad del dataset.

## ✅ Resultado didactico esperado

Al terminar este bloque debes poder justificar por que un mismo ANOVA puede llevar a conclusiones mas o menos fiables segun como se diseno el experimento.
