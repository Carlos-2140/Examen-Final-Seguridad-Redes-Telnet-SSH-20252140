# Examen Final — Ataque y Mitigación: de Telnet a SSH

**▶️ Video de demostración (YouTube):** [Ver demostración](https://www.youtube.com/watch?v=vy4ZKRoky8c)

**Estudiante:** Carlos Ariel · **Matrícula:** 20252140
**Entorno:** GNS3 · Router Cisco IOS 12.4 · Switch Cisco IOSvL2 15.2 · PC administrador Windows 10 · Kali Linux (atacante)

---

## Propósito

Demostrar, en un entorno de laboratorio **aislado**, el riesgo de administrar equipos de red con **Telnet** (sin cifrado): mediante un puerto espejo se captura una sesión de administración y se recuperan las credenciales en texto claro. Luego se **mitiga** migrando la administración a **SSH versión 2**, deshabilitando Telnet y restringiendo el origen de la administración. Todas las pruebas se realizan contra equipos y cuentas de prueba creados para esta práctica.

---

## Topología

![Topología en GNS3](Topologia/Topologia.png)

![Diagrama de la topología](Topologia/Examen%20Final_%20Ataque%20y%20Mitigaci%C3%B3n%20segura.png)

La red es **10.21.40.0/24**, dentro de la **VLAN 10 (ADMIN)**. El switch replica (SPAN) el tráfico del PC administrador (Gi0/2) hacia el puerto del atacante (Gi0/1), lo que permite capturar la sesión de administración.

---

## Direccionamiento

| Dispositivo | Interfaz | Dirección IP | Gateway |
|---|---|---|---|
| R-CARLOS-2140 (Router) | f0/0 | 10.21.40.1/24 | — |
| SW-CARLOS-2140 (Switch) | SVI VLAN 10 | 10.21.40.2/24 | 10.21.40.1 |
| PC-Admin (Windows 10) | Ethernet | 10.21.40.10/24 | 10.21.40.1 |
| KALI-20252140 (Atacante) | eth0 | Sin IP (puerto espejo) | — |

Detalle completo (red, máscara, rango útil, broadcast y mapa de puertos) en [Direccionamiento/README.md](Direccionamiento/README.md).

---

## 1. Conectividad base (antes del ataque)

Antes de atacar se verifica que la red funciona y que la administración está configurada por Telnet.

#### 1.1 Router — interfaz y líneas VTY (Telnet)
![Router show ip interface brief](Evidencias/antes-01-router-show-ip-int-brief.png)

**Descripción:** FastEthernet0/0 activo con 10.21.40.1 y las líneas VTY con `transport input telnet`.

#### 1.2 Switch — interfaz de gestión
![Switch show ip interface brief](Evidencias/antes-02-switch-show-ip-int-brief.png)

**Descripción:** SVI de la VLAN 10 activo con 10.21.40.2.

#### 1.3 Switch — VLAN de administración
![Switch show vlan brief](Evidencias/antes-03-switch-show-vlan-brief.png)

**Descripción:** VLAN 10 (ADMIN) con los puertos Gi0/0 y Gi0/2.

#### 1.4 Switch — puerto espejo (SPAN)
![Switch monitor session](Evidencias/antes-04-switch-monitor-session.png)

**Descripción:** Sesión SPAN con origen Gi0/2 y destino Gi0/1 (hacia el atacante).

#### 1.5 PC administrador — direccionamiento
![Windows ipconfig](Evidencias/antes-05-windows-ipconfig.png)

**Descripción:** El PC administrador con 10.21.40.10 y gateway 10.21.40.1.

#### 1.6 PC administrador — conectividad
![Windows ping](Evidencias/antes-06-windows-ping.png)

**Descripción:** Ping correcto al router (10.21.40.1) y al switch (10.21.40.2), sin pérdida.

---

## 2. Ataque: captura de credenciales por Telnet

Con el puerto espejo activo, el atacante (Kali) ejecuta Wireshark en su interfaz y el administrador abre una sesión Telnet al router. El switch envía una copia de ese tráfico a Kali.

#### 2.1 Captura de la sesión Telnet
![Wireshark paquetes Telnet](Evidencias/ataque-01-wireshark-telnet-paquetes.png)

**Descripción:** Paquetes Telnet entre el PC administrador (10.21.40.10) y el router (10.21.40.1).

#### 2.2 Credenciales en texto claro
![Wireshark Follow TCP Stream](Evidencias/ataque-02-wireshark-telnet-credenciales.png)

**Descripción:** *Follow TCP Stream* mostrando el usuario y la contraseña de administración en texto claro.

### Explicación del riesgo

Telnet no cifra la comunicación: el usuario, la contraseña, el `enable secret` y cada comando viajan en texto plano. Cualquiera con acceso al camino del tráfico (un puerto espejo, un *hub*, envenenamiento ARP o un switch comprometido) puede leer esa información y, con las credenciales de administración, tomar control total del router y del switch: modificar la configuración, redirigir el tráfico, dejar la red fuera de servicio o usar los equipos como punto de pivote. Durante la captura quedó expuesta incluso la configuración completa del equipo.

---

## 3. Mitigación: SSH v2, Telnet deshabilitado y origen restringido

Se aplican los mismos controles en el router y en el switch:

- **SSH versión 2** (`crypto key generate rsa` + `ip ssh version 2`): genera el par de llaves RSA y cifra toda la sesión de administración; descarta SSHv1.
- **Telnet deshabilitado** (`transport input ssh` en las líneas VTY): las VTY solo aceptan SSH, por lo que el puerto 23 deja de responder.
- **Origen restringido** (ACL `ADMIN-REMOTA` + `access-class in`): solo el PC administrador (10.21.40.10) puede abrir sesión; cualquier otro origen se rechaza y se registra.
- **Endurecimiento adicional:** `service password-encryption`, `exec-timeout` y límites de tiempo e intentos de SSH.

#### 3.1 Router — SSH habilitado
![Router show ip ssh](Evidencias/despues-01-router-show-ip-ssh.png)

**Descripción:** SSH habilitado, versión 2.0, en el router.

#### 3.2 Router — líneas VTY tras la mitigación
![Router line vty SSH](Evidencias/despues-02-router-line-vty-ssh.png)

**Descripción:** VTY con `transport input ssh` y `access-class ADMIN-REMOTA in`.

#### 3.3 Switch — SSH habilitado
![Switch show ip ssh](Evidencias/despues-03-switch-show-ip-ssh.png)

**Descripción:** SSH habilitado, versión 2.0, en el switch.

#### 3.4 Switch — líneas VTY tras la mitigación
![Switch line vty SSH](Evidencias/despues-04-switch-line-vty-ssh.png)

**Descripción:** VTY con `transport input ssh` y `access-class ADMIN-REMOTA in`.

---

## 4. Comprobación (después)

#### 4.1 Telnet ya no responde
![Telnet rechazado](Evidencias/despues-05-windows-telnet-rechazado.png)

**Descripción:** Desde el PC administrador, Telnet al router falla: puerto 23 cerrado.

#### 4.2 Sesión SSH cifrada
![Wireshark SSH](Evidencias/despues-06-wireshark-ssh-paquetes.png)

**Descripción:** El mismo puerto espejo ahora captura una sesión SSHv2 entre 10.21.40.10 y 10.21.40.1.

#### 4.3 Contenido cifrado
![Wireshark SSH cifrado](Evidencias/despues-07-wireshark-ssh-cifrado.png)

**Descripción:** El contenido de la sesión SSH es ilegible; solo la negociación de versión es visible.

#### 4.4 Origen no autorizado denegado
![Switch SSH denegado](Evidencias/despues-08-switch-ssh-denegado-acl.png)

**Descripción:** Un intento de SSH desde el switch (origen no permitido) es rechazado.

#### 4.5 Registro del bloqueo
![Router access-list](Evidencias/despues-09-router-access-list-hits.png)

**Descripción:** La ACL `ADMIN-REMOTA` muestra accesos permitidos al host 10.21.40.10 y coincidencias en el `deny` (intentos bloqueados).

---

## Archivos de configuración

| Equipo | Archivo |
|---|---|
| Router | [running-config-R-CARLOS-2140.txt](Configuraciones/running-config-R-CARLOS-2140.txt) |
| Switch | [running-config-SW-CARLOS-2140.txt](Configuraciones/running-config-SW-CARLOS-2140.txt) |

---

## Resultados y observaciones

| Objetivo | Resultado |
|---|---|
| Conectividad base | Correcta en toda la VLAN 10 antes del ataque. |
| Ataque por Telnet | Credenciales recuperadas en texto claro mediante el puerto espejo. |
| Mitigación | SSH v2 activo, Telnet deshabilitado y administración restringida al PC administrador. |
| Comprobación | SSH cifrado verificado, Telnet sin respuesta y origen no autorizado bloqueado por la ACL. |

**Observaciones:** las credenciales mostradas pertenecen a cuentas de prueba de un laboratorio aislado. En los archivos de configuración las contraseñas se presentan redactadas; son copias de documentación, no aptas para restauración.
