Este método permite ampliar una imagen empleando un método llamado super resolución, el cual aumenta el tamaño de las imagenes sin perder detalles como los metodos tradicionales.

# Envío de la imagen a ampliar

Enviamos una imagen, usando el método **/super_resolution**

![](https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/ife_original.jpg)


En el *body* de la llamada ponemos la url del documento que se va a ampliar.

`{"document_url":"https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/ife_original.jpg"}`

Lo anterior nos devuelve la siguiente respuesta

`{"filename_document": "9ab4bd4d-5f13-43a2-9893-af78fe2991bb__ife_orginal.jpg", "status": "queued", "uuid": "9ab4bd4d-5f13-43a2-9893-af78fe2991bb"}`

La cual indica que se acepto la petición y ya se encolo, proporcionandonos un identificador de la operacion.

# Revisión de estatus y/o resultado de la imagen a aumentar

Enviamos el identificador de operación proporcionado en la acción anterior usando el método **/status_result_superresolution**

En el *body* enviamos el uuid

`{"uuid": "e95e49a1-a1a9-43c7-98a6-af37a0e425f1"}`

Nos devuelve una respuesta de la siguiente forma

![](https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/aumentada_superresolucion.png)

`{"filename_document": "e95e49a1-a1a9-43c7-98a6-af37a0e425f1__ife_original.jpg", "status": "finished","result": "https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/e95e49a1-a1a9-43c7-98a6-af37a0e425f1_aumentada_superresolucion.jpg"}`

# Comparación con una imagen ampliada por métodos tradicionales
La siguiente imagen se amplio empleado métodos tradicionales, se observa que la imagen pierde calidad y detalles.

![](https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/aumentada_tradicional.png)