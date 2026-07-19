# Curso Tec de Mexico - Redes

## Sesión 1 (Redes)

### 1.1 Tipos de redes: LAN y WAN

| Características | LAN | WAN |
|---|---|---|
| Alcance | 100 m - pocos KM | Cientos a miles Gbps |
| Velocidad | 100 Mbps - 10 Gbps | 1 Mbps - varios Gbps |
| Latencia | 1 ms | 10 ms - 100+ms |
| Costo | Bajo a moderado | Elevado |
| Propiedad | Organización interna | Compartida por ISP |
| Seguridad | Mayor control | Requiere VPN |
| Medios comunes | UTP, Wifi, fibra óptica | Fibra submarina, satélite, MPLS |
| Ej: | Oficina, Universidad, hogar | Internet, Red, corporativa global |

**Buenas prácticas:** LAN para usuarios internos con alta velocidad - WAN con VPN para comunicar sedes distantes

### 1.2 Topología de red - Bus y Estrella

#### Comparativa de topologías

| | BUS | ESTRELLA | ANILLO | MALLA | HIBRIDA |
|---|---|---|---|---|---|
| | + Sin dispositivo central | + Sin colisiones (Switch full duplex) | Token circulante - sin colisiones | N(N-1)/2 enlaces en malla total | Combina 2+ topologías |
| | + Económico | + Falla = solo ese nodo | Latencia predecible | Muy costosa en malla completa | Flexibilidad máxima |
| | Colisiones frecuentes | + Fácil instalación y diagnostico | Un nodo roto puede detener el anillo | Múltiples rutas simultaneas | Redundancia donde más importa |
| | Fallo del cable = toda la red cae | Switch = Punto único de fallo | Uso: PROFIBUS industrial, Token Ring IBM | Alta tolerancia a fallos | Mayor complejidad y costos |
| | Estado: Obsoleta (Can bus en autos) | Estado: Dominante en redes actuales | Estado: Obsoleta en LAN | Uso: Backbone ISP, internet | Uso: Campus, empresas medianas |

| Topología | Colisiones | Fallo un nodo | Costo | Estado actual |
|---|---|---|---|---|
| BUS | Frecuentes | Cae toda la red | Muy bajo | Obsoleta |
| Estrella | Sin colisiones | Solo ese nodo | Bajo - medio | Dominante |
| Anillo | Sin colisiones | Puede parar anillo | Medio | Obsoleta en LAN |
| Malla | Sin colisiones | Sin impacto (parcial) | Muy alto | Backbones ISP |
| Hibrida | Depende de la zona | Variable | Alto | Universal |


### 1.3 Medios de transmisión - Cable UTP

Cable de Par Trenzado (UTP/STP): 4 pares de hilos de cobre trenzados - el trenzado reduce la diafonía (crosstalk)

| Categorías | Velocidad | Distancia | Uso |
|---|---|---|---|
| Cat5e | 1 Gbps | 100 m | Hogares/Oficinas |
| Cat6 | 10 Gbps (55 m) | 100 m | Oficinas/DC |
| Cat6A | 10 Gbps | 100 m | Data centers |
| Cat7 | 10 Gbps | 100 m | Industrial (STP) |

#### Fibra Óptica

| | Monomodo (SMF) | Multimodo (MMF) |
|---|---|---|
| Núcleo/Transmisión: | Núcleo 8 - 10 um - haz de luz | Núcleo 50 um - múltiples haces |
| Velocidad máx. | 100+ Gbps | 10 - 100 Gbps |
| Distancia máx. | 80+ km | 150 - 400 m |
| Uso típico | WAN, cables submarinos, ISP | Data centers, campus |
| Conectores | LC, SC | LC, SC, MTP/MPO |

**Principio clave:** Reflexión interna total - la luz rebota dentro del núcleo y recorre grandes distancias con pérdida mínima. Inmune a interferencias EM.

**Conector:** RJ-45 | **Estándares:** T568A y T568B

**Ventajas:** + Económico y fácil de instalar + Alta disponibilidad de equipos + Estándar universal en LAN
**Desventajas:** - Máximo 100 m sin repetidor - Susceptible a interferencia EM - STP más costoso y rígido

### 1.3 Comunicaciones inalámbricas y comparativas de medios

#### WiFi (IEEE 802.11)

| Banda | Velocidad | Alcance interior | Interferencia |
|---|---|---|---|
| 2.4 GHz | Hasta 600 Mbps | ~45 m | Alta (microondas, vecinos) |
| 5 GHz | Hasta 3.5 Gbps | ~20 m | Baja |
| 6 GHz (WiFi 6E) | Hasta 9.6 Gbps | ~10 - 15 m | Muy baja |

#### Comparativa de medios

| Medio | Velocidad | Distancia | Costo | Interferencia |
|---|---|---|---|---|
| UTP Cat6 | 1 - 10 Gbps | 100 m | Bajo | Media |
| Fibra multimodo | 10 - 100 Gbps | 400 m | Medio - alto | Nula |
| Fibra monomodo | 100+ Gbps | 80+ km | Alto | Nula |
| WiFi6 (5 GHz) | Hasta 9.6 Gbps* | ~20 m | Bajo | Media |

### 1.4 Conceptos clave: Ancho de banda y Latencia

| | Ancho de banda | Latencia (PING) | Throughput | Jitter |
|---|---|---|---|---|
| Definición | Capacidad máxima teórica del enlace | Tiempo de un paquete de origen a destino | Velocidad real de transferencia de datos útiles | Variación en la latencia entre paquetes |
| Unidad | Mbps / Gbps | Milisegundos (ms) | Siempre < ancho de banda teórico | Milisegundos (ms) |
| Analogía | Autopista de 4 carriles = 100 Mbps. Más carriles = más autos simultáneos | Tiempo en responder una carta = latencia. Menos ms = respuesta más rápida | ISP anuncia 100 Mbps -> descarga real: 85 Mbps. Diferencia: sobrecarga de protocolos + compartición | Paquetes llegan 20ms, 80ms, 15ms, 90ms = Cortaduras y silencios en VoIP |
| Ejemplos | Streaming 4K: ~25 Mbps por pantalla. Videollamada HD: ~3.5 Mbps. Videojuego online: <5 Mbps (Latencia > BW) | LAN local: < 1 ms. ISP mismo país: 5 - 20 ms. Otro continente: 100 - 200 ms | ¿Por qué es menor que el BW? Encabezados TCP/IP (overhead), Retransmisiones por error, Congestión de red | Impacto crítico en: VoIP/videollamadas, Streaming en vivo (sin buffer), Videojuegos competitivos. Solución: Buffer de desjitter (añade latencia) |

**Notas importantes:**
- Mayor BW != mejor experiencia si la latencia es alta
- Videojuegos: < 50 ms | VoIP: < 150 ms
- Medir: speedtest.net (throughput real)
- Jitter aceptable en VoIP: < 30 ms

#### Resumen de parámetros de red

| Parámetro | Definición | Unidad | Valor ideal | Aplicación crítica |
|---|---|---|---|---|
| Ancho de banda | Capacidad máxima del enlace | Mbps / Gbps | 25 Mbps (4K) | Streaming, descargas |
| Latencia | Tiempo de tránsito origen -> destino | ms (milisegundos) | < 50 ms (gaming) | Videojuegos, VoIP |
| Throughput | Velocidad real de datos útiles | Mbps | ~90% del BW | Transferencias masivas |
| Jitter | Variación de la latencia | ms (milisegundos) | < 30 ms (VoIP) | Videollamadas, VoIP |

**Ejemplos prácticos:**
1. Un jugador tiene 200 Mbps pero experimenta lag → Problema: de latencia o jitter, no de BW
2. Descarga real 60 Mbps en enlace de 100 Mbps → Problema: Sobrecarga o congestión
3. Videollamada con voz cortada aunque internet 'funciona' → Problema: Jitter o conexión errónea

### 1.5 Modelo OSI - 7 capas

| Capa | Función | Protocolos/Ejemplos | Unidad de datos |
|---|---|---|---|
| 7 Aplicación | Interfaz con el usuario | HTTP, FTP, SMTP, DNS | Datos |
| 6 Presentación | Cifrado, compresión, formato | TLS/SSL, JPEG, ASCII | Datos |
| 5 Sesión | Establecer y gestionar sesiones | NetBIOS, RPC, SQL | Datos |
| 4 Transporte | Entrega confiable extremo a extremo | TCP, UDP | Segmento |
| 3 Red | Direccionamiento IP y enrutamiento | IP, ICMP, OSPF | Paquete |
| 2 Enlace de datos | Direccionamiento MAC, acceso al medio | Ethernet, WiFi, PPP | Trama |
| 1 Física | Transmisión de bit por el medio | UTP, fibra, señales RF | Bits |


### Conclusiones
- LAN Y WAN son complementarias: LAN para alta velocidad interna; WAN para conectar sedes y acceder a internet con VPN. 
- La topología defina como fluye la información y determina la tolerancia a fallos: estrella domina hoy por su facilidad de mantenimiento.
- El medio de trasmisión equilibra velocidad, distancia, costo e interferencia: UTP para LAN cortas; fibra para larga distancia o alta velocidad.
- BW + latencia + throughput + jitter describen juntos la calidad real de la red. Un solo parámetro no es suficiente para diagnosticar. 
- OSI organiza la comunicación en 7 capas conceptuales; TCP/IP la incrementa en capas reales. Ambos con herramientas complementarias.
- La encapsulación agrega encabezados capa a capa en el emisor; la desencapsulacion los elimina en el receptor. Cada PDU tiene un nombre propio.
