VLAN Configuration – Cisco Packet Tracer

🇪🇸 Español

Descripción

Práctica de redes realizada en Cisco Packet Tracer, en la que se configura una red local dividida en dos VLAN (Virtual Local Area Network) para segmentar los dispositivos y separar el tráfico de red.

Objetivos

Comprender el funcionamiento de las VLAN.

Crear y configurar dos VLAN en un switch.

Asignar puertos a diferentes VLAN.

Comprobar la conectividad entre dispositivos.

Comprender cómo se realiza la segmentación de una red local.

Herramientas utilizadas

Cisco Packet Tracer

Switches Cisco

Equipos finales (PCs)

CLI de Cisco IOS

Procedimiento

1. Crear las VLAN

Se crean dos VLAN en el switch para separar los dispositivos en diferentes segmentos de red.

enable
configure terminal
vlan 10
name VLAN10
exit
vlan 20
name VLAN20
exit

2. Asignar los puertos

Se configuran los puertos del switch para que pertenezcan a la VLAN correspondiente.

interface range fa0/1-2
switchport mode access
switchport access vlan 10
exit

interface range fa0/3-4
switchport mode access
switchport access vlan 20
exit

3. Verificar la configuración

Se comprueba que las VLAN se hayan creado correctamente y que los puertos estén asignados.

show vlan brief

Resultados

Se consigue segmentar la red local en dos VLAN independientes, permitiendo agrupar dispositivos y separar el tráfico a nivel de capa 2.

Los dispositivos pertenecientes a VLAN diferentes no pueden comunicarse directamente sin una configuración de enrutamiento entre VLAN.

Conocimientos adquiridos

Segmentación de redes mediante VLAN.

Configuración básica de switches Cisco.

Asignación de puertos a VLAN.

Uso de comandos Cisco IOS.

Verificación y resolución de problemas de conectividad.
