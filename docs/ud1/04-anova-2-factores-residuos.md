---
title: "ANOVA de dos factores - residuos y diagnostico"
slug: "ud1-anova-2-factores-residuos"
date: "2026-03-11"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud1", "anova", "residuos"]
difficulty: "intermedio"
type: "definicion"
prerequisitos: ["ud1-anova-2-factores-fundamentos"]
---

# 🧪 Residuos y Diagnostico (U1D)

Objetivo: interpretar residuos y usar los graficos de diagnostico del ANOVA de dos factores.

## ➕ Definicion de residuo

$$
\hat{\epsilon}_{ijk}=Y_{ijk}-\bar{Y}_{ij.}
$$

Propiedad clave por celda:

$$
\sum_k \hat{\epsilon}_{ijk}=0
$$

Ejemplo directo de clase:

$$
Y_{ijk}=80\ (\text{SGD},\ lr=0.01,\ rep\ 2),\quad \bar{Y}_{ij.}=80\ \Rightarrow\ \hat{\epsilon}=80-80=0
$$

Patron por celda en el ejemplo U1C/U1D:

- SGD, lr=0.01: residuos $\{-2,0,+2\}$.
- SGD, lr=0.10: residuos $\{-2,0,+2\}$.
- Adam, lr=0.01: residuos $\{-2,0,+2\}$.
- Adam, lr=0.10: residuos $\{-2,0,+2\}$.

## 🔎 Graficos de diagnostico

### Residuos vs ajustados

Sirve para revisar homocedasticidad.

Lectura usada en materiales: spread parecido alrededor de 0 en todas las celdas sugiere homocedasticidad aceptable.

### Grafico Q-Q

Sirve para revisar normalidad.

Lectura usada en materiales: puntos cercanos a la diagonal sugieren normalidad aceptable (con cautela si el tamano muestral es pequeno).

### Residuos vs numero de observacion

Sirve para revisar independencia y patrones sistematicos en el orden de toma de datos.

Lectura usada en materiales: oscilacion alrededor de 0 sin tendencia clara.

## 🧩 Ejercicio practico del PDF (tiempo de inferencia)

Enunciado: tiempo de inferencia (ms) segun hardware (CPU/GPU) y batch (1/32), con 3 replicas por celda.

| Hardware | Batch | Replica 1 | Replica 2 | Replica 3 | $\bar{Y}_{ij.}$ |
| -------- | ----: | --------: | --------: | --------: | --------------: |
| CPU      |     1 |       150 |       152 |       148 |           150.0 |
| CPU      |    32 |       120 |       118 |       122 |           120.0 |
| GPU      |     1 |        80 |        82 |        78 |            80.0 |
| GPU      |    32 |        30 |        32 |        28 |            30.0 |

Diseno: $a=2$, $b=2$, $n=3$, total 12 observaciones.

### Paso 1: medias marginales y media global

$$
\bar{Y}_{CPU}=\frac{150+120}{2}=135,\quad \bar{Y}_{GPU}=\frac{80+30}{2}=55
$$

$$
\bar{Y}_{b=1}=\frac{150+80}{2}=115,\quad \bar{Y}_{b=32}=\frac{120+30}{2}=75
$$

$$
\bar{Y}_{...}=95
$$

### Paso 2: sumas de cuadrados

$$
SC_A=bn\sum_i(\bar{Y}_{i..}-95)^2=2\cdot3[(135-95)^2+(55-95)^2]=19200
$$

$$
SC_B=an\sum_j(\bar{Y}_{.j.}-95)^2=2\cdot3[(115-95)^2+(75-95)^2]=4800
$$

$$
SC_{celdas}=3[(150-95)^2+(120-95)^2+(80-95)^2+(30-95)^2]=25350
$$

$$
SC_{AB}=SC_{celdas}-SC_A-SC_B=25350-19200-4800=1350
$$

$$
SC_T=\sum (Y_{ijk}-95)^2=25374
$$

$$
SC_E=SC_T-SC_A-SC_B-SC_{AB}=25374-19200-4800-1350=24
$$

### Paso 3: tabla ANOVA del ejercicio

Con $gl_A=1$, $gl_B=1$, $gl_{AB}=1$, $gl_E=8$, $gl_T=11$ y $MC_E=24/8=3$.

| Fuente                  |    SC |  gl |    F | Decision |
| ----------------------- | ----: | --: | ---: | -------- |
| Hardware (A)            | 19200 |   1 | 6400 | Sig.     |
| Batch (B)               |  4800 |   1 | 1600 | Sig.     |
| Interaccion $A\times B$ |  1350 |   1 |  450 | Sig.     |
| Error                   |    24 |   8 |    - | -        |
| Total                   | 25374 |  11 |    - | -        |

Con $F_{0.05}(1,8)=5.32$, los tres estadisticos F son mucho mayores que 5.32.

Conclusion del ejercicio: hardware, batch e interaccion son significativos.

### Paso 4: grafico de perfiles e interpretacion

```mermaid
xychart-beta
	title "Tiempo de inferencia medio (ms)"
	x-axis ["batch=1", "batch=32"]
	y-axis "ms" 20 --> 160
	line "CPU" [150, 120]
	line "GPU" [80, 30]
```

Lectura del grafico:

- Pendientes distintas -> hay interaccion.
- Al pasar de batch=1 a batch=32, CPU baja 30 ms y GPU baja 50 ms.
- El efecto de batch depende del hardware (interaccion fuerte).

## ✅ Diagnostico de residuos del ejercicio

Tabla resumida de residuos reportada:

| HW  | Batch | Residuos  |
| --- | ----: | --------- |
| CPU |     1 | 0, +2, -2 |
| CPU |    32 | 0, -2, +2 |
| GPU |     1 | 0, +2, -2 |
| GPU |    32 | 0, +2, -2 |

Estadisticos clave:

- Media de residuos: $\bar{\hat{\epsilon}}=0$.
- Todos los residuos en $\{-2,0,+2\}$.
- Varianza por celda igual (4) -> homocedasticidad perfecta.

Resumen de contrastes de supuestos (material):

- Shapiro-Wilk: $W=0.894$, $p=0.12$ -> normalidad aceptable.
- Levene: $F=0.00$, $p=1.00$ -> homocedasticidad aceptable.
- Independencia: depende del diseno experimental (replicas independientes).

## 🗺️ Mapa conceptual rapido

```mermaid
flowchart TD
	A[ANOVA 2 factores] --> B[Modelo Yijk]
	A --> C[Descomposicion SCT]
	A --> D[Tabla ANOVA]
	D --> E[3 hipotesis: A, B, AxB]
	A --> F[Grafico de perfiles]
	A --> G[Diagnostico de residuos]
```

## ✅ Checklist de aplicacion

Antes:

- Dos factores categoricos.
- Respuesta cuantitativa continua.
- Observaciones independientes.
- Al menos 2 replicas por celda.

Durante:

- Calcular medias de celda y marginales.
- Dibujar grafico de perfiles primero.
- Completar tabla ANOVA.
- Revisar interaccion antes de interpretar efectos principales.

Despues:

- Residuos vs observacion.
- Residuos vs ajustados.
- Q-Q plot.
- Si interaccion es significativa: interpretar por niveles.
- Si no es significativa: interpretar efectos principales.

## ✅ Lecturas del ejemplo de U1D

Para el ejemplo con 12 observaciones:

- Sin tendencia sistematica en residuos vs numero de observacion.
- Prueba de Shapiro-Wilk reportada con $p>0.05$.
- Prueba de Levene reportada con $p>0.05$.

Interpretacion general reportada: normalidad y homocedasticidad aceptables en el ejemplo mostrado.

!!! note "📌 Recordatorio"
Los diagnosticos apoyan la validez del modelo, pero siempre se interpretan junto con el contexto del experimento.

## 🔗 Relacionado

- [ANOVA 2 factores - fundamentos](03-anova-2-factores-fundamentos.md)
- [Ejercicios guia UD1](05-ejercicios-guia-ud1.md)
