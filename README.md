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