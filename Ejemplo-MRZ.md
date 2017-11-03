Esta función permite obtener la información MRZ(de una imagen) de pasaportes, documentos de identidad y otros documentos MRTD (Machine Readable Travel Document) que cumplan la normativa del ICAO.

# Envío de imagen
Usamos el método /mrzreader_downloadphoto y enviamos el url de la imagen que contiene la información MRZ.


![DNI peruano](https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/dni_peru.jpg)

en el *body* especificamos lo siguiente:

`{"id_url":"https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/dni_peru.jpg"}`

y nos devuelve la siguiente respuesta indicando que se encolo para ser procesada

`{"status": "queued", "filename_id": "febfc221-f24d-4836-a6b5-8d1230a2fd33__dni_peru.jpg", "uuid": "febfc221-f24d-4836-a6b5-8d1230a2fd33"}`