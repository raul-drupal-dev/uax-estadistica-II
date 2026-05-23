---
title: "ANOVA de un factor - fundamentos"
slug: "ud1-anova-1-factor-fundamentos"
date: "2026-03-11"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud1", "anova", "definicion"]
difficulty: "intro"
type: "definicion"
prerequisitos: []
---

# 📘 ANOVA de un Factor

Objetivo: entender la idea del ANOVA de un factor, su modelo, sus supuestos y la tabla ANOVA.

## ✅ Definicion y objetivo

El ANOVA de un factor se usa para determinar si hay diferencias significativas entre las medias de tres o mas grupos independientes.

Hipotesis:

$$
H_0:\ \mu_1 = \mu_2 = \cdots = \mu_k
$$

$$
H_1:\ \text{al menos una media difiere}
$$

## 🧱 Modelo y parametrizacion

Para la observacion $j$ del grupo $i$:

$$
y_{ij}=\mu+\alpha_i+\epsilon_{ij}
$$

Donde:

- $\mu$: media general.
- $\alpha_i$: efecto del nivel $i$.
- $\epsilon_{ij}$: error aleatorio con distribucion normal $N(0,\sigma^2)$.

Restriccion de identificabilidad (diseno desbalanceado incluido):

$$
\sum_{i=1}^{k} n_i\alpha_i = 0
$$

Relacion con medias de grupo:

$$
\mu_i=\mu+\alpha_i
$$

Estimadores usados en clase:

$$
\hat{\mu}=\bar{y}_{..},\quad \hat{\mu}_i=\bar{y}_{i.},\quad \hat{\alpha}_i=\bar{y}_{i.}-\bar{y}_{..}
$$

## ➕ Descomposicion de variabilidad

Identidad fundamental:

$$
SST = SS_{Entre} + SS_{Dentro}
$$

Forma expandida:

$$
\sum_{i=1}^k\sum_{j=1}^{n_i}(y_{ij}-\bar{y}_{..})^2
=
\sum_{i=1}^k n_i(\bar{y}_{i.}-\bar{y}_{..})^2
+
\sum_{i=1}^k\sum_{j=1}^{n_i}(y_{ij}-\bar{y}_{i.})^2
$$

## 📊 Estadistico F y decision

Media cuadratica entre y dentro:

$$
MS_{Entre}=\frac{SS_{Entre}}{k-1}
$$

$$
MS_{Dentro}=\frac{SS_{Dentro}}{N-k}
$$

Estadistico:

$$
F=\frac{MS_{Entre}}{MS_{Dentro}}
$$

Si $p$-valor $<\alpha$, rechazamos $H_0$.

## 🧭 Flujo de trabajo del ANOVA

Segun el esquema de clase, el flujo recomendado es:

1. Datos y grupos.
2. Calcular medias ($\bar{y}_{i.}$ y $\bar{y}_{..}$).
3. Calcular sumas de cuadrados ($SST$, $SS_{Entre}$, $SS_{Dentro}$).
4. Calcular cuadrados medios ($MS_{Entre}$ y $MS_{Dentro}$).
5. Calcular estadistico $F$.
6. Tomar decision (comparar con valor critico o usar $p$-valor).

```mermaid
flowchart LR
    A[1. Datos y grupos] --> B[2. Medias de grupo y media global]
    B --> C[3. Sumas de cuadrados: SST, SS Entre, SS Dentro]
    C --> D[4. Cuadrados medios: MS Entre, MS Dentro]
    D --> E[5. Estadistico F]
    E --> F[6. Decision sobre H0]
```

## ⚠️ Supuestos

- Independencia de las observaciones.
- Normalidad de los errores.
- Homocedasticidad (varianza constante entre grupos).

!!! warning "Cuidado"

    Si los supuestos fallan, la interpretacion del ANOVA clasico puede ser invalida.

## 🧪 Ejemplo visto en clase

Comparacion de metodos de ensenanza (Tradicional, Interactivo, Mixto).

### Datos originales

| Observacion | Metodo A (Tradicional) | Metodo B (Interactivo) | Metodo C (Mixto) |
| ----------: | ---------------------: | ---------------------: | ---------------: |
|           1 |                     68 |                     78 |               72 |
|           2 |                     72 |                     85 |               78 |
|           3 |                     70 |                     82 |                - |
|           4 |                      - |                     80 |                - |
|           5 |                      - |                     75 |                - |

Tamano por grupo:

$$
n_A=3,\quad n_B=5,\quad n_C=2,\quad N=10
$$

### Paso 1: medias de grupo y media global

Suma y media del grupo A:

$$
\sum y_A = 68+72+70=210,\quad \bar{y}_{A.}=\frac{210}{3}=70
$$

Suma y media del grupo B:

$$
\sum y_B = 78+85+82+80+75=400,\quad \bar{y}_{B.}=\frac{400}{5}=80
$$

Suma y media del grupo C:

$$
\sum y_C = 72+78=150,\quad \bar{y}_{C.}=\frac{150}{2}=75
$$

Media global:

$$
\bar{y}_{..}=\frac{210+400+150}{10}=\frac{760}{10}=76
$$

### Paso 2: calcular $SS_{Dentro}$

Para A:

$$
(68-70)^2+(72-70)^2+(70-70)^2=4+4+0=8
$$

Para B:

$$
(78-80)^2+(85-80)^2+(82-80)^2+(80-80)^2+(75-80)^2
$$

$$
=4+25+4+0+25=58
$$

Para C:

$$
(72-75)^2+(78-75)^2=9+9=18
$$

Sumando:

$$
SS_{Dentro}=8+58+18=84
$$

### Paso 3: calcular $SS_{Entre}$

$$
SS_{Entre}=n_A(\bar{y}_{A.}-\bar{y}_{..})^2+n_B(\bar{y}_{B.}-\bar{y}_{..})^2+n_C(\bar{y}_{C.}-\bar{y}_{..})^2
$$

$$
=3(70-76)^2+5(80-76)^2+2(75-76)^2
$$

$$
=3\cdot 36+5\cdot 16+2\cdot 1=108+80+2=190
$$

### Paso 4: calcular $SST$

Usando la identidad:

$$
SST=SS_{Entre}+SS_{Dentro}=190+84=274
$$

Comprobacion directa con respecto a la media global ($\bar{y}_{..}=76$):

$$
SST=\sum_{i,j}(y_{ij}-76)^2=274
$$

Resultados que luego entran en la tabla ANOVA:

$$
SST=274,\quad SS_{Entre}=190,\quad SS_{Dentro}=84
$$

$$
F=7.92,\quad p\text{-valor}=0.016
$$

**Conclusion:** se rechaza $H_0$ al 5%, por lo que no todas las medias son iguales.

## 📋 Tabla ANOVA completa (ejemplo)

En el ejemplo de metodos de ensenanza del material:

- $k=3$ grupos.
- $N=10$ observaciones.

### Paso 1: grados de libertad

$$
gl_{Entre}=k-1=3-1=2
$$

$$
gl_{Dentro}=N-k=10-3=7
$$

$$
gl_T=N-1=10-1=9
$$

Comprobacion:

$$
gl_T = gl_{Entre}+gl_{Dentro}=2+7=9
$$

### Paso 2: cuadrados medios

$$
MS_{Entre}=\frac{SS_{Entre}}{gl_{Entre}}=\frac{190}{2}=95.00
$$

$$
MS_{Dentro}=\frac{SS_{Dentro}}{gl_{Dentro}}=\frac{84}{7}=12.00
$$

### Paso 3: estadistico F

$$
F=\frac{MS_{Entre}}{MS_{Dentro}}=\frac{95.00}{12.00}=7.92
$$

Con distribucion bajo $H_0$:

$$
F\sim F_{(2,7)}
$$

### Tabla ANOVA (completa)

| Fuente           |     SS |  gl |    MS |    F | p-valor |
| ---------------- | -----: | --: | ----: | ---: | ------: |
| Entre grupos     | 190.00 |   2 | 95.00 | 7.92 |   0.016 |
| Dentro de grupos |  84.00 |   7 | 12.00 |    - |       - |
| Total            | 274.00 |   9 |     - |    - |       - |

### Interpretacion (nivel $\alpha=0.05$)

Como $p$-valor $=0.016<0.05$, se rechaza $H_0$.

**Interpretacion:** existe evidencia estadisticamente significativa de que al menos uno de los metodos de ensenanza tiene una media diferente.

!!! tip "✨ Idea clave para examen"

    Un ANOVA significativo te dice que hay diferencias globales, pero no entre que pares concretos. Para eso se usan contrastes post-hoc.

## 🔗 Relacionado

- [Contrastes post-hoc](02-contrastes-post-hoc.md)
- [Resumen consolidado UD1](resumen.md)
