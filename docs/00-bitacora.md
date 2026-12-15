# Bitacora de sesiones

La bitacora es el registro cronologico del trabajo. Anade una entrada al final
de cada sesion y conserva las anteriores. Escribe datos comprobables y enlaza
las evidencias utiles; evita frases generales como "he trabajado en Proxmox".

## Sesion 01 - 13/10/2026

- Objetivo: iniciar GitHub y la documentacion Markdown.
- Acciones realizadas: inventario de un equipo fisico con Lliurex (`lscpu`, `free`, `lsblk`, `ip a`, `df`) y con Windows desde Hiren's Boot (CPU-Z, HWiNFO64 y CrystalDiskInfo). Rellenado el informe `01-inventario-hardware.md` 
- Decisiones y motivos: version prevista Proxmox VE 9.2. Instalacion directa en el equipo fisico, sin VirtualBox. Uso de ext4/LVM en lugar de ZFS para no gastar RAM en cache. Reparto previsto: 2 GB y 2 vCPU para `srv-aso` y para `cli-linux`, con 1,6 GB de RAM de margen. Se prioriza mejorar el disco (SSD) antes que la RAM, porque el HDD es el cuello de botella y el unico punto de fallo.
- Pruebas y resultados: se esperaba confirmar que el equipo cumple los requisitos de Proxmox. Resultado: CPU x86_64 de 64 bits con VT-x (Pentium G4560, 2 nucleos / 4 hilos), 7,6 GiB de RAM utiles, HDD Toshiba DT01ACA050 de 465,8 GB.
- Documentos o evidencias: [Inventario de hardware](01-inventario-hardware.md).
- Incidencias y solucion o estado pendiente: Ninguna.
- Siguiente paso: Seguir con la Fase 2.

## Sesion 02 - 20/10/2026

- Objetivo: Fase 2, diseñar la red del laboratorio Proxmox antes de instalar servicios.
- Acciones realizadas: He rellenado el documento `02-diagrama-red.md` con los apartados Objetivo, Diseño de red, Tabla y Conclusión. Definidos nombre del nodo, interfaz de gestión, bridges, red de laboratorio, IPs, gateway, DNS y puertos.
- Decisiones y motivos: red 192.168.56.0/24. `vmbr0` como bridge exterior y `vmbr1` como bridge del laboratorio. Nodo en 192.168.56.20, `srv-aso` en 192.168.56.30 y `cli-linux` en 192.168.56.40. El nodo es el gateway de los invitados. DNS 8.8.8.8. De momento solo se documenta el puerto 8006, que es el puerto de proxmox.
- Pruebas y resultados: ninguna todavía, esta sesión es solo diseño y no se ha instalado ni configurado nada.
- Documentos o evidencias: [Diseño de red](02-diagrama-red.md).
- Incidencias y solucion o estado pendiente: ninguna.
- Siguiente paso: Realizar la instalación de Proxmox

Anadir una entrada con esta estructura en cada sesion. El historial de
GitHub registra los commits; no hace falta incluir el hash del propio
commit dentro de su entrada de bitacora.

## Sesion 03 - 10/11/2026

- Objetivo: Fase 3, instalar Proxmox VE dentro de una máquina virtual de VirtualBox y dejarlo con la red diseñada en la fase 2, con acceso al panel web desde el navegador.
- Acciones realizadas: He creado la máquina `pve-pena` en VirtualBox 7.2.4 con dos adaptadores: NAT para Internet y solo-anfitrión (192.168.56.0/24) con el modo promiscuo en "Permitir todo". He activado la virtualización anidada con VBoxManage, he instalado Proxmox VE 9.2 desde la ISO y después he añadido a mano el bridge `vmbr1` en `/etc/network/interfaces`. He rellenado el documento `03-instalacion-proxmox.md`.
- Decisiones y motivos: hostname `pve-pena.lab`. En el instalador, la IP `10.0.2.20/24` con gateway `10.0.2.2` (la red NAT de VirtualBox) para que el nodo tenga salida a Internet por `vmbr0`. El bridge `vmbr1` en `192.168.56.20/24` sobre la segunda tarjeta para entrar al panel desde el equipo anfitrión, tal como se diseñó en la fase 2. DNS 8.8.8.8. He activado la virtualización anidada para poder crear después las máquinas `srv-aso` y `cli-linux` dentro de Proxmox.
- Pruebas y resultados: he comprobado con `hostnamectl`, `ip -br addr`, `pveversion` y `df -h` que el hostname, las IPs de `vmbr0` y `vmbr1`, y el disco es correcto. He entrado al panel web en `https://192.168.56.20:8006` con el usuario `root` y funciona.
- Documentos o evidencias: [Instalación de Proxmox](03-instalacion-proxmox.md) y las capturas de `evidencias/capturas-o-salidas/` (1 a 5).
- Incidencias y solucion o estado pendiente:
  - Primero intenté hacer la instalación en mi equipo con Windows, pero VirtualBox no me dejó arrancar bien la máquina con la virtualización anidada, por un conflicto con la virtualización de Windows (Hyper-V). Para no perder más tiempo, la reinstalé desde cero en el equipo de clase, donde sí ha funcionado. Solucionado.
  - El hostname no acepta la ñ, así que el nodo se llama `pve-pena` en vez de `pve-peña`. Solucionado.
- Siguiente paso: arreglar los repositorios para que funcione la actualización y empezar a crear las máquinas `srv-aso` y `cli-linux` en `vmbr1`.

## Sesion 04 - 17/11/2026

- Objetivo: Fase 4, revisar la configuración base del nodo para tener una base estable antes de crear las máquinas.
- Acciones realizadas, he comprobado la virtualización anidada dentro de Proxmox para cerrar la fase 3. He revisado los almacenamientos en el panel y con `pvesm status` y `df -h`, y he creado el almacenamiento `backups` en `/srv/backups`. He revisado la red en System > Network y con `ip -br addr` e `ip route`, y he comprobado el DNS y el acceso al repositorio con `getent hosts` y `apt update`. He revisado las cuentas y el firewall con `pveum user list`, `pveum acl list` y `pve-firewall status`. He medido los recursos del anfitrión y del nodo con `nproc` y `free -h`, y he hecho la tabla de reparto. Todo está documentado en `03-instalacion-proxmox.md`, en la sección de la fase 4.
- Decisiones y motivos, almacenamiento `backups` solo para copias, para tenerlas separadas de las ISO y las plantillas de `local`. Los discos de las máquinas van en `local-lvm`, que es el único que admite discos de VM. Solo uso la cuenta `root@pam`, porque no hay otro usuario creado. El firewall se queda desactivado porque no se pide lo contrario. Reparto de recursos, 2 GB de RAM reservados para el nodo, `srv-aso` con 2 vCPU, 2 GB y 10 GB de disco, `cli-linux` con 1 vCPU, 2 GB y 8 GB de disco, y 8 GB para la plantilla. Al anfitrión le quedan 5 hilos y unos 7 GB de RAM.
- Pruebas y resultados, KVM funciona dentro del nodo. Los tres almacenamientos están activos. Los bridges `vmbr0` y `vmbr1` están UP con las IPs del diseño y la ruta por defecto sale por `vmbr0`. El DNS resuelve nombres y `apt update` descarga de los repositorios de Debian. En el anfitrión hay 138 GB libres, suficientes para que crezca el VDI.
- Documentos o evidencias: [Instalación y configuración base de Proxmox](03-instalacion-proxmox.md) y las capturas de `evidencias/capturas-o-salidas/`.
- Incidencias y solucion o estado pendiente:
  - El `ping` no responde desde el nodo por la limitación del NAT de VirtualBox. Comprobé la conexión con `getent hosts` y `apt update`.
  - Los repositorios enterprise de Proxmox dan `401 Unauthorized` porque necesitan suscripción. No los he desactivado porque no se ha indicado en clase.
  - Las copias de seguridad están en el mismo disco que el laboratorio, así que un fallo de ese disco afectaría a las dos cosas. Queda anotado como riesgo.
- Siguiente paso: Fase 5

## Sesion 05 - 24/11/2026

- Objetivo: corregir la documentación a partir de la nota de seguimiento hasta la fase 4 y resolver el error 401 de los repositorios.
- Acciones realizadas: he rellenado lo que estaba pendiente en el `README.md`, la ficha inicial y la memoria técnica. He desactivado los repositorios enterprise de Proxmox (`pve-enterprise` y `ceph-squid`) y he añadido `pve-no-subscription` desde pve-pena > Actualizaciones > Repositorios. Documentado en el punto 5 de `03-instalacion-proxmox.md`.
- Decisiones y motivos: uso el repositorio `pve-no-subscription` por indicación del profesor, porque los enterprise necesitan suscripción.
- Pruebas y resultados: `apt update` termina sin errores y descarga de Debian y de `download.proxmox.com`. En el panel, la actualización de paquetes ya no da error y muestra los paquetes disponibles.
- Documentos o evidencias: [Instalación y configuración base de Proxmox](03-instalacion-proxmox.md), [Memoria técnica](10-memoria-tecnica.md) y las capturas 21 y 22.
- Incidencias y solucion o estado pendiente: el error 401 de los repositorios enterprise queda solucionado.
- Siguiente paso: completar lo nuevo de la fase 4 y empezar la fase 5.

## Sesion 06 - 01/12/2026

- Objetivo: completar la fase 4 con todo lo que añadió el profesor al enunciado, identificación de discos, almacenamientos, segundo disco, cuentas y acceso limitado.
- Acciones realizadas: he identificado los discos del nodo con `lsblk`, `findmnt /`, `pvs`, `vgs` y `lvs`, y he hecho la tabla de discos y la de almacenamientos con su backend, pool y disco. He probado la subida de ISO en `local` y he comprobado el destino de copias con `findmnt -T` y `df -h`. He añadido un segundo disco `pve-datos.vdi` de 20 GB, he creado en él el directorio `copias-disco` en ext4 para copias y lo he comprobado antes y después de reiniciar. He revisado usuarios, grupos, permisos y roles, y he hecho el ejercicio de acceso limitado con `alumno-lectura@pve` y el rol `AulaLectura`. He añadido una frase de comprobado y pendiente en cada bloque.
- Decisiones y motivos: uso `backups` y `copias-disco` como destinos de copias, el segundo en un disco aparte del sistema. El rol `AulaLectura` solo tiene `Sys.Audit` y lo asigné en `/nodes/pve-pena` sin propagar, para limitar el acceso solo a ver el nodo. La red se queda como la diseñé en la fase 2.
- Pruebas y resultados: `copias-disco` sigue montado en `/dev/sdb1` y activo después de reiniciar. Con `AulaLectura`, `alumno-lectura@pve` puede consultar `status` pero no `syslog`. Al quitar la asignación, `status` da error 403 por falta de `Sys.Audit`.
- Documentos o evidencias: [Instalación y configuración base de Proxmox](03-instalacion-proxmox.md) y las capturas 23 a 49.
- Incidencias y solucion o estado pendiente: la cuenta `alumno-lectura@pve` y el rol `AulaLectura` siguen creados sin ninguna asignación. Pendiente de borrarlos si el profesor indica que no se usan más.
- Siguiente paso: Fase 5, crear la plantilla Linux y probar el clonado.

## Sesion 07 - 15/12/2026

- Objetivo: Fase 5, preparar las dos bases Linux, una máquina virtual y un contenedor, para convertirlas después en plantilla.
- Acciones realizadas: he actualizado Proxmox de 9.2.2 a 9.3.1 desde el repositorio no-subscription. He descargado la ISO de Debian 13.6 netinst en `local` con Descargar desde URL y la plantilla de contenedor `debian-13-standard_13.6-1`. He puesto NAT en el nodo editando `/etc/network/interfaces` para que `vmbr1` tenga Internet. He creado e instalado la VM 900 `linux-base-v1` y la he configurado con el usuario `david` con sudo, SSH, zona horaria, paquetes básicos y agente QEMU, y le he quitado la ISO. He creado el contenedor 901 `lxc-base-v1`, lo he actualizado, he instalado `sudo` y lo he configurado igual que la VM. Todo está documentado en `04-plantilla-linux.md`.
- Decisiones y motivos: uso Debian 13 porque es el mismo sistema que lleva Proxmox por debajo, y la ISO netinst porque pesa poco. La VM tiene 1 vCPU, 1 GiB y 8 GiB en `local-lvm` con Descartar activado, porque `local-lvm` es LVM-thin. El contenedor tiene 1 núcleo, 512 MiB y 4 GiB, y es sin privilegios para que su root no sea root en el nodo. La VM va en 192.168.56.60 y el contenedor en 192.168.56.61, con el nodo como puerta de enlace. La contraseña de root de la VM la dejé vacía para que `david` quedara con sudo. Como el profesor dijo que aún no hemos llegado a la plantilla, no las he convertido.
- Pruebas y resultados: en las dos bases `hostname -f` da el nombre con `.lab`, la IP es la del diseño y `apt update` descarga sin errores, así que el NAT funciona. Zona horaria Europe/Madrid, SSH activo y `david` en el grupo sudo. En la VM el agente QEMU funciona y Proxmox ve su IP en el resumen.
- Documentos o evidencias: [Plantilla Linux](04-plantilla-linux.md) y las capturas 50 a 84.
- Incidencias y solucion o estado pendiente:
  - `vmbr1` no tenía Internet y el instalador no podía descargar paquetes. Solucionado con NAT en el nodo.
  - El ping a Internet da 100% de pérdida porque la red bloquea el ICMP. Lo compruebo con `apt update`.
  - La contraseña del contenedor tenía que tener 5 caracteres o más. Solucionado.
  - La plantilla del contenedor no traía `sudo`. Lo instalé con apt.
- Siguiente paso: convertir las dos bases en plantilla, hacer los clones de ensayo y las pruebas, cuando lo veamos en clase.

[Volver al indice](../README.md)
