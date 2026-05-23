---
title: "Contrastes post-hoc"
slug: "ud1-contrastes-post-hoc"
date: "2026-03-11"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud1", "anova", "post-hoc"]
difficulty: "intermedio"
type: "definicion"
prerequisitos: ["ud1-anova-1-factor-fundamentos"]
---

# 🔍 Contrastes Post-Hoc

Objetivo: identificar que pares de grupos difieren una vez que ANOVA es significativo.

## ❗ Por que son necesarios

Tras rechazar $H_0$ en ANOVA, sabemos que hay diferencias, pero no entre que grupos concretos.

Si hacemos muchas comparaciones sin correccion, aumenta el error tipo I global.

Formula vista en materiales:

$$
P(\text{al menos un error tipo I}) = 1-(1-\alpha)^m
$$

## ✅ Metodos principales

### Tukey HSD

Compara todos los pares de medias y controla el error familiar (FWER).

Estadistico mostrado en apuntes:

$$
q=\frac{|\bar{y}_i-\bar{y}_j|}{\sqrt{MSE/n_h}}
$$

Con tamaño muestral armonico:

$$
n_h = \frac{k}{\sum_{i=1}^k \frac{1}{n_i}}
$$

Se rechaza $H_0: \mu_i=\mu_j$ si $q>q_{\alpha,k,N-k}$.

---

### Bonferroni

Dividir el nivel de signicancia α entre el número de comparaciones m

Ajuste conservador y simple:

$$
\alpha^*=\frac{\alpha}{m}
$$

Util cuando hay pocas comparaciones planificadas.

---

### Scheffe

Metodo mas general y muy conservador. Permite contrastar cualquier combinacion lineal de medias.

!!! note "📌 Idea practica"

    Tukey suele ser la opcion base cuando quieres comparar todos los pares.

## 📊 Tabla comparativa (como en el PDF)

| Criterio          | Tukey HSD           | Bonferroni          | Scheffe              |
| ----------------- | ------------------- | ------------------- | -------------------- |
| Conservadurismo   | Moderado            | Alto                | Muy alto             |
| Aplicacion        | Todas pares         | Todas pares         | Cualquier contraste  |
| Complejidad       | Media               | Baja                | Alta                 |
| Poder estadistico | Alto                | Medio               | Bajo                 |
| Uso en IA         | Comparar algoritmos | Pocas comparaciones | Contrastes complejos |

## 🧪 Ejemplo visto en clase

Comparacion de precision (accuracy %) de 3 algoritmos tras ANOVA significativo.

### Datos del ejemplo (tal como en el PDF)

| Algoritmo | $n_i$ | $\bar{y}_i$ |
| --------- | ----: | ----------: |
| A         |     3 |        85.0 |
| B         |     5 |        78.0 |
| C         |     2 |        92.0 |

Datos adicionales reportados:

- $k=3$, $N=10$.
- De ANOVA previo: $MSE=20.5$ con grados de libertad $N-k=7$.
- ANOVA previo: $F=8.45$, $p=0.012$ (se rechaza $H_0$).
- Nivel de significacion: $\alpha=0.05$.

!!! note "📌 Objetivo del post-hoc"

    Decidir que pares de algoritmos difieren significativamente: A-B, A-C o B-C.

### 1) Aplicacion de Tukey HSD

Paso 1. Tamano armonico:

$$
n_h = \frac{3}{\frac{1}{3}+\frac{1}{5}+\frac{1}{2}} = \frac{3}{0.333+0.200+0.500}=2.90
$$

Paso 2. Valor critico (tabla):

$$
q_{0.05,3,7}\approx 3.95
$$

Paso 3. Margen de error:

$$
ME = q\sqrt{\frac{MSE}{n_h}} = 3.95\sqrt{\frac{20.5}{2.90}} = 3.95\times 2.66 = 10.5
$$

Paso 4. Intervalos de confianza:

$$
\mu_A-\mu_B:(85-78)\pm 10.5 = 7\pm10.5=[-3.5,17.5]
$$

$$
\mu_A-\mu_C:(85-92)\pm 10.5 = -7\pm10.5=[-17.5,3.5]
$$

$$
\mu_B-\mu_C:(78-92)\pm 10.5 = -14\pm10.5=[-24.5,-3.5]
$$

Conclusion Tukey: solo **B vs C** difieren significativamente.

Por que (que miramos exactamente):

- Criterio de decision: un par es significativo si su intervalo de confianza **no contiene 0**.
- A-B: $[-3.5,17.5]$ contiene 0, luego la diferencia observada ($7$ puntos) no supera la incertidumbre del metodo.
- A-C: $[-17.5,3.5]$ contiene 0, asi que tampoco hay evidencia suficiente.
- B-C: $[-24.5,-3.5]$ no contiene 0, por eso si hay diferencia significativa.

Lectura intuitiva:

- La separacion entre B y C es de $14$ puntos, mayor que el margen de Tukey ($10.5$), por eso el intervalo queda totalmente a un lado de 0.

### 2) Aplicacion de Bonferroni

Paso 1. Numero de comparaciones:

$$
m=\binom{3}{2}=3
$$

Paso 2. Nivel ajustado:

$$
\alpha_{Bonf}=\frac{0.05}{3}=0.0167
$$

Paso 3. Valor critico bilateral:

$$
t_{0.00833,7}\approx 2.998
$$

Paso 4. Margenes de error por pareja:

$$
ME_{A,B}=2.998\sqrt{20.5\left(\frac{1}{3}+\frac{1}{5}\right)}=2.998\times 3.69=11.1
$$

$$
ME_{A,C}=2.998\sqrt{20.5\left(\frac{1}{3}+\frac{1}{2}\right)}=2.998\times 4.13=12.4
$$

$$
ME_{B,C}=2.998\sqrt{20.5\left(\frac{1}{5}+\frac{1}{2}\right)}=2.998\times 3.36=10.1
$$

Intervalos:

$$
\mu_A-\mu_B:7\pm11.1=[-4.1,18.1]
$$

$$
\mu_A-\mu_C:-7\pm12.4=[-19.4,5.4]
$$

$$
\mu_B-\mu_C:-14\pm10.1=[-24.1,-3.9]
$$

Conclusion Bonferroni: solo **B vs C** difieren significativamente.

Por que (que miramos exactamente):

- Bonferroni endurece el criterio al usar $\alpha/3$, por eso los margenes crecen.
- A-B: $[-4.1,18.1]$ contiene 0, no significativo.
- A-C: $[-19.4,5.4]$ contiene 0, no significativo.
- B-C: $[-24.1,-3.9]$ no contiene 0, significativo.

Lectura intuitiva:

- Aunque Bonferroni es mas conservador, la diferencia B-C sigue siendo lo bastante grande para mantenerse lejos de 0.

### 3) Aplicacion de Scheffe

Paso 1. Valor critico F:

$$
F_{0.05,2,7}=4.74
$$

Paso 2. Constante de Scheffe:

$$
S=\sqrt{(k-1)F_{\alpha,k-1,N-k}}=\sqrt{2\times4.74}=3.08
$$

Paso 3. Margenes por pareja:

$$
ME_{A,B}=3.08\times3.69=11.4
$$

$$
ME_{A,C}=3.08\times4.13=12.7
$$

$$
ME_{B,C}=3.08\times3.36=10.3
$$

Intervalos:

$$
\mu_A-\mu_B:7\pm11.4=[-4.4,18.4]
$$

$$
\mu_A-\mu_C:-7\pm12.7=[-19.7,5.7]
$$

$$
\mu_B-\mu_C:-14\pm10.3=[-24.3,-3.7]
$$

Conclusion Scheffe: solo **B vs C** difieren significativamente.

Por que (que miramos exactamente):

- Scheffe es el mas conservador, por eso produce los intervalos mas anchos.
- A-B: $[-4.4,18.4]$ contiene 0.
- A-C: $[-19.7,5.7]$ contiene 0.
- B-C: $[-24.3,-3.7]$ no contiene 0.

Lectura intuitiva:

- Si incluso con el metodo mas conservador B-C sigue excluyendo 0, la evidencia para ese par es especialmente robusta.

### Resultado final del ejemplo

Los tres metodos (Tukey, Bonferroni y Scheffe) coinciden en el mismo patron:

- **B vs C**: diferencia significativa.
- **A vs B** y **A vs C**: no significativas.

### ✅ Regla practica para decidir en examen

1. Calcula el intervalo de cada par con el metodo pedido.
2. Revisa si el intervalo incluye 0.
3. Si **incluye 0**: no puedes afirmar diferencia significativa.
4. Si **no incluye 0**: si hay diferencia significativa.

En este ejemplo, en los 3 metodos, solo B-C excluye 0.

## 🔗 Relacionado

- [ANOVA 1 factor - fundamentos](01-anova-1-factor-fundamentos.md)
- [Ejercicios guia UD1](05-ejercicios-guia-ud1.md)
