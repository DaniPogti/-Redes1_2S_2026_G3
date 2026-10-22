# Area Backbone Nucleo de la red

> **Actualización de relevo (22/10/2026):** este documento conserva el registro de su fase. La implementación reportada de Occidente y Norte y sus correcciones se documentan en [Fase 2 - Integrante 2](configuraciones_Integrante2.md). Las menciones históricas a Norte/Occidente pendientes corresponden al estado anterior; la convergencia nacional continúa pendiente de evidencia final.


## Topologia

* Topologia de triangulo/anillo para eliminar los puntos unicos de fallo. Cumple con alta disponibilidad, por si falla el enrutamiento dinamico (OSPF/EIGRP/RIP) recalculará la ruta por el camino alterno sin perder conectividad.

### Sede Occidente (Agencia Regional Comercial)

* Switch 2960: Es el estándar de Capa 2 ideal para implementar el dominio VTP (bantech34) requerido en la sede y segmentar los puertos de acceso.

### Sede Norte (Centro de Autorización de Créditos)

* Bucle Físico Intencional: La disposición en triángulo de los tres switches crea deliberadamente un bucle de Capa 2 Esto para demostrar el funcionamiento del protocolo Rapid PVST+ (Spanning Tree), forzando el bloqueo preventivo de un puerto y la elección manual del Root Bridge.

### Sede Oriente (Centro Financiero Legado)

Switches Multicapa en el Borde: esta sede es como legada y con redundancia de Gateway. Los equipos de Capa 3 (Multicapa) son estrictamente necesarios aquí para configurar interfaces virtuales e implementar protocolos de redundancia de primer salto (FHRP) como HSRP o VRRP, permitiendo que si MS1 falla, MS2 asuma la puerta de enlace de las PCs instantáneamente.

### Sede Central y Data Center (Alta Seguridad)

* Multiplicidad de Switches L2: Colocar tres switches permite que existan suficientes enlaces físicos paralelos para configurar EtherChannel (LACP/PAgP), agregando ancho de banda y redundancia hacia los servidores críticos, tal como exige el apartado de requerimientos adicionales de diseño.

## WIC/HWIC

Un router empresarial requiere tarjetas de expansión (WIC/HWIC) para soportar tecnologías heredadas (como conexiones WAN vía enlaces Seriales) y tecnologías de alta velocidad (como los transceptores SFP para Fibra Óptica). Al insertar los módulos HWIC-2T y HWIC-1GE-SFP, se habilita la capacidad física para cumplir con esta restricción del proyecto.

# Conexion cables 

* Enlace de Fibra Óptica (naranja): Core 1 GigabitEthernet0/2/0 con Fibra a Core 2 GigabitEthernet0/2/0
* Enlace Serial (WAN) Serial DCE (rojo): Core 2 Serial0/3/0 con Core 3 Serial0/3/0 
* Enlace Ethernet LAN Copper Cross-Over o cable cruzado: Core 3 GigabitEthernet0/0 a Core 1 GigabitEthernet0/0

* Sede Occidente al Core: puerto GigabitEthernet0/0 del router R-Occidente a un puerto libre GigabitEthernet0/1 en el R-CORE2
* Sede Norte al Core: puerto GigabitEthernet0/0 del router R-Norte a un puerto libre GigabitEthernet0/1 en el R-CORE3.
* Sede Central al Core: puerto GigabitEthernet0/0 del router R-Central1 a un puerto libre  GigabitEthernet0/1 en el R-CORE1.
* Sede Oriente al Core (Caso Especial): GigabitEthernet0/1 del MS1 al único puerto libre que te queda en el R-CORE1 (el GigabitEthernet0/2). GigabitEthernet0/1 del MS2 hacia un puerto libre en el R-CORE2 GigabitEthernet0/0. Justificacion(Redundancia Cruzada (Cross-Connect): Al conectar la Sede Oriente a dos routers distintos del Backbone (R-CORE1 y R-CORE2), se garantiza que la falla catastrófica de un equipo del núcleo no aísle a la sede legada. Esta es la arquitectura estándar en Centros Financieros reales y soluciona eficientemente la limitante de densidad de puertos físicos del router 2911.)

Justificacion: Cable Cruzado (Crossover): Se utiliza obligatoriamente para conectar equipos que operan en la misma capa del modelo OSI (Router con Router por puertos Ethernet) previniendo colisiones de transmisión/recepción en los pines del cable de cobre.

* Sede Norte (Centro de Autorización): sw4 Gigabit 1 con sw3 Gigabit 1, sw4 Gigabit 2 con sw5 Gigabit 2, sw5 Gigabit 1 con sw3 Gigabit 2, R-NORTE GIGABIT 1 a fastethernet 24. 

Justificacion: Auto-negociación (Auto-Negotiation): En redes Cisco, no es obligatorio que ambos extremos de un cable tengan la misma capacidad máxima. Cuando conectas un puerto Gigabit (1000 Mbps) a un puerto FastEthernet (100 Mbps), el router negocia automáticamente su velocidad a la baja para coincidir con el switch. Diseño Óptimo: Haber utilizado los puertos Gigabit exclusivamente para el anillo entre los switches (SW-3, SW-4 y SW-5) fue la mejor decisión, ya que los enlaces troncales (Trunks) entre switches son los que soportan la carga agregada de todas las PCs de la sede.

* Cableado Interno de Sede Oriente (Legado): SW-6 FastEthernet0/23 a FastEthernet0/1 del MS1. SW-6  FastEthernet0/24 a FastEthernet0/2 del MS2. SW-7 FastEthernet0/23 a FastEthernet0/3 del MS1. SW-7 FastEthernet0/24 a FastEthernet0/4 del MS2.

Justificación Técnica:
Al no disponer de enlaces Gigabit en la capa de acceso, utilizamos los puertos FastEthernet de mayor numeración (23 y 24) en los switches L2 para establecer los enlaces troncales (uplinks) hacia la capa de distribución (Multicapas). Esta topología de "doble conexión" asegura que cada switch de acceso tenga una ruta física hacia ambos Multicapas, lo cual es el requisito fundamental para que el Integrante 3 pueda configurar la Alta Disponibilidad (HSRP/VRRP) en esta sede legada.

* Cableado Interno de Sede Central y Data Center: R-Central1 GigabitEthernet0/1 a GigabitEthernet0/0 del router R-Central2. R-Central2 GigabitEthernet0/1 a GigabitEthernet0/1 del switch SW-8. FastEthernet0/24 SW-8 al FastEthernet0/24 del SW-9. FastEthernet0/23 del SW-8 al FastEthernet0/23 del SW-9. FastEthernet0/22 SW-9 al FastEthernet0/22 del SW-10. FastEthernet0/21 del SW-9 al FastEthernet0/21 del SW-10.

Justificacion: Con este esquema, todos los servidores tienen un camino físico hacia el router R-Central2 y luego hacia el núcleo. Al colocar dos cables paralelos entre los switches (SW-8, SW-9 y SW-10), cumples físicamente con el requisito del proyecto de preparar la topología para LACP/PAgP (EtherChannel), permitiendo que en la Fase 3 se sume la velocidad de ambos cables para evitar cuellos de botella en el Data Center.

### Tabla de Conexiones Físicas Estratégicas (Mapa de Cableado)

| Origen | Puerto Local | Destino | Puerto Remoto | Tipo de Cable | Propósito / Justificación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R-CORE1** | Gi0/2/0 | **R-CORE2** | Gi0/2/0 | Fibra Óptica | Enlace principal de alta velocidad del Backbone. |
| **R-CORE2** | Se0/3/0 | **R-CORE3** | Se0/3/0 | Serial DCE/DTE | Enlace de respaldo WAN legado del Backbone. |
| **R-CORE3** | Gi0/0 | **R-CORE1** | Gi0/0 | Cobre Cruzado | Cierre del anillo Core OSPF Área 0. |
| **R-Occidente** | Gi0/0 | **R-CORE2** | Gi0/1 | Cobre Directo | Conexión de Sede Occidente al Backbone. |
| **R-Norte** | Gi0/0 | **R-CORE3** | Gi0/1 | Cobre Directo | Conexión de Sede Norte al Backbone. |
| **R-Central1** | Gi0/0 | **R-CORE1** | Gi0/1 | Cobre Directo | Conexión del Data Center al Backbone. |
| **MS1** | Gi0/1 | **R-CORE1** | Gi0/2 | Cobre Directo | Salida principal de Sede Oriente. |
| **MS2** | Gi0/1 | **R-CORE2** | Gi0/0 | Cobre Directo | Redundancia cruzada (Cross-Connect) de Oriente. Evita aislamiento si R-CORE1 falla. |
| **R-Norte** | Gi0/1 | **SW-3** | Fa0/24 | Cobre Directo | Bajada LAN Norte (Usa Fa0/24 porque los puertos Gi forman el bucle Spanning Tree). |
| **R-Central1** | Gi0/1 | **R-Central2**| Gi0/0 | Cobre Cruzado | Routers en cascada para seguridad estática DC. |
| **SW-8** | Fa0/23 y Fa0/24 | **SW-9** | Fa0/23 y Fa0/24 | Cobre Directo (x2)| Cables paralelos. **Preparación obligatoria para EtherChannel (LACP/PAgP)**. |
| **SW-9** | Fa0/21 y Fa0/22 | **SW-10** | Fa0/21 y Fa0/22 | Cobre Directo (x2)| Cables paralelos. **Preparación obligatoria para EtherChannel (LACP/PAgP)**. |
| **SW-6** | Fa0/23 y Fa0/24 | **MS1, MS2**| Fa0/1, Fa0/2 | Cobre Directo (x2)| Doble enlace de acceso hacia Distribución. Base para Alta Disponibilidad (HSRP). |

# Diseño y Aplicación de Subneteo Core (Capa 3)

Asignar direcciones IP a los tres cables que conectaste en el triángulo central para que los routers puedan comunicarse entre sí.

Para el Backbone, la mejor práctica es utilizar VLSM con máscaras /30 (255.255.255.252). Una subred /30 solo permite 2 direcciones IP útiles, lo cual es matemáticamente perfecto para un cable que solo conecta 2 routers, evitando desperdicio de direcciones.

Se va usar la red privada 10.0.0.0 subdividida de la siguiente manera. 

* Configuración de R-CORE1
    Conecta hacia R-CORE2 por Fibra y hacia R-CORE3 por Cobre

Enlace de Fibra hacia R-CORE2
```
enable
configure terminal
interface GigabitEthernet0/2/0
ip address 10.0.0.1 255.255.255.252
no shutdown
exit
```

Enlace de Cobre hacia R-CORE3
```
interface GigabitEthernet0/0
ip address 10.0.0.9 255.255.255.252
no shutdown
exit
do write
```

![alt text](image.png)

* Configuración de R-CORE2
    Conecta hacia R-CORE1 por Fibra y hacia R-CORE3 por Serial

Enlace de Fibra hacia R-CORE1
```
enable
configure terminal
interface GigabitEthernet0/2/0
ip address 10.0.0.2 255.255.255.252
no shutdown
exit
```

Enlace Serial hacia R-CORE3
```
interface Serial0/3/0
ip address 10.0.0.5 255.255.255.252
clock rate 64000
no shutdown
exit
do write
```
![alt text](image-1.png)

* Configuración de R-CORE3
    Conecta hacia R-CORE2 por Serial y hacia R-CORE1 por Cobre

Enlace Serial hacia R-CORE2
```
enable
configure terminal
interface Serial0/3/0
ip address 10.0.0.6 255.255.255.252
no shutdown
exit
```

Enlace de Cobre hacia R-CORE1
```
interface GigabitEthernet0/0
ip address 10.0.0.10 255.255.255.252
no shutdown
exit
do write
```
![alt text](image-2.png)

## Justificacion: 

* VLSM con Máscaras /30 (255.255.255.252): Se aplicó esta técnica de subneteo en los enlaces troncales punto a punto del backbone para optimizar el espacio de direccionamiento IP. Al proveer exactamente 2 IPs útiles por subred, se previene el desperdicio de direcciones, se reduce el tamaño del dominio de broadcast y se mitiga el riesgo de que dispositivos no autorizados se conecten al medio físico troncal.

* Comando clock rate: En el enlace serial (WAN) entre R-CORE2 y R-CORE3, fue necesario definir la sincronización de reloj (clock rate 64000) en el extremo DCE (R-CORE2) para establecer la velocidad de transmisión de datos en el medio físico legado.

# Inicialización del Enrutamiento Dinámico Base (Backbone Core)

* En R-CORE1

```
enable
configure terminal
router ospf 1
! Publicar enlace de Fibra
network 10.0.0.0 0.0.0.3 area 0
! Publicar enlace de Cobre
network 10.0.0.8 0.0.0.3 area 0
exit
do write
```
![alt text](image-3.png)

* En R-CORE2

```
enable
configure terminal
router ospf 1
! Publicar enlace de Fibra
network 10.0.0.0 0.0.0.3 area 0
! Publicar enlace Serial
network 10.0.0.4 0.0.0.3 area 0
exit
do write
```
![alt text](image-4.png)

* En R-CORE3

```
enable
configure terminal
router ospf 1
! Publicar enlace Serial
network 10.0.0.4 0.0.0.3 area 0
! Publicar enlace de Cobre
network 10.0.0.8 0.0.0.3 area 0
exit
do write
```
![alt text](image-5.png)

## Justificación:

OSPF Single-Area en el Backbone: Se definió OSPF Área 0 como el protocolo de enrutamiento principal (IGP) del núcleo debido a su rápido algoritmo SPF (Shortest Path First) y su capacidad para reaccionar ante cambios de topología. Al publicar los enlaces de fibra, serial y cobre, el protocolo calcula automáticamente la ruta de menor costo (priorizando la fibra óptica por su alto ancho de banda) y mantiene el enlace serial como ruta de respaldo automático, garantizando la tolerancia a fallos exigida para el backbone.