# Area Backbone Nucleo de la red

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