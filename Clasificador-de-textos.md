# Clasificador de textos
## La clasificación de texto es un problema central para muchas aplicaciones, del mismo modo la detección de spam, el análisis de sentimientos o las respuestas inteligentes son de gran importancia y vienen enlazados a este tema. El objetivo de la clasificación de texto es asignar documentos a una o varias categorías. 
## En nuestro proyecto se quieren clasificar mensajes cortos (de no más de 512 caracteres) de una red social, de forma que al usuario de dicha red se le puedan ofrecer publicaciones que se acerquen más a sus preferencias. Para esto se construyó un clasificador usando la biblioteca de `FastText`, que dado un texto, si tiene suficiente información para clasificar el mensaje, este será ubicado para alguna de estas y en caso contrario se le dará valor -1.
## Las categorías son las siguientes:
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
