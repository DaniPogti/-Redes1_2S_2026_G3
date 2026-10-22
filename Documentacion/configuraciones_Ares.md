# Configuraciones Sede Oriente y Data Center (Arelis)

> **Actualización de relevo (22/10/2026):** este documento conserva el registro de su fase. La implementación reportada de Occidente y Norte y sus correcciones se documentan en [Fase 2 - Integrante 2](configuraciones_Integrante2.md). Las menciones históricas a Norte/Occidente pendientes corresponden al estado anterior; la convergencia nacional continúa pendiente de evidencia final.


## A. Estado después de recuperar `BanTechGT_G3.pkt` (21/10/2026)

**Alcance:** Sede Oriente y Data Center funcionales según CLI, con redundancia LAN/WAN y LACP demostradas. La convergencia final OSPF–EIGRP–RIP aún depende de las sedes Norte/Occidente. El `.pkt` en este paquete se conserva tal cual se subió; no se ejecutó Cisco Packet Tracer automáticamente para validar su contenido binario.

| Subsistema | Última evidencia/estado |
|---|---|
| Oriente VLAN 83 y 93, 14 PCs físicas | Configurado; direccionamiento documentado; IP individual de todas las PCs debe cotejarse en Packet Tracer para auditoría |
| HSRP MS1/MS2 | MS1 Active prioridad **105**, MS2 Standby **100**, ambas VIP `.1` |
| HSRP tracking | En MS1 VLAN 83/93 `standby ... track GigabitEthernet0/1`, decremento predeterminado 10 |
| Failover WAN | Aprobado en pruebas anteriores con MS1 Gi0/1 caído y tráfico al DC por MS2 |
| R-CORE1 RIP | `R 192.168.83.0/26 [100/1]` y `R 192.168.93.0/25 [100/1]` vía 10.0.1.1 tras reabrir archivo |
| R-CORE1 rutas flotantes | `192.168.83.0/26`, `192.168.93.0/25` por 10.0.0.2, distancia **115** |
| R-CORE1 OSPF | `redistribute rip subnets`, `redistribute static subnets`; evita copiar rutas experimentales 95/130 |
| R-CENTRAL1 OSPF | VLAN 83/93 `O E2`, vecindad FULL; 3 rutas estáticas hacia DC |
| Data Center | VLAN 14/24/34, 21 equipos revisados por la integrante, Po1/Po2 con pruebas LACP exitosas |
| Integración EIGRP / pruebas nacionales | Pendiente de configuración de Occidente/Norte por integrante 2 |



## B. Plan IP de la parte 3

| VLAN | Nombre | Subred | Máscara | Gateway |
|---|---|---|---|---|
| 83 | BOVEDA | `192.168.83.0/26` | `255.255.255.192` | HSRP VIP `192.168.83.1` |
| 93 | PLATAFORMA | `192.168.93.0/25` | `255.255.255.128` | HSRP VIP `192.168.93.1` |
| 14 | CORE_BD | `192.168.14.0/27` | `255.255.255.224` | `192.168.14.1` |
| 24 | WEB_APPS | `192.168.24.0/26` | `255.255.255.192` | `192.168.24.1` |
| 34 | NOC | `192.168.34.0/28` | `255.255.255.240` | `192.168.34.1` |

**Capacidad:** las subredes se dimensionaron para 40 y 60 hosts lógicos de Oriente (más IP de HSRP), y 14, 28 y 10 hosts en Data Center. .

### B.1. IP punto a punto (máscara `255.255.255.252`)

| Red | Puerto y equipo A | Puerto y equipo B |
|---|---|---|
| `10.0.1.0/30` | MS1 Gi0/1 → `10.0.1.1` | R-CORE1 Gi0/2 → `10.0.1.2` |
| `10.0.1.4/30` | MS2 Gi0/1 → `10.0.1.5` | R-CORE2 Gi0/0 → `10.0.1.6` |
| `10.0.2.0/30` | R-CENTRAL1 Gi0/1 → `10.0.2.1` | R-CENTRAL2 Gi0/0 → `10.0.2.2` |
| `10.0.2.4/30` | R-CORE1 Gi0/1 → `10.0.2.5` | R-CENTRAL1 Gi0/0 → `10.0.2.6` |

La reserva de estas redes frente al direccionamiento de las partes 1 y 2 **debe confirmarse con el equipo**.

## C. Sede Oriente: equipos, VLANs, STP y HSRP

### C.1. Puertos físicos

| Desde | Puerto | Hasta | Puerto | Tipo |
|---|---|---|---|---|
| SW-6 | Fa0/23 | MS1 | Fa0/1 | trunk 83,93 |
| SW-6 | Fa0/24 | MS2 | Fa0/2 | trunk 83,93 |
| SW-7 | Fa0/23 | MS1 | Fa0/3 | trunk 83,93 |
| SW-7 | Fa0/24 | MS2 | Fa0/4 | trunk 83,93 |
| MS1 | Gi0/1 | R-CORE1 | Gi0/2 | puerto enrutado 10.0.1.0/30 |
| MS2 | Gi0/1 | R-CORE2 | Gi0/0 | puerto enrutado 10.0.1.4/30 |

**SW-6:** Fa0/1 a Fa0/7 (PC50–PC56) en VLAN 83. **SW-7:** Fa0/1 a Fa0/7 (PC57–PC63) en VLAN 93. Los puertos a PCs usan `switchport mode access`, `switchport access vlan ...`, `spanning-tree portfast`.

### C.2. VLANs en MS1, MS2, SW-6 y SW-7

Bloque lógico usado en los cuatro switches:

```cisco
configure terminal
vlan 83
 name BOVEDA
exit
vlan 93
 name PLATAFORMA
exit
end
show vlan brief
```

### C.3. MS1 (switch multicapa principal)

Las salidas demostraron que MS1 se configuró como puente raíz de VLAN 83/93 y gateway HSRP **Active** con prioridad 105 en la versión recuperada. Configuración lógica aplicada:

```cisco
configure terminal
ip routing
spanning-tree mode rapid-pvst
spanning-tree vlan 83,93 priority 4096
!
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 83,93
exit
interface FastEthernet0/3
 switchport mode trunk
 switchport trunk allowed vlan 83,93
exit
!
interface Vlan83
 ip address 192.168.83.2 255.255.255.192
 standby 83 ip 192.168.83.1
 standby 83 priority 105
 standby 83 track GigabitEthernet0/1
 standby 83 preempt
 no shutdown
exit
interface Vlan93
 ip address 192.168.93.2 255.255.255.128
 standby 93 ip 192.168.93.1
 standby 93 priority 105
 standby 93 track GigabitEthernet0/1
 standby 93 preempt
 no shutdown
exit
!
interface GigabitEthernet0/1
 description ENLACE_A_R-CORE1
 no switchport
 ip address 10.0.1.1 255.255.255.252
 no shutdown
exit
!
router rip
 version 2
 no auto-summary
 network 10.0.0.0
 network 192.168.83.0
 network 192.168.93.0
 passive-interface default
 no passive-interface GigabitEthernet0/1
exit
ip route 0.0.0.0 0.0.0.0 10.0.1.2
end
```

**Verificaciones**: `show standby brief` → VLAN 83/93 Active; `show spanning-tree vlan 83` y `93` → `This bridge is the root`; `show interfaces trunk`; `show ip route` → `S* 0.0.0.0/0 via 10.0.1.2`, dos VLAN conectadas y rutas RIP hacia CORE.

### C.4. MS2 (switch multicapa secundario)

MS2 fue registrado como Standby con prioridad 100 y en pruebas de pérdida de enlaces LAN de MS1 pasó a Active en ambas VLANs:

```cisco
configure terminal
ip routing
spanning-tree mode rapid-pvst
spanning-tree vlan 83,93 priority 8192
!
interface FastEthernet0/2
 switchport mode trunk
 switchport trunk allowed vlan 83,93
exit
interface FastEthernet0/4
 switchport mode trunk
 switchport trunk allowed vlan 83,93
exit
!
interface Vlan83
 ip address 192.168.83.3 255.255.255.192
 standby 83 ip 192.168.83.1
 standby 83 priority 100
 standby 83 preempt
 no shutdown
exit
interface Vlan93
 ip address 192.168.93.3 255.255.255.128
 standby 93 ip 192.168.93.1
 standby 93 priority 100
 standby 93 preempt
 no shutdown
exit
!
interface GigabitEthernet0/1
 description ENLACE_A_R-CORE2
 no switchport
 ip address 10.0.1.5 255.255.255.252
 no shutdown
exit
router rip
 version 2
 no auto-summary
 network 10.0.0.0
 network 192.168.83.0
 network 192.168.93.0
 passive-interface default
 no passive-interface GigabitEthernet0/1
exit
ip route 0.0.0.0 0.0.0.0 10.0.1.6
end
```

**Verificaciones**: `show standby brief` → Standby en condición normal; `show spanning-tree` → MS1 reconocido como root; Fa0/4 observado `Altn BLK` (es un bloqueo normal por STP); `show ip route` → `S*` vía 10.0.1.6. Pings desde MS2 a `192.168.14.2` (4/5), `192.168.24.2` y `192.168.34.2` (5/5 cada uno).

### C.5. SW-6 (acceso BOVEDA)

```cisco
configure terminal
spanning-tree mode rapid-pvst
interface range FastEthernet0/1 - 7
 switchport mode access
 switchport access vlan 83
 spanning-tree portfast
exit
interface FastEthernet0/23
 switchport mode trunk
 switchport trunk allowed vlan 83,93
exit
interface FastEthernet0/24
 switchport mode trunk
 switchport trunk allowed vlan 83,93
exit
end
```

### C.6. SW-7 (acceso PLATAFORMA)

```cisco
configure terminal
spanning-tree mode rapid-pvst
interface range FastEthernet0/1 - 7
 switchport mode access
 switchport access vlan 93
 spanning-tree portfast
exit
interface FastEthernet0/23
 switchport mode trunk
 switchport trunk allowed vlan 83,93
exit
interface FastEthernet0/24
 switchport mode trunk
 switchport trunk allowed vlan 83,93
exit
end
```

### C.7. Asignación IP de PCs Oriente

Estas 14 direcciones **forman el plan aplicado**; existen pruebas explícitas en PCs piloto y extremos, pero no hay una transcripción completa del `ipconfig` de las 14 PCs en las transcripciones actuales.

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


**Prueba de recuperación HSRP realizada:** se deshabilitaron temporalmente `MS1 Fa0/1` y `MS1 Fa0/3`, MS2 pasó a `Active`, PC56 alcanzó su VIP y otra VLAN tras la transición; luego se restauraron ambos puertos de MS1 y volvió a `Active`. Posteriormente se probó el corte de Gi0/1 y se observó continuidad vía MS2. No se ha demostrado la caída física total de R-CORE1. 

## D. Data Center: equipos, LACP, Router-on-a-Stick

### D.1. Topología de acceso

| Equipo A | Puertos | Equipo B | Puertos | Uso |
|---|---|---|---|---|
| SW-8 | Fa0/23, Fa0/24 | SW-9 | Fa0/23, Fa0/24 | EtherChannel Po1 / LACP |
| SW-9 | Fa0/21, Fa0/22 | SW-10 | Fa0/21, Fa0/22 | EtherChannel Po2 / LACP |
| R-CENTRAL2 | Gi0/1 | SW-8 | Gi0/1 | trunk 14,24,34 |
| SW-8 | Fa0/1–7 | Servidores/PCs CORE_BD | NIC | access VLAN 14 |
| SW-9 | Fa0/1–7 | Servidores/PCs WEB_APPS | NIC | access VLAN 24 |
| SW-10 | Fa0/1–7 | Servidores/PCs NOC | NIC | access VLAN 34 |

Los tres switches tienen creadas las VLAN 14, 24 y 34. Los enlaces de EtherChannel transportan las tres VLAN y aparecieron como `Po1(SU)` / `Po2(SU)` y miembros `(P)` en `show etherchannel summary`.

### D.2. SW-8

```cisco
configure terminal
vlan 14
 name CORE_BD
exit
vlan 24
 name WEB_APPS
exit
vlan 34
 name NOC
exit
!
interface range FastEthernet0/1 - 7
 switchport mode access
 switchport access vlan 14
 spanning-tree portfast
exit
!
interface range FastEthernet0/23 - 24
 channel-group 1 mode active
exit
interface Port-channel1
 switchport mode trunk
 switchport trunk allowed vlan 14,24,34
exit
!
interface GigabitEthernet0/1
 description TRUNK_A_R-CENTRAL2
 switchport mode trunk
 switchport trunk allowed vlan 14,24,34
 no shutdown
exit
end
```

**Comprobación**: `show etherchannel summary` → Po1(SU), Fa0/23(P), Fa0/24(P); `show interfaces trunk` → Po1 y Gi0/1. **Nota:** la configuración troncal exacta de todos los puertos físicos debe contrastarse con `show running-config` antes de reutilizar el bloque.

### D.3. SW-9

```cisco
configure terminal
vlan 14
 name CORE_BD
exit
vlan 24
 name WEB_APPS
exit
vlan 34
 name NOC
exit
!
interface range FastEthernet0/1 - 7
 switchport mode access
 switchport access vlan 24
 spanning-tree portfast
exit
!
interface range FastEthernet0/23 - 24
 channel-group 1 mode active
exit
interface Port-channel1
 switchport mode trunk
 switchport trunk allowed vlan 14,24,34
exit
!
interface range FastEthernet0/21 - 22
 channel-group 2 mode active
exit
interface Port-channel2
 switchport mode trunk
 switchport trunk allowed vlan 14,24,34
exit
end
```

**Comprobación**: `show etherchannel summary` → Po1(SU) miembros Fa0/23(P), Fa0/24(P), y Po2(SU) miembros Fa0/21(P), Fa0/22(P).

### D.4. SW-10

```cisco
configure terminal
vlan 14
 name CORE_BD
exit
vlan 24
 name WEB_APPS
exit
vlan 34
 name NOC
exit
!
interface range FastEthernet0/1 - 7
 switchport mode access
 switchport access vlan 34
 spanning-tree portfast
exit
!
interface range FastEthernet0/21 - 22
 channel-group 2 mode active
exit
interface Port-channel2
 switchport mode trunk
 switchport trunk allowed vlan 14,24,34
exit
end
```

**Comprobación**: `show etherchannel summary` → Po2(SU), Fa0/21(P), Fa0/22(P).

### D.5. R-CENTRAL2 (router de acceso Data Center)

Comandos exactos aportados durante las pruebas de creación de subinterfaces:

```cisco
configure terminal
interface GigabitEthernet0/1
 description ENLACE_A_SW8_DATACENTER
 no ip address
 no shutdown
exit
interface GigabitEthernet0/1.14
 description GATEWAY_CORE_BD
 encapsulation dot1Q 14
 ip address 192.168.14.1 255.255.255.224
exit
interface GigabitEthernet0/1.24
 description GATEWAY_WEB_APPS
 encapsulation dot1Q 24
 ip address 192.168.24.1 255.255.255.192
exit
interface GigabitEthernet0/1.34
 description GATEWAY_NOC
 encapsulation dot1Q 34
 ip address 192.168.34.1 255.255.255.240
exit
interface GigabitEthernet0/0
 description ENLACE_A_R-CENTRAL1
 ip address 10.0.2.2 255.255.255.252
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 10.0.2.1
end
```

**Rutas visibles en `show ip route`:** tres redes `C` `192.168.14.0/27`, `192.168.24.0/26`, `192.168.34.0/28` y una ruta estática por defecto `S*` vía `10.0.2.1`. **No agregar rutas estáticas a las VLAN en este equipo**, porque están directamente conectadas.

### D.6. R-CENTRAL1 (router de distribución de estáticas)

```cisco
configure terminal
interface GigabitEthernet0/1
 description ENLACE_A_R-CENTRAL2
 ip address 10.0.2.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/0
 description ENLACE_A_R-CORE1
 ip address 10.0.2.6 255.255.255.252
 no shutdown
exit
!
ip route 192.168.14.0 255.255.255.224 10.0.2.2
ip route 192.168.24.0 255.255.255.192 10.0.2.2
ip route 192.168.34.0 255.255.255.240 10.0.2.2
!
router ospf 1
 network 10.0.2.4 0.0.0.3 area 0
 redistribute static subnets
exit
end
```

**Comprobación:** `show ip route` → las tres rutas estáticas `S` vía 10.0.2.2; `show ip protocols` → OSPF 1 `Redistributing External Routes from, static`; el enlace OSPF con R-CORE1 acabó formando vecindad `FULL` (vista en R-CORE1).

### D.7. Plan de las 21 IP de Data Center

**El plan de asignación** es asignar los siete hosts de cada switch de `.2` a `.8`, a razón de una IP por puerto Fa0/1–7. **En el material observado no hay pruebas individuales de que los 21 equipos estén ya configurados**. Se comprobaron los `.2` de cada segmento mediante pings y el router. No marcar el resto como terminado hasta inspeccionar `Desktop → IP Configuration`.

| Switch / VLAN | Puerto | IP planeada | Máscara | Gateway | Estado |
|---|---|---|---|---|---|
| SW-8 / 14 | Fa0/1 | `192.168.14.2` | `255.255.255.224` | `192.168.14.1` | Ping confirmado |
| SW-8 / 14 | Fa0/2 | `192.168.14.3` | `255.255.255.224` | `192.168.14.1` | Revisar Desktop > IP Configuration |
| SW-8 / 14 | Fa0/3 | `192.168.14.4` | `255.255.255.224` | `192.168.14.1` | Revisar Desktop > IP Configuration |
| SW-8 / 14 | Fa0/4 | `192.168.14.5` | `255.255.255.224` | `192.168.14.1` | Revisar Desktop > IP Configuration |
| SW-8 / 14 | Fa0/5 | `192.168.14.6` | `255.255.255.224` | `192.168.14.1` | Revisar Desktop > IP Configuration |
| SW-8 / 14 | Fa0/6 | `192.168.14.7` | `255.255.255.224` | `192.168.14.1` | Revisar Desktop > IP Configuration |
| SW-8 / 14 | Fa0/7 | `192.168.14.8` | `255.255.255.224` | `192.168.14.1` | Revisar Desktop > IP Configuration |
| SW-9 / 24 | Fa0/1 | `192.168.24.2` | `255.255.255.192` | `192.168.24.1` | Ping confirmado |
| SW-9 / 24 | Fa0/2 | `192.168.24.3` | `255.255.255.192` | `192.168.24.1` | Revisar Desktop > IP Configuration |
| SW-9 / 24 | Fa0/3 | `192.168.24.4` | `255.255.255.192` | `192.168.24.1` | Revisar Desktop > IP Configuration |
| SW-9 / 24 | Fa0/4 | `192.168.24.5` | `255.255.255.192` | `192.168.24.1` | Revisar Desktop > IP Configuration |
| SW-9 / 24 | Fa0/5 | `192.168.24.6` | `255.255.255.192` | `192.168.24.1` | Revisar Desktop > IP Configuration |
| SW-9 / 24 | Fa0/6 | `192.168.24.7` | `255.255.255.192` | `192.168.24.1` | Revisar Desktop > IP Configuration |
| SW-9 / 24 | Fa0/7 | `192.168.24.8` | `255.255.255.192` | `192.168.24.1` | Revisar Desktop > IP Configuration |
| SW-10 / 34 | Fa0/1 | `192.168.34.2` | `255.255.255.240` | `192.168.34.1` | Ping confirmado |
| SW-10 / 34 | Fa0/2 | `192.168.34.3` | `255.255.255.240` | `192.168.34.1` | Revisar Desktop > IP Configuration |
| SW-10 / 34 | Fa0/3 | `192.168.34.4` | `255.255.255.240` | `192.168.34.1` | Revisar Desktop > IP Configuration |
| SW-10 / 34 | Fa0/4 | `192.168.34.5` | `255.255.255.240` | `192.168.34.1` | Revisar Desktop > IP Configuration |
| SW-10 / 34 | Fa0/5 | `192.168.34.6` | `255.255.255.240` | `192.168.34.1` | Revisar Desktop > IP Configuration |
| SW-10 / 34 | Fa0/6 | `192.168.34.7` | `255.255.255.240` | `192.168.34.1` | Revisar Desktop > IP Configuration |
| SW-10 / 34 | Fa0/7 | `192.168.34.8` | `255.255.255.240` | `192.168.34.1` | Revisar Desktop > IP Configuration |


## E. Routers del backbone modificados 

### E.1. R-CORE1 — RIP de Oriente + OSPF de Central

En el router se preserva el OSPF del núcleo (`10.0.0.0/30` y `10.0.0.8/30` ya existentes). Los cambios atribuibles a esta fase son:

```cisco
configure terminal
interface GigabitEthernet0/2
 description ENLACE_A_MS1
 ip address 10.0.1.2 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 description ENLACE_A_R-CENTRAL1
 ip address 10.0.2.5 255.255.255.252
 no shutdown
exit
!
router rip
 version 2
 no auto-summary
 network 10.0.0.0
 passive-interface default
 no passive-interface GigabitEthernet0/2
 distance 100 10.0.1.1 0.0.0.0
exit
!
router ospf 1
  network 10.0.2.4 0.0.0.3 area 0
  redistribute rip subnets
  redistribute static subnets
exit
!
ip route 192.168.83.0 255.255.255.192 10.0.0.2 115
ip route 192.168.93.0 255.255.255.128 10.0.0.2 115
end
```

**Evidencia tras recuperar el archivo:** `show ip route` recibió `R 192.168.83.0/26` y `R 192.168.93.0/25` vía `10.0.1.1`, con distancia 100; muestra `O E2` hacia el Data Center vía `10.0.2.6`. `show ip ospf neighbor` identificó vecinos R-CORE2, R-CORE3 y R-CENTRAL1 (`10.0.2.6`, estado `FULL/DR`).

**Precaución:** En el simulador el IOS del router no admitió los comandos de route-map intentados. Por ello `redistribute rip subnets` quedó **sin filtro de redes operativo**; se observó además la exportación de prefijos de infraestructura `10.0.1.0/30` y, al menos en la base de datos OSPF, `10.0.2.4/30` como externo histórico. Revisar antes de sumar otras redistribuciones. La presencia de una ACL `SOLO_ORIENTE` no significa que esa ACL ya esté vinculada a la redistribución.

### E.2. R-CORE2 — RIP Oriente y anuncio OSPF de enlace

```cisco
configure terminal
interface GigabitEthernet0/0
 description ENLACE_A_MS2
 ip address 10.0.1.6 255.255.255.252
 no shutdown
exit
router rip
 version 2
 no auto-summary
 network 10.0.0.0
 passive-interface default
 no passive-interface GigabitEthernet0/0
 distance 100 10.0.1.5 0.0.0.0
exit
router ospf 1
 network 10.0.1.4 0.0.0.3 area 0
 passive-interface GigabitEthernet0/0
exit
end
```

**Evidencia:** `show ip route` reportó VLAN 83/93 como rutas RIP vía 10.0.1.5, y tres VLAN del Data Center `O E2` vía 10.0.0.1. `R-CORE1` y `R-CORE3` aprendieron `10.0.1.4/30` como `O` (no E2), lo que permitió que los pings originados en MS2 hacia el Data Center respondieran. **No se agregó `redistribute rip subnets` a R-CORE2**, para no crear un segundo punto de redistribución bidireccional sin planificación.

### E.3. R-CORE3 — nodo de comprobación

**Según las verificaciones registradas no fue necesario cambiar su configuración** para integrar Oriente y Data Center. Se usó para comprobar la propagación: `show ip route` incluyó cinco prefijos `O E2`:

```text
O E2 192.168.14.0/27
O E2 192.168.24.0/26
O E2 192.168.34.0/28
O E2 192.168.83.0/26
O E2 192.168.93.0/25
```

`show ip ospf database external` mostró que los tres prefijos del Data Center se anuncian desde Router ID `10.0.2.6` (R-CENTRAL1), y los dos de Oriente desde Router ID `10.0.0.9` (R-CORE1).

## F. Pruebas registradas y cómo repetirlas

### F.1. Oriente ↔ Data Center (éxito)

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

Las pérdidas de primer paquete **pueden** relacionarse con ARP; las pruebas muestran llegada a destino, pero no permiten afirmar por sí solas la causa de los primeros paquetes fallidos.

### F.2. Comandos de comprobación rápida, por dispositivo

```text
MS1 / MS2:
 show standby brief
 show ip route
 show ip interface brief
 show spanning-tree vlan 83
 show spanning-tree vlan 93

SW-6 / SW-7:
 show vlan brief
 show interfaces trunk

SW-8 / SW-9 / SW-10:
 show vlan brief
 show etherchannel summary
 show interfaces trunk

R-CENTRAL1 / R-CENTRAL2:
 show ip interface brief
 show ip route

R-CORE1:
 show ip protocols
 show ip ospf neighbor
 show ip route

R-CORE2:
 show ip route
 show ip protocols

R-CORE3:
 show ip route
 show ip ospf database external
```

Para pings desde equipos finales, usar `Desktop → Command Prompt`. Para routers / MS, usar CLI en modo privilegiado (`enable`). Los switches 2960 de acceso no tienen IP de gestión asignada, por lo que **ping desde SW-9# o SW-10# no sirve como prueba de conectividad del host**.

## G. Prueba HSRP local ya realizada y reversión

Se aplicó en `MS1`:

```cisco
configure terminal
interface range FastEthernet0/1 , FastEthernet0/3
 shutdown
end
```

Durante la prueba, MS2 pasó a `Active` en grupos 83 y 93. Se probó desde PC56 acceso a la VIP y otra VLAN con 3/4 pings. Se restauró inmediatamente:

```cisco
configure terminal
interface range FastEthernet0/1 , FastEthernet0/3
 no shutdown
end
show standby brief
```

MS1 volvió a Active por prioridad y `preempt`. **No repetir innecesariamente un shutdown sobre la copia que va a recibir el compañero sin hacer un respaldo antes.**

## H. Puntos delicados

1. **No tocar los rangos en uso:** `192.168.83.0/26`, `192.168.93.0/25`, `192.168.14.0/27`, `192.168.24.0/26`, `192.168.34.0/28`; enlaces `10.0.1.0/30`, `10.0.1.4/30`, `10.0.2.0/30` y `10.0.2.4/30`.
2. **No resetear R-CORE1/R-CORE2:** ya contienen procesos OSPF del núcleo + RIP para Oriente; R-CORE1 redistribuye RIP y tiene el enlace con R-CENTRAL1.
3. **No modificar HSRP sin verificar el rol:** MS1 Active y MS2 Standby. Las IP de las PCs son las VIP `.1`, no las SVI `.2` y `.3`.
4. **R-CENTRAL2 enruta las VLAN 14/24/34 con subinterfaces**, y R-CENTRAL1 usa estáticas; no crear una segunda configuración incompatible en los switches.
5. **No añadir a ciegas `redistribute rip subnets` a R-CORE2 ni EIGRP↔OSPF**: documentar direcciones, distancias administrativas, límites de redistribución y evitar bucles o reintroducción de rutas.
6. **Archivo Packet Tracer:** el `.pkt` que el integrante 2 debe utilizar es el de esta etapa, no el archivo inicial. Los archivos `.pkt` no se pueden fusionar por Git.
7. **Restante por separado:** Norte/Occidente pertenecen al integrante 2; convergencia nacional final corresponde a la fase 3 pero debe hacerse tras la configuración de esas dos sedes.




## I. Pruebas adicionales verificadas 

### I.1. EtherChannel LACP Po1: caída y recuperación de SW-8 Fa0/23

| Momento | Verificación / resultado |
|---|---|
| Estado normal | SW-8 `Po1(SU) LACP Fa0/23(P) Fa0/24(P)` |
| Fa0/23 apagado | SW-8 `Po1(SU) LACP Fa0/23(D) Fa0/24(P)` |
| Comunicación con el miembro restante | Server1 → `192.168.24.2`: 4/4; → `192.168.34.2`: 4/4 |
| Restauración | `no shutdown`; ambos puertos nuevamente `(P)` |

### I.2. EtherChannel LACP Po2: caída y recuperación de SW-9 Fa0/21

| Momento | Verificación / resultado |
|---|---|
| Estado normal | SW-9 `Po2(SU) LACP Fa0/21(P) Fa0/22(P)` |
| Fa0/21 apagado | SW-9 `Po2(SU) LACP Fa0/21(D) Fa0/22(P)` |
| Comunicación con el miembro restante | Server1 → `192.168.34.2`: 4/4; → `192.168.24.2`: 4/4 |
| Restauración | `no shutdown`; ambos puertos nuevamente `(P)` |

### I.3. HSRP WAN y rutas alternativas

El comando `standby 83 track GigabitEthernet0/1 20` fue rechazado por esta versión de Packet Tracer. El comando **sin `20`** fue aceptado; `show standby` informó *decrement 10*.

```cisco
! Estado HSRP recuperado de MS1
interface Vlan83
 standby 83 priority 105
 standby 83 preempt
 standby 83 track GigabitEthernet0/1
!
interface Vlan93
 standby 93 priority 105
 standby 93 preempt
 standby 93 track GigabitEthernet0/1
```

- Normal: MS1 prioridad 105/Active, MS2 prioridad 100/Standby; R-CORE1 aprende VLAN 83/93 por RIP con distancia 100 vía 10.0.1.1.
- Corte temporal de `MS1 Gi0/1`: MS1 baja a prioridad 95, MS2 pasa a Active, y en R-CORE1 se activa el respaldo estático hacia R-CORE2.
- Durante el corte, PC56 → servidores `192.168.14.2`, `192.168.24.2` y `192.168.34.2`: **4/4 cada uno** en las pruebas registradas.
- Se restauró MS1 Gi0/1 y se observó regreso a Active por `preempt` y recuperación de pings.
- Se probaron temporalmente rutas con 95/130, pero **no forman parte del `.pkt` recuperado**. El `.pkt` reabierto mostró únicamente rutas flotantes 115 y RIP 100, con HSRP tracking preservado.

**Alcance:** la conmutación WAN se probó antes del cierre accidental. Tras recuperar el `.pkt`, se comprobó el estado normal y la configuración de tracking/rutas, pero no se volvió a apagar el enlace en ese archivo. No afirmar que el equipo completo R-CORE1 quedó aislado y probado.



