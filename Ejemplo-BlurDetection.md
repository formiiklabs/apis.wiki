Este método permite saber si la imagen de un documento es legible o no.

# Envio de la imagen a verificar

Enviamos una imagen borrosa, usando el método **/blurdetection_downloadphoto**

![](https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/id_borrosa.jpg)


En el *body* de la llamada ponemos la url del documento a verificar.

`{"document_url":"https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/id_borrosa.jpg"}`

Lo anterior nos devuelve la siguiente respuesta

`{"filename_document": "9ab4bd4d-5f13-43a2-9893-af78fe2991bb__id_borrosa.jpg", "status": "queued", "uuid": "9ab4bd4d-5f13-43a2-9893-af78fe2991bb"}`

La cual indica que se acepto la petición y ya se encolo, proporcionandonos un identificador de la operacion.

# Revisión de estatus y/o resultado de la imagen a verificar

Enviamos el identificador de operación proporcionado en la acción anterior usando el método **/status_result_blurdetection**

En el *body* enviamos el uuid

`{"uuid": "e95e49a1-a1a9-43c7-98a6-af37a0e425f1"}`

Nos devuelve una respuesta de la siguiente forma

`{"filename_document": "e95e49a1-a1a9-43c7-98a6-af37a0e425f1__id_borrosa.jpg", "status": "finished", "blur": "112.346907099", "uuid": "e95e49a1-a1a9-43c7-98a6-af37a0e425f1", "result": "blurry"}`


