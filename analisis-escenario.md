[< Volver a la página de inicio](https://github.com/HL7CO/minsalud-encounter-report/wiki/Home) | [Ir a ejemplos de recursos >](https://github.com/HL7CO/minsalud-encounter-report/wiki/ejemplos-recursos)

# 2. Análisis del escenario

El punto de partida es un documento (Mayo 2019), que contiene la propuesta inicial (borrador) de un conjunto de variables para la Interoperabilidad de datos de la Historia Clínica (IHC).

Dichas variables son el resultado del diálogo con actores del sector salud realizado a través de mesas de trabajo organizadas por el Ministerio de Salud y Protección Social.

Con el fin refinar el dominio de información y obtener un modelo de datos que pueda ser representado mediante estándares internacionales HL7, es necesario analizar el escenario de interoperabilidad y el conjunto de variables, empleando el Modelo de Información de Referencia - RIM de HL7 (estándar ISO/HL7 27932:2009).

![HL7 RIM](images/RIM_NormativeContent.gif)

## 2.1. Grupos de variables

En el documento inicial, las variables propuestas están dividas en cuatro grupos:

1. Variables de identificación de los usuarios.
2. Variables de contacto con el servicio de salud.
3. Variables de tecnologías en salud.
4. Variables de resultados de valoración clínica y de laboratorio.



### 2.1.1. Variables de identificación de los usuarios

Al analizar el primer grupo de variables, se observa que la información se relaciona principalmente con la clase **Entidad** de tipo *persona*, la cual desempeña el **Rol** de *paciente* y **Participa** como *sujeto* del **Acto médico**.

La mayoría de las variables pueden representarse y registrarse a través del recurso FHIR tipo **Patient**.

En el escenario, también se observa que el recurso **Patient** se relaciona con recursos tpo **Organization** y **Consent**.


### 2.1.2. Variables de contacto con el servicio de salud

Al analizar el segundo grupo de variables, se observa que la información se relaciona principalmente con la clase **Acto** de tipo *encuentro* con el paciente.

La mayoría de las variables pueden representarse y registrarse a través del recurso FHIR tipo **Encounter**.

En **Encuentro** (Encounter) representa el **Acto focal** del dominio que se requiere modelar.

En el escenario, también se observa que el recurso **Encounter** se relaciona con recursos tpo **Organization** y **Patient**, **Practitioner**, **Observation** y **Condition**.

### 2.1.3. Variables de tecnologías en salud

Al analizar el tercer grupo de variables, se observa que la información se relaciona principalmente con la clase **Acto** de tipo *suministro* de *entidades* tipo *medicamentos* u otro tipo de *substancias* o *dispositivos médicos*, para el tratamiento del *paciente*.

La mayoría de las variables pueden representarse y registrarse a través de los recursos FHIR tipo **MedicationRequest** y **SupplyRequest**.

En el escenario, también se observa que los recursos **MedicationRequest** y **SupplyRequest** se relacionan con recursos tpo **Organization** y **Patient**, **Practitioner**, **Medication** y **Encounter**.

### 2.1.4. Variables de resultados de valoración clínica y de laboratorio

Al analizar el cuarto grupo de variables, se observa que la información se relaciona principalmente con la clase **Acto** de tipo *observaciones* y *problemas de salud (condiciones)*, halladas durante el encuentro.

La mayoría de las variables pueden representarse y registrarse a través de los recursos FHIR tipo **Observation** y **Condition**.

En el escenario, también se observa que los recursos **Observation** y **Condition** se relacionan con recursos tpo **Organization** y **Patient**, **Practitioner**, **Encounter**, **AllergyIntolerance**, **FamilyMemberHistory**, etc.



## 2.2. Modelo de artefactos de interoperabilidad

A partir del análisis del escenario de interoperabilidad y el conjunto de variables, empleando el estándar HL7 RIM, se obtiene un Modelo de Información Refinado de Mensajes (R-MIM) que contiene aquellas clases y asociaciones necesarias para representar los artefactos de interoperabilidad que van a utilizarse en el escenario.

Si bien, el estándar HL7 RIM está implicito en las clases que se representan a través de recursos FHIR, el proceso de análisis garantiza que los modelos derivados sean consistentes.

### 2.2.1. Modelo inicial

El siguiente diagrama R-MIM, representa un modelo inicial de la información que se requiere representar a través de recursos HL7 FHIR.

En el modelo, el acto focal está representado por un **Encuentro (Encounter)** y en él se observan las participaciones de las Entidades que desempeñan roles de *Paciente (Patient)*, *Profesional de la salud (Practitioner)* y las *Organizaciones (Organization)* que enmarcan el escenario.

En el modelo también se observa la relación del **Encuentro** con diversos **Actos** de tipo *Observación (Observation)*, *Problema/Condición de salud (Condition)*, *Solicitud de medicamentos (MedicationRequest)* y *Solicitud de suministros (SupplyRequest)*.

![RMIM - 1](images/RMIM-1.png)

### 2.2.1. Modelo de documento

A partir del modelo inicial y luego de un análisis más detallado se infiere que al tratarse de un reporte regulatorio de tipo clínico, puede representarse como un documento FHIR.

Para tal fin se utilizará un recurso tipo **Composition**, cuyas *Secciones (Section)* correspondan a los conjuntos de datos del requerimiento y cuyas entradas correspondan a instancias de recursos FHIR.
Esto facilita la compatibilidad y trasformación en documentos tipo *HL7 CDA R2*.

El siguiente diagrama R-MIM, representa un segundo modelo de la información que se requiere representar a través de recursos HL7 FHIR.

![RMIM - 1](images/RMIM-2.png)

## 2.3. Estructura de los recursos

Un recurso FHIR es una unidad de información que contiene un conjunto de elementos de datos estructurados, para representar un concepto de salud.

Dichos recursos se clasifican en tipos de recursos, de acuerdo a la información que se quiere representar para intercambiar y / o almacenar.

Los recursos de pueden agrupar, con el fin de resolver una amplia gama de problemas relacionados con la atención médica, tanto clínicos como administrativos.

Ver información acerca de los Recursos en la [especificación FHIR](http://hl7.org/fhir/resource.html).

Ver información acerca de los tipos de Recursos disponibles en la [especificación FHIR](http://hl7.org/fhir/resourcelist.html).

En el modelo de los artefactos de interoperabilidad, descritos en el numeral 2.2 de la presente wiki, se destacan dos tipos de recursos:

1. El recurso Composition.
2. Los recursos independientes.

### 2.3.1. Recurso Composition

Es el recurso principal del escenario (acto focal).

Su estructura está compuesta por un conjunto de elementos de dato de identificación, clasificación y relación con otros recursos (metadatos), y cuatro (4) secciones, que corresponden a los grupos de variables propuestas.

Se infiere que en el escenario propuesto, toda la información será tratada como un solo bloque de elementos de dato que representan un encuentro de salud.

Por esta razón, la mayoría de recursos se encuentran autocontenidos en la composición

### 2.3.2. Recursos independientes

Se infiere que en el escenario propuesto, existen algunos tipos de recursos que participan en múltiples encuentros.

Por razones facilitar la búsqueda e intercambio de recursos, se recomienda que las instancias de estos tipos de recursos se almacenen en forma independiente de los recursos tipo Composition:

1. Patient.
2. Organization.
3. Practitioner.

## 2.4. Formatos XML o JSON

La especificación del estándar HL7 FHIR define que para escenarios reales de intercambio los recursos se pueden representar en diversos formatos:

* XML
* JSON
* Turtle (RDF)

Si bien XML y JSON son los formatos más frecuentemente utilizados por los implementadores, la especificación a futuro podría incluir representaciones en otros formatos.

Más información acerca de [XML](https://es.wikipedia.org/wiki/Extensible_Markup_Language).

Ver información acerca del uso del formato XML en la [especificación FHIR](http://hl7.org/fhir/xml.html).

Más información acerca de [JSON](https://es.wikipedia.org/wiki/JSON).

Ver información acerca del uso del formato XML en la [especificación FHIR](http://hl7.org/fhir/json.html).

[< Volver a la página de inicio](https://github.com/HL7CO/minsalud-encounter-report/wiki/Home) | [Ir a ejemplos de recursos >](https://github.com/HL7CO/minsalud-encounter-report/wiki/ejemplos-recursos)