Este servicio permite determinar si la imagen de un documento pertenece a un documento de identificación oficial mexicano, como puede ser IFE,INE o pasaporte.

# Envío de documento

Se envía la imagen usando el método **/id_classifier_downloadphoto** 

![](https://lzcaldia.files.wordpress.com/2011/07/foto-1-nota-3.jpg)

en el *body* se pasa el url de la imagen

`{"url":"https://lzcaldia.files.wordpress.com/2011/07/foto-1-nota-3.jpg"}`

y nos devuelve una respuesta con la siguiente forma, indicandonos que se encolo la imagen para procesarla

`{"status": "queued", "uuid": "d2a777c7-19fa-4b60-ab48-0a7f6f98e3a4", "filename": "d2a777c7-19fa-4b60-ab48-0a7f6f98e3a4__foto-1-nota-3.jpg"}`

# Revisión de resultados o estado

Usamos el método **/status_result** en el *body* enviamos el identificador de la operación

`{"uuid": "d2a777c7-19fa-4b60-ab48-0a7f6f98e3a4"}`

y nos regresa la siguiente respuesta

`{"status": "finished", "uudi": "d2a777c7-19fa-4b60-ab48-0a7f6f98e3a4", "type": "IFE ANVERSO", "score": 0.6417600512504578, "filename": "d2a777c7-19fa-4b60-ab48-0a7f6f98e3a4__foto-1-nota-3.jpg"}`