Este método permite extraer de cualquier documento de identificación el rostro de la persona.

# Envío del documento de identificación

Enviamos una imagen, usando el método **/faceextraction_downloadphoto**

![](https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/rostro_original.png)


En el *body* de la llamada ponemos la url del documento a utilizar.

`{"document_url":"https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/rostro_original.jpg"}`

Lo anterior nos devuelve la siguiente respuesta

`{"filename_document": "9ab4bd4d-5f13-43a2-9893-af78fe2991bb__rostro_original.jpg", "status": "queued", "uuid": "9ab4bd4d-5f13-43a2-9893-af78fe2991bb"}`

La cual indica que se acepto la petición y ya se encolo, proporcionandonos un identificador de la operacion.

# Revisión de estatus y/o resultado de la imagen

Enviamos el identificador de operación proporcionado en la acción anterior usando el método **/status_result_faceextraction**

En el *body* enviamos el uuid

`{"uuid": "e95e49a1-a1a9-43c7-98a6-af37a0e425f1"}`

Nos devuelve una respuesta de la siguiente forma

![](https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/rostro.png)

`{"filename_document": "e95e49a1-a1a9-43c7-98a6-af37a0e425f1__rostro_original.jpg", "status": "finished", "result": "https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/e95e49a1-a1a9-43c7-98a6-af37a0e425f1_rostro.jpg"}`


