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

![](https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/iferev1.jpg)

`{"id_url":"https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/iferev1.jpg"}`

`{"status": "completed", "filename_id": "ca6903e9-04ed-46aa-a5b4-9e60f3ce0c68__iferev1.jpg", "uuid": "ca6903e9-04ed-46aa-a5b4-9e60f3ce0c68", "mrz": {"surname": "RODRIGUEZ PEREZ", "valid_date_of_birth": true, "number": "155640286", "valid_number": true, "sex": "H", "names": "ESAU", "valid_expiration_date": true, "check_composite": "3", "type": "ID", "method": "direct", "mrz_type": "TD1", "optional1": "<<1894077294787", "check_expiration_date": "0", "optional2": "<O1<<DO472<", "valid_composite": false, "valid_score": 77, "nationality": "MEX", "check_number": "5", "country": "MEX", "check_date_of_birth": "9", "date_of_birth": "890312", "expiration_date": "271231"}}`


## VISA (Visa - Estados Unidos)

![](https://isravalenzuela.files.wordpress.com/2014/05/fefita-la-grande-visa.jpg)

`{"id_url":"https://isravalenzuela.files.wordpress.com/2014/05/fefita-la-grande-visa.jpg"}`

`{"status": "completed", "filename_id": "b2e3c410-e7a4-4eda-9ee8-bf4169262bc0__fefita-la-grande-visa.jpg", "uuid": "b2e3c410-e7a4-4eda-9ee8-bf4169262bc0", "mrz": {"mrz_type": "MRVA", "surname": "TAVERAS", "optional1": "P1SDOOHPRSO633WJ", "type": "VN", "country": "USA", "valid_date_of_birth": false, "check_date_of_birth": "1", "number": "SG1629950", "valid_number": true, "sex": "F", "valid_score": 70, "date_of_birth": "630918", "names": "HANUELA JOSEFA", "check_expiration_date": "8", "expiration_date": "141101", "valid_expiration_date": true, "nationality": "OOH", "check_number": "0", "method": "rescaled(3)"}}`