### La clasificación de texto es un problema central para muchas aplicaciones, del mismo modo la detección de spam, el análisis de sentimientos o las respuestas inteligentes son de gran importancia y vienen enlazados a este tema. El objetivo de la clasificación de texto es asignar documentos a una o varias categorías. 
### En nuestro proyecto se quieren clasificar mensajes cortos (de no más de 512 caracteres) de una red social, de forma que al usuario de dicha red se le puedan ofrecer publicaciones que se acerquen más a sus preferencias. Para esto se construyó un clasificador usando la biblioteca de `FastText`, que dado un texto, si tiene suficiente información para clasificar el mensaje, este será ubicado para alguna de estas y en caso contrario se le dará valor -1.
### Las categorías son las siguientes:
##Clasificaciones:
### 1. Society & Culture
### 2. Science & Math
### 3. Health
### 4. Education
### 5. Computer & Internet
### 6. Sports
### 7. Business & Finance
### 8. Entretainment
### 9. Family
### 10. Goverment & Politic

# Biblioteca `FastText`:
###  Una idea popular en el aprendizaje automático moderno es representar palabras por vectores. Estos vectores capturan información oculta sobre un idioma, como analogías de palabras o semántica. También se utiliza para mejorar el rendimiento de los clasificadores de texto.
### Para entrenar un clasificador de texto, `fastText` tiene la función `train_supervised` que es la que utilizamos. La misma recibe un archivo de texto que contiene una oración de entrenamiento por línea junto con las etiquetas de clasificación. 
### Este además permite predecir la clasificación de un mensaje y de forma predeterminada, devuelve solo una etiqueta: la que tiene la mayor probabilidad. También puede predecir más de una etiqueta especificando el parámetro:` predict k`.


### Se utilizó un conjunto de datos para entrenar nuestro clasificador y se consiguió un resultado de 0.61 de precisión. 