# Direccionamiento IP

## Esquema basado en la matrícula

La matrícula **20252140** define la red: se toman los últimos cuatro dígitos (**2140**) como segundo y tercer octeto, resultando en la red **10.21.40.0/24**. Toda la administración de los equipos se realiza dentro de la **VLAN 10 (ADMIN)**.

## Datos de la red

| Parámetro | Valor |
|---|---|
| Red | 10.21.40.0 |
| Máscara | 255.255.255.0 (/24) |
| Rango útil | 10.21.40.1 – 10.21.40.254 |
| Broadcast | 10.21.40.255 |
| Gateway predeterminado | 10.21.40.1 (router) |
| VLAN de administración | VLAN 10 — ADMIN |

## Tabla de direccionamiento

| Dispositivo | Interfaz | Dirección IP | Máscara | Gateway |
|---|---|---|---|---|
| R-CARLOS-2140 (Router) | f0/0 | 10.21.40.1 | 255.255.255.0 | — |
| SW-CARLOS-2140 (Switch) | SVI VLAN 10 | 10.21.40.2 | 255.255.255.0 | 10.21.40.1 |
| PC-Admin (Windows 10) | Ethernet | 10.21.40.10 | 255.255.255.0 | 10.21.40.1 |
| KALI-20252140 (Atacante) | eth0 | Sin IP (puerto espejo) | — | — |

El equipo atacante no requiere dirección IP: su interfaz está conectada al puerto destino del espejo y solo recibe copias del tráfico en modo promiscuo.

## Mapa de puertos del switch

| Puerto | Conexión | VLAN / Función |
|---|---|---|
| Gi0/0 | Enlace al router (f0/0) | VLAN 10 |
| Gi0/2 | PC-Admin (Windows 10) | VLAN 10 — origen del espejo |
| Gi0/1 | Kali (atacante) | Destino del puerto espejo (SPAN) |

## Puerto espejo (SPAN)

- **Origen:** Gi0/2 (tráfico del administrador), en ambos sentidos.
- **Destino:** Gi0/1 (Kali).

El espejo copia el tráfico de administración hacia el puerto del atacante, lo que permite capturar la sesión Telnet durante la demostración del ataque y, tras la mitigación, comprobar que el tráfico SSH viaja cifrado.
