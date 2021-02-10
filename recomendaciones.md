[< Volver a prueba de concepto](https://github.com/HL7CO/minsalud-encounter-report/wiki/prueba-concepto) | [Inicio](https://github.com/HL7CO/minsalud-encounter-report/wiki/Home)
# 5. Recomendaciones

Antes de replicar el ejercicio para uso en producción...

## 5.1. Diseño

No se recomienda el uso en producción de derivaciones de los ejemplos de recursos FHIR asociados a este ejercicio.  

Será necesario un análisis más detallado del escenario de interoperabilidad, prácticas, requisitos, regulaciones, factibilidad y elementos de dato, necesarios para definir un perfil que adapte los recursos FHIR al caso particular.  

Se recomienda realizar un HIE JAD Camp de entre 16 y 24 horas, para analizar y diseñar el caso en forma consensual con los interesados.  

## 5.2. Construcción de perfiles

Como resultado de la fase de diseño (HIE JAD Camp), se obtendrá una descripción de cómo utilizar los recursos FHIR, sus elementos y restricciones, así como las características de API, para responder a los requerimientos del proyecto y su implementación, permitiendo determinar reglas de uso sobre:

* Qué elementos de recursos se usan o no.

* Qué elementos adicionales se agregan que no forman parte de la especificación base (FHIR).  

* Qué terminologías se usan en elementos particulares.  

* Qué y cómo se usan las funciones de API.  

* Qué alcance de uso geográfico y jurisdicción tiene (regional, nacional o internacional)

Dichas reglas y restricciones se documentan en guías de implementación comprensibles y disponibles para los implementadores / desarrolladores. (markdown, repositorios git, etc.).  

Para su puesta en producción, se debe desarrollar uno o más recursos FHIR de conformidad para el perfilamiento (StructureDefinition), que contengan el conjunto de definiciones de elementos de datos y sus reglas de uso asociadas.

Las ontologías, terminologías o enumeraciones e conceptos a utilizar dentro del perfil, deben incluirse en la documentación.  

Para su puesta en producción, se debe desarrollar uno o más recursos FHIR de terminología que contengan la declaración, descripción y conjunto de valores a utilizar.  

Para los elementos de dato adicionales, que no forman parte de la especificación FHIR, se requerirá generar los recursos de conformidad para la extensión de elementos correspondientes.  

## 5.3. Prueba de concepto

Una vez definidos y documentados los perfiles FHIR, necesarios para el proyecto es posible realizar una prueba de concepto que involucre a múltiples actores del escenario de interoperabilidad.  

Se recomienda realizar un HIE DEV Camp de entre 24 y 40 horas, para el desarrollo y pruebas prácticas de uso de FHIR en el proyecto.  

Se recomienda la participación de los responsables de la plataforma de interoperabilidad del estado (X-Road).  

Este evento puede considerarse una primera parte de un FHIR® Connectathon.

## 5.4. FHIR® Connectathon

Es un evento de dos días, que brinda la oportunidad para que los implementadores y desarrolladores demuestren de manera práctica el uso de FHIR y la conectividad de su software en el escenario propuesto.  

La participación exitosa en las pruebas realizadas durante el connectathon pueden dar pié a obtener declaraciones de conformidad de software.  

Se recomienda la participación de los responsables de la plataforma de interoperabilidad del estado (X-Road).


[< Volver a prueba de concepto](https://github.com/HL7CO/minsalud-encounter-report/wiki/prueba-concepto) | [Inicio](https://github.com/HL7CO/minsalud-encounter-report/wiki/Home)
