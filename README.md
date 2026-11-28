# Ontología EDINT de Tráfico de Vehículos en las Ciudades

[![Documentación](https://img.shields.io/badge/documentaci%C3%B3n-edint.es-blue)](https://edint.es/def/trafico)
![Prefijo](https://img.shields.io/badge/prefijo-edinttraf-informational)
[![Licencia](https://img.shields.io/badge/licencia-CC%20BY--SA%204.0-lightgrey)](LICENSE)

La ontología de Tráfico representa los datos de medición del tráfico de vehículos de una ciudad así como las incidencias planificadas y no planificadas que pueden ocurrir. Incluye también las observaciones de control de velocidad y acceso de vehículos específicos.

## Propósito y alcance de la ontología (Purpose and scope of the ontology)

El propósito de esta ontología es el de proporcionar un vocabulario común para la representación de datos principales de las mediciones de tráfico en las ciudades tales como la intensidad, densidad, ocupación etc., así como mediciones de control que se hacen sobre vehículos específicos tales como la velocidad y el control de acceso. Además se representan los datos de las incidencias de tráfico planificadas y no planificadas y su geolocalización.

## Prefijo y espacio de nombres de la ontología (Prefix and namespace of the ontology)

El prefijo de esta ontología es `edinttraf` y se publica bajo el espacio de nombres https://edint.es/def/trafico#

## Modelo conceptual de la ontología (Ontology conceptual model)

![Diagrama del modelo conceptual de sensores de tráfico](diagrams/diagrama-conceptual-sensors.png)

![Diagrama del modelo conceptual de incidencias de tráfico](diagrams/diagrama-conceptual-incidence.png)

## Estructura del repositorio (Repository structure)

El repositorio contiene las siguientes carpetas

| Carpeta                  | Descripción                                                                                                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **diagrams/**      | Contiene diagramas y otros recursos que representan el modelo conceptual de la ontología (por ejemplo, jerarquías de clases, relaciones).                                    |
| **documentation/** | Contiene la documentación de la ontología y artefactos relacionados en formato HTML o dirigida a usuarios.                                                                   |
| **kos/**           | Contiene la implementación de vocabularios controlados o KOS, generalmente implementaciones SKOS en RDF.                                                                      |
| **ontology/**      | Contiene los archivos de implementación de la ontología en formatos como .owl, .rdf, .ttl o .jsonld                                                                          |
| **requirements/**  | Contiene todos los documentos utilizados para definir los requisitos de la ontología: ejemplos de datos, preguntas de competencia, requisitos funcionales, casos de uso, etc. |
| **resources/**     | Incluye los logos del proyecto.                                                                                                                                                |
| **shapes/**        | Contiene las restricciones SHACL utilizadas para validar datos respecto a la ontología.                                                                                         |

## Relación con ontologías anteriores (Relationship with previous ontologies)

Esta ontología sustituye a la ontología `http://vocab.ciudadesabiertas.es/def/transporte/trafico`, desarrollada en el proyecto Ciudades Abiertas (repositorio [CiudadesAbiertas/vocab-transporte-trafico](https://github.com/CiudadesAbiertas/vocab-transporte-trafico)). La ontología anterior está deprecada: sus ficheros la marcan con `owl:deprecated` e indican, término a término, el término de esta ontología que lo sustituye (`dcterms:isReplacedBy`) o el más próximo (`rdfs:seeAlso`). Su URI se mantiene por compatibilidad, pero los datos nuevos deben usar esta ontología.

Las correspondencias entre ambas ontologías están en [`alignments/ontologia-anterior.ttl`](alignments/ontologia-anterior.ttl) (`skos:exactMatch` para equivalencias exactas y `skos:closeMatch` para aproximadas).

*This ontology supersedes the deprecated ontology `http://vocab.ciudadesabiertas.es/def/transporte/trafico`; the old one keeps its IRIs for backwards compatibility.*

## Mantenimiento del proyecto (Project maintenance)

Para manejar las incidencias o mejoras sugeridas con respecto a la ontología, recomendamos seguir las guías proporcionadas en ([Issues Management](./ISSUES.md)) para generar una incidencia.

## Financiación (Funding)

Esta ontología ha sido desarrollada en el contexto del Espacio de Datos para las Infraestructuras Urbanas Inteligentes ([EDINT](https://edint.es/)).

![Logos](./resources/EDINT_UE_V-Color.png)
