Este método permite saber si la imagen de un documento es legible o no.

Enviamos una imagen borrosa, usando el método **/blurdetection_downloadphoto**

![](https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/id_borrosa.jpg)


En el *body* de la llamada ponemos la url del documento a verificar.

`{"document_url":"https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/id_borrosa.jpg"}`

Lo anterior nos devuelve la siguiente respuesta

`{"filename_document": "9ab4bd4d-5f13-43a2-9893-af78fe2991bb__id_borrosa.jpg", "status": "queued", "uuid": "9ab4bd4d-5f13-43a2-9893-af78fe2991bb"}`

La cual indica que se acepto la petición y ya se encolo, proporcionandonos un identificador de la operacion.

