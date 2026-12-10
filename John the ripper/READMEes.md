🇪🇸 Español

📌 Descripción

Práctica de ciberseguridad centrada en la auditoría de contraseñas mediante John the Ripper, una herramienta utilizada para comprobar la resistencia de contraseñas almacenadas mediante hashes.

El objetivo fue realizar un ataque por diccionario (Dictionary Attack) sobre un conjunto de hashes proporcionados en un entorno de laboratorio controlado, identificando y recuperando contraseñas débiles.

Durante la práctica se trabajó con diferentes formatos de almacenamiento de contraseñas: MD5crypt, SHA-256crypt y SHA-512crypt.

🎯 Objetivos

Familiarizarse con John the Ripper.

Comprender el funcionamiento de los ataques por diccionario.

Identificar diferentes formatos de hashes.

Auditar contraseñas mediante diccionarios.

Diferenciar entre MD5crypt, SHA-256crypt y SHA-512crypt.

Interpretar los resultados obtenidos durante el proceso.

Gestionar archivos y directorios desde la terminal de Linux.

🛠️ Herramientas y tecnologías

Herramienta

Descripción

Kali Linux

Sistema operativo utilizado para la auditoría.

John the Ripper

Herramienta de auditoría y recuperación de contraseñas.

VirtualBox

Entorno de virtualización.

Terminal Linux

Administración mediante línea de comandos.

Wordlist

Diccionario de posibles contraseñas.

🔍 Desarrollo de la práctica

1. Preparación del entorno

Inicio de Kali Linux en VirtualBox.

Configuración de una carpeta compartida entre el sistema anfitrión y la máquina virtual.

Comprobación de los archivos necesarios.

Creación de un directorio de trabajo personal.

2. Organización de archivos

Se utilizaron dos archivos principales:

hashes.txt: contiene los hashes de las contraseñas que se van a auditar.

diccionario.txt: contiene las posibles contraseñas utilizadas durante el ataque.

Los archivos se copiaron a un directorio de trabajo dentro del sistema Kali Linux para facilitar su gestión y evitar posibles problemas de permisos.

3. Auditoría mediante ataque por diccionario

Se utilizó John the Ripper para probar las palabras del diccionario contra los hashes proporcionados.

MD5crypt:

john --wordlist=./diccionario.txt ./hashes.txt

SHA-256crypt:

john --format=sha256crypt --wordlist=./diccionario.txt ./hashes.txt

SHA-512crypt:

john --format=sha512crypt --wordlist=./diccionario.txt ./hashes.txt

4. Visualización de resultados

Se utilizó el parámetro --show para consultar las contraseñas recuperadas.

john --show --format=md5crypt ./hashes.txt

john --show --format=sha256crypt ./hashes.txt

john --show --format=sha512crypt ./hashes.txt

Para consultar todos los resultados:

john --show ./hashes.txt

📊 Resultados obtenidos

Durante la práctica se consiguieron recuperar los ocho hashes proporcionados mediante el ataque por diccionario.

Formato

Identificador

Resultado

MD5crypt

$1$

2/2 recuperados

SHA-256crypt

$5$

2/2 recuperados

SHA-512crypt

$6$

4/4 recuperados

Total



8/8 recuperados

📚 Conocimientos adquiridos

Uso práctico de John the Ripper.

Ejecución de ataques por diccionario.

Identificación de diferentes formatos de hashes.

Funcionamiento de MD5crypt, SHA-256crypt y SHA-512crypt.

Comprensión del concepto de salt (sal).

Interpretación de resultados y sesiones de John the Ripper.

Administración de archivos y directorios en Linux.

Uso de comandos de terminal para la auditoría de contraseñas.

⚠️ Entorno de pruebas

Todas las pruebas se realizaron en un entorno de laboratorio controlado con fines educativos.

La práctica se centró exclusivamente en la auditoría de hashes proporcionados, sin interactuar con sistemas externos ni cuentas reales.
