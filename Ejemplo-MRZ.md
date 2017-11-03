Esta función permite obtener la información MRZ(de una imagen) de **pasaportes**,**visas**, **documentos de identidad** y otros documentos MRTD (Machine Readable Travel Document) que cumplan la normativa del ICAO.

# Envío de imagen
Usamos el método /mrzreader_downloadphoto y enviamos el url de la imagen que contiene la información MRZ.


![DNI peruano](https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/dni_peru.jpg)

en el *body* especificamos lo siguiente:

`{"id_url":"https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/dni_peru.jpg"}`

y nos devuelve la siguiente respuesta indicando que se encolo para ser procesada

`{"status": "queued", "filename_id": "febfc221-f24d-4836-a6b5-8d1230a2fd33__dni_peru.jpg", "uuid": "febfc221-f24d-4836-a6b5-8d1230a2fd33"}`


# Revisión de resultados o estado

Usamos el método /status_result_mrzreader en el body enviamos el identificador de la operación

{"uuid": "febfc221-f24d-4836-a6b5-8d1230a2fd33"}

y nos regresa la siguiente respuesta

{"status": "completed", "filename_id": "febfc221-f24d-4836-a6b5-8d1230a2fd33__dni_peru.jpg", "uuid": "febfc221-f24d-4836-a6b5-8d1230a2fd33", "mrz": {"surname": "CASTILLO", "valid_date_of_birth": true, "number": "43451826<", "valid_number": true, "sex": "F", "names": "VANESSA SILVIA", "valid_expiration_date": true, "check_composite": "0", "type": "I<", "method": "direct", "mrz_type": "TD1", "optional1": "<<<<<<<<<<<<<<<", "check_expiration_date": "0", "optional2": "<<<<<<<<<<<", "valid_composite": true, "valid_score": 100, "nationality": "PER", "check_number": "9", "country": "PER", "check_date_of_birth": "9", "date_of_birth": "860218", "expiration_date": "200518"}}


# Ejemplos
## INE (Documento de identidad - México)

