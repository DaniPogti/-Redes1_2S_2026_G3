# Manual técnico - BanTech GT

**Proyecto 2: Infraestructura Financiera y Alta Disponibilidad**  
**Curso:** Redes de Computadoras 1, segundo semestre de 2026  
**Grupo:** 3 | **Y:** 3 | **XX:** 34 | **Dominio VTP:** `bantech34`  
**Fecha:** 24 de octubre de 2026  
**Simulación:** `BanTechGT_G3.pkt`


## Requisitos documentales y alcance

Este detalla la configuración del núcleo, areas (Occidente, Norte, Oriente, Data Center). Se conservan los valores finales documentados y se distingue entre configuración de referencia y resultados reportados . 


## Arquitectura y justificación

### Inventario y funciones

| Área | Dispositivos | Función | Hosts representados |
|---|---|---|---:|
| Backbone | R-CORE1, R-CORE2, R-CORE3; Cisco 2911 | Triángulo de capa 3, OSPF área 0 e integración de dominios | No aplica |
| Occidente | R-Occidente (2911), SW-1/SW-2 (2960) | Router-on-a-Stick, EIGRP AS 34 y VTP | 28 |
| Norte | R-Norte (2911), SW-3/SW-4/SW-5 (2960) | OSPF, Router-on-a-Stick y triángulo Rapid PVST+ | 21 |
| Oriente | MS1/MS2 (multicapa), SW-6/SW-7 (acceso) | HSRP, SVI, Rapid PVST+ y RIPv2 | 14 |
| Central y Data Center | R-CENTRAL1/R-CENTRAL2 (2911), SW-8/SW-9/SW-10 (2960) | Rutas estáticas, inter-VLAN y dos EtherChannel LACP | 21 |
| Total | 7 routers, 2 switches multicapa, 10 switches de acceso | 12 áreas funcionales | **84** |



### Backbone

El triángulo de tres routers ofrece rutas alternativas entre los nodos del núcleo ante la pérdida de un enlace. Se documentan fibra entre CORE1/CORE2, serial DCE/DTE entre CORE2/CORE3 y Ethernet de cobre entre CORE3/CORE1. Los módulos HWIC-2T y HWIC-1GE-SFP permiten disponer de los medios requeridos. CORE2 aporta reloj serial de 64000 en el extremo DCE.

OSPF área 0 distribuye las redes del núcleo y de Norte, junto con prefijos redistribuidos. Su elección responde a la necesidad de convergencia y rutas alternativas. La preferencia de ruta depende del costo configurado y del ancho de banda considerado por OSPF; el medio de fibra, por sí solo, no prueba que siempre se elija ese camino. Las subredes /30 asignan dos IP útiles por enlace. Entre esos enlaces se usa una máscara uniforme; las LAN tienen tamaños variables según la demanda.

El triángulo no elimina todos los puntos únicos de falla de la red: varias sedes tienen un solo router o un solo enlace al Core. Tampoco equivale a agregación de enlaces; el requisito de agregación dentro del núcleo continúa sin quedar demostrado en las fuentes.

### Occidente

SW-1 es principal y servidor VTP; SW-2 es cliente. Esta estructura permite distribuir las VLAN de Cajas, Asesores, Gerencia y Seguridad desde un punto de administración. R-Occidente realiza Router-on-a-Stick mediante cuatro subinterfaces 802.1Q y anuncia las redes por EIGRP AS 34, diferenciando el dominio regional del OSPF del núcleo. Los trunks permiten transportar las áreas por los enlaces compartidos y las VLAN separan sus dominios de broadcast. No hay redundancia física entre los dos switches ni del router. La segmentación no implica aislamiento mediante ACL.



### Norte

SW-3/SW-4/SW-5 forman un triángulo para preservar un camino alternativo entre los switches de la sede. Rapid PVST+ evita los bucles. SW-3 es raíz de VLAN 53/63/73 con prioridad 4096 porque concentra la conexión al router; SW-4 usa 8192 y SW-5 12288. El router realiza inter-VLAN y participa en OSPF área 0, integrando directamente esta sede con el núcleo. El esquema responde a la continuidad requerida para la autorización de créditos, pero no protege la caída de SW-3, de R-Norte o de su enlace único.


### Oriente

MS1/MS2 actúan como distribución y gateways redundantes. SW-6 y SW-7 conectan a ambos multicapas mediante trunks. Cada multicapa tiene salida hacia un router distinto del Core, reduciendo la dependencia de un único acceso al núcleo. HSRP mantiene la misma puerta de enlace virtual `.1` para los hosts; Rapid PVST+ evita bucles y RIPv2 representa el dominio legado. MS1 es raíz STP y HSRP Active en operación normal. El seguimiento de su Gi0/1 reduce su prioridad de 105 a 95, permitiendo que MS2, con prioridad 100, tome el rol activo.



### Central y Data Center

R-CENTRAL2 proporciona los gateways de los servidores mediante subinterfaces; R-CENTRAL1 concentra las rutas estáticas hacia esos prefijos y las exporta a OSPF. Esto mantiene el segmento de servidores con enrutamiento estático y evita ejecutar un protocolo dinámico en su router de acceso. No se documentan ACL que permitan afirmar aislamiento de seguridad adicional.

SW-8 es el switch de entrada desde el router y atiende CORE_BD; SW-9 conecta WEB_APPS y enlaza con SW-10, que atiende NOC. Po1 agrupa dos enlaces entre SW-8/SW-9 y Po2 otros dos entre SW-9/SW-10 mediante LACP. Se obtiene capacidad agregada y continuidad ante la pérdida de un miembro; la cadena mantiene puntos únicos de falla en sus switches y routers. La agregación del Data Center no sustituye la requerida en el núcleo.



## Direccionamiento y VLAN

### Parámetros y subneteo de LAN

Los ID corresponden a Y=3: Occidente 13/23/33/43, Norte 53/63/73, Oriente 83/93, Data Center 14/24/34. XX=34 determina el dominio VTP `bantech34`. EIGRP AS 34 es una decisión de diseño, no una exigencia de identificación del enunciado.

| Sede | VLAN / nombre | Hosts requeridos | Red | Máscara | Rango útil | Broadcast | Gateway |
|---|---|---:|---|---|---|---|---|
| Occidente | 13 / Cajas | 45 | `192.168.13.0/26` | `255.255.255.192` | `192.168.13.1` - `192.168.13.62` | `192.168.13.63` | `192.168.13.1` |
| Occidente | 23 / Asesores | 30 | `192.168.23.0/26` | `255.255.255.192` | `192.168.23.1` - `192.168.23.62` | `192.168.23.63` | `192.168.23.1` |
| Occidente | 33 / Gerencia | 10 | `192.168.33.0/28` | `255.255.255.240` | `192.168.33.1` - `192.168.33.14` | `192.168.33.15` | `192.168.33.1` |
| Occidente | 43 / Seguridad | 12 | `192.168.43.0/28` | `255.255.255.240` | `192.168.43.1` - `192.168.43.14` | `192.168.43.15` | `192.168.43.1` |
| Norte | 53 / Analisis | 50 | `192.168.53.0/26` | `255.255.255.192` | `192.168.53.1` - `192.168.53.62` | `192.168.53.63` | `192.168.53.1` |
| Norte | 63 / Auditoria | 25 | `192.168.63.0/27` | `255.255.255.224` | `192.168.63.1` - `192.168.63.30` | `192.168.63.31` | `192.168.63.1` |
| Norte | 73 / Legal | 14 | `192.168.73.0/27` | `255.255.255.224` | `192.168.73.1` - `192.168.73.30` | `192.168.73.31` | `192.168.73.1` |
| Oriente | 83 / BOVEDA | 40 | `192.168.83.0/26` | `255.255.255.192` | `192.168.83.1` - `192.168.83.62` | `192.168.83.63` | `192.168.83.1` (VIP) |
| Oriente | 93 / PLATAFORMA | 60 | `192.168.93.0/25` | `255.255.255.128` | `192.168.93.1` - `192.168.93.126` | `192.168.93.127` | `192.168.93.1` (VIP) |
| Data Center | 14 / CORE_BD | 14 | `192.168.14.0/27` | `255.255.255.224` | `192.168.14.1` - `192.168.14.30` | `192.168.14.31` | `192.168.14.1` |
| Data Center | 24 / WEB_APPS | 28 | `192.168.24.0/26` | `255.255.255.192` | `192.168.24.1` - `192.168.24.62` | `192.168.24.63` | `192.168.24.1` |
| Data Center | 34 / NOC | 10 | `192.168.34.0/28` | `255.255.255.240` | `192.168.34.1` - `192.168.34.14` | `192.168.34.15` | `192.168.34.1` |



### Enlaces punto a punto

Todos utilizan máscara `255.255.255.252` (/30). El rango útil es el par de IP indicado; el broadcast es la dirección de red más tres.

| Red | Equipo / interfaz A | IP A | Equipo / interfaz B | IP B | Broadcast |
|---|---|---|---|---|---|
| 10.0.0.0/30 | R-CORE1 Gi0/2/0 | 10.0.0.1 | R-CORE2 Gi0/2/0 | 10.0.0.2 | 10.0.0.3 |
| 10.0.0.4/30 | R-CORE2 Se0/3/0 | 10.0.0.5 | R-CORE3 Se0/3/0 | 10.0.0.6 | 10.0.0.7 |
| 10.0.0.8/30 | R-CORE1 Gi0/0 | 10.0.0.9 | R-CORE3 Gi0/0 | 10.0.0.10 | 10.0.0.11 |
| 10.0.1.0/30 | MS1 Gi0/1 | 10.0.1.1 | R-CORE1 Gi0/2 | 10.0.1.2 | 10.0.1.3 |
| 10.0.1.4/30 | MS2 Gi0/1 | 10.0.1.5 | R-CORE2 Gi0/0 | 10.0.1.6 | 10.0.1.7 |
| 10.0.2.0/30 | R-CENTRAL1 Gi0/1 | 10.0.2.1 | R-CENTRAL2 Gi0/0 | 10.0.2.2 | 10.0.2.3 |
| 10.0.2.4/30 | R-CORE1 Gi0/1 | 10.0.2.5 | R-CENTRAL1 Gi0/0 | 10.0.2.6 | 10.0.2.7 |
| 10.0.3.0/30 | R-CORE2 Gi0/1 | 10.0.3.1 | R-Occidente Gi0/0 | 10.0.3.2 | 10.0.3.3 |
| 10.0.3.4/30 | R-CORE3 Gi0/1 | 10.0.3.5 | R-Norte Gi0/0 | 10.0.3.6 | 10.0.3.7 |

### Asignaciones a equipos finales

En Occidente y Norte, cada área utiliza `.2` a `.8` en su propia red, con máscara y gateway de la tabla 3.1; son siete direcciones distintas por área. No consta un inventario final que vincule cada nombre de PC con cada IP. Las pruebas nacionales identifican explícitamente Occidente `192.168.13.2` y Norte `192.168.53.7`.

En Oriente el plan aplicado es:

| PC | VLAN | IP | Máscara | Gateway |
|---|---:|---|---|---|
| PC50 | 83 | `192.168.83.10` | `255.255.255.192` | `192.168.83.1` |
| PC51 | 83 | `192.168.83.11` | `255.255.255.192` | `192.168.83.1` |
| PC52 | 83 | `192.168.83.12` | `255.255.255.192` | `192.168.83.1` |
| PC53 | 83 | `192.168.83.13` | `255.255.255.192` | `192.168.83.1` |
| PC54 | 83 | `192.168.83.14` | `255.255.255.192` | `192.168.83.1` |
| PC55 | 83 | `192.168.83.15` | `255.255.255.192` | `192.168.83.1` |
| PC56 | 83 | `192.168.83.16` | `255.255.255.192` | `192.168.83.1` |
| PC57 | 93 | `192.168.93.10` | `255.255.255.128` | `192.168.93.1` |
| PC58 | 93 | `192.168.93.11` | `255.255.255.128` | `192.168.93.1` |
| PC59 | 93 | `192.168.93.12` | `255.255.255.128` | `192.168.93.1` |
| PC60 | 93 | `192.168.93.13` | `255.255.255.128` | `192.168.93.1` |
| PC61 | 93 | `192.168.93.14` | `255.255.255.128` | `192.168.93.1` |
| PC62 | 93 | `192.168.93.15` | `255.255.255.128` | `192.168.93.1` |
| PC63 | 93 | `192.168.93.16` | `255.255.255.128` | `192.168.93.1` |



## Cableado y mapeo lógico

### Core y borde

Los puertos enrutados de Core y borde están enumerados en la tabla. Los tres enlaces internos usan fibra, serial y cobre respectivamente. La documentación registra cobre directo en enlaces Core/sede y cruzado entre CORE3/CORE1 y entre los routers Central. Las descripciones originales son inconsistentes al llamar obligatorio al cruzado y documentar directo en otros enlaces entre routers: se conserva el inventario de conexiones sin tratar ese tipo de cable como garantía de ausencia de colisiones.

### Occidente y Norte

| Equipo / puerto | Destino | Función / VLAN | 
|---|---|---|
| SW-1 Gi0/1 | R-Occidente Gi0/1 | Trunk 13,23,33,43 | 
| SW-1 Gi0/2 | SW-2 Gi0/1 | Trunk 13,23,33,43 | 
| SW-1 Fa0/1-7 | PCs Cajas | Access 13 | 
| SW-1 Fa0/8-14 | PCs Asesores | Access 23 | 
| SW-2 Fa0/1-7 | PCs Gerencia | Access 33 | 
| SW-2 Fa0/8-14 | PCs Seguridad | Access 43 |
| SW-3 Fa0/24 | R-Norte Gi0/1 | Trunk 53,63,73 | 
| SW-3 Gi0/1 | SW-4 Gi0/1 | Trunk 53,63,73 | 
| SW-3 Gi0/2 | SW-5 Gi0/1 | Trunk 53,63,73 |
| SW-4 Gi0/2 | SW-5 Gi0/2 | Trunk 53,63,73 | 
| SW-3 Fa0/1-7 | PCs Analisis | Access 53 | 
| SW-4 Fa0/1-7 | PCs Auditoria | Access 63 |
| SW-5 Fa0/1-7 | PCs Legal | Access 73 |



### Oriente

| Desde | Puerto | Hasta | Puerto | Tipo |
|---|---|---|---|---|
| SW-6 | Fa0/23 | MS1 | Fa0/1 | trunk 83,93 |
| SW-6 | Fa0/24 | MS2 | Fa0/2 | trunk 83,93 |
| SW-7 | Fa0/23 | MS1 | Fa0/3 | trunk 83,93 |
| SW-7 | Fa0/24 | MS2 | Fa0/4 | trunk 83,93 |
| MS1 | Gi0/1 | R-CORE1 | Gi0/2 | puerto enrutado 10.0.1.0/30 |
| MS2 | Gi0/1 | R-CORE2 | Gi0/0 | puerto enrutado 10.0.1.4/30 |



### Data Center

| Equipo A | Puertos | Equipo B | Puertos | Uso |
|---|---|---|---|---|
| SW-8 | Fa0/23, Fa0/24 | SW-9 | Fa0/23, Fa0/24 | EtherChannel Po1 / LACP |
| SW-9 | Fa0/21, Fa0/22 | SW-10 | Fa0/21, Fa0/22 | EtherChannel Po2 / LACP |
| R-CENTRAL2 | Gi0/1 | SW-8 | Gi0/1 | trunk 14,24,34 |
| SW-8 | Fa0/1–7 | Servidores/PCs CORE_BD | NIC | access VLAN 14 |
| SW-9 | Fa0/1–7 | Servidores/PCs WEB_APPS | NIC | access VLAN 24 |
| SW-10 | Fa0/1–7 | Servidores/PCs NOC | NIC | access VLAN 34 |






## Integración del enrutamiento

| Dominio | Protocolo | Punto de integración | Retorno / salida |
|---|---|---|---|
| Occidente | EIGRP AS 34 | R-CORE2: `redistribute eigrp 34 subnets` hacia OSPF | R-Occidente: defecto vía 10.0.3.1 |
| Norte y núcleo | OSPF 1 área 0 | Vecindad R-Norte/R-CORE3 | Rutas OSPF |
| Oriente | RIPv2 | R-CORE1: `redistribute rip subnets` hacia OSPF | MS1: defecto vía 10.0.1.2; MS2: vía 10.0.1.6 |
| Central / Data Center | Estático | R-CENTRAL1: `redistribute static subnets` hacia OSPF | R-CENTRAL2: defecto vía 10.0.2.1 |




## Validación y resultados

### Integración nacional 



| Segmento | Verificación realizada | Resultado observado |
|---|---|---|
| Occidente — EIGRP AS 34 | Vecindad `R-OCCIDENTE 10.0.3.2` ↔ `R-CORE2 10.0.3.1` | Vecinos activos; R-CORE2 aprendió `192.168.13.0/26` como **D**, distancia 90. |
| Norte — OSPF área 0 | R-NORTE anuncia sus subredes; R-CORE1 consulta `192.168.53.0/26` | Ruta **O** vía `10.0.0.10`. |
| Oriente — RIPv2 | R-CORE1 y R-CORE2 consultan `192.168.83.0/26` | Rutas **R**, distancia 100, vía MS1 `10.0.1.1` y MS2 `10.0.1.5`, respectivamente. |
| Redistribución EIGRP → OSPF | R-CORE2: `redistribute eigrp 34 subnets` | R-NORTE recibió prefijos de Occidente como **O E2**. |
| Redistribución RIP → OSPF | R-CORE1: `redistribute rip subnets` | R-NORTE recibió los prefijos de Oriente 83/93 como **O E2**. |
| Segmento estático del Data Center | R-CENTRAL1: `redistribute static subnets` en OSPF | Los prefijos 14/24/34 se observan anunciados al núcleo. |

### Pings entre sedes

| Origen | Destino | Último resultado observado |
|---|---|---|
| PC56 Oriente `192.168.83.16` | Gateways Occidente `192.168.13.1`, `192.168.23.1` | 3/4 inicial (VLAN 13); 4/4 (VLAN 23) |
| PC56 Oriente | Gateways Norte `192.168.53.1`, `192.168.63.1`, `192.168.73.1` | 4/4 en las tres VLAN |
| PC Occidente `192.168.13.2` | PC56 Oriente `192.168.83.16` | 4/4 |
| PC Norte `192.168.53.7` | PC56 Oriente `192.168.83.16` | 4/4 |
| PC Occidente `192.168.13.2` | Server1 Data Center `192.168.14.2` | 4/4 en la repetición (primera prueba: 2/4) |
| PC Norte `192.168.53.7` | Server1 Data Center | 4/4 |
| PC Occidente | PC Norte `192.168.53.7` | 4/4 |
| PC Norte | PC Occidente `192.168.13.2` | 4/4 |
| Server1 Data Center `192.168.14.2` | PC Occidente `192.168.13.2` | 4/4 |
| Server1 Data Center | PC Norte `192.168.53.7` | 4/4 |

Las pérdidas iniciales se conservan como fueron reportadas. No se atribuyen automáticamente a ARP porque la causa no fue comprobada. Las repeticiones exitosas demuestran conectividad entre los extremos indicados, no una auditoría de las 84 IP.

### Pruebas de Oriente y Data Center

| Origen | Destino | Observado |
|---|---|---|
| PC de Oriente | 192.168.14.2 | 4/4 |
| PC de Oriente | 192.168.24.2 | 4/4 |
| PC de Oriente | 192.168.34.2 | 4/4 |
| Server del Data Center | 192.168.83.16 | 4/4 |
| Server del Data Center | 192.168.93.16 | 4/4 |
| R-CORE3 | 192.168.14.2 | 5/5 |
| R-CORE3 | 192.168.24.2 | 4/5 |
| R-CORE3 | 192.168.34.2 | 4/5 |
| MS2 | 192.168.14.2 | 4/5 |
| MS2 | 192.168.24.2 | 5/5 |
| MS2 | 192.168.34.2 | 5/5 |

| Caso probado | Resultado registrado |
|---|---|
| Comunicación normal PC56 → `192.168.14.2` | 4/4 tras recuperar el archivo |
| Comunicación normal PC56 → `192.168.24.2` | 3/4 tras recuperar el archivo; los tres últimos respondieron |
| Comunicación normal PC56 → `192.168.34.2` | 3/4 tras recuperar el archivo; los tres últimos respondieron |
| R-CENTRAL1 → PC56 `192.168.83.16` | 5/5 en la prueba anterior al cierre |
| Servidor Data Center → PC56 / PC63 | 4/4 a ambos destinos en la prueba anterior al cierre |
| LACP Po1: desconexión de SW-8 Fa0/23 | Po1(SU), Fa0/24(P), pings 4/4, enlace restaurado |
| LACP Po2: desconexión de SW-9 Fa0/21 | Po2(SU), Fa0/22(P), pings 4/4, enlace restaurado |
| HSRP falla LAN de MS1 | MS2 tomó Active, luego se restauró |
| HSRP falla MS1 Gi0/1 + caminos alternativos | MS1 prioridad 95, MS2 Active, rutas de respaldo y pings a VLAN 14/24/34 4/4, según prueba previa |
| Recuperación tras fallo de Packet Tracer | MS1 Active 105 con tracking; MS2 Standby; R-CORE1 usa RIP 100; R-CENTRAL1 aprende VLAN 83/93 vía OSPF |

#### LACP: fallas de miembros

**Po1: caída y recuperación de SW-8 Fa0/23**

| Momento | Verificación / resultado |
|---|---|
| Estado normal | SW-8 `Po1(SU) LACP Fa0/23(P) Fa0/24(P)` |
| Fa0/23 apagado | SW-8 `Po1(SU) LACP Fa0/23(D) Fa0/24(P)` |
| Comunicación con el miembro restante | Server1 → `192.168.24.2`: 4/4; → `192.168.34.2`: 4/4 |
| Restauración | `no shutdown`; ambos puertos nuevamente `(P)` |

**Po2: caída y recuperación de SW-9 Fa0/21**

| Momento | Verificación / resultado |
|---|---|
| Estado normal | SW-9 `Po2(SU) LACP Fa0/21(P) Fa0/22(P)` |
| Fa0/21 apagado | SW-9 `Po2(SU) LACP Fa0/21(D) Fa0/22(P)` |
| Comunicación con el miembro restante | Server1 → `192.168.34.2`: 4/4; → `192.168.24.2`: 4/4 |
| Restauración | `no shutdown`; ambos puertos nuevamente `(P)` |

#### HSRP: transición y recuperación

MS1 usa prioridad 105 y MS2 100. Al caer MS1 Gi0/1, el decremento de 10 deja MS1 en 95 y MS2 pasa a Active. Se reportaron pings 4/4 a las tres VLAN del Data Center durante la falla, y recuperación tras restaurar el enlace. La copia integrada aún no dispone de captura final de esa falla WAN. 




## Capturas 


### Topología implementada



![Topología histórica de BanTech GT incluida en el README](Documentacion/evidencias_Ares/imagen3.png)
![alt text](<Documentacion/evidencia topologia/image-1.png>)
![alt text](<Documentacion/evidencia topologia/image-2.png>) 
![alt text](<Documentacion/evidencia topologia/image-3.png>) 
![alt text](<Documentacion/evidencia topologia/image-4.png>) 
![alt text](<Documentacion/evidencia topologia/image-5.png>) ![alt text](<Documentacion/evidencia topologia/image.png>)

### Conectividad extremo a extremo



![Occidente hacia Norte y Data Center](Documentacion/evidencias_Ares/Captura%20de%20pantalla%202026-10-22%20172201.png)

![Norte hacia Occidente](Documentacion/evidencias_Ares/Captura%20de%20pantalla%202026-10-22%20172240.png)

![Server1 hacia Occidente y Norte](Documentacion/evidencias_Ares/Captura%20de%20pantalla%202026-10-22%20172346.png)

![Norte hacia Oriente y Data Center](Documentacion/evidencias_Ares/Captura%20de%20pantalla%202026-10-22%20171646.png)



### Tablas de rutas y redistribución


![Rutas de Occidente, Norte y Oriente reportadas en R-CORE1](Documentacion/evidencias_Ares/Captura%20de%20pantalla%202026-10-22%20172627.png)



### Conmutación por falla


![HSRP histórico con prioridad 110: no representa la prioridad final 105](Documentacion/evidencias_Ares/imagen48.png)


### Evidencias adicionales


![EtherChannel Po1 en Data Center](Documentacion/evidencias_Ares/imagen97.png)

![EtherChannel Po2 en Data Center](Documentacion/evidencias_Ares/imagen105.png)

![Pruebas históricas de conectividad del Data Center](Documentacion/evidencias_Ares/imagen124.png)

![Interfaces de CORE1](Documentacion/image.png)

![Interfaces de CORE2](Documentacion/image-1.png)

![Interfaces de CORE3](Documentacion/image-2.png)

![OSPF inicial en CORE1](Documentacion/image-3.png)

![OSPF inicial en CORE2](Documentacion/image-4.png)

![OSPF inicial en CORE3](Documentacion/image-5.png)



