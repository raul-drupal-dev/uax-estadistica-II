---
title: "ANOVA de dos factores - fundamentos"
slug: "ud1-anova-2-factores-fundamentos"
date: "2026-03-11"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud1", "anova", "dos-factores"]
difficulty: "intermedio"
type: "definicion"
prerequisitos: ["ud1-anova-1-factor-fundamentos"]
---

# 📗 ANOVA de Dos Factores (U1C)

Objetivo: entender que cambia al pasar de 1 a 2 factores y como interpretar la interaccion.

## 🧱 Modelo

Modelo de 2 factores:

$$
Y_{ijk}=\mu+\alpha_i+\beta_j+(\alpha\beta)_{ij}+\epsilon_{ijk}
$$

Interpretacion:

- $\mu$: media global.
- $\alpha_i$: efecto del factor A.
- $\beta_j$: efecto del factor B.
- $(\alpha\beta)_{ij}$: interaccion entre A y B.
- $\epsilon_{ijk}$: error aleatorio.

## ✨ Que cambia respecto a 1 factor

En 1 factor:

$$
SCT = SCA + SCE
$$

En 2 factores:

$$
SCT = SCA + SCB + SC_{AB} + SCE
$$

## 🔁 Interaccion: idea clave

Hay interaccion cuando el efecto de A depende del nivel de B.

- Sin interaccion: lineas paralelas en grafico de perfiles.
- Con interaccion: lineas no paralelas o que se cruzan.

```mermaid
flowchart LR
    A[Sin interaccion] --> B[Lineas paralelas]
    C[Con interaccion] --> D[Lineas no paralelas]
    C --> E[Posible cruce de lineas]
```

!!! warning "⚠️ Cuidado con la interpretacion"

    Si hay interaccion fuerte, interpretar efectos principales por separado puede ser enganoso.

## 📊 Tabla ANOVA de dos factores (guia)

- Factor A:

$$
SC_A = bn\sum_i (\bar{Y}_{i..}-\bar{Y})^2,\quad gl_A=a-1,\quad MC_A=\frac{SC_A}{a-1},\quad F_A=\frac{MC_A}{MC_E}
$$

- Factor B:

$$
SC_B = an\sum_j (\bar{Y}_{.j.}-\bar{Y})^2,\quad gl_B=b-1,\quad MC_B=\frac{SC_B}{b-1},\quad F_B=\frac{MC_B}{MC_E}
$$

- Interaccion $A\times B$:

$$
SC_{AB}=SC_{celdas}-SC_A-SC_B,\quad gl_{AB}=(a-1)(b-1),\quad MC_{AB}=\frac{SC_{AB}}{(a-1)(b-1)},\quad F_{AB}=\frac{MC_{AB}}{MC_E}
$$

- Error:

$$
SC_E=\sum_{i,j,k}(Y_{ijk}-\bar{Y}_{ij.})^2,\quad gl_E=ab(n-1),\quad MC_E=\frac{SC_E}{ab(n-1)}
$$

- Total:

$$
SC_T=\sum_{i,j,k}(Y_{ijk}-\bar{Y})^2,\quad gl_T=abn-1
$$

Nota de clase sobre celdas:

$$
SC_{celdas}=n\sum_{i,j}(\bar{Y}_{ij.}-\bar{Y})^2
$$

Comprobacion de grados de libertad:

$$
(a-1)+(b-1)+(a-1)(b-1)+ab(n-1)=abn-1
$$

## 🧪 Ejemplo de clase

Caso optimizador (SGD/Adam) y learning rate (0.01/0.1) en precision.

### Datos del ejemplo (tal y como en el PDF)

Se comparan 2 optimizadores ($a=2$) y 2 tasas de aprendizaje ($b=2$), con 3 replicas por celda ($n=3$).

| Optimizador | lr   | Replica 1 | Replica 2 | Replica 3 | $\bar{Y}_{ij.}$ |
| ----------- | ---- | --------: | --------: | --------: | --------------: |
| SGD         | 0.01 |        78 |        80 |        82 |            80.0 |
| SGD         | 0.10 |        85 |        87 |        89 |            87.0 |
| Adam        | 0.01 |        81 |        83 |        85 |            83.0 |
| Adam        | 0.10 |        82 |        84 |        86 |            84.0 |

Medias marginales y global:

$$
\bar{Y}_{SGD..}=\frac{80+87}{2}=83.5,\quad \bar{Y}_{Adam..}=\frac{83+84}{2}=83.5
$$

$$
\bar{Y}_{.0.01.}=\frac{80+83}{2}=81.5,\quad \bar{Y}_{.0.10.}=\frac{87+84}{2}=85.5
$$

$$
\bar{Y}_{...}=\frac{78+80+\cdots+86}{12}=83.5
$$

### Calculo de sumas de cuadrados (paso a paso)

#### 1) Variabilidad total

$$
SC_T=\sum_{i,j,k}(Y_{ijk}-83.5)^2=210
$$

#### 2) Efecto del optimizador (A)

$$
SC_A=bn\sum_i(\bar{Y}_{i..}-\bar{Y})^2=2\cdot3\left[(83.5-83.5)^2+(83.5-83.5)^2\right]=0
$$

#### 3) Efecto de la tasa de aprendizaje (B)

$$
SC_B=an\sum_j(\bar{Y}_{.j.}-\bar{Y})^2
$$

$$
=2\cdot3\left[(81.5-83.5)^2+(85.5-83.5)^2\right]=48
$$

#### 4) Interaccion

Primero, variabilidad entre celdas:

$$
SC_{celdas}=n\sum_{i,j}(\bar{Y}_{ij.}-\bar{Y})^2
$$

$$
=3\left[(80-83.5)^2+(87-83.5)^2+(83-83.5)^2+(84-83.5)^2\right]
$$

$$
=3(12.25+12.25+0.25+0.25)=75
$$

Ahora:

$$
SC_{AB}=SC_{celdas}-SC_A-SC_B=75-0-48=27
$$

#### 5) Error

$$
SC_E=SC_T-SC_A-SC_B-SC_{AB}=210-0-48-27=135
$$

Verificacion:

$$
SC_A+SC_B+SC_{AB}+SC_E=0+48+27+135=210=SC_T
$$

### Tabla ANOVA del ejemplo (resultado final)

Valores de grados de libertad:

$$
gl_A=1,\quad gl_B=1,\quad gl_{AB}=1,\quad gl_E=ab(n-1)=8,\quad gl_T=abn-1=11
$$

Con $\alpha=0.05$ y valor critico $F_{0.05}(1,8)=5.32$:

| Fuente                  |  SC |  gl |     MC |    F | Decision           |
| ----------------------- | --: | --: | -----: | ---: | ------------------ |
| Optimizador (A)         |   0 |   1 |    0.0 | 0.00 | $<5.32$ -> No sig. |
| Tasa lr (B)             |  48 |   1 |   48.0 | 2.84 | $<5.32$ -> No sig. |
| Interaccion $A\times B$ |  27 |   1 |   27.0 | 1.60 | $<5.32$ -> No sig. |
| Error                   | 135 |   8 | 16.875 |    - | -                  |
| Total                   | 210 |  11 |      - |    - | -                  |

### Conclusiones del ejemplo

- Ningun factor ni la interaccion alcanzan significacion estadistica al 5%.
- Las diferencias observadas podrian deberse al azar.
- Para detectar efectos con mas claridad, haria falta mayor tamano muestral o mayor diferencia real.

### 📈 Grafico de perfiles (como en el PDF)

```mermaid
xychart-beta
    title "Grafico de perfiles: precision media por lr"
    x-axis ["lr=0.01", "lr=0.10"]
    y-axis "Precision media (%)" 76 --> 92
    line "SGD" [80, 87]
    line "Adam" [83, 84]
```

Lectura del grafico:

- Las lineas no son paralelas: SGD sube +7 (de 80 a 87), Adam sube +1 (de 83 a 84).
- Esto sugiere interaccion ordinal (la tasa ayuda mas a SGD que a Adam).
- Aun asi, en este ejemplo con $n=3$ por celda, no hay significacion estadistica en ANOVA.

## 🔗 Relacionado

- [ANOVA 2 factores - residuos y diagnostico](04-anova-2-factores-residuos.md)
- [Resumen consolidado UD1](resumen.md)
