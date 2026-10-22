# Fase 2: configuración de Occidente y Norte (Integrante 2)

Actualización: 22 de octubre de 2026.

## 1. Alcance y estado de la evidencia

Este documento registra la configuración de la fase que el integrante 2 reporta haber implementado, incorporando las correcciones acordadas durante el procedimiento. Los bloques son la configuración de referencia de esa implementación, no una exportación de `show running-config` del archivo Packet Tracer. No se ha auditado el `.pkt` ni se han recibido resultados finales de vecinos, pings o conmutación de Norte; esos resultados permanecen pendientes de evidencia.

Se conservan expresamente los nombres **Analisis** y **Legal** en Norte, además de **Auditoria**. Los rótulos Aprobaciones y Monitoreo de la imagen de referencia corresponden, respectivamente, a Analisis y Legal; deben alinearse las etiquetas visuales con estos nombres definitivos.

- Occidente: R-Occidente (2911), SW-1 y SW-2 (2960), cuatro VLAN y 28 PCs.
- Norte: R-Norte (2911), SW-3/SW-4/SW-5 (2960), tres VLAN y 21 PCs.
- Backbone: adiciones en R-CORE2 y R-CORE3, conservando la configuración de las fases anteriores.
- **No existe ni se necesita SW-0 en Occidente.** La propuesta inicial con tres switches fue sustituida por los dos switches reales.

### Corrección del error VTP

La salida de `show version` del dispositivo temporalmente llamado SW-0 identificó un Cisco 2911. El error de `vtp domain bantech34` ocurrió porque se estaba aplicando el bloque del switch sobre R-Occidente. El nombre debe ser R-Occidente; VTP se configura en los 2960 SW-1/SW-2. Que el router simulado responda a `show vtp status` no demuestra que admita los comandos del switch en configuración global.

## 2. Direccionamiento

| Sede | VLAN | Nombre | Demanda de hosts | Red | Máscara | Gateway | Siete PCs |
|---|---:|---|---:|---|---|---|---|
| Occidente | 13 | Cajas | 45 | `192.168.13.0/26` | `255.255.255.192` | `192.168.13.1` | `192.168.13.2` a `192.168.13.8` |
| Occidente | 23 | Asesores | 30 | `192.168.23.0/26` | `255.255.255.192` | `192.168.23.1` | `192.168.23.2` a `192.168.23.8` |
| Occidente | 33 | Gerencia | 10 | `192.168.33.0/28` | `255.255.255.240` | `192.168.33.1` | `192.168.33.2` a `192.168.33.8` |
| Occidente | 43 | Seguridad | 12 | `192.168.43.0/28` | `255.255.255.240` | `192.168.43.1` | `192.168.43.2` a `192.168.43.8` |
| Norte | 53 | Analisis | 50 | `192.168.53.0/26` | `255.255.255.192` | `192.168.53.1` | `192.168.53.2` a `192.168.53.8` |
| Norte | 63 | Auditoria | 25 | `192.168.63.0/27` | `255.255.255.224` | `192.168.63.1` | `192.168.63.2` a `192.168.63.8` |
| Norte | 73 | Legal | 14 | `192.168.73.0/27` | `255.255.255.224` | `192.168.73.1` | `192.168.73.2` a `192.168.73.8` |

Las máscaras consideran la demanda del enunciado más una dirección para el gateway: Asesores requiere /26 para 30 PCs más gateway, y Legal /27 para 14 PCs más gateway. Las siete PCs por área son la representación mínima de la simulación; la capacidad IP no implica que ya existan puertos físicos para toda la demanda.

En cada PC: Desktop > IP Configuration > Static. Asignar una IP distinta del intervalo, máscara de su VLAN y gateway `.1`. DNS no es necesario para las pruebas por IP. No se configuró DHCP como parte de este procedimiento.

| Enlace | Red / máscara | Extremo Core | Extremo sede |
|---|---|---|---|
| R-CORE2 - R-Occidente | `10.0.3.0/30`, `255.255.255.252` | Gi0/1: `10.0.3.1` | Gi0/0: `10.0.3.2` |
| R-CORE3 - R-Norte | `10.0.3.4/30`, `255.255.255.252` | Gi0/1: `10.0.3.5` | Gi0/0: `10.0.3.6` |

Estos enlaces se incorporan al esquema documentado sin superponerse con las redes anteriores `10.0.0.x`, `10.0.1.x` y `10.0.2.x`.

## 3. Cableado, puertos y roles

| Equipo / puerto | Destino | Función / VLAN | Procedencia |
|---|---|---|---|
| SW-1 Gi0/1 | R-Occidente Gi0/1 | Trunk 13,23,33,43 | Confirmado por el integrante 2 |
| SW-1 Gi0/2 | SW-2 Gi0/1 | Trunk 13,23,33,43 | Confirmado por el integrante 2 |
| SW-1 Fa0/1-7 | PCs Cajas | Access 13 | Confirmado por el integrante 2 |
| SW-1 Fa0/8-14 | PCs Asesores | Access 23 | Rango corregido para evitar solapamiento de Fa0/7; cotejar cableado |
| SW-2 Fa0/1-7 | PCs Gerencia | Access 33 | Asignación de la guía; puertos no confirmados individualmente |
| SW-2 Fa0/8-14 | PCs Seguridad | Access 43 | Asignación de la guía; puertos no confirmados individualmente |
| SW-3 Fa0/24 | R-Norte Gi0/1 | Trunk 53,63,73 | Documentación de fase 1 |
| SW-3 Gi0/1 | SW-4 Gi0/1 | Trunk 53,63,73 | Documentación de fase 1 |
| SW-3 Gi0/2 | SW-5 Gi0/1 | Trunk 53,63,73 | Documentación de fase 1 |
| SW-4 Gi0/2 | SW-5 Gi0/2 | Trunk 53,63,73 | Documentación de fase 1 |
| SW-3 Fa0/1-7 | PCs Analisis | Access 53 | Asignación de la guía; cotejar cableado |
| SW-4 Fa0/1-7 | PCs Auditoria | Access 63 | Asignación de la guía; cotejar cableado |
| SW-5 Fa0/1-7 | PCs Legal | Access 73 | Asignación de la guía; cotejar cableado |

SW-1 es principal y servidor VTP; SW-2 es cliente. Ambos usan dominio `bantech34`, contraseña `cisco` y versión 2. En Norte se crean las VLAN localmente con VTP transparente. SW-3 es raíz Rapid PVST+ (prioridad 4096), SW-4 secundaria (8192) y SW-5 tiene prioridad 12288 para las tres VLAN.

## 4. Configuración agrupada por equipo

Los bloques reflejan el procedimiento final. En equipos ya configurados, cotejar antes de reaplicar. Los bloques del Core son adiciones: no borran ni sustituyen RIP/OSPF, interfaces ni rutas de las otras fases. Verificar los puertos pendientes de confirmación de la tabla anterior antes de copiar los bloques de acceso.

### SW-1

```cisco
enable
configure terminal
hostname SW-1
vtp domain bantech34
vtp password cisco
vtp version 2
vtp mode server
vlan 13
 name Cajas
exit
vlan 23
 name Asesores
exit
vlan 33
 name Gerencia
exit
vlan 43
 name Seguridad
exit
spanning-tree mode rapid-pvst
spanning-tree vlan 13,23,33,43 priority 4096
interface GigabitEthernet0/1
 description TRUNK_A_R-OCCIDENTE
 switchport mode trunk
 switchport trunk allowed vlan 13,23,33,43
 no shutdown
exit
interface GigabitEthernet0/2
 description TRUNK_A_SW-2
 switchport mode trunk
 switchport trunk allowed vlan 13,23,33,43
 no shutdown
exit
interface range FastEthernet0/1 - 7
 description PCS_CAJAS
 switchport mode access
 switchport access vlan 13
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit
interface range FastEthernet0/8 - 14
 description PCS_ASESORES
 switchport mode access
 switchport access vlan 23
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit
end
write memory
show vtp status
show vlan brief
show interfaces trunk
```

### SW-2

```cisco
enable
configure terminal
hostname SW-2
vtp domain bantech34
vtp password cisco
vtp version 2
vtp mode client
spanning-tree mode rapid-pvst
spanning-tree vlan 13,23,33,43 priority 8192
interface GigabitEthernet0/1
 description TRUNK_A_SW-1
 switchport mode trunk
 switchport trunk allowed vlan 13,23,33,43
 no shutdown
exit
interface range FastEthernet0/1 - 7
 description PCS_GERENCIA
 switchport mode access
 switchport access vlan 33
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit
interface range FastEthernet0/8 - 14
 description PCS_SEGURIDAD
 switchport mode access
 switchport access vlan 43
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit
end
write memory
show vtp status
show vlan brief
show interfaces trunk
```

En SW-2, las VLAN se aprenden desde SW-1 por VTP. No se crean manualmente en el cliente. Los 2960 no requieren el comando `switchport trunk encapsulation dot1q`. PortFast y BPDU Guard se aplican solo a los puertos de PCs.

### SW-3

```cisco
enable
configure terminal
hostname SW-3
vtp mode transparent
vlan 53
 name Analisis
exit
vlan 63
 name Auditoria
exit
vlan 73
 name Legal
exit
spanning-tree mode rapid-pvst
spanning-tree vlan 53,63,73 priority 4096
interface FastEthernet0/24
 description TRUNK_A_R-NORTE
 switchport mode trunk
 switchport trunk allowed vlan 53,63,73
 no shutdown
exit
interface GigabitEthernet0/1
 description TRUNK_A_SW-4
 switchport mode trunk
 switchport trunk allowed vlan 53,63,73
 no shutdown
exit
interface GigabitEthernet0/2
 description TRUNK_A_SW-5
 switchport mode trunk
 switchport trunk allowed vlan 53,63,73
 no shutdown
exit
interface range FastEthernet0/1 - 7
 description PCS_ANALISIS
 switchport mode access
 switchport access vlan 53
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit
end
write memory
show vlan brief
show interfaces trunk
show spanning-tree vlan 53
```

### SW-4

```cisco
enable
configure terminal
hostname SW-4
vtp mode transparent
vlan 53
 name Analisis
exit
vlan 63
 name Auditoria
exit
vlan 73
 name Legal
exit
spanning-tree mode rapid-pvst
spanning-tree vlan 53,63,73 priority 8192
interface GigabitEthernet0/1
 description TRUNK_A_SW-3
 switchport mode trunk
 switchport trunk allowed vlan 53,63,73
 no shutdown
exit
interface GigabitEthernet0/2
 description TRUNK_A_SW-5
 switchport mode trunk
 switchport trunk allowed vlan 53,63,73
 no shutdown
exit
interface range FastEthernet0/1 - 7
 description PCS_AUDITORIA
 switchport mode access
 switchport access vlan 63
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit
end
write memory
show vlan brief
show interfaces trunk
show spanning-tree vlan 63
```

### SW-5

```cisco
enable
configure terminal
hostname SW-5
vtp mode transparent
vlan 53
 name Analisis
exit
vlan 63
 name Auditoria
exit
vlan 73
 name Legal
exit
spanning-tree mode rapid-pvst
spanning-tree vlan 53,63,73 priority 12288
interface GigabitEthernet0/1
 description TRUNK_A_SW-3
 switchport mode trunk
 switchport trunk allowed vlan 53,63,73
 no shutdown
exit
interface GigabitEthernet0/2
 description TRUNK_A_SW-4
 switchport mode trunk
 switchport trunk allowed vlan 53,63,73
 no shutdown
exit
interface range FastEthernet0/1 - 7
 description PCS_LEGAL
 switchport mode access
 switchport access vlan 73
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
exit
end
write memory
show vlan brief
show interfaces trunk
show spanning-tree vlan 73
```

### R-Occidente

```cisco
enable
configure terminal
hostname R-Occidente
interface GigabitEthernet0/0
 description ENLACE_A_R-CORE2
 ip address 10.0.3.2 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 description TRUNK_A_SW-1
 no ip address
 no shutdown
exit
interface GigabitEthernet0/1.13
 description GATEWAY_CAJAS
 encapsulation dot1Q 13
 ip address 192.168.13.1 255.255.255.192
exit
interface GigabitEthernet0/1.23
 description GATEWAY_ASESORES
 encapsulation dot1Q 23
 ip address 192.168.23.1 255.255.255.192
exit
interface GigabitEthernet0/1.33
 description GATEWAY_GERENCIA
 encapsulation dot1Q 33
 ip address 192.168.33.1 255.255.255.240
exit
interface GigabitEthernet0/1.43
 description GATEWAY_SEGURIDAD
 encapsulation dot1Q 43
 ip address 192.168.43.1 255.255.255.240
exit
router eigrp 34
 no auto-summary
 passive-interface default
 no passive-interface GigabitEthernet0/0
 network 10.0.3.0 0.0.0.3
 network 192.168.13.0 0.0.0.63
 network 192.168.23.0 0.0.0.63
 network 192.168.33.0 0.0.0.15
 network 192.168.43.0 0.0.0.15
exit
ip route 0.0.0.0 0.0.0.0 10.0.3.1
end
write memory
show ip interface brief
show ip eigrp neighbors
show ip route
```

### R-Norte

```cisco
enable
configure terminal
hostname R-Norte
interface GigabitEthernet0/0
 description ENLACE_A_R-CORE3
 ip address 10.0.3.6 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 description TRUNK_A_SW-3
 no ip address
 no shutdown
exit
interface GigabitEthernet0/1.53
 description GATEWAY_ANALISIS
 encapsulation dot1Q 53
 ip address 192.168.53.1 255.255.255.192
exit
interface GigabitEthernet0/1.63
 description GATEWAY_AUDITORIA
 encapsulation dot1Q 63
 ip address 192.168.63.1 255.255.255.224
exit
interface GigabitEthernet0/1.73
 description GATEWAY_LEGAL
 encapsulation dot1Q 73
 ip address 192.168.73.1 255.255.255.224
exit
router ospf 1
 passive-interface default
 no passive-interface GigabitEthernet0/0
 network 10.0.3.4 0.0.0.3 area 0
 network 192.168.53.0 0.0.0.63 area 0
 network 192.168.63.0 0.0.0.31 area 0
 network 192.168.73.0 0.0.0.31 area 0
exit
end
write memory
show ip interface brief
show ip ospf neighbor
show ip route
```

### R-CORE2: adiciones para Occidente

```cisco
enable
configure terminal
interface GigabitEthernet0/1
 description ENLACE_A_R-OCCIDENTE
 ip address 10.0.3.1 255.255.255.252
 no shutdown
exit
router eigrp 34
 no auto-summary
 passive-interface default
 no passive-interface GigabitEthernet0/1
 network 10.0.3.0 0.0.0.3
exit
router ospf 1
 network 10.0.3.0 0.0.0.3 area 0
 passive-interface GigabitEthernet0/1
 redistribute eigrp 34 subnets
exit
end
write memory
show ip eigrp neighbors
show ip protocols
show ip route
```

### R-CORE3: adiciones para Norte

```cisco
enable
configure terminal
interface GigabitEthernet0/1
 description ENLACE_A_R-NORTE
 ip address 10.0.3.5 255.255.255.252
 no shutdown
exit
router ospf 1
 network 10.0.3.4 0.0.0.3 area 0
 no passive-interface GigabitEthernet0/1
exit
end
write memory
show ip ospf neighbor
show ip route
```

## 5. Integración y justificación técnica

**Occidente.** Dos switches 2960 permiten atender las 28 PCs de la simulación. SW-1 concentra el enlace a R-Occidente, las PCs de Cajas/Asesores y el trunk a SW-2, que atiende Gerencia/Seguridad. VTP centraliza la creación de VLAN en SW-1 y las replica a SW-2; las asignaciones de puertos se configuran localmente. Router-on-a-Stick permite comunicar las cuatro VLAN mediante un enlace 802.1Q. La segmentación separa dominios de broadcast; no constituye una política de aislamiento mediante ACL. Esta topología facilita la administración, pero no ofrece un camino alternativo ante la caída del enlace SW-1/SW-2, del router o del switch principal.

**Norte.** El triángulo de SW-3/SW-4/SW-5 proporciona caminos alternativos entre switches. Rapid PVST+ bloquea un camino redundante por VLAN y permite recuperarlo ante una falla de enlace. SW-3 es raíz por su conexión directa al router; SW-4 tiene la siguiente prioridad. Las subinterfaces de R-Norte realizan inter-VLAN. La redundancia del triángulo no protege la caída de SW-3, del router ni del enlace único entre ellos.

**Enrutamiento.** Se usa EIGRP AS 34 en Occidente y OSPF 1 área 0 en Norte, manteniendo RIPv2 de Oriente y las rutas estáticas de Central. El AS 34 es una decisión de diseño, no un requisito del enunciado. Las interfaces hacia PCs son pasivas en los protocolos de enrutamiento.

La integración entregada en la guía añade `redistribute eigrp 34 subnets` en R-CORE2. Occidente utiliza una ruta predeterminada hacia `10.0.3.1` para el tráfico remoto; no se añade redistribución OSPF hacia EIGRP. Las rutas EIGRP internas tienen distancia administrativa predeterminada 90, OSPF 110 y la ruta estática predeterminada de Occidente 1. Se conserva el RIP con distancia 100 y las rutas de respaldo de Oriente documentadas por el integrante 3.

El límite EIGRP está en el enlace R-Occidente/R-CORE2; el resto del Core continúa usando OSPF. La exportación EIGRP→OSPF se concentra en R-CORE2. No se incorporan filtros route-map en estos bloques: no se debe afirmar que existe filtrado de prefijos. Tampoco se añade `redistribute rip` en R-CORE2 ni se modifica la integración de R-CORE1. La red `10.0.3.0/30` se anuncia en OSPF como interfaz pasiva para permitir el retorno al enlace de Occidente.

Esta adición alcanza parte del cierre de fase 3 y debe comunicarse al integrante 3 para validar convergencia y retorno entre todas las sedes. La ausencia de redistribución inversa en este límite evita realimentación EIGRP/OSPF allí; no demuestra por sí sola ausencia de bucles en toda la red.

## 6. Validación y evidencias pendientes

Los siguientes son resultados **esperados**, no pruebas aprobadas. No se recibieron salidas finales de CLI ni capturas de estas pruebas en esta fase.

| Prueba | Resultado esperado | Estado |
|---|---|---|
| SW-1 / SW-2: `show vtp status`, `show vlan brief` | Server/Client, dominio bantech34, VLAN 13/23/33/43 | Pendiente de evidencia |
| Switches: `show interfaces trunk` | Trunks de la tabla activos y VLAN permitidas | Pendiente de evidencia |
| SW-3: `show spanning-tree vlan 53`, repetir 63 y 73 | SW-3 raíz en las tres VLAN | Pendiente de evidencia |
| R-Occidente: `show ip eigrp neighbors` | Vecino 10.0.3.1 | Pendiente de evidencia |
| R-Norte: `show ip ospf neighbor` | Vecindad FULL con CORE3 | Pendiente de evidencia |
| R-CORE2: `show ip route` | Cuatro redes de Occidente como D vía 10.0.3.2 | Pendiente de evidencia |
| R-CORE3: `show ip route` | Tres redes de Norte como O vía 10.0.3.6 | Pendiente de evidencia |
| R-Norte: `show ip route` | Redes de Occidente como O E2 | Pendiente de evidencia |
| R-Occidente: `show ip route` | LAN conectadas y S* vía 10.0.3.1; no se esperan D EX remotas | Pendiente de evidencia |
| 49 PCs: IP, máscara, gateway y ping local | Direcciones únicas y respuesta del gateway | Pendiente de verificación individual |
| Pings inter-VLAN y entre sedes en ambos sentidos | Respuestas tras convergencia | Pendiente de evidencia |
| Corte del enlace SW-4/SW-3 y restauración | Camino alternativo SW-4/SW-5/SW-3 | Pendiente de evidencia |

Desde Cajas `192.168.13.2`, probar las otras VLAN de Occidente (`192.168.23.2`, `192.168.33.2`, `192.168.43.2`), Norte (`192.168.53.2`, `192.168.63.2`, `192.168.73.2`), los servidores documentados (`192.168.14.2`, `192.168.24.2`, `192.168.34.2`) y el host documentado de Oriente `192.168.83.16`. Repetir en sentido inverso. Verificar que los destinos mantengan esas IP en el archivo recibido.

Para la prueba STP, comprobar primero un ping de Auditoria a Analisis, desconectar temporalmente SW-4 Gi0/1 - SW-3 Gi0/1, esperar convergencia y repetir. Capturar el puerto alternativo y los pings; restaurar el cable en los mismos puertos y comprobar recuperación. Con costos Gigabit iguales y las prioridades propuestas, SW-5 Gi0/2 se espera alternativo en estado normal. No registrar la prueba como exitosa sin ejecutarla.

## 7. Entrega y pendientes conjuntos

- Incorporar capturas actuales de VLAN/VTP, vecinos, rutas, pings y conmutación STP.
- Confirmar rangos físicos de PCs pendientes de la tabla de cableado y que las etiquetas de Norte sean Analisis, Auditoria y Legal.
- Guardar configuraciones con `write memory` y el proyecto con Save/Ctrl+S. El guardado definitivo del `.pkt` no fue verificado durante esta actualización documental.
- Entregar el mismo `.pkt` al integrante 3: los archivos Packet Tracer no se fusionan mediante Git.
- Validar convergencia nacional con el esquema de redistribución indicado, preservando Oriente y Data Center.
- Revisar con los integrantes 1 y 3 la agregación de enlaces exigida en el núcleo: la documentación previa muestra un triángulo de enlaces individuales y EtherChannel en el Data Center; esto último no demuestra agregación en el backbone.

## 8. Fuentes y relación con los otros documentos

- [Enunciado del proyecto](../0970_Proyecto_2_2S2026.pdf): requisitos de Occidente, Norte y documentación.
- Plan de proyecto del grupo 3, páginas 2-3: reparto de fase 2 y cierre nacional en fase 3 (archivo facilitado fuera del repositorio).
- [Configuración de fase 1](configuracion.md): puertos del Core y triángulo de Norte.
- [Configuración de Oriente y Data Center](configuraciones_Ares.md): redes reservadas, RIP/OSPF y rutas existentes.
- [Manual consolidado](../README.md).
- Correcciones aportadas por el integrante 2: modelo 2911 de R-Occidente, dos switches en Occidente, puertos Gigabit de SW-1/SW-2 y conservación de los nombres Analisis y Legal.
