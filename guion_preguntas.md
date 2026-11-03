---
title: "Memoria"
output: html_document
date: "2026-10-28"
---

• En relación al DEA
– ¿Cuántos ejemplos y variables predictoras tiene el conjunto de datos? Distingue a las numéricas
de las categóricas.
– Para cada predictor categórico, reporta, de la mejor forma posible, la distribución de valores y
coméntalo brevemente.
– Para cada predictor numérico, reporta m´ınimo, máximo, el primer cuartil, el tercer cuartil, media
y mediana. Indica si la variable sigue o no una distribución normal.
– Responde, mediante una sola l´ınea de código en R, si el conjunto de datos tiene valores nulos y
cuántos nulos por columna.
10
∗ ¿Existe alguna columna digna de mención?
∗ Elabora una estrategia para el tratamiento de datos nulos y apl´ıcala en el resto de la práctica.
– Representa las posibles relaciones de la variable de clase, de forma individual, con cada una de
los predictores, haciendo uso de algún gráfico con el mecanismo de las facetas (mostrar varios
gráficos agrupados por alguna caracter´ıstica), y comenta los resultados.
– Explora si el análisis de componentes principales es útil, en este problema particular, como mecan-
ismo de visualización e interpretación de los datos para visualizar la separabilidad de las clases
y comenta cómo interpretar´ıas los dos primeros componentes principales. Busca la visualización
más atractiva posible. Interpreta los datos de manera detallada a la luz de lo que te sugiere el
mecanismo de visualización usado.
– Recuerda analizar con cierta profundidad 3 predictores individualmente (análisis monovariable)
y realizar al menos 1 análisis de forma multivariable. No es necesario analizarlos todos (para esta
práctica analizar todos es excesivo), solo los tres más interesantes. Si analizas más de los pedidos
deber´ıa estar MUY JUSTIFICADO.
• En relación al preproceso de datos y feature engineering
– ¿Hay predictores que no tengan utilidad y ser´ıan eliminables? ¿Por y en base a qué?
– ¿Qué predictores habr´ıa que normalizar? ¿Por qué? ¿Cuál ser´ıa la estrategia de normalización en
cada caso?
– ¿Podr´ıa ser interesante transformar algún atributo o grupos de atributos en uno nuevo? ¿Por
qué?
• En relación al Entrenamiento de Modelos/Técnicas
– ¿Por qué has escogido estudiar éste o aquel modelo frente a otros potencialmente alternativos?
– ¿Has identificado y explicado cada uno de los hiper-parámetros de configuración a explorar de los
modelos escogidos (m´ınimo los que explora caret para ese modelo)?
– ¿Por qué has escogido probar esos valores espec´ıficos de éste o aquél hiperparámetro?
– ¿Has experimentado con hiperparámetros “ocultos” que no ofrece directamente caret? P.e. el
parámetro ntree de Random Forest (la implementación rf solo permite modificar mtry, pero
ntree es también muy influyente). Ver sección 11.2.5 del tutorial caretML.pdf.
– ¿Has seguido alguna estrategia para la generación del grid de valores de los hiperparámetros a
explorar? ¿Las has detallado? ¿La has justificado?
– ¿Has hecho exploraciones más profundas/varios ciclos de éste o aquél hiperparámetro afinando el
grano? (P.e.: 100, 200, 300, 400, ... y luego 125, 150, 175, 200, 225, 250, 275, ... al detectar un
pico en 200) ¿Ha funcionado el ajuste de grano más fino?
• En relación a la comparación de Modelos
– ¿Hay algún modelo mejor que los demás? Justif´ıcalo.
– ¿Hay algún modelo en particular que sea mejor que otro en particular? Justif´ıcalo.
– ¿En base a qué criterio consideras que éste o aquel modelo es mejor? Justif´ıcalo
