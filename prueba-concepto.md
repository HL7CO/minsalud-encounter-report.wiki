[< Volver a ejemplos de recursos](https://github.com/HL7CO/minsalud-encounter-report/wiki/ejemplos-recursos) | [Inicio](https://github.com/HL7CO/minsalud-encounter-report/wiki/Home) | [Ir a recomendaciones >](https://github.com/HL7CO/minsalud-encounter-report/wiki/recomendaciones)


# 4. Prueba de concepto

Para realizar esta prueba de concepto, de conformidad con el estándar HL7 FHIR, se requiere dos componentes de la especificación:

1. El uso de recursos FHIR.
2. El uso del modelo de intercambio de recursos API FHIR.

## 4.1. API FHIR

FHIR® se describe a menudo como una especificación 'RESTful’ para definir una API, cuyas operaciones e interacciones de recursos han sido diseñadas para el sector salud.

FHIR se basa en el paradigma de arquitectura de interoperabilidad ROA (Resource Oriented Architecture).

La implementación de una API FHIR, a menudo se hace empleando un tipo de plataforma de software denominada CDR (Repositorio de Datos Clínicos), capaz de soportar interacciones de recursos FHIR (FHIR System). Esta es una estrategia informática que consiste en contar con una capa de abstracción de la interoperabilidad con un con propósito exclusivo de intercambio.

Ver información acerca de **RESTful API** en la [especificación FHIR](http://hl7.org/fhir/http.html).

## 4.2. Herramientas de software

Además de los ejemplos disponibles en el repositorio, serán necesarias las siguientes herramientas.

1. Un CDR FHIR Systema disponible para pruebas.
2. Un editor de código.
3. Una herramienta de software API Testing.

### 4.2.1. SmileCDR

SmileCDR es una plataforma FHIR System, que permite almacenar e intercambiar recursos FHIR.

![SmileCDR](images/smilecdr.png)

Sitio web: <https://smilecdr.com>

La URL de pruebas para FHIR R4 es: <https://try.smilecdr.com/baseR4/>

### 4.2.2. Atom

Puede utilizar su editor de preferido (ej: Visual Studio o VS Code).

Atom es un editor de código, multiplataforma, bajo licencia MIT (free software).

Soporta adecuadamente lenguajes XML y JSON, entre muchos otros.

![Atom](images/Atom.png)

Sitio web: <https://atom.io>

URL de descarga: <https://atom.io/download/>

### 4.2.3. Postman

Es un software para realizar pruebas API.

![Atom](images/Postman.png)

Sitio web: <https://www.getpostman.com>

URL de descarga: <https://www.getpostman.com/downloads/>


## 4.3. Uso básico de API FHIR®

Utilizando los ejemplos disponibles en el repositorio, SmileCDR como servidor API FHIR y Postman como cliente de pruebas API, realizaremos las siguientes interacciones de creación y consulta de recursos:

### Crear el recurso correspondiente a la organización prestadora

```
[POST] o [PUT] https://try.smilecdr.com/baseR4/Organization/codHabPreSalud-1100199991
```

Envío del recurso:  

![Atom](images/API-test-1.png)

Respuesta del servidor:

![Atom](images/API-test-2.png)

Visualización del sergmento narrativo del recurso:

![Atom](images/API-test-3.png)


### Comprobar la existencia del recurso

```
[GET] https://try.smilecdr.com/baseR4/Organization/codHabPreSalud-1100199991
```

![Atom](images/API-test-4.png)

Respuesta del servidor:

![Atom](images/API-test-5.png)

### Crear y comprobar recursos correspondientes a otras organizaciones

```
[PUT] y [GET] https://try.smilecdr.com/baseR4/Organization/codAdminSalud-EPS1000
```

### Crear y comprobar recursos correspondientes a profesionales de la salud

```
[PUT] y [GET] https://try.smilecdr.com/baseR4/Practitioner/rethus-cc759836522H
```


### Crear y comprobar el recurso correspondiente al paciente

```
[PUT] y [GET] https://try.smilecdr.com/baseR4/Patient/17b87319-eefc-4a61-ad9f-6dc6ec6be16e
```

### Crear y comprobar el recurso correspondiente a la cobertura de salud del paciente

```
[PUT] y [GET] https://try.smilecdr.com/baseR4/Coverage/0f8f68d2-583a-477f-869f-e47ff35d95bd
```

### Crear y comprobar el recurso correspondiente a la composición (documento)

```
[PUT] y [GET] https://try.smilecdr.com/baseR4/Composition/8371c461-c9fa-4462-8452-9ce2f6ddd022
```

### Crear y comprobar el recurso correspondiente a la composición (documento) empleando un Bundle

```
[PUT] y [GET] https://try.smilecdr.com/baseR4/Bundle/b093aec5-d8e6-4e99-b9f6-2408abb1b043
```

## 4.4. Algunas operaciones API FHIR®

Ver información acerca de **Operaciones RESTful API** en la [especificación FHIR](http://hl7.org/fhir/operations.html).


### Consulta por nombre:

```
[GET] https://try.smilecdr.com/baseR4/Patient?name=Jorge
```

### Consulta por identificación:

```
[GET] https://try.smilecdr.com/baseR4/Patient?identifier=1029384756K
```

### Consulta compuesta:

```
[GET] https://try.smilecdr.com/baseR4/Patient?identifier=1029384756K&name=Jorge, Carlos
```

### Operación $everything:

```
[GET] https://try.smilecdr.com/baseR4/Patient/17b87319-eefc-4a61-ad9f-6dc6ec6be16e/$everything
```

### Búsqueda de composiciones (documentos):

```
[GET] https://try.smilecdr.com/baseR4/Composition?subject=Patient/17b87319-eefc-4a61-ad9f-6dc6ec6be16e&_sort=date
```


### Solicitud de recurso en formato XML:

```
[GET] https://try.smilecdr.com/baseR4/Patient/17b87319-eefc-4a61-ad9f-6dc6ec6be16e?_format=xml
```

[< Volver a ejemplos de recursos](https://github.com/HL7CO/minsalud-encounter-report/wiki/ejemplos-recursos) | [Inicio](https://github.com/HL7CO/minsalud-encounter-report/wiki/Home) | [Ir a recomendaciones >](https://github.com/HL7CO/minsalud-encounter-report/wiki/recomendaciones)
