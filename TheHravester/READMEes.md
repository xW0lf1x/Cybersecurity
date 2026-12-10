theHarvester – OSINT & Information Gathering

🇪🇸 Español

1. Descripción

En esta práctica se utiliza theHarvester, una herramienta de OSINT (Open Source Intelligence) diseñada para recopilar información pública relacionada con un dominio o una organización.

Permite obtener información como:

Direcciones de correo electrónico.

Subdominios y nombres de host.

Direcciones IP.

URLs y otros datos relacionados con el objetivo.

La herramienta consulta diferentes fuentes públicas para facilitar la fase inicial de reconocimiento en una auditoría de seguridad.

2. Objetivos

Familiarizarse con la herramienta theHarvester.

Comprender el concepto de OSINT y reconocimiento pasivo.

Recopilar información pública sobre un dominio.

Identificar posibles subdominios y direcciones de correo.

Aprender a guardar y analizar los resultados obtenidos.

3. Entorno y herramientas

Herramienta

Uso

Kali Linux

Sistema operativo de auditoría

theHarvester

Recopilación de información OSINT

Terminal Linux

Ejecución de comandos

4. Procedimiento

4.1. Comprobar la instalación

theHarvester -h

Muestra la ayuda de la herramienta y sus opciones disponibles.

4.2. Realizar una búsqueda

Ejemplo de consulta utilizando fuentes pasivas:

theHarvester -d example.com -b crtsh,certspotter

-d: especifica el dominio que se quiere investigar.

-b: selecciona las fuentes de información que se van a consultar.

crtsh,certspotter: fuentes relacionadas con registros públicos de certificados.

example.com es un dominio reservado para ejemplos. En una práctica real debe sustituirse por un dominio propio o expresamente autorizado.

4.3. Guardar los resultados

theHarvester -d example.com -b crtsh,certspotter -f informe

La opción -f permite guardar los resultados en archivos de informe, incluyendo formatos JSON, JSONL y XML en las versiones actuales.

4.4. Analizar los resultados

Una vez finalizada la búsqueda, se pueden revisar los datos recopilados para identificar:

Correos electrónicos encontrados.

Subdominios asociados al dominio.

Nombres de host.

Direcciones IP y otros datos disponibles.

Fuentes que han proporcionado la información.

5. Resultados

La herramienta permite centralizar información pública procedente de distintas fuentes.

Los resultados concretos dependen del dominio consultado, las fuentes seleccionadas y la disponibilidad de los proveedores. Una búsqueda sin resultados no significa necesariamente que haya fallado.

Resultados obtenidos en mi práctica:

Dominio analizado: [Añadir dominio autorizado]

Fuentes utilizadas: [Añadir fuentes]

Correos electrónicos encontrados: [Añadir resultado]

Subdominios encontrados: [Añadir resultado]

Otros hallazgos: [Añadir resultado]

6. Conocimientos adquiridos

Uso de herramientas OSINT.

Reconocimiento pasivo de dominios.

Identificación de subdominios y correos electrónicos.

Consulta de fuentes públicas de información.

Interpretación y almacenamiento de resultados.

Uso de herramientas de ciberseguridad en Kali Linux.

7. Uso responsable

Esta práctica se realiza con fines educativos y de aprendizaje. Las consultas deben limitarse a dominios propios o sobre los que exista autorización expresa.
