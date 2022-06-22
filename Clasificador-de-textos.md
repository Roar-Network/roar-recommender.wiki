La clasificación de texto es un problema central para muchas aplicaciones, del mismo modo la detección de spam, el análisis de sentimientos o las respuestas inteligentes son de gran importancia y vienen enlazados a este tema. El objetivo de la clasificación de texto es asignar documentos a una o varias categorías. 
En nuestro proyecto se quieren clasificar mensajes cortos (de no más de 512 caracteres) de una red social, de forma que al usuario de dicha red se le puedan ofrecer publicaciones que se acerquen más a sus preferencias. Para esto se construyó un clasificador usando la biblioteca de `FastText`, que dado un texto, si tiene suficiente información para clasificar el mensaje, este será ubicado para alguna de estas y en caso contrario se le dará valor -1. Las categorías son las siguientes.
Clasificaciones:

1. Society & Culture
2. Science & Math
3. Health
4. Education
5. Computer & Internet
6. Sports
7. Business & Finance
8. Entretainment
9. Family
10. Goverment & Politic

## Biblioteca `FastText`:

Una idea popular en el aprendizaje automático moderno es representar palabras por vectores. Estos vectores capturan información oculta sobre un idioma, como analogías de palabras o semántica. También se utiliza para mejorar el rendimiento de los clasificadores de texto.

`fastText ` proporciona dos modelos para calcular representaciones de palabras: `skipgram ` y `cbow `(`continuous-b ag-o f-words`).

El modelo `skipgram ` aprende a predecir una palabra objetivo gracias a una palabra cercana. Por otro lado, el modelo `cbow ` predice la palabra objetivo según su contexto. El contexto se representa como una bolsa de las palabras contenidas en una ventana de tamaño fijo alrededor de la palabra de destino.

Ilustremos esta diferencia con un ejemplo: dada la frase _"Poets have been mysteriously silent on the subject of cheese"_ y la palabra objetivo _"silent"_, un modelo de `skipgram ` intenta predecir el objetivo utilizando una palabra cercana aleatoria, como _"subject"_ o _"misteriosamente"_. El modelo `cbow` toma todas las palabras en una ventana circundante, como _been_, `misteriosamente`, _on_, _the_, y usa la suma de sus vectores para predecir el objetivo. La siguiente figura resume esta diferencia con otro ejemplo:

![Distribución de las categorías en el conjunto de datos](https://github.com/Roar-Network/.github/blob/master/img/dataset-category.png)

Para entrenar un clasificador de texto, `fastText` tiene la función `train_supervised` que es la que utilizamos. La misma recibe un archivo de texto que contiene una oración de entrenamiento por línea junto con las etiquetas de clasificación. 

Este además permite predecir la clasificación de un mensaje y de forma predeterminada, devuelve solo una etiqueta: la que tiene la mayor probabilidad. También puede predecir más de una etiqueta especificando el parámetro:` predict k`.


## Nuestro Clasificador
Se utilizó un conjunto de datos para entrenar nuestro clasificador. Como se muestra a continuación en el gráfico, los datos estaban desbalanceados. Para ajustar esto se utilizó `stratifield k-fold`  que además de mantener el `k-fold` entre el `train `y el `test`, secciona el conjunto en subconjuntos donde las categorías estén representadas lo más uniforme posible. 
![](https://github.com/Roar-Network/.github/blob/master/img/dataset-category.png)

Como `baseline ` se creó a partir del conjunto de datos la probabilidad de que el mensaje fuera de una determinada categoría y a partir de la generación de una variable aleatoria uniforme se seleccionaba dicha categoría.
Con este mátodo y el clasificador usado, se consiguió un resultado de 0.61 de precisión.

 

