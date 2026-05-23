---
title: "Repaso ANOVA y conexion con DOE"
slug: "ud2-repaso-anova-puente-doe"
date: "2026-03-15"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud2", "repaso", "anova", "doe"]
difficulty: "intro"
type: "definicion"
prerequisitos: ["ud1-anova-1-factor-fundamentos", "ud1-anova-2-factores-fundamentos"]
---

# 🔁 Repaso rapido ANOVA para entrar en DOE

Objetivo: recuperar las formulas e hipotesis de ANOVA que vamos a reutilizar en diseno de experimentos (DOE).

!!! important "📌 Idea clave"

    En UD2 no cambiamos el corazon estadistico de ANOVA: cambiamos como planificamos el experimento para que las conclusiones sean mas robustas.

## 1. ANOVA de 1 factor (recordatorio)

Modelo:

$$
Y_{ij}=\mu+\tau_i+\epsilon_{ij}
$$

Hipotesis:

$$
H_0:\ \tau_1=\tau_2=\cdots=\tau_k=0
$$

$$
H_1:\ \text{al menos un }\tau_i\neq 0
$$

Descomposicion:

$$
SST=SSTr+SSE
$$

Estadistico:

$$
F=\frac{MSTr}{MSE}
$$

## 2. ANOVA de 2 factores (recordatorio)

### Sin interaccion (modelo aditivo)

$$
Y_{ijk}=\mu+\tau_i+\beta_j+\epsilon_{ijk}
$$

### Con interaccion

$$
Y_{ijk}=\mu+\tau_i+\beta_j+(\tau\beta)_{ij}+\epsilon_{ijk}
$$

!!! note "🧠 Lectura rapida"

    Si la interaccion es significativa, el efecto de un factor depende del nivel del otro. Esta idea sera central al interpretar experimentos de IA con varios hiperparametros.

## 3. Del analisis al diseno

En UD1 partimos de datos ya recogidos. En UD2 decidimos antes:

- Que factor nos interesa estudiar.
- Que fuentes de variabilidad queremos controlar.
- Cuantas replicas haremos.
- Como aleatorizar para reducir sesgo.

## 4. Conexion directa con DOE, DCA y DBA

### Paso 1

Elegimos el factor de interes (por ejemplo, optimizador).

### Paso 2

Identificamos variabilidad externa (por ejemplo, dataset o hardware).

### Paso 3

Seleccionamos diseno:

- DCA si las unidades son homogeneas.
- DBA si existe heterogeneidad conocida y queremos bloquearla.

### Paso 4

Aplicamos ANOVA sobre el diseno elegido para contrastar hipotesis.

## ✅ Mini-checklist previo a un experimento

- Defino claramente variable respuesta.
- Defino tratamientos y niveles.
- Defino si necesito bloqueo.
- Defino criterio de decision estadistica ($\alpha$ y contraste).
