---
title: "Ejercicios guia UD2"
slug: "ud2-ejercicios-guia"
date: "2026-03-15"
authors: ["Profesor Dr. Carlos Mate", "Raul Jimenez"]
tags: ["ud2", "ejercicios", "doe", "dca", "dba"]
difficulty: "intermedio"
type: "ejercicio"
prerequisitos: ["ud2-repaso-anova-puente-doe", "ud2-fundamentos-doe", "ud2-dca", "ud2-dba"]
---

# 🧪 Ejercicios guia - UD2

Objetivo: practicar exactamente los tipos de ejercicios trabajados en clase (PDF A y PDF B), con resolucion paso a paso.

## Lista de ejercicios

1. DCA con comparacion de algoritmos.
2. DBA con optimizadores y dataset como bloque.
3. Elegir DCA o DBA en un caso de IA.
4. Plantear hipotesis y modelo en repaso ANOVA + DOE.
5. Construir matriz basica de un diseno factorial 2^3.
6. Interpretar una superficie de respuesta.

???+ example "Ejercicio 1 - DCA: algoritmos de clasificacion"

    Se observan exactitudes (%) para SVM, RF y NN en tres datasets:

    - SVM: 82, 79, 84
    - RF: 88, 85, 87
    - NN: 91, 93, 89

    1) Calcula las medias por algoritmo.
    2) Interpreta el resultado ANOVA reportado en clase ($p=0.0046$).
    3) Redacta una conclusion de negocio.

    <details>
    <summary>Ver solucion</summary>

    Medias:

    $$
    \bar{Y}_{SVM}=81.7,\quad \bar{Y}_{RF}=86.7,\quad \bar{Y}_{NN}=91.0
    $$

    Como $p=0.0046<0.05$, rechazamos $H_0$ y concluimos que no todas las medias son iguales.

    Conclusion: existe evidencia de que el algoritmo afecta al rendimiento, y NN aparece como mejor media en este conjunto.

    </details>

???+ example "Ejercicio 2 - DBA: optimizador con bloqueo por dataset"

    Datos de exactitud (%):

    - MNIST: SGD 91, Adam 95, RMSprop 93
    - CIFAR-10: SGD 72, Adam 78, RMSprop 75
    - ImageNet: SGD 58, Adam 65, RMSprop 62

    1) Identifica tratamiento y bloque.
    2) Explica por que no conviene usar DCA aqui.
    3) Interpreta que significa que SS del bloque sea muy grande.

    <details>
    <summary>Ver solucion</summary>

    Tratamiento: optimizador.

    Bloque: dataset.

    DCA mezclaria dificultad del dataset con efecto del optimizador. En DBA el bloque absorbe parte de esa variabilidad externa.

    SS de bloque grande implica que la dificultad del dataset explica una parte importante de la variabilidad total.

    </details>

???+ example "Ejercicio 3 - Decision DCA vs DBA"

    Caso: quieres comparar 4 modelos en 1 solo dataset estable y mismo hardware, con 20 repeticiones por modelo.

    Pregunta: ¿DCA o DBA? Justifica.

    <details>
    <summary>Ver solucion</summary>

    La opcion natural es DCA porque no hay una fuente clara de heterogeneidad para bloquear.

    Si mas adelante incorporas varios datasets o hardwares, entonces podria pasar a DBA.

    </details>

???+ example "Ejercicio 4 - Puente ANOVA y DOE"

    Define para un experimento de optimizador (SGD, Adam, RMSprop):

    1) Variable respuesta.
    2) Hipotesis del contraste.
    3) Modelo estadistico si usas DCA.

    <details>
    <summary>Ver solucion</summary>

    Variable respuesta: exactitud media de validacion.

    Hipotesis:

    $$
    H_0:\ \tau_{SGD}=\tau_{Adam}=\tau_{RMSprop}=0
    $$

    $$
    H_1:\ \text{al menos un efecto difiere de 0}
    $$

    Modelo DCA:

    $$
    Y_{ij}=\mu+\tau_i+\epsilon_{ij}
    $$

    </details>

???+ example "Ejercicio 5 - Factorial 2^3"

    
    Considera factores binarios:

    - A: Optimizador (SGD/Adam)
    - B: Learning rate (bajo/alto)
    - C: Batch size (pequeno/grande)

    1) ¿Cuantas corridas tiene el diseno completo?
    2) Escribe las 8 combinaciones de tratamiento.

    <details>
    <summary>Ver solucion</summary>

    Numero de corridas:

    $$
    2^3=8
    $$

    Combinaciones: (A-,B-,C-), (A+,B-,C-), (A-,B+,C-), (A+,B+,C-), (A-,B-,C+), (A+,B-,C+), (A-,B+,C+), (A+,B+,C+).

    </details>

???+ example "Ejercicio 6 - Superficie de respuesta"

    En un grafico de contorno, observas que al aumentar learning rate la respuesta mejora al principio pero luego cae.

    Pregunta: ¿que te sugiere sobre el modelo y la region optima?

    <details>
    <summary>Ver solucion</summary>

    Sugiere curvatura (termino cuadratico relevante), por lo que un modelo lineal simple puede ser insuficiente.

    Existe un optimo local para learning rate; conviene explorar alrededor de esa region para robustez.

    </details>

## ✅ Errores tipicos que debes evitar

- Confundir tratamiento con bloque.
- Elegir DCA cuando hay heterogeneidad clara.
- Interpretar p-valor como tamano de efecto.
- Ignorar interacciones en disenos con varios factores.
