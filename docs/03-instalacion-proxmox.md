# 03-instalacion-proxmox

## Objetivo
Instalar Proxmox dentro de una máquina virtual de VirtualBox en el equipo de clase y dejarlo con la red que diseñé en la fase 2, para poder entrar al panel web desde el navegador.

## Procedimiento
1. Abrí VirtualBox y miré la versión en Ayuda y Acerca de VirtualBox: es la **7.2.4**.
2. Me descargué la ISO de Proxmox VE 9.2.
3. En VirtualBox creé una máquina nueva, `pve-pena`, de tipo Linux Debian 64 bits, con 8192 MB de RAM, 3 vCPUs y un disco de 80 GB.
4. Le puse dos adaptadores de red:
   - Adaptador 1 en NAT, para que tenga Internet.
   - Adaptador 2 en solo-anfitrión (red 192.168.56.0/24), para poder entrar al panel desde mi equipo. Le puse el modo promiscuo en "Permitir todo".
5. Con la máquina apagada, activé la virtualización anidada con VBoxManage.
6. Monté la ISO, arranqué la máquina y seguí el instalador. En la parte de red puse:
   - Hostname: `pve-pena.lab`
   - IP: `10.0.2.20/24`
   - Gateway: `10.0.2.2`
   - DNS: `8.8.8.8`
7. Al acabar quité la ISO y reinicié.
8. Como el instalador solo configura una tarjeta de red, añadí a mano el bridge `vmbr1` con la IP `192.168.56.20` en `/etc/network/interfaces`.
9. Entré desde el navegador a `https://192.168.56.20:8006` con el usuario `root` y funcionó.

## Comandos usados

```bash
# Editar la red para añadir vmbr1
nano /etc/network/interfaces

# Lo que añadí al final del archivo
auto vmbr1
iface vmbr1 inet static
    address 192.168.56.20/24
    bridge-ports nic1
    bridge-stp off
    bridge-fd 0

# Aplicar los cambios
systemctl restart networking

# Comprobaciones
hostnamectl
ip -br addr
pveversion
df -h

# Comprobar que KVM está disponible dentro de Proxmox
egrep -c '(vmx|svm)' /proc/cpuinfo
ls -l /dev/kvm
lsmod | egrep kvm
```

## Evidencias

![Adaptador 1](../evidencias/capturas-o-salidas/1.png)

Adaptador 1 de la máquina en NAT.

![Adaptador 2](../evidencias/capturas-o-salidas/2.png)

Adaptador 2 en solo-anfitrión, con el modo promiscuo en "Permitir todo".

![Almacenamiento](../evidencias/capturas-o-salidas/3.png)

Disco virtual de la máquina, donde está instalado Proxmox.

![Comprobaciones](../evidencias/capturas-o-salidas/4.png)

Comprobaciones dentro de Proxmox: el hostname, las IPs de `vmbr0` y `vmbr1`, la versión (9.2.4) y el disco.

![Panel web](../evidencias/capturas-o-salidas/5.png)

Panel web de Proxmox abierto desde el navegador de mi equipo. Abajo se ve la tarea de actualización con error.

![KVM](../evidencias/capturas-o-salidas/6.png)

Comprobación de KVM dentro de Proxmox: la CPU virtual tiene las extensiones vmx (6 = 3 vCPUs × 2 líneas), existe /dev/kvm y los módulos kvm y kvm_intel están cargados. La virtualización anidada funciona, así que srv-aso y cli-linux se podrán crear como máquinas KVM.

## Incidencias
- **El hostname no acepta la ñ**, así que el nodo se llama `pve-pena`.

## Conclusion
He conseguido instalar Proxmox dentro de VirtualBox y entrar al panel web desde mi equipo, con la red como la diseñé en la fase 2.

## Fase 4: Configuración base del nodo

### 1. Almacenamiento

#### Discos del nodo

Revisé los discos en pve-pena > Discos y desde la consola del nodo.

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
findmnt /
pvs
vgs
lvs -o lv_name,vg_name,lv_size,segtype,data_percent,metadata_percent
```

El nodo solo tiene un disco, `sda`, que es el `pve-pena.vdi` de VirtualBox, en el panel sale como `VBOX_HARDDISK`. Ese VDI es un archivo que está guardado en el disco real del equipo de clase, así que hay dos niveles, el disco que ve Proxmox y el disco físico del anfitrión.

| Dispositivo | Tamaño | Tipo | Uso | Corresponde a |
|---|---|---|---|---|
| `sda` | 80G | Disco | Disco del nodo | pve-pena.vdi |
| `sda1` | 1007K | Partición | Arranque BIOS | pve-pena.vdi |
| `sda2` | 512M | Partición vfat | Arranque EFI | pve-pena.vdi |
| `sda3` | 79,5G | Partición LVM | Volumen físico del grupo pve | pve-pena.vdi |
| `pve-root` | 29,93G | Volumen lógico, ext4 | Sistema /,local y backups | pve-pena.vdi |
| `pve-data` | 29,93G | Thin pool | local-lvm, discos de las VM | pve-pena.vdi |
| `pve-swap` | 7,75G | Volumen lógico | Swap | pve-pena.vdi |

Con `findmnt /` se ve que la raíz está en `/dev/mapper/pve-root`, y en el árbol de `lsblk` se ve que ese volumen está dentro de `sda3`, que es parte de `sda`. Entre `root`, `data`, `swap`, los 9,88G libres y los metadatos se llenan los 80 GB del disco. En el panel pone 85,90 GB y en `lsblk` 80G porque uno usa GB y el otro GiB, pero es lo mismo realmente.

![Discos en consola](../evidencias/capturas-o-salidas/23.png)

Salida de `lsblk`, `findmnt /`, `pvs`, `vgs` y `lvs`, un disco `sda` con el grupo `pve` y los volúmenes `root`, `data` y `swap`.

![Discos en el panel](../evidencias/capturas-o-salidas/24.png)

Discos del nodo en pve-pena > Discos, `/dev/sda` con modelo `VBOX_HARDDISK` y sus tres particiones.

#### Almacenamientos de Proxmox

Revisé los almacenamientos en Datacenter > Storage y desde la consola del nodo.

| Almacenamiento | Backend | Ruta o pool real | Disco que lo sostiene | Contenido habilitado | Espacio disponible |
|---|---|---|---|---|---|
| `local` | Directorio | /var/lib/vz | pve-root (sda3) | Backup, Import, ISO image, Container template | 24 GiB |
| `local-lvm` | LVM-Thin | Grupo pve, thin pool data | pve-data (sda3) | Disk image, Container | 30 GiB |
| `backups` | Directorio | /srv/backups | pve-root (sda3) | Backup | 24 GiB |
| `copias-disco` | Directorio | /mnt/pve/copias-disco | sdb1 (pve-datos.vdi) | Backup | 19 GiB |

`local` y `backups` están los dos en `pve-root`, por eso tienen el mismo espacio libre. Aunque salgan cuatro almacenamientos solo hay dos discos, `local`, `local-lvm` y `backups` salen de `sda`, y `copias-disco` del disco nuevo `sdb`, que explico en la ampliación.

```bash
# Ver los almacenamientos y su espacio
pvesm status
df -h
```

En `df -h`, `local` y `backups` aparecen dentro de `/dev/mapper/pve-root`, porque los dos son carpetas de `/`. `local-lvm` no sale en `df` porque no es una carpeta, es un thin pool, un espacio reservado en LVM del que se van sacando los discos de las máquinas según se crean. Como no tiene sistema de archivos no se monta, y por eso `df` no lo ve.

Subir una ISO, en `local` > Imágenes ISO sí me deja abrir la ventana para cargar una ISO, porque es un directorio y admite ISO. En `local-lvm` no sale esa opción, solo Discos de la VM y Volúmenes de CT. Un pool LVM-thin no sirve para guardar una ISO porque no tiene sistema de archivos, solo reparte espacio para crear discos, y una ISO es un archivo que tiene que ir en una carpeta.

![Almacenamientos en el panel](../evidencias/capturas-o-salidas/9.png)

Almacenamientos del nodo en Datacenter > Storage, `backups`, `local` y `local-lvm`, con el contenido que admite cada uno.

![pvesm status y df -h](../evidencias/capturas-o-salidas/10.png)

Salida de `pvesm status` y `df -h` antes de crear `backups`.

![Subir ISO en local](../evidencias/capturas-o-salidas/26.png)

Ventana para cargar una ISO en `local`, que sí admite ISO.

![local-lvm sin ISO](../evidencias/capturas-o-salidas/27.png)

`local-lvm` es LVM-Thin y solo admite discos de VM y volúmenes de contenedores, no ISO.

#### Destino de las copias

El almacenamiento `backups` en `/srv/backups`, con contenido Backup, lo creé en la sesión anterior con los comandos de abajo, así que uso ese para las copias y no creo otro. Ahora he comprobado dónde está con `findmnt -T` y `df -h`.

```bash
# Crear el almacenamiento de backups
mkdir -p /srv/backups
pvesm add dir backups --path /srv/backups --content backup
pvesm status

# Comprobar dónde está
findmnt -T /srv/backups
df -h /srv/backups
```

Con `findmnt -T` se ve que `/srv/backups` no tiene un disco propio, está dentro de `/dev/mapper/pve-root`, el mismo volumen que el sistema. Tiene 24G libres de 30G.

![Almacenamiento de backups](../evidencias/capturas-o-salidas/11.png)

Creación del almacenamiento `backups` y comprobación de que aparece activo.

![Destino de copias](../evidencias/capturas-o-salidas/25.png)

`findmnt -T` y `df -h` de `/srv/backups`, está en `pve-root` y tiene 24G libres.

**Espacio del anfitrión:**

```bash
ls -lh ~/"VirtualBox VMs"/pve-pena/
df -h ~/"VirtualBox VMs"
```

El disco `pve-pena.vdi` es dinámico, ahora ocupa 4,2 GB y puede crecer hasta 80 GB. En el disco real del anfitrión quedan 138 GB libres, así que hay espacio de sobra para que crezca.

Advertencia: Las copias de `backups` se guardan en el mismo VDI y en el mismo disco físico que el laboratorio. Si ese disco falla, se perderían a la vez las máquinas y sus copias. En un entorno real las copias deberían ir a otro disco o a otro equipo.

![Espacio del anfitrión](../evidencias/capturas-o-salidas/12.png)

Tamaño actual del VDI y espacio libre en el disco del anfitrión.

#### Ampliación: segundo disco virtual

Como se ha pedido en clase, añadí un segundo disco al nodo para tener las copias en un disco distinto al del sistema.

1. Guardé la salida de `lsblk` de antes y apagué Proxmox desde el panel.
2. Con la máquina apagada, en VirtualBox > Configuración > Almacenamiento añadí al controlador SATA un disco nuevo, `pve-datos.vdi`, de 20 GB y reservado dinámicamente. El VDI de instalación lo dejé igual.
3. Arranqué Proxmox y repetí `lsblk`. El disco nuevo es `sdb`, de 20G y sin particiones. Lo comprobé por el tamaño y porque en pve-pena > Discos sale sin usar y con un serial distinto al de `sda`.
4. En pve-pena > Discos > Directorio > Crear: Directorio elegí solo `/dev/sdb`, ext4, el nombre `copias-disco` y Agregar almacenamiento marcado.
5. En Datacenter > Storage edité `copias-disco` para que solo tenga contenido Respaldo, limitado al nodo `pve-pena` y sin compartir.
6. Comprobé el montaje, reinicié el nodo y lo volví a comprobar.

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
lsblk -f
findmnt --mountpoint /mnt/pve/copias-disco
df -h /mnt/pve/copias-disco
pvesm status
```

Proxmox creó la partición `sdb1`, la formateó en ext4 y la montó en `/mnt/pve/copias-disco`. `findmnt` muestra que ese directorio está en `/dev/sdb1`, no en `pve-root` como `backups`. Tiene 20G y 19G libres. Después de reiniciar sigue montado igual y `copias-disco` sale como activo, así que el montaje se mantiene.

Ahora hay dos destinos de copias, `backups` en el disco del sistema y `copias-disco` en el disco nuevo. Aun así, los dos VDI están guardados en el mismo disco físico del equipo de clase, así que esto separa las copias dentro del nodo pero no protege si falla el disco del anfitrión.

![Segundo disco en VirtualBox](../evidencias/capturas-o-salidas/28.png)

Configuración de VirtualBox con la máquina apagada, `pve-datos.vdi` de 20 GB en el puerto SATA 1 junto a `pve-pena.vdi`.

![lsblk con el disco nuevo](../evidencias/capturas-o-salidas/29.png)

`lsblk` después de arrancar, aparece `sdb` de 20G sin particiones.

![Disco nuevo en el panel](../evidencias/capturas-o-salidas/30.png)

pve-pena > Discos, `/dev/sdb` sin usar y con un serial distinto al de `sda`.

![Crear directorio](../evidencias/capturas-o-salidas/31.png)

Creación del directorio `copias-disco` en `/dev/sdb` con ext4.

![Editar copias-disco](../evidencias/capturas-o-salidas/32.png)

`copias-disco` con contenido Respaldo, solo para el nodo `pve-pena` y sin compartir.

![Almacenamientos con copias-disco](../evidencias/capturas-o-salidas/33.png)

Lista de almacenamientos con `copias-disco` añadido.

![Comprobación del montaje](../evidencias/capturas-o-salidas/34.png)

`lsblk -f`, `findmnt`, `df -h` y `pvesm status`, `sdb1` montado en `/mnt/pve/copias-disco` y `copias-disco` activo.

![Comprobación tras reiniciar](../evidencias/capturas-o-salidas/35.png)

Las mismas comprobaciones después de reiniciar el nodo, el disco sigue montado y activo.

**Comprobado y pendiente:** he identificado el disco del nodo y sus volúmenes, he relacionado cada almacenamiento con su disco y su contenido, y he comprobado que `backups` y `copias-disco` están activos, este último también después de reiniciar.

### 2. Red

Revisé la red en pve-pena > System > Network y desde la consola del nodo.

| Interfaz | Tipo | Puerto | IP | Gateway | Adaptador de VirtualBox | Función |
|---|---|---|---|---|---|---|
| `nic0` | Tarjeta de red | — | — | — | Adaptador 1 (NAT) | Puerto de vmbr0 |
| `nic1` | Tarjeta de red | — | — | — | Adaptador 2 (solo-anfitrión) | Puerto de vmbr1 |
| `vmbr0` | Bridge | `nic0` | 10.0.2.20/24 | 10.0.2.2 | NAT | Salida a Internet |
| `vmbr1` | Bridge | `nic1` | 192.168.56.20/24 | — | Solo-anfitrión | Gestión y red del laboratorio |

Cada interfaz se relaciona con su adaptador de VirtualBox por la MAC: `nic0` es `enx08002748564f` (Adaptador 1, MAC `08:00:27:48:56:4F`) y `nic1` es `enx08002741668f` (Adaptador 2, MAC `08:00:27:41:66:8F`).

La IP, la máscara y el gateway coinciden con el diseño de la fase 2. La dirección de gestión es 192.168.56.20, `vmbr1`, desde donde entro al panel en `https://192.168.56.20:8006`. Solo hay una ruta por defecto, por `vmbr0` hacia 10.0.2.2, así que todo lo que va a Internet sale por el NAT. `vmbr1` no lleva gateway porque es la red interna del laboratorio.

```bash
# Interfaces y rutas
ip -br addr
ip route

# DNS y acceso al repositorio
cat /etc/resolv.conf
getent hosts google.com
apt update
```

En `ip -br addr`, `vmbr0` y `vmbr1` están UP con sus IPs. `nic0` y `nic1` no tienen IP porque son los puertos de los bridges, y salen como UNKNOWN porque la tarjeta virtual de VirtualBox no informa del estado del enlace.

Resolución de nombres: el DNS es 8.8.8.8 y funciona, porque `getent hosts google.com` devuelve su IP. El `ping` no responde, pero es una limitación de la red del instituto, no falta de conexión porque `apt update` sí descarga.

Repositorio de paquetes: `apt update` descarga sin problemas los repositorios de Debian (`deb.debian.org` y `security.debian.org`). Los repositorios enterprise de Proxmox (`pve` y `ceph-squid`) dan `401 Unauthorized` porque necesitan suscripción, por eso aparece el error de actualización en el panel. Se corrigió en el punto 5.

![Red en el panel](../evidencias/capturas-o-salidas/14.png)

Red del nodo en *System > Network*: `nic0` y `nic1` con sus MAC y los bridges `vmbr0` (10.0.2.20/24, gateway 10.0.2.2) y `vmbr1` (192.168.56.20/24).

![ip -br addr e ip route](../evidencias/capturas-o-salidas/15.png)

Salida de `ip -br addr` e `ip route`: los dos bridges UP y la ruta por defecto por `vmbr0`.

![DNS y repositorio](../evidencias/capturas-o-salidas/16.png)

DNS configurado, resolución de nombres correcta, ping bloqueado por el NAT y `apt update` con los repositorios de Debian funcionando y los enterprise con error 401.

**Comprobado y pendiente:** las IPs, la máscara y el gateway coinciden con el diseño, cada interfaz está relacionada con su adaptador de VirtualBox, el panel abre desde el anfitrión y el nodo resuelve nombres y descarga paquetes. No queda nada pendiente de la red, el error de los repositorios se arregló en el punto 5.

### 3. Accesos administrativos

#### Cuentas, grupos y permisos

Revisé las cuentas en Datacenter > Permisos > Usuarios, los grupos en Permisos > Grupos y las asignaciones en Permisos, y lo comprobé desde la consola del nodo.

```bash
pveum user list
pveum group list
pveum acl list
pveum role list
```

No hay grupos ni permisos heredados. `root@pam` no tiene ninguna asignación en la lista de permisos porque es el superusuario y ya tiene todos los permisos de serie. Los roles que salen son los que trae Proxmox de serie, `AulaLectura` lo creé después para el ejercicio de abajo.

| Cuenta | Dónde se utiliza | Rol o permisos | Ámbito | Para qué la necesito |
|---|---|---|---|---|
| `root@pam` | Panel de Proxmox y consola del nodo | Administración completa | Todo el nodo (/), sin asignación porque es el superusuario | Instalar, configurar y recuperar el nodo |
| `alumno-lectura@pve` | Panel de Proxmox | Ninguno ahora, en la prueba tuvo `AulaLectura`, solo `Sys.Audit` | Durante la prueba, `/nodes/pve-pena` sin propagar | Probar un acceso limitado de solo lectura |

Solo uso de momento `root@pam` para administrar el nodo. No es una cuenta limitada, es el superusuario y puede hacer de todo, por ejemplo borrar máquinas, apagar el nodo o cambiar la red, así que hay que usarla con cuidado. Los usuarios de dentro de `srv-aso` y `cli-linux` son otra cosa, sirven para entrar en cada máquina y no en el panel de Proxmox, así que los documentaré cuando cree las máquinas.

![Grupos](../evidencias/capturas-o-salidas/36.png)

Permisos > Grupos, no hay ningún grupo creado.

![Cuentas, grupos, permisos y roles](../evidencias/capturas-o-salidas/37.png)

`pveum user list`, `group list`, `acl list` y `role list` antes del ejercicio, solo `root@pam`, sin grupos ni asignaciones y los roles de serie.

#### Ejercicio: acceso limitado

Hice el ejercicio con la sesión de `root@pam` abierta en una ventana y la cuenta limitada en una ventana privada, sin tocar los permisos de `root@pam`.

1. Creé el usuario `alumno-lectura` en el dominio `pve`, habilitado y sin grupos.
2. Entré con él sin ningún rol. Puede iniciar sesión, pero el nodo no muestra datos y su menú solo tiene Buscar, Historial de tareas y Suscripción, no aparece Resumen.
3. Creé el rol `AulaLectura` solo con `Sys.Audit`, que es el permiso para ver el estado del sistema.
4. Lo asigné a `alumno-lectura@pve` en la ruta `/nodes/pve-pena` sin propagar. Cerré la sesión de prueba y volví a entrar, y ya podía ver el Resumen del nodo.
5. Probé dos consultas a la API desde la ventana privada, `status` y `syslog`.
6. Quité la asignación y volví a cargar el estado del nodo con la misma sesión.

| Cuenta y situación | Prueba | Resultado previsto | Resultado obtenido y explicación |
|---|---|---|---|
| `alumno-lectura@pve`, sin ACL | Iniciar sesión | Permitido, sin acceso al estado del nodo | Permitido. Entra y sale su usuario arriba, pero el nodo no muestra datos y no tiene la opción Resumen |
| Con `AulaLectura` en el nodo | Consultar `status` | Permitido | Permitido. Devuelve el JSON con `uptime`, `cpu`, `memory` y `loadavg`, porque tiene `Sys.Audit` |
| Con `AulaLectura` en el nodo | Consultar `syslog` | Denegado, HTTP 403 | Denegado. Sale `Permission check failed (/nodes/pve-pena, Sys.Syslog)`, porque el rol no tiene `Sys.Syslog` |
| Tras retirar la asignación | Consultar `status` | Denegado, HTTP 403 | Denegado. Sale `Permission check failed (/nodes/pve-pena, Sys.Audit) (403)`. La cuenta sigue existiendo y la sesión abierta, lo que he quitado es el permiso |

```text
https://192.168.56.20:8006/api2/json/nodes/pve-pena/status
https://192.168.56.20:8006/api2/json/nodes/pve-pena/syslog?limit=1
```

Estado final: la cuenta `alumno-lectura@pve` y el rol `AulaLectura` siguen creados, pero sin ninguna asignación, así que la cuenta no puede ver el nodo.

![Crear usuario](../evidencias/capturas-o-salidas/38.png)

Creación de `alumno-lectura` en el dominio `pve`, sin grupos.

![Usuarios](../evidencias/capturas-o-salidas/39.png)

Lista de usuarios con `root@pam` y `alumno-lectura@pve`.

![Sin rol](../evidencias/capturas-o-salidas/40.png)

Sesión de `alumno-lectura@pve` sin rol, el nodo sale sin datos.

![Nodo sin Resumen](../evidencias/capturas-o-salidas/41.png)

Sin rol, el menú del nodo no tiene Resumen.

![Crear rol](../evidencias/capturas-o-salidas/42.png)

Creación del rol `AulaLectura` solo con `Sys.Audit`.

![Asignar permiso](../evidencias/capturas-o-salidas/43.png)

Asignación de `AulaLectura` a `alumno-lectura@pve` en `/nodes/pve-pena`, sin propagar.

![Lista de permisos](../evidencias/capturas-o-salidas/44.png)

La asignación en la lista de permisos.

![Resumen con rol](../evidencias/capturas-o-salidas/45.png)

Con el rol, `alumno-lectura@pve` ya ve el Resumen del nodo.

![status permitido](../evidencias/capturas-o-salidas/46.png)

Consulta a `status` permitida, devuelve los datos del nodo en JSON.

![syslog denegado](../evidencias/capturas-o-salidas/47.png)

Consulta a `syslog` denegada por falta de `Sys.Syslog`.

![Permiso retirado](../evidencias/capturas-o-salidas/48.png)

Lista de permisos vacía después de quitar la asignación.

![status denegado](../evidencias/capturas-o-salidas/49.png)

Después de quitar el permiso, el estado del nodo da error 403 por falta de `Sys.Audit`.

#### Firewall y aislamiento

```bash
pve-firewall status
```

Firewall: `pve-firewall status` devuelve `disabled/running`, el servicio está en marcha pero el firewall no está activado, así que no filtra nada.

Aislamiento del laboratorio:
- El panel (`https://192.168.56.20:8006`) solo es accesible desde el equipo anfitrión, porque `vmbr1` está en una red solo-anfitrión de VirtualBox que no sale a la red del aula.
- La salida a Internet es por NAT (`vmbr0`), el nodo puede salir, pero desde la red del aula no se puede entrar porque no hay reenvío de puertos.
- `srv-aso` y `cli-linux` irán en `vmbr1`, aislados de la red del centro.
- Las contraseñas no aparecen en las capturas ni en el repositorio.

![Usuarios iniciales](../evidencias/capturas-o-salidas/17.png)

Usuarios del nodo al empezar la fase, solo `root@pam`.

![Cuentas, permisos y firewall](../evidencias/capturas-o-salidas/18.png)

Salida de `pveum user list`, `pveum acl list` y `pve-firewall status` al empezar la fase, firewall desactivado.

**Comprobado y pendiente:** he revisado las cuentas, los grupos y los permisos, y el acceso limitado de `alumno-lectura@pve` funciona como se esperaba, lee el estado con `Sys.Audit`, no puede leer el syslog y pierde el acceso al quitarle el permiso. Queda pendiente borrar la cuenta y el rol si el profesor indica que no se van a usar más.

### 4. Reparto de recursos

Partí del presupuesto del inventario y lo ajusté con lo que he medido tras instalar.

```bash
# En el anfitrión, pc de clase
nproc
free -h

# En el nodo Proxmox
nproc
free -h
```

Datos medidos:
- Anfitrión, PC de clase: 8 hilos y 15 GiB de RAM. Le doy a la VM `pve-pena` 3 vCPU y 8 GB, así que quedan 5 hilos y unos 7 GB para LliureX y VirtualBox.
- Nodo `pve-pena`: 3 vCPU y 7,8 GiB de RAM. Sin ninguna máquina encendida, Proxmox gasta 1,5 GiB.
- Almacenamiento: `local-lvm` tiene unos 30 GiB para discos de máquinas, y `local`/`backups` unos 24 GiB libres.

| Elemento | CPU/vCPU | RAM | Disco o almacenamiento | Motivo del reparto |
|---|---|---|---|---|
| Nodo Proxmox | 3 vCPU (compartidas con las máquinas) | 2 GB reservados | Sistema en `local`  | Proxmox gasta 1,5 GiB sin máquinas, con 2 GB el panel y la consola siguen respondiendo con servidor y cliente encendidos |
| srv-aso | 2 vCPU | 2 GB | 10 GB en `local-lvm` | Es el servidor del servicio ASO y el que más carga tendrá; mantengo lo del inventario |
| cli-linux | 1 vCPU | 2 GB | 8 GB en `local-lvm` | Solo hace de cliente para probar el servicio, le bajo a 1 vCPU respecto al inventario para no repartir más CPU de la necesaria |
| Plantillas, ISO, copias y margen | — | 1,8 GB libres | Plantilla 8 GB en `local-lvm`, ISO en `local`, copias en `backups` y en `copias-disco` | Margen para realizar las siguientes fases |
| Anfitrión (CLASE) | 5 hilos | ~7 GB | 138 GB libres en el disco real | Que LliureX y VirtualBox no se queden sin recursos |

Comprobación de que cabe:
- RAM del nodo: 2 + 2 + 2 = 6 GB de 7,8 GiB, y queda 1,8 GB de margen.
- Disco en `local-lvm`: 10 + 8 + 8 = 26 GB de 30 GiB, y quedan unos 4 GB. Como es LVM-Thin, los discos solo ocupan lo que se usa de verdad, así que el margen real será mayor.
- vCPU: 2 + 1 = 3, las mismas que tiene el nodo. Las vCPU se comparten, así que el nodo puede seguir funcionando aunque las dos máquinas trabajen a la vez.

No consumo todos los recursos: el objetivo es poder administrar el nodo mientras `srv-aso` y `cli-linux` funcionan.

![Recursos del anfitrión](../evidencias/capturas-o-salidas/19.png)

Hilos y RAM del anfitrión PC Clase (`nproc` y `free -h`).

![Recursos del nodo](../evidencias/capturas-o-salidas/20.png)

vCPU y RAM del nodo Proxmox sin máquinas encendidas: 3 vCPU y 1,5 GiB usados de 7,8 GiB.

**Comprobado y pendiente:** el reparto deja margen de RAM y disco en el nodo y en el anfitrión para tener `srv-aso` y `cli-linux` encendidas a la vez. Queda pendiente comprobarlo de verdad cuando cree las máquinas más adelante.

### 5. Repositorios

Los repositorios enterprise de Proxmox (`pve-enterprise` y `ceph-squid`) daban `401 Unauthorized` porque necesitan suscripción. Siguiendo la indicación del profesor, los desactivé en pve-pena > Actualizaciones > Repositorios y añadí el repositorio `pve-no-subscription`. Ahora `apt update` descarga todo sin errores, incluido `download.proxmox.com`.

```bash
apt update
```

![Repositorios](../evidencias/capturas-o-salidas/21.png)

Repositorios del nodo, los enterprise desactivados y `pve-no-subscription` activado. El aviso amarillo solo indica que no se recomienda para producción.

![apt update sin errores](../evidencias/capturas-o-salidas/22.png)

`apt update` sin errores, descarga de Debian y de `download.proxmox.com`.

**Comprobado y pendiente:** los repositorios enterprise están desactivados, `pve-no-subscription` está activo y `apt update` termina sin errores. No queda nada pendiente.

### Comprobado y pendiente

He comprobado que el panel es accesible desde el anfitrión, que el nodo tiene la red prevista y resuelve nombres, que los repositorios funcionan sin errores, que los almacenamientos `local`, `local-lvm`, `backups` y `copias-disco` están activos, que el disco nuevo sigue montado después de reiniciar, que el acceso limitado de `alumno-lectura@pve` funciona como se esperaba y que el reparto de recursos deja margen para continuar.

Pendiente: Borrar `alumno-lectura@pve` y el rol `AulaLectura` si el profesor indica que no se van a usar más.

[Volver al indice](../README.md)
