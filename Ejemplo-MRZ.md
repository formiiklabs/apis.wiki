Esta función permite obtener la información MRZ(de una imagen) de **pasaportes**,**visas**, **documentos de identidad** y otros documentos MRTD (Machine Readable Travel Document) que cumplan la normativa del ICAO.

![](https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/mrz.png)


# Envío de imagen
Usamos el método /mrzreader_downloadphoto y enviamos el url de la imagen que contiene la información MRZ. En este ejemplo utilizamos un DNI peruano.


![DNI peruano](https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/dni_peru.jpg)

en el *body* especificamos lo siguiente:

`{"id_url":"https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/dni_peru.jpg"}`

y nos devuelve la siguiente respuesta indicando que se encolo para ser procesada

`{"status": "queued", "filename_id": "febfc221-f24d-4836-a6b5-8d1230a2fd33__dni_peru.jpg", "uuid": "febfc221-f24d-4836-a6b5-8d1230a2fd33"}`


# Revisión de resultados o estado

Usamos el método /status_result_mrzreader en el body enviamos el identificador de la operación

`{"uuid": "febfc221-f24d-4836-a6b5-8d1230a2fd33"}`

y nos regresa la siguiente respuesta

```javascript
{
    "status": "completed",
    "filename_id": "febfc221-f24d-4836-a6b5-8d1230a2fd33__dni_peru.jpg",
    "uuid": "febfc221-f24d-4836-a6b5-8d1230a2fd33",
    "mrz": {
        "surname": "CASTILLO",
        "valid_date_of_birth": true,
        "number": "43451826<",
        "valid_number": true,
        "sex": "F",
        "names": "VANESSA SILVIA",
        "valid_expiration_date": true,
        "check_composite": "0",
        "type": "I<",
        "method": "direct",
        "mrz_type": "TD1",
        "optional1": "<<<<<<<<<<<<<<<",
        "check_expiration_date": "0",
        "optional2": "<<<<<<<<<<<",
        "valid_composite": true,
        "valid_score": 100,
        "nationality": "PER",
        "check_number": "9",
        "country": "PER",
        "check_date_of_birth": "9",
        "date_of_birth": "860218",
        "expiration_date": "200518"
    }
}
```

# Ejemplos
## INE (Documento de identidad - México)

![](https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/iferev1.jpg)

### Petición

`{"id_url":"https://formiiklabsapi1964.blob.core.windows.net/formiiklabssamples/iferev1.jpg"}`

### Respuesta

```javascript
{
    "status": "completed",
    "filename_id": "ca6903e9-04ed-46aa-a5b4-9e60f3ce0c68__iferev1.jpg",
    "uuid": "ca6903e9-04ed-46aa-a5b4-9e60f3ce0c68",
    "mrz": {
        "surname": "RODRIGUEZ PEREZ",
        "valid_date_of_birth": true,
        "number": "155640286",
        "valid_number": true,
        "sex": "H",
        "names": "ESAU",
        "valid_expiration_date": true,
        "check_composite": "3",
        "type": "ID",
        "method": "direct",
        "mrz_type": "TD1",
        "optional1": "<<1894077294787",
        "check_expiration_date": "0",
        "optional2": "<O1<<DO472<",
        "valid_composite": false,
        "valid_score": 77,
        "nationality": "MEX",
        "check_number": "5",
        "country": "MEX",
        "check_date_of_birth": "9",
        "date_of_birth": "890312",
        "expiration_date": "271231"
    }
}
```


## VISA (Visa - Estados Unidos)

![](http://3.bp.blogspot.com/-DsQ6DpAmG7U/U8zPjWLgj7I/AAAAAAAAAIQ/rWqjJGBhUNA/s1600/visa.jpg)

### Petición

`{"id_url":"http://3.bp.blogspot.com/-DsQ6DpAmG7U/U8zPjWLgj7I/AAAAAAAAAIQ/rWqjJGBhUNA/s1600/visa.jpg"}`

### Respuesta

```javascript
{
    "status": "completed",
    "filename_id": "efc49992-cb9b-48b7-bb9e-9bdfab8b26b3__visa.jpg",
    "uuid": "efc49992-cb9b-48b7-bb9e-9bdfab8b26b3",
    "mrz": {
        "mrz_type": "MRVA",
        "surname": "PINYOL I DAVI",
        "optional1": "F1HDDOSG9X053392",
        "type": "VN",
        "country": "USA",
        "valid_date_of_birth": true,
        "check_date_of_birth": "1",
        "number": "BF241120<",
        "valid_number": true,
        "sex": "F",
        "valid_score": 100,
        "date_of_birth": "900321",
        "names": "MARTA",
        "check_expiration_date": "5",
        "expiration_date": "130511",
        "valid_expiration_date": true,
        "nationality": "ESP",
        "check_number": "0",
        "method": "black_tophat"
    }
}
```