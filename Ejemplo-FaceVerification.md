Este servicio permite comparar 2 imagenes que contienen un rostro cada una, por ejemplo pueden ser una *selfie*, la foto de una identificación como pueden ser pasaporte, IFE,INE,etc. y determinar si se trata de la misma persona.

# Envío de imagenes

Usamos el método **/face_verifier_downloadphoto** y enviamos 2 imagenes de personas similares fisicamente 

![Kevin James](http://media2.s-nbcnews.com/i/newscms/2015_16/495986/kevin-james-today-150416-tease_3e4dc98d7de5d43c5e98ddaa74246508.jpg)
![Pasaporte Duarte](https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/pasaporte_duarte.jpg)


en el *body* agregamos la url de cada imagen

`{"selfie_url":"http://media2.s-nbcnews.com/i/newscms/2015_16/495986/kevin-james-today-150416-tease_3e4dc98d7de5d43c5e98ddaa74246508.jpg","id_url":"https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/pasaporte_duarte.jpg"}`

nos devuelve la siguiente respuesta, indicando que se encolo el trabajo 

`{"status": "queued", "filename_selfie": "b00131bf-b567-41db-b410-09b587d32683__kevin-james-today-150416-tease_3e4dc98d7de5d43c5e98ddaa74246508.jpg", "filename_id": "b00131bf-b567-41db-b410-09b587d32683__pasaporte_duarte.jpg", "uuid": "b00131bf-b567-41db-b410-09b587d32683"}`

# Revisión de resultados o estatus

Usamos el metodo **/status_result_faceverifier** en el body indicamos el **uuid** de la operación que se nos proporciona en la acción anterior

`{"uuid": "b00131bf-b567-41db-b410-09b587d32683"}`

y nos regresa la siguiente respuesta

`{"status": "finished", "uuid": "b00131bf-b567-41db-b410-09b587d32683", "filename_selfie": "b00131bf-b567-41db-b410-09b587d32683__kevin-james-today-150416-tease_3e4dc98d7de5d43c5e98ddaa74246508.jpg", "filename_id": "b00131bf-b567-41db-b410-09b587d32683__pasaporte_duarte.jpg", "score": 0.7283424139022827, "verification": "not the same person"}`

indicando que se trata de personas diferentes


