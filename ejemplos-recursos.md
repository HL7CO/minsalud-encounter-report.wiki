[< Volver a análisis del escenario](https://github.com/HL7CO/minsalud-encounter-report/wiki/analisis-escenario) | [Inicio](https://github.com/HL7CO/minsalud-encounter-report/wiki/Home) | [Ir a prueba de concepto >](https://github.com/HL7CO/minsalud-encounter-report/wiki/prueba-concepto)

# 3. Ejemplos de recursos

En repositorio se encuetran ejemplos de cada una de los recursos requeridos para representar la información del escenario de interoperabilidad.

Estos ejemplos facilitarán la comprensión del uso de FHIR y la prueba de concepto correspondiente.

No se recomienda el uso en producción de derivaciones de los ejemplos de recursos FHIR asociados a este ejercicio.

En el siguiente enlace, se encuentra un ejemplo del paquete de transmisión (Bundle), que contiene los recursos FHIR de ejemplo para la composición de este escenario, he incluye comentarios que explican su estructura [Ver ejemplo con comentarios](https://github.com/HL7CO/minsalud-encounter-report)


## 3.1. Colecciones de recursos.

Si bien en el diseño de la prueba de concepto solamente se utilizarán instancias de recursos tipo Patient, Practitioner, Organization y Composition, se puede observar que en este último están contenidos otros tipos de recursos necesarios para representar la información requerida.

1. Patient
2. Practitioner
3. Organization
4. Composition
	* AllergyIntolerance
	* Condition
	* Consent
	* Encounter
	* FamilyMemberHistory
	* Medication
	* MedicationRequest
	* Observation
	* ServiceRequest
5. Coverage
6. Bundle

## 3.2 Extensiones de datos

Eventualmente, dentro de un recurso FHIR se requiere representar información adicional que no hace parte de la defición básica de la estructura del recurso.

En este tipo de casos, es posible definir *Extensiones (Extension)* de elementos de dato.

### Ejemplo de extensión en sintaxis XML

```
#!xml
    <extension id="etnia" url="http://fhir.minsalud.gov.co/StructureDefinition/etnia">
        <valueCodeableConcept>
            <coding>
                <system value="http://fhir.minsalud.gov.co/terminologies-systems/etnia"/>
                <code value="6"/>
                <display value="Ninguno de los anteriores"/>
            </coding>
        </valueCodeableConcept>
    </extension>
```


### Ejemplo de extensión en sintaxis JSON

```
#!json
    {
      "id": "etnia",
      "url": "http://fhir.minsalud.gov.co/StructureDefinition/etnia",
      "valueCodeableConcept": {
        "coding": [
          {
            "system": "http://fhir.minsalud.gov.co/terminologies-systems/etnia",
            "code": "6",
            "display": "Ninguno de los anteriores"
          }
        ]
      }
    }
```

Ver información acerca de extensibilidad en la [especificación FHIR](http://hl7.org/fhir/extensibility.html).


## 3.3. Recursos Patient

El recurso **Patient** permite representar la información de una persona (o animal), que desempeña el rol de paciente.

Los elementos de datos en el recurso Patient incluyen información de identificación y demográfica del paciente.

Ver información acerca del recurso **Patient** en la [especificación FHIR](http://hl7.org/fhir/patient.html).

Descargue ejemplos de recursos **Patient** en el [repositorio](https://github.com/HL7CO/minsalud-encounter-report/tree/main/Examples/Patient).

## 3.4. Recursos Practitioner

El recurso **Practitioner** permite representar la información de una persona que desempeña el rol de profesional de la salud, responsable de la atención médica.

Los elementos de datos en el recurso Practitioner incluyen información de identificación, de localización y cualificación del profesinal de la salud.

Dentro de los Practitioners de incluyen: médicos, dentistas, farmacéuticos, asistentes médicos, enfermeras, parteras, nutricionistas, terapeutas, optómetras, paramédicos, técnicos médicos, radiólogos, profesionales de atención domiciliaria, veterinarios, etc.

Ver información acerca del recurso **Practitioner** en la [especificación FHIR](http://hl7.org/fhir/practitioner.html).

Descargue ejemplos de recursos **Practitioner** en el [repositorio](https://github.com/HL7CO/minsalud-encounter-report/tree/main/Examples/Practitioner).

## 3.5. Recursos Organization

El recurso **Organization** permite representar la información de una entidad juridica (empresas, instituciones, compañías, agencias de gobierno, etc).

Los elementos de datos en el recurso Organization incluyen información de identificación, de localización y contactos de una organización.

Ver información acerca del recurso **Organization** en la [especificación FHIR](http://hl7.org/fhir/organization.html).

Descargue ejemplos de recursos **Organization** en el [repositorio](https://github.com/HL7CO/minsalud-encounter-report/tree/main/Examples/Organization).


## 3.6. Recursos Composition

El recurso **Composition** permite representar un conjunto de información relacionada con la atención médica que se reúne en un solo paquete lógico que proporciona una sola declaración coherente de significado, establece su propio contexto.

Una composición es la estructura básica a partir de la cual se construyen los documentos FHIR.

Ver información acerca del recurso **Composition** en la [especificación FHIR](http://hl7.org/fhir/composition.html).

Descargue ejemplos de recursos **Composition** en el [repositorio](https://github.com/HL7CO/minsalud-encounter-report/tree/main/Examples/Composition).

## 3.6.1. Recursos contenidos en el documento

| Recurso  				| Especificación  | Ejemplos       |
|:---------------------	|:---------------:|---------------:|
|AllergyIntolerance		|[Ver especificación FHIR](http://hl7.org/fhir/allergyintolerance.html)|[Ejemplos](https://github.com/HL7CO/minsalud-encounter-report/tree/main/Examples/AllergyIntolerance)|
|Condition				|[Ver especificación FHIR](http://hl7.org/fhir/condition.html)|[Ejemplos](https://github.com/HL7CO/minsalud-encounter-report/tree/main/Examples/Condition)|
|Consent					|[Ver especificación FHIR](http://hl7.org/fhir/consent.html)|[Ejemplos](https://github.com/HL7CO/minsalud-encounter-report/tree/main/Examples/Consent)|
|**Encounter**			|[Ver especificación FHIR](http://hl7.org/fhir/encounter.html)|[Ejemplos](https://github.com/HL7CO/minsalud-encounter-report/tree/main/Examples/Encounter)|
|FamilyMemberHistory	|[Ver especificación FHIR](http://hl7.org/fhir/familymemberhistory.html)|[Ejemplos](https://github.com/HL7CO/minsalud-encounter-report/tree/main/Examples/FamilyMemberHistory)|
|Medication				|[Ver especificación FHIR](http://hl7.org/fhir/medication.html)|[Ejemplos](https://github.com/HL7CO/minsalud-encounter-report/tree/main/Examples/Medication)|
|MedicationRequest		|[Ver especificación FHIR](http://hl7.org/fhir/medicationrequest.html)|[Ejemplos](https://github.com/HL7CO/minsalud-encounter-report/tree/main/Examples/MedicationRequest)|
|Observation				|[Ver especificación FHIR](http://hl7.org/fhir/observation.html)|[Ejemplos](https://github.com/HL7CO/minsalud-encounter-report/tree/main/Examples/Observation)|
|ServiceRequest			|[Ver especificación FHIR](http://hl7.org/fhir/servicerequest.html)|[Ejemplos](https://github.com/HL7CO/minsalud-encounter-report/tree/main/Examples/ServiceRequest)|


## 3.7. Recursos Coverage

El recurso **Coverage** permite representar información de identificadores y descriptores de alto nivel de un plan de seguro o plan de beneficios de seguridad social en salud.

Ver información acerca del recurso **Coverage** en la [especificación FHIR](http://hl7.org/fhir/coverage.html).

Descargue ejemplos de recursos **Coverage** en el [repositorio](https://github.com/HL7CO/minsalud-encounter-report/tree/main/Examples/Coverage).


## 3.8. Recursos Bundle

El recurso **Bundle** es un contenedor para una colección de recursos, con los siguientes fines:

* Devolver un conjunto de recursos que cumplan algunos criterios como parte de una operación del servidor (Búsqueda RESTful).  

* Enviar un conjunto de recursos como parte de un intercambio de mensajes (ver Mensajes).  

* Agrupando un conjunto de recursos autónomos para actuar como una colección intercambiable y persistente con integridad clínica, por ejemplo un documento clínico (ver Documentos).  

* Crear / actualizar / eliminar un conjunto de recursos en un servidor como una sola operación (incluido hacerlo como una sola transacción atómica) (ver Transacciones).  

* Almacenar una colección de recursos

Ver información acerca del recurso **Bundle** en la [especificación FHIR](http://hl7.org/fhir/bundle.html).

Descargue ejemplos de recursos **Bundle** en el [repositorio](https://github.com/HL7CO/minsalud-encounter-report/tree/main/Examples/Bundle).

En el siguiente enlace, se encuentra un ejemplo del paquete de transmisión (Bundle), que contiene los recursos FHIR de ejemplo para la composición de este escenario, he incluye comentarios que explican su estructura [Ver ejemplo con comentarios](https://github.com/HL7CO/minsalud-encounter-report/blob/main/Examples/Bundle/bundle-comentarios.xml)

[< Volver a análisis del escenario](https://github.com/HL7CO/minsalud-encounter-report/wiki/analisis-escenario) | [Inicio](https://github.com/HL7CO/minsalud-encounter-report/wiki/Home) | [Ir a prueba de concepto >](https://github.com/HL7CO/minsalud-encounter-report/wiki/prueba-concepto)