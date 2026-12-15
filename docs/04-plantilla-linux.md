# Fase 5. Plantilla Linux

En esta fase hay que preparar dos bases Linux, una máquina virtual y un contenedor, para luego convertirlas en plantilla y clonarlas. De momento he creado las dos bases, la conversión a plantilla se hará cuando lo explique el profesor.

## 1. Origen y recursos

| Tipo | ID | Nombre | Origen | CPU | RAM | Disco | Red |
|---|---|---|---|---|---|---|---|
| VM | 900 | linux-base-v1 | ISO `debian-13.6.0-amd64-netinst.iso` | 1 vCPU | 1 GiB | 8 GiB en `local-lvm` | vmbr1, 192.168.56.60/24 |
| LXC | 901 | lxc-base-v1 | Plantilla `debian-13-standard_13.6-1_amd64.tar.zst` | 1 núcleo | 512 MiB + 512 MiB swap | 4 GiB en `local-lvm` | vmbr1, 192.168.56.61/24 |

He elegido Debian 13 porque es el mismo sistema que lleva Proxmox por debajo. La ISO es la netinst porque pesa poco y descarga solo lo que hace falta.

### Descarga de la ISO

La ISO la he descargado directamente desde Proxmox, con **Descargar desde URL**, y se guarda en `local`.

![Descarga de la ISO desde URL](../evidencias/capturas-o-salidas/50.png)
![ISO descargada en local](../evidencias/capturas-o-salidas/51.png)

### Descarga de la plantilla del contenedor

La plantilla de Debian 13 para contenedores la he descargado desde **local > Plantillas de CT > Plantillas**. La descarga termina bien y comprueba el checksum.

![Descarga de la plantilla CT](../evidencias/capturas-o-salidas/72.png)
![Plantilla en local](../evidencias/capturas-o-salidas/73.png)

### NAT en el nodo

Las dos bases van en vmbr1, que es la red solo-anfitrión, y esa red no tiene Internet. Sin Internet no se pueden instalar paquetes ni actualizar, así que he hecho que el nodo haga NAT de 192.168.56.0/24 hacia vmbr0. He añadido estas líneas al bloque de vmbr1 en `/etc/network/interfaces`:

    post-up   echo 1 > /proc/sys/net/ipv4/ip_forward
    post-up   iptables -t nat -A POSTROUTING -s 192.168.56.0/24 -o vmbr0 -j MASQUERADE
    post-down iptables -t nat -D POSTROUTING -s 192.168.56.0/24 -o vmbr0 -j MASQUERADE

Lo he aplicado con `ifreload -a`. El reenvío sale a `1` y aparece la regla MASQUERADE.

![Configuración de vmbr1 con NAT](../evidencias/capturas-o-salidas/52.png)
![Reenvío activo y regla MASQUERADE](../evidencias/capturas-o-salidas/53.png)

## 2. Preparación

### Creación de la VM 900

La he creado con **Crear VM** con estos valores:

| Pestaña | Valores |
|---|---|
| General | Nodo pve-pena, ID 900, nombre linux-base-v1 |
| SO | ISO de Debian 13.6, tipo Linux |
| Sistema | VirtIO SCSI single, SeaBIOS, Qemu Agent activado |
| Discos | SCSI, local-lvm, 8 GiB, Descartar activado |
| CPU | 1 zócalo, 1 núcleo |
| Memoria | 1024 MiB |
| Red | vmbr1, VirtIO, sin firewall |

He marcado Descartar porque local-lvm es LVM-thin, así lo que borra la VM se libera también en el pool.

![General](../evidencias/capturas-o-salidas/54.png)
![SO](../evidencias/capturas-o-salidas/55.png)
![Sistema](../evidencias/capturas-o-salidas/56.png)
![Discos](../evidencias/capturas-o-salidas/57.png)
![CPU](../evidencias/capturas-o-salidas/58.png)
![Memoria](../evidencias/capturas-o-salidas/59.png)
![Red](../evidencias/capturas-o-salidas/60.png)
![Resumen de la VM](../evidencias/capturas-o-salidas/61.png)

### Instalación de Debian en la VM

He usado la instalación normal, en modo texto. En vmbr1 no hay DHCP, por eso la red la he puesto a mano.

- IP 192.168.56.60/24, pasarela 192.168.56.20, DNS 8.8.8.8
- Nombre linux-base-v1, dominio lab
- Contraseña de root vacía, así mi usuario `david` queda con sudo
- Particionado guiado, todo en una partición
- Réplica deb.debian.org
- Solo servidor SSH y utilidades estándar, sin escritorio

![Arranque desde la ISO](../evidencias/capturas-o-salidas/62.png)
![IP manual](../evidencias/capturas-o-salidas/63.png)
![Pasarela](../evidencias/capturas-o-salidas/64.png)
![Nombre de la máquina](../evidencias/capturas-o-salidas/65.png)
![Selección de programas](../evidencias/capturas-o-salidas/66.png)

### Comprobación de la VM

Al entrar compruebo el nombre, la IP, el disco y que tiene Internet con `apt update`. El ping a Internet no contesta porque la red no deja pasar el ICMP, pero `apt update` descarga sin errores.

![Primer login y comprobaciones](../evidencias/capturas-o-salidas/67.png)

### Configuración mínima de la VM

    sudo apt install -y curl nano rsync acl qemu-guest-agent
    sudo timedatectl set-timezone Europe/Madrid
    sudo systemctl start qemu-guest-agent

Queda con la zona horaria Europe/Madrid, SSH y el agente funcionando, y `david` en el grupo sudo.

![Configuración mínima](../evidencias/capturas-o-salidas/68.png)

Con el agente QEMU, Proxmox ya ve la IP de la VM en el resumen.

![Resumen con la IP del agente](../evidencias/capturas-o-salidas/69.png)

Por último he quitado la ISO del CD, porque la plantilla no tiene que llevarla.

![Quitar la ISO](../evidencias/capturas-o-salidas/70.png)
![Hardware final de la VM](../evidencias/capturas-o-salidas/71.png)

### Creación del contenedor 901

Lo he creado con **Crear CT** con estos valores:

| Pestaña | Valores |
|---|---|
| General | Nodo pve-pena, ID 901, nombre lxc-base-v1, sin privilegios, anidamiento activado |
| Plantilla | local, debian-13-standard_13.6-1 |
| Discos | local-lvm, 4 GiB |
| CPU | 1 núcleo |
| Memoria | 512 MiB y 512 MiB de swap |
| Red | eth0, vmbr1, IP 192.168.56.61/24, puerta de enlace 192.168.56.20, sin firewall |
| DNS | Dominio lab, servidor 8.8.8.8 |

Es sin privilegios porque así el root del contenedor no es root en el nodo, es más seguro. Aquí no hay instalador, la red y el nombre se ponen en el asistente.

![General](../evidencias/capturas-o-salidas/74.png)
![Plantilla](../evidencias/capturas-o-salidas/75.png)
![Discos](../evidencias/capturas-o-salidas/76.png)
![CPU](../evidencias/capturas-o-salidas/77.png)
![Memoria](../evidencias/capturas-o-salidas/78.png)
![Red](../evidencias/capturas-o-salidas/79.png)
![DNS](../evidencias/capturas-o-salidas/80.png)
![Resumen del contenedor](../evidencias/capturas-o-salidas/81.png)
![Contenedor creado](../evidencias/capturas-o-salidas/82.png)

### Comprobación del contenedor

Entro como root y compruebo el nombre, la IP y que tiene Internet.

![Comprobación del contenedor](../evidencias/capturas-o-salidas/83.png)

### Configuración mínima del contenedor

La plantilla venía de la 13.6 y había 73 paquetes por actualizar, así que primero lo actualizo. La plantilla no trae `sudo`, por eso lo instalo. La zona horaria la pongo con `ln` porque en un contenedor sin privilegios `timedatectl` puede fallar. El contenedor no necesita el agente QEMU, eso es solo para VMs.

    apt full-upgrade -y
    apt install -y sudo curl nano rsync acl
    ln -sf /usr/share/zoneinfo/Europe/Madrid /etc/localtime
    echo Europe/Madrid > /etc/timezone
    adduser david
    usermod -aG sudo david

Queda con la hora en CET, SSH funcionando y `david` en el grupo sudo, igual que la VM.

![Configuración mínima del contenedor](../evidencias/capturas-o-salidas/84.png)

## 3. Conversión y clon de ensayo

Pendiente, todavía no lo hemos visto en clase. Las dos bases ya están preparadas para convertirlas.

## 4. Pruebas y correcciones

| Problema | Solución |
|---|---|
| vmbr1 no tiene Internet y el instalador no podía descargar paquetes | NAT en el nodo hacia vmbr0 |
| El DHCP falla al instalar la VM | Red puesta a mano |
| El ping a deb.debian.org da 100% de pérdida | La red bloquea el ICMP, lo compruebo con `apt update` |
| Error al instalar paquetes, puse `resync` | Era `rsync` |
| La contraseña del contenedor salía en rojo | Tiene que tener mínimo 5 caracteres |
| El contenedor no trae `sudo` | Lo instalo con apt |

### Comprobado y pendiente

**Comprobado:** ISO y plantilla CT descargadas, NAT funcionando, VM 900 y contenedor 901 creados con red, Internet, usuario `david` con sudo, SSH, zona horaria y paquetes. La VM además con el agente QEMU y sin la ISO.

**Pendiente:** la conversión a plantilla, los clones y las pruebas.

[Volver al indice](../README.md)
