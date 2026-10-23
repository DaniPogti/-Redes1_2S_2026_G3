# -Redes1_2S_2026_G3
Redes de Computadoras 1, Semestre 2 2026, Proyecto 2


## Arquitectura Física Total y Núcleo de Red (Backbone Core)

### 1. Resumen de Implementación Física
Se estableció la topología física completa del proyecto "BanTech", garantizando el cumplimiento de las restricciones de la rúbrica oficial antes de iniciar las configuraciones lógicas de borde. 

* **Despliegue de Hosts:** Se cumplió con la regla estricta de implementar un mínimo de **7 dispositivos finales por área funcional**, resultando en la colocación de 84 hosts distribuidos en las distintas sedes (Occidente, Norte, Oriente, Sede Central y Data Center).
* **Nomenclatura:** Se configuró el comando `hostname` en la CLI de absolutamente todos los Routers, Switches L2 y Switches Multicapa del lienzo, coincidiendo de forma exacta con la topología gráfica.
* **Diversidad de Medios (Backbone):** El núcleo transaccional se interconectó asegurando el uso simultáneo de tres medios de transmisión distintos: Fibra Óptica (SFP), Serial DCE/DTE (simulando red WAN) y Fast/Gigabit Ethernet (Cobre Cruzado).

### 2. Justificación Técnica del Diseño de Capa 3 (Núcleo)
Para el **Backbone Core**, se optó por una topología en anillo/triángulo conformado por tres routers Cisco 2911 (`R-CORE1`, `R-CORE2` y `R-CORE3`). Este diseño elimina cualquier punto único de fallo, cumpliendo con la premisa de alta disponibilidad.

* **Subneteo (VLSM):** Para la interconexión de estos equipos troncales, se diseñó un esquema de direccionamiento utilizando **máscaras de subred /30 (255.255.255.252)** sobre el bloque `10.0.0.0`. Esta práctica de ingeniería previene el desperdicio de direcciones IP al asignar exactamente dos direcciones útiles por enlace punto a punto, limitando además los dominios de broadcast.
* **Enrutamiento Dinámico:** Se inicializó el protocolo **OSPF (Área 0)** como el IGP central del backbone. OSPF se eligió por su métrica basada en el ancho de banda (Costo), lo que permite que el tráfico priorice naturalmente el enlace de fibra óptica y mantenga el enlace serial como una ruta de redundancia automática.

### 3. Tabla de Direccionamiento IP (Enlaces Troncales Punto a Punto)

| Enlace / Medio Físico | Red VLSM | Dispositivo Local (Interfaz) | Dirección IP | Dispositivo Destino (Interfaz) | Dirección IP |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Fibra Óptica** | `10.0.0.0/30` | R-CORE1 (G0/2/0) | `10.0.0.1` | R-CORE2 (G0/2/0) | `10.0.0.2` |
| **Serial (WAN)** | `10.0.0.4/30` | R-CORE2 (S0/3/0) | `10.0.0.5` | R-CORE3 (S0/3/0) | `10.0.0.6` |
| **Cobre (Cross-Over)**| `10.0.0.8/30` | R-CORE3 (G0/0) | `10.0.0.10`| R-CORE1 (G0/0) | `10.0.0.9` |

### 4. Matriz de Conexiones Físicas Críticas y Justificaciones

A continuación, se documentan los enlaces físicos estratégicos establecidos durante la Fase 1, detallando los puertos exactos utilizados para garantizar la arquitectura de alta disponibilidad exigida en el proyecto.

#### 4.1. Enlaces del Backbone Core (Núcleo)
| Medio de Transmisión | Dispositivo 1 | Puerto Local | Dispositivo 2 | Puerto Destino |
| :--- | :--- | :--- | :--- | :--- |
| **Fibra Óptica (Naranja)** | R-CORE1 | GigabitEthernet0/2/0 | R-CORE2 | GigabitEthernet0/2/0 |
| **Serial WAN DCE (Rojo)** | R-CORE2 | Serial0/3/0 | R-CORE3 | Serial0/3/0 |
| **Cobre Cruzado (Cross-Over)**| R-CORE3 | GigabitEthernet0/0 | R-CORE1 | GigabitEthernet0/0 |

> **Justificación Técnica (Cable Cruzado):** Se utilizó obligatoriamente cable de cobre cruzado (Cross-Over) para conectar R-CORE3 con R-CORE1, ya que ambos equipos operan en la misma capa del modelo OSI (Capa 3). Esto previene colisiones de transmisión/recepción (Tx/Rx) en los pines físicos de las interfaces Ethernet.

#### 4.2. Conexiones Troncales (Sedes hacia el Backbone)
| Sede | Dispositivo de Borde | Puerto Local | Enlace Core | Puerto Destino |
| :--- | :--- | :--- | :--- | :--- |
| **Occidente** | R-Occidente | GigabitEthernet0/0 | R-CORE2 | GigabitEthernet0/1 |
| **Norte** | R-Norte | GigabitEthernet0/0 | R-CORE3 | GigabitEthernet0/1 |
| **Central** | R-Central1 | GigabitEthernet0/0 | R-CORE1 | GigabitEthernet0/1 |
| **Oriente (Legado)** | MS1 (Multicapa) | GigabitEthernet0/1 | R-CORE1 | GigabitEthernet0/2 |
| **Oriente (Legado)** | MS2 (Multicapa) | GigabitEthernet0/1 | R-CORE2 | GigabitEthernet0/0 |

> **Justificación Técnica (Redundancia Cruzada en Sede Oriente):** Al conectar la Sede Oriente a dos routers distintos del Backbone (`R-CORE1` y `R-CORE2`), se implementó un *Cross-Connect*. Esto garantiza que la falla catastrófica de un equipo del núcleo no aísle a la sede legada. Esta es la arquitectura estándar en Centros Financieros reales y soluciona eficientemente la limitante de densidad de puertos físicos del router modelo 2911.

#### 4.3. Cableado Interno Estratégico (Redes LAN)

**A. Sede Norte (Centro de Autorización)**
| Conexión | Dispositivo Origen | Puerto Origen | Dispositivo Destino | Puerto Destino |
| :--- | :--- | :--- | :--- | :--- |
| **Anillo Spanning Tree** | SW-4 | GigabitEthernet0/1 | SW-3 | GigabitEthernet0/1 |
| **Anillo Spanning Tree** | SW-4 | GigabitEthernet0/2 | SW-5 | GigabitEthernet0/2 |
| **Anillo Spanning Tree** | SW-5 | GigabitEthernet0/1 | SW-3 | GigabitEthernet0/2 |
| **Uplink a Router** | R-Norte | GigabitEthernet0/1 | SW-3 | FastEthernet0/24 |

> **Justificación Técnica:** Haber utilizado los puertos Gigabit exclusivamente para el anillo entre los switches (SW-3, SW-4 y SW-5) asegura un diseño óptimo, ya que estos enlaces troncales (Trunks) soportan la carga agregada de todas las PCs. Para la conexión al router se utilizó un puerto FastEthernet basándose en el principio de **Auto-negociación (Auto-Negotiation)** de Cisco, permitiendo que la interfaz Gigabit del router adapte su velocidad a la baja para coincidir con el switch sin problemas de compatibilidad.

**B. Sede Oriente (Legado)**
| Conexión de Acceso a Distribución | Origen (Switch L2) | Puerto Origen | Destino (Multicapa) | Puerto Destino |
| :--- | :--- | :--- | :--- | :--- |
| **Doble Conexión SW-6** | SW-6 | FastEthernet0/23 | MS1 | FastEthernet0/1 |
| **Doble Conexión SW-6** | SW-6 | FastEthernet0/24 | MS2 | FastEthernet0/2 |
| **Doble Conexión SW-7** | SW-7 | FastEthernet0/23 | MS1 | FastEthernet0/3 |
| **Doble Conexión SW-7** | SW-7 | FastEthernet0/24 | MS2 | FastEthernet0/4 |

> **Justificación Técnica:** Al no disponer de enlaces Gigabit en la capa de acceso, utilizamos los puertos FastEthernet de mayor numeración (23 y 24) en los switches L2 para establecer los *uplinks* hacia la capa de distribución. Esta topología de "doble conexión" asegura que cada switch de acceso tenga una ruta física ininterrumpida hacia ambos Multicapas, siendo el requisito fundamental para que la Fase 3 configure Alta Disponibilidad (HSRP/VRRP).

**C. Sede Central y Data Center**
| Conexión DC | Dispositivo Origen | Puerto Origen | Dispositivo Destino | Puerto Destino |
| :--- | :--- | :--- | :--- | :--- |
| **Routers en Cascada** | R-Central1 | GigabitEthernet0/1 | R-Central2 | GigabitEthernet0/0 |
| **Router a Switch Core DC**| R-Central2 | GigabitEthernet0/1 | SW-8 | GigabitEthernet0/1 |
| **Enlace Paralelo 1** | SW-8 | FastEthernet0/24 | SW-9 | FastEthernet0/24 |
| **Enlace Paralelo 2** | SW-8 | FastEthernet0/23 | SW-9 | FastEthernet0/23 |
| **Enlace Paralelo 1** | SW-9 | FastEthernet0/22 | SW-10 | FastEthernet0/22 |
| **Enlace Paralelo 2** | SW-9 | FastEthernet0/21 | SW-10 | FastEthernet0/21 |

> **Justificación Técnica (Preparación EtherChannel):** Con este esquema jerárquico, todos los servidores poseen un camino físico hacia el router R-Central2 y luego hacia el núcleo. Al colocar dos cables paralelos entre los switches (SW-8, SW-9 y SW-10), se cumple el requisito de diseño de preparar la topología física para LACP/PAgP (EtherChannel). Esto permitirá a la Fase 3 sumar lógicamente el ancho de banda de ambos cables para prevenir cuellos de botella masivos en el Data Center.

---

## Implementación lógica: Sede Oriente y Data Center 

### 5. Alcance, responsables y estado

La implementación **independiente** de la Sede Oriente y del Data Center está funcional según los resultados de consola y las pruebas de conectividad realizadas el 21 de octubre de 2026. La topología entregada incorpora HSRP, RIPv2, OSPF en el backbone, rutas estáticas en Central y dos EtherChannel LACP. **La parte 3 del proyecto conjunto no está completada íntegramente:** falta validar la convergencia nacional OSPF–EIGRP–RIP y las cuatro sedes. El integrante 2 reportó la implementación de Norte y Occidente el 22 de octubre; véase la sección 11 y su registro de evidencia pendiente.

> **Alcance de esta verificación:** estas afirmaciones se basan en las salidas de CLI y las pruebas compartidas durante la implementación y recuperación tras el cierre inesperado de Packet Tracer. 

| Entrega / ámbito | Estado documentado | Quién puede completarlo |
|---|---|---|
| Oriente: VLAN 83/93, trunk, Rapid PVST+, HSRP, RIP | Implementado; pings y conmutación HSRP verificados | Integrante 3 |
| Data Center: VLAN 14/24/34, 21 hosts, LACP, inter-VLAN | Implementado; pruebas Po1/Po2 satisfactorias | Integrante 3 |
| RIP/OSPF y rutas estáticas hacia Central | Operativo en la última revisión CLI; `O E2` y RIP verificadas | Integrante 3 |
| Respaldo WAN de Oriente | Probado: caída de MS1 Gi0/1, MS2 Active y comunicación mantenida | Integrante 3 |
| Guardado definitivo y capturas actuales | Se debe confirmar físicamente en Packet Tracer/Git | Integrante 3 |
| Occidente: VTP, VLAN 13/23/33/43, EIGRP | Implementación reportada en fase 2; validación pendiente de evidencia | Integrante 2 |
| Norte: VLAN 53/63/73, Rapid PVST+, OSPF | Implementación reportada en fase 2; validación pendiente de evidencia | Integrante 2 |
| Convergencia completa y pings de cuatro sedes | Pendiente por dependencia de Occidente y Norte | Cierre conjunto, liderado por integrante 3 |

### 6. Tabla de VLAN y direccionamiento

| Sede | VLAN | Nombre | Subred / máscara | Gateway de clientes | Dispositivo de enrutamiento |
|---|---:|---|---|---|---|
| Oriente | 83 | `BOVEDA` | `192.168.83.0/26` — `255.255.255.192` | VIP `192.168.83.1` | MS1/MS2 — HSRP |
| Oriente | 93 | `PLATAFORMA` | `192.168.93.0/25` — `255.255.255.128` | VIP `192.168.93.1` | MS1/MS2 — HSRP |
| Data Center | 14 | `CORE_BD` | `192.168.14.0/27` — `255.255.255.224` | `192.168.14.1` | R-CENTRAL2 Gi0/1.14 |
| Data Center | 24 | `WEB_APPS` | `192.168.24.0/26` — `255.255.255.192` | `192.168.24.1` | R-CENTRAL2 Gi0/1.24 |
| Data Center | 34 | `NOC` | `192.168.34.0/28` — `255.255.255.240` | `192.168.34.1` | R-CENTRAL2 Gi0/1.34 |


**Enlaces punto a punto**, todos con máscara `255.255.255.252`:

| Red | Extremo A | Extremo B |
|---|---|---|
| `10.0.1.0/30` | MS1 Gi0/1 — `10.0.1.1` | R-CORE1 Gi0/2 — `10.0.1.2` |
| `10.0.1.4/30` | MS2 Gi0/1 — `10.0.1.5` | R-CORE2 Gi0/0 — `10.0.1.6` |
| `10.0.2.0/30` | R-CENTRAL1 Gi0/1 — `10.0.2.1` | R-CENTRAL2 Gi0/0 — `10.0.2.2` |
| `10.0.2.4/30` | R-CORE1 Gi0/1 — `10.0.2.5` | R-CENTRAL1 Gi0/0 — `10.0.2.6` |

### 7. Justificación técnica de Oriente

**Sede Oriente — Centro Financiero Legado.** Se eligieron dos switches multicapa (`MS1` y `MS2`) conectados redundantemente a los switches de acceso `SW-6` y `SW-7` y a dos routers del backbone. La separación lógica mediante las VLAN `BOVEDA` y `PLATAFORMA` reduce los dominios de broadcast, mientras Rapid PVST+ previene bucles de capa 2. Los gateways virtuales HSRP permiten que las estaciones utilicen siempre las direcciones `.1` y que MS2 asuma la función si MS1 deja de estar disponible. El seguimiento de `MS1 Gi0/1` evita mantener como Active a un gateway sin salida hacia el núcleo.

**Configuración clave de HSRP (MS1):**

```cisco
interface Vlan83
 standby 83 ip 192.168.83.1
 standby 83 priority 105
 standby 83 preempt
 standby 83 track GigabitEthernet0/1
!
interface Vlan93
 standby 93 ip 192.168.93.1
 standby 93 priority 105
 standby 93 preempt
 standby 93 track GigabitEthernet0/1
```

El tracking disminuye la prioridad de MS1 de **105 a 95** durante la caída del enlace; MS2 mantiene prioridad **100** y pasa a Active. En operación normal MS1 es Active y MS2 Standby. MS1/2 distribuyen las VLAN de Oriente por RIPv2 hacia sus routers de borde del backbone.

### 8. Justificación técnica del Data Center

**Data Center y Central — Alta Seguridad.** Se dispusieron tres switches de acceso (`SW-8`, `SW-9` y `SW-10`) organizados en una cadena con enlaces EtherChannel de dos puertos: `Po1` entre SW-8/SW-9 y `Po2` entre SW-9/SW-10. LACP permite que un enlace siga transportando tráfico cuando falla temporalmente uno de los cables miembros. Cada switch tiene siete dispositivos finales en su VLAN funcional; las VLAN 14, 24 y 34 se transportan por trunks 802.1Q y `R-CENTRAL2` realiza el enrutamiento inter-VLAN mediante subinterfaces (Router-on-a-Stick).

`R-CENTRAL2` tiene una ruta predeterminada hacia `R-CENTRAL1`; este último mantiene rutas estáticas a las redes 14/24/34 y las anuncia a OSPF usando `redistribute static subnets`. Con ello se conserva el segmento estático exigido por el proyecto y el núcleo puede alcanzar los servicios del Data Center.

**LACP observado:**

```text
SW-8: Po1(SU), Fa0/23(P), Fa0/24(P)
SW-9: Po1(SU) y Po2(SU), ambos con sus dos miembros (P)
SW-10: Po2(SU), Fa0/21(P), Fa0/22(P)
```

### 9. Redistribución y rutas de respaldo

 R-CORE1 lo siguiente:

```cisco
router rip
 version 2
 distance 100 10.0.1.1 0.0.0.0
 passive-interface default
 no passive-interface GigabitEthernet0/2
 network 10.0.0.0
 no auto-summary
!
router ospf 1
 redistribute rip subnets
 redistribute static subnets
 network 10.0.2.4 0.0.0.3 area 0
!
ip route 192.168.83.0 255.255.255.192 10.0.0.2 115
ip route 192.168.93.0 255.255.255.128 10.0.0.2 115
```

En estado normal R-CORE1 presenta las rutas `R 192.168.83.0/26 [100/1] via 10.0.1.1` y `R 192.168.93.0/25 [100/1] via 10.0.1.1`. Si se pierde MS1 Gi0/1, se verificó en pruebas anteriores que se usan las rutas estáticas flotantes por `10.0.0.2` (R-CORE2), conservando acceso al Data Center. **No corresponde conservar las rutas experimentales de distancia 95/130** de una prueba posterior; no figuran en el `.pkt` recuperado.

En R-CENTRAL1 se vieron `O E2 192.168.83.0/26` y `O E2 192.168.93.0/25` vía `10.0.2.5`, y la vecindad con R-CORE1 fue `FULL`. OSPF también distribuye los tres prefijos estáticos del Data Center. En esa revisión aún faltaba Occidente. La fase 2 documentada más abajo incorpora EIGRP y su exportación a OSPF en R-CORE2; las pruebas nacionales y la revisión de retornos siguen pendientes de evidencia.

### 10. Pruebas realizadas y evidencias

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

**Evidencias gráficas rutas relativas 

![Mapa general de BanTech GT](Documentacion/evidencias_Ares/imagen3.png)

*Topología del proyecto (captura del paquete original).*

![HSRP previo al tracking](Documentacion/evidencias_Ares/imagen48.png)

*HSRP histórico: prioridad 110. Esta imagen es anterior a la configuración final de prioridad 105 y se conserva como evidencia del proceso, no del estado actual.*

![EtherChannel Po1](Documentacion/evidencias_Ares/imagen97.png)

*EtherChannel SW-8 / LACP en estado `Po1(SU)`.*

![Pings históricos de Data Center](Documentacion/evidencias_Ares/imagen124.png)

*Captura de pruebas de comunicación durante la implementación; el texto de esta sección contiene los resultados más recientes.*




## 11. Fase 2: Occidente y Norte (Integrante 2)

Actualización del 22 de octubre de 2026. Se documenta la implementación reportada por el integrante 2 y las correcciones del procedimiento. **No se han recibido pruebas finales de conectividad ni se ha auditado el `.pkt` en esta actualización.** Los resultados esperados no se consideran pruebas aprobadas.

El procedimiento completo, los comandos agrupados por equipo y la lista de verificaciones están en [Configuraciones del integrante 2](Documentacion/configuraciones_Integrante2.md).

### 11.1. Topología y nomenclatura definitivas

Occidente utiliza **R-Occidente (2911), SW-1 y SW-2 (2960)**. No se añade SW-0. SW-1 Gi0/1 conecta a R-Occidente Gi0/1; SW-1 Gi0/2 conecta a SW-2 Gi0/1. SW-1 es servidor VTP del dominio `bantech34` (contraseña `cisco`, versión 2), y SW-2 es cliente.

Cajas utiliza SW-1 Fa0/1-7; el rango de Asesores se corrigió a Fa0/8-14 para evitar duplicar Fa0/7. Para SW-2, la guía asigna Fa0/1-7 a Gerencia y Fa0/8-14 a Seguridad; estos puertos deben cotejarse con el cableado real. En total se contemplan 28 PCs de Occidente y 21 de Norte.

En Norte se conservan **Analisis (53), Auditoria (63) y Legal (73)**, conforme al enunciado. Los rótulos Aprobaciones y Monitoreo de la imagen de referencia deben alinearse con Analisis y Legal. Se mantiene el triángulo documentado de SW-3/SW-4/SW-5 y la conexión R-Norte Gi0/1 - SW-3 Fa0/24.

### 11.2. VLAN y direccionamiento

| Sede | VLAN | Nombre | Demanda de hosts | Red | Máscara | Gateway | Siete PCs |
|---|---:|---|---:|---|---|---|---|
| Occidente | 13 | Cajas | 45 | `192.168.13.0/26` | `255.255.255.192` | `192.168.13.1` | `192.168.13.2` a `192.168.13.8` |
| Occidente | 23 | Asesores | 30 | `192.168.23.0/26` | `255.255.255.192` | `192.168.23.1` | `192.168.23.2` a `192.168.23.8` |
| Occidente | 33 | Gerencia | 10 | `192.168.33.0/28` | `255.255.255.240` | `192.168.33.1` | `192.168.33.2` a `192.168.33.8` |
| Occidente | 43 | Seguridad | 12 | `192.168.43.0/28` | `255.255.255.240` | `192.168.43.1` | `192.168.43.2` a `192.168.43.8` |
| Norte | 53 | Analisis | 50 | `192.168.53.0/26` | `255.255.255.192` | `192.168.53.1` | `192.168.53.2` a `192.168.53.8` |
| Norte | 63 | Auditoria | 25 | `192.168.63.0/27` | `255.255.255.224` | `192.168.63.1` | `192.168.63.2` a `192.168.63.8` |
| Norte | 73 | Legal | 14 | `192.168.73.0/27` | `255.255.255.224` | `192.168.73.1` | `192.168.73.2` a `192.168.73.8` |

Las máscaras reservan una dirección adicional para el gateway: Asesores usa /26 (30 PCs más gateway), y Legal /27 (14 PCs más gateway). La simulación representa siete dispositivos por área; la ampliación física hasta la demanda total requiere puertos adicionales.

| Enlace | Red | Core | Router de sede |
|---|---|---|---|
| CORE2 - Occidente | `10.0.3.0/30` | CORE2 Gi0/1: `10.0.3.1` | R-Occidente Gi0/0: `10.0.3.2` |
| CORE3 - Norte | `10.0.3.4/30` | CORE3 Gi0/1: `10.0.3.5` | R-Norte Gi0/0: `10.0.3.6` |

### 11.3. Arquitectura y enrutamiento

**Occidente:** SW-1 centraliza la distribución de VLAN mediante VTP y concentra el trunk al router y el enlace a SW-2. R-Occidente realiza Router-on-a-Stick con cuatro subinterfaces en Gi0/1. Esto facilita la administración y separa dominios de broadcast, aunque el router, el switch principal y sus enlaces son puntos únicos de falla. La separación por VLAN no equivale a filtrado de tráfico mediante ACL.

**Norte:** Rapid PVST+ permite utilizar un triángulo físico sin bucles de capa 2. SW-3 es raíz de las tres VLAN (prioridad 4096) por su conexión directa a R-Norte; SW-4 es secundaria (8192) y SW-5 tiene prioridad 12288. Las VLAN se crean localmente con VTP transparente. R-Norte proporciona los gateways mediante subinterfaces. La redundancia protege la pérdida de un enlace entre switches, pero no la caída del router o de SW-3.

Occidente anuncia sus redes mediante **EIGRP AS 34** hacia R-CORE2; Norte utiliza **OSPF 1, área 0** hacia R-CORE3. El procedimiento incluye `redistribute eigrp 34 subnets` en R-CORE2 y una ruta predeterminada en R-Occidente hacia `10.0.3.1`. No se añade redistribución OSPF→EIGRP ni RIP en R-CORE2. El enlace de Occidente se anuncia también en OSPF como interfaz pasiva. La integración de Oriente y las rutas estáticas de Central se conservan.

Esta adición se entrega al integrante 3 para el cierre nacional. Los bloques no contienen filtros route-map; no se afirma que exista filtrado de redistribución ni que la convergencia esté validada.

### 11.4. Evidencia pendiente y relevo

Pendiente: confirmar las IP de las 49 PCs y los puertos de acceso indicados, capturar VTP/VLAN/trunks, vecinos EIGRP/OSPF, tablas de rutas y pings en ambos sentidos entre sedes. En Norte debe demostrarse la recuperación tras cortar temporalmente SW-4 Gi0/1 - SW-3 Gi0/1 y restaurar el enlace.

Se esperan rutas `D` de Occidente en R-CORE2, `O` de Norte en R-CORE3 y `O E2` de Occidente en los demás routers OSPF. R-Occidente utiliza su ruta `S*` para destinos remotos; no se esperan rutas `D EX` remotas con este diseño. Estos son criterios de validación, no resultados medidos.

Guardar configuraciones y `.pkt`, y entregar ese mismo archivo al integrante 3. Revisar conjuntamente la agregación de enlaces exigida en el núcleo: el EtherChannel documentado en el Data Center no demuestra por sí solo cumplimiento de ese requisito del backbone.


---

## 12. Validación de integración nacional — integrante 3


### 12.1. Convergencia de los dominios de enrutamiento

| Segmento | Verificación realizada | Resultado observado |
|---|---|---|
| Occidente — EIGRP AS 34 | Vecindad `R-OCCIDENTE 10.0.3.2` ↔ `R-CORE2 10.0.3.1` | Vecinos activos; R-CORE2 aprendió `192.168.13.0/26` como **D**, distancia 90. |
| Norte — OSPF área 0 | R-NORTE anuncia sus subredes; R-CORE1 consulta `192.168.53.0/26` | Ruta **O** vía `10.0.0.10`. |
| Oriente — RIPv2 | R-CORE1 y R-CORE2 consultan `192.168.83.0/26` | Rutas **R**, distancia 100, vía MS1 `10.0.1.1` y MS2 `10.0.1.5`, respectivamente. |
| Redistribución EIGRP → OSPF | R-CORE2: `redistribute eigrp 34 subnets` | R-NORTE recibió prefijos de Occidente como **O E2**. |
| Redistribución RIP → OSPF | R-CORE1: `redistribute rip subnets` | R-NORTE recibió los prefijos de Oriente 83/93 como **O E2**. |
| Segmento estático del Data Center | R-CENTRAL1: `redistribute static subnets` en OSPF | Los prefijos 14/24/34 se observan anunciados al núcleo. |

Los puntos de redistribución verificados permiten la **conectividad funcional entre las cuatro sedes**. En las salidas suministradas **no consta redistribución inversa explícita OSPF → EIGRP o RIP**; Occidente también utiliza una ruta predeterminada hacia R-CORE2. No se atribuye a las pruebas un mecanismo que no se haya observado.

**Evidencia de rutas en R-CORE1 (OSPF y RIP):**

![Rutas de Occidente, Norte y Oriente verificadas en R-CORE1](Documentacion/evidencias_Ares/Captura%20de%20pantalla%202026-10-22%20172627.png)

### 12.2. Pruebas de conectividad entre sedes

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

Las pérdidas iniciales de algunas pruebas se registran tal cual; sus causas no fueron verificadas. Las repeticiones indicadas y el intercambio entre sedes sí muestran conectividad en los escenarios probados.

**Evidencia: PC Occidente → Norte y Data Center:**

![Conectividad desde Occidente hacia Norte y Data Center](Documentacion/evidencias_Ares/Captura%20de%20pantalla%202026-10-22%20172201.png)

**Evidencia: PC Norte → Occidente:**

![Conectividad desde Norte hacia Occidente](Documentacion/evidencias_Ares/Captura%20de%20pantalla%202026-10-22%20172240.png)

**Evidencia: Data Center → Occidente y Norte:**

![Conectividad desde Server1 hacia Occidente y Norte](Documentacion/evidencias_Ares/Captura%20de%20pantalla%202026-10-22%20172346.png)

**Evidencia complementaria de Norte → Oriente y Data Center:**

![Conectividad desde Norte hacia Oriente y Data Center](Documentacion/evidencias_Ares/Captura%20de%20pantalla%202026-10-22%20171646.png)

### 12.3. Disponibilidad de Oriente y Data Center

En las pruebas individuales de Oriente se comprobó HSRP con prioridad **105** en MS1 y **100** en MS2. El seguimiento de `MS1 Gi0/1` reduce en 10 la prioridad cuando el enlace cae; MS2 pasó a *Active*, y se observó acceso a las VLAN 14/24/34 del Data Center por la ruta de respaldo. Tras restaurar el enlace volvió el funcionamiento normal. **La prueba de caída WAN aún no tiene una captura final adjunta de esta copia integrada**, aunque se conservan sus resultados de consola.

En el Data Center, los EtherChannel LACP `Po1` (SW-8↔SW-9) y `Po2` (SW-9↔SW-10) mantuvieron conectividad al deshabilitar temporalmente uno de sus dos puertos miembros. Los enlaces fueron restaurados. **Estas pruebas de acceso a servidores no sustituyen la agregación de enlaces requerida para el backbone.**

**Evidencias de configuración LACP anteriores (puertos agrupados en uso):**

![EtherChannel Po1 en el Data Center](Documentacion/evidencias_Ares/imagen97.png)

![EtherChannel Po2 en el Data Center](Documentacion/evidencias_Ares/imagen105.png)

