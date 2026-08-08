

# RPi-Video-Sync-Looper

[中文說明](README.zh_TW.md) | [Registro de Cambios](CHANGELOG.md) | [Taller](docs/2023-12-02-workshop-DAC-Taipei.pdf) | [Donar](https://github.com/andrewintw/donate)

**RPi-Video-Sync-Looper** es un reproductor de video de código abierto diseñado específicamente para artistas y creadores, adaptado para dispositivos Raspberry Pi. Permite que varios dispositivos Raspberry Pi reproduzcan videos diferentes mientras asegura que las líneas de tiempo de reproducción de estos videos permanezcan sincronizadas. RPi-Video-Sync-Looper es ideal para crear instalaciones de arte digital, introducciones de video para obras de arte o cualquier proyecto que requiera reproducción de video sincronizada en múltiples pantallas. Ayuda a los artistas a configurar rápidamente un sistema de reproducción.

Este documento explicará lo que puede hacer RPi-Video-Sync-Looper y cómo aplicarlo rápidamente a su obra de arte. Se evitará profundizar en demasiados detalles técnicos.

Nota: En este documento, el término "dispositivos de reproducción" se refiere a dispositivos que ejecutan Raspberry Pi con el paquete RPi-Video-Sync-Looper instalado.


## Última Versión

* Imagen del sistema operativo (Google Drive)
	* [rasbian-buster-videosync.img.gz](https://drive.google.com/file/d/12vLELGUK_BJGedrWqSaZTP26Sa3fQxK0/view?usp=drive_link) (v1.0.0, actualizado el 04-12-2023, [Registro de Cambios](CHANGELOG.md))


## Escenarios de Aplicación

Actualmente, las aplicaciones principales incluyen:

* La común "reproducción en bucle de un solo video" en exposiciones.
* Obras de arte con "reproducción de video sincronizada en múltiples pantallas", por ejemplo, "[#GhostKeepers](https://www.facebook.com/GhostKeepers)" del artista [LEE Tzu-Tung](https://www.tzutung.com/).


![](docs/images/ghostkeepers-800.jpg)

*Lee Tzu-Tung, "#GhostKeepers", cortesía de MoNTUE. Fotografía de Wei-Cheng Huang.*

¿Qué tan fácil es usar RPi-Video-Sync-Looper para estos dos escenarios?

**Si desea configurar un dispositivo de "reproducción en bucle de un solo video":**

1. Grabar la imagen de Raspbian con RPi-Video-Sync-Looper preinstalada en una tarjeta SD e insertarla en el Raspberry Pi.
2. Inserte una unidad USB que contenga un archivo de video en el Raspberry Pi.
3. Después de encenderlo, RPi-Video-Sync-Looper reproducirá su video en bucle continuamente.

**Si desea configurar un sistema de "reproducción de video sincronizada en múltiples pantallas":**

1. Grabar la imagen de Raspbian con RPi-Video-Sync-Looper preinstalada en varias tarjetas SD.
2. Inserte las tarjetas SD en un lector de tarjetas USB y léalas en su computadora.
3. Usando un editor de texto, modifique el archivo de configuración de RPi-Video-Sync-Looper en las tarjetas SD para determinar el rol que desempeñará en la reproducción sincronizada (esto se explicará más adelante).
4. Inserte las tarjetas SD y una unidad USB con un archivo de video en el Raspberry Pi.
5. Una vez que haya configurado el entorno de red y conectado los cables de video y audio, simplemente encienda el Raspberry Pi y ejecutará un sistema de reproducción sincronizada.

**No se requieren conocimientos de operación de Linux.**


## Características Principales

- **Sincronización de Video en Múltiples Dispositivos**: Cuando varios dispositivos reproducen videos diferentes simultáneamente, RPi-Video-Sync-Looper asegura que el progreso de reproducción de estos videos permanezca sincronizado.

- **Configuración Sencilla**: Utilice un archivo de configuración simple para especificar los parámetros de reproducción. No necesita ningún conocimiento de operación de Linux.

- **Código Abierto**: RPi-Video-Sync-Looper es software de código abierto, y se agradecen las contribuciones para el desarrollo secundario y la colaboración.


## Guía de Configuración


**Concepto de Reproducción Sincronizada:**

Para configurar un sistema de reproducción sincronizada, debe designar un dispositivo como "Principal (Master)" y los demás como "Secundarios (Slaves)". Todos los dispositivos (Principal y Secundarios) deben estar conectados a la misma red de área local (LAN). Cuando el Principal reproduce un video, transmite su información de progreso de reproducción por la red local. Cada Secundario recibe esta información y ajusta su propio progreso de reproducción de video según el progreso del Principal, logrando así una reproducción sincronizada. Por lo tanto, en la configuración de RPi-Video-Sync-Looper, lo único que necesita confirmar es si cada máquina desempeña el rol de Principal o Secundario.


**Dispositivo Utilizado:**


El dispositivo utilizado para el desarrollo y prueba de RPi-Video-Sync-Looper es el [Raspberry Pi 3 Model B+](https://www.raspberrypi.com/products/raspberry-pi-3-model-b-plus/). El Raspberry Pi 4 también puede ejecutar RPi-Video-Sync-Looper, pero requiere la versión anterior de Raspbian (se mencionará más adelante).


![](docs/images/rasp-pi-3-board.png)


**Los pasos para configurar un sistema de reproducción de video sincronizada en múltiples pantallas utilizando RPi-Video-Sync-Looper son los siguientes:**

1. Instale el paquete RPi-Video-Sync-Looper en cada Raspberry Pi que participe en la reproducción sincronizada.
2. Modifique el archivo de configuración para determinar si cada Raspberry Pi desempeñará el rol de Principal o Secundario.
3. Prepare una unidad USB para cada dispositivo de reproducción y coloque el archivo de video que desea reproducir en el directorio raíz (directorio de nivel superior) de la unidad.
4. Conecte todos los Raspberry Pi que participen en la reproducción sincronizada a la misma red de área local (LAN). Es posible que necesite un switch y cables de red.
5. Conecte la salida HDMI del Raspberry Pi a un monitor. El sonido puede emitirse directamente desde el HDMI o a través del jack de audio de 3.5 mm hacia altavoces.
6. Inserte la unidad USB que contiene el archivo de video en el Raspberry Pi antes de encenderlo.
7. La reproducción sincronizada debería comenzar en aproximadamente 20 segundos.

A continuación se proporcionan explicaciones detalladas para cada paso:


### 1. Instalar RPi-Video-Sync-Looper

Puede instalar RPi-Video-Sync-Looper de dos formas:

* Método 1: **(¡Recomendado!!!)** Use la imagen de Raspbian con RPi-Video-Sync-Looper preinstalada.
* Método 2: Instale el paquete RPi-Video-Sync-Looper en un entorno Raspbian existente (requiere conocimientos de Linux).


#### Método 1: Usar la Imagen Raspbian Preinstalada con RPi-Video-Sync-Looper (Recomendado)

1. Descargue [rasbian-buster-videosync.img.gz](#latest-release) desde Google Drive.
2. Use [balenaEtcher](https://etcher.balena.io/) para grabar rasbian-buster-videosync.img.gz en una tarjeta micro SD con una capacidad de 8GB o más.

Usar balenaEtcher es muy simple. Después de abrirlo, haga clic en "Flash from file" y seleccione el archivo rasbian-buster-videosync.img.gz. No es necesario descomprimir el archivo de imagen con antelación; balenaEtcher lo detectará y descomprimirá automáticamente durante el proceso de grabación.

![](docs/images/balenaEtcher-01.png)

Haga clic en "Select target" para elegir la unidad destino para la imagen.

![](docs/images/balenaEtcher-02.png)

Inserte su tarjeta SD en su computadora y debería ver una partición etiquetada como "Dispositivo de Almacenamiento Masivo USB". Confirme que el tamaño de la partición coincida con el tamaño de su tarjeta SD y selecciónela.

![](docs/images/balenaEtcher-03.png)

Finalmente, presione "Flash" para iniciar el proceso de grabación.

![](docs/images/balenaEtcher-04.png)

Después de una grabación exitosa, la tarjeta SD contendrá un sistema Raspbian que admite reproducción sincronizada. 


#### Método 2: Instalar el Paquete RPi-Video-Sync-Looper en un Entorno Raspbian Existente

Este método requiere experiencia en Linux y requisitos específicos de la distribución Raspbian. Asegúrese de estar usando `Raspbian Buster` (Debian 10). Este proyecto utiliza omxplayer como reproductor de video, pero las versiones más nuevas de Raspbian (como bullseye, bookworm, etc.) ya no admiten omxplayer.

El sistema Linux base utilizado en este proyecto proviene de la versión oficial de Raspberry Pi, [2023-05-03-raspios-buster-armhf-lite.img.xz](https://downloads.raspberrypi.org/raspios_oldstable_lite_armhf/images/raspios_oldstable_lite_armhf-2023-05-03/). Raspbian generalmente lanza dos versiones: una versión Lite sin GUI de X-window (que es la elegida para este proyecto) y una versión completa con un entorno de escritorio (posiblemente etiquetada como "full" en el nombre del archivo). Por lo general, no se requiere un sistema Linux con entorno de escritorio. Sin embargo, si prefiere configurar los ajustes a través de una GUI, puede instalar la versión completa de Raspbian (por ejemplo, [2023-05-03-raspios-buster-armhf.img.xz](https://downloads.raspberrypi.com/raspios_oldstable_armhf/images/raspios_oldstable_armhf-2023-05-03/)).

Si ya está usando Raspbian Buster, puede omitir el paso de grabar la imagen de Raspbian. De lo contrario, después de descargar raspios-buster-arm64-lite.zip, use [balenaEtcher](https://etcher.balena.io/) para grabar el .zip en una tarjeta SD.


Después de que Raspbian inicie, asegúrese de que su Raspberry Pi esté conectado a internet. Luego, ejecute los siguientes comandos:

Primero, instale los paquetes necesarios:

```
sudo apt update && \
sudo apt install -y omxplayer exfat-fuse exfat-utils python3 psmisc procps libpcre3 fonts-freefont-ttf fbset libssh-4 python3-dbus
```

Luego ejecute:

```
curl -LJs https://raw.githubusercontent.com/andrewintw/rpi-video-sync-looper/main/install.sh | sudo bash
```

El script install.sh verificará si se han instalado los paquetes requeridos, luego descargará e instalará los archivos necesarios en el sistema de archivos de su Raspberry Pi. Los archivos requeridos se encuentran en el directorio [rootfs/](rootfs/) del repositorio Git. Si está familiarizado con las operaciones de Linux, también puede descargarlos e instalarlos manualmente.


**¡Nota!!!** Por defecto, "Principal (Master)" es el rol de reproducción instalado. También puede especificar el rol (Principal o Secundario) durante la instalación con los siguientes comandos:

Para asignar un dispositivo como Principal, ejecute el siguiente comando de instalación:

```
curl -LJs https://raw.githubusercontent.com/andrewintw/rpi-video-sync-looper/main/install.sh | sudo bash -s -- master
```

Para asignar un dispositivo como Secundario, ejecute el siguiente comando de instalación:

```
curl -LJs https://raw.githubusercontent.com/andrewintw/rpi-video-sync-looper/main/install.sh | sudo bash -s -- slave
```

Por supuesto, también puede cambiar los roles después de la instalación modificando el archivo de configuración (ver el siguiente paso).


### 2. Configurar el Archivo video-sync.conf

El archivo de configuración de RPi-Video-Sync-Looper se encuentra en /boot y se llama [video-sync.conf](rootfs/boot/video-sync.conf). Si está familiarizado con las operaciones de Linux, puede editarlo directamente usando un editor de texto en la ventana de terminal de su Raspberry Pi:


```
sudo vi /boot/video-sync.conf
```

o

```
sudo nano /boot/video-sync.conf
```

Si no está familiarizado con Linux, primero puede apagar el Raspberry Pi (usando el comando `sudo poweroff` o desconectando la alimentación). Después de que se apague, retire la tarjeta SD y conéctela a su computadora usando un lector de tarjetas USB (como se muestra a continuación).

![](docs/images/sd-card-reader.png)

Encontrará una partición llamada "boot". Dentro de ese directorio, verá el archivo video-sync.conf, que es el archivo de configuración principal para RPi-Video-Sync-Looper.

![](docs/images/edit-config-01.png)

Al usar Principal (el valor predeterminado), el archivo video-sync.conf se ve así:

```connfig
video.player=omxplayer
video.player.mode='sync_loop'
video.player.role='master'
video.player.loop='1'
video.player.verbose='0'
video.player.audiodev='both'
video.player.filepath='/media/USB'
video.player.ifname='eth0'
video.player.rundemo='0'
```

Algunos de los elementos de configuración están diseñados para trabajo futuro y no se usan actualmente. Aquí hay algunos de los ajustes más críticos y sus explicaciones:

* **video.player.role**
	* Rol de sincronización
	* Se puede establecer en `master` (predeterminado) o `slave`
* **video.player.loop**
	* ¿Debe reproducirse en bucle?
	* Se puede establecer en `1` (bucle) o `0` (reproducir una vez)
* **video.player.audiodev**
	* ¿Dónde debe dirigirse la salida de audio?
	* Se puede establecer en: hdmi / local / both (predeterminado)
* **video.player.filepath**
	* Dónde encontrar el video a reproducir
	* El predeterminado es `/media/USB`, que es la ruta donde se monta la unidad USB en el sistema
* **video.player.rundemo**
	* ¿Se está ejecutando en modo DEMO?
	* Se puede establecer en `1` (sí) o `0` (no, predeterminado)
	* En modo DEMO, intentará reproducir "/home/pi/synctest.mp4"


### 3. Preparar la Unidad USB y el Archivo de Video

En este paso, hay tres cosas clave que debe asegurar:

* Confirmar el formato del archivo de video: H.264
* Asegurarse de que los nombres de los archivos de video sean consistentes
* Asegurarse de que la unidad USB esté formateada como exFAT


**Usar Formato de Video H.264**

[omxplayer](https://github.com/popcornmix/omxplayer) puede reproducir la mayoría de los formatos de video. Para permitir que el sistema detecte automáticamente los archivos de video en su unidad USB, RPi-Video-Sync-Looper actualmente solo detecta los siguientes formatos: `*.mp4`, `*.mkv`, `*.m4v`, `*.mov`, `*.avi`. [omxplayer-sync](https://github.com/turingmachine/omxplayer-sync) recomienda usar archivos mp4 codificados en formato H.264.

Además, el hardware utilizado en este proyecto es el Raspberry Pi 3 Model B+, que admite una resolución máxima de 1920x1080 (1080p/Full HD). Si necesita usar resoluciones 2K o 4K, deberá probar con hardware Pi 4 o superior.

Según la documentación de [OMXPlayer-Sync](https://github.com/turingmachine/omxplayer-sync), el video debe tener al menos 60 segundos de duración.

**Nombres de Archivos de Video Consistentes**

Los archivos de video que participan en la reproducción sincronizada deben tener el mismo nombre de archivo. Por ejemplo, si está utilizando tres dispositivos Raspberry Pi (un Principal + dos Secundarios) para reproducción sincronizada, los archivos de video en las unidades USB insertadas en estos tres dispositivos Raspberry Pi pueden tener contenido diferente, pero los "**nombres de archivo deben ser los mismos**". Por ejemplo, si el Principal reproduce un video con el nombre GK5.mp4, los otros dos dispositivos también deberían reproducir un video llamado GK5.mp4. Sin embargo, el tamaño de los archivos mp4 reproducidos por estos tres dispositivos puede ser diferente porque su contenido es diferente.

Además, los archivos de video (por ejemplo, GK5.mp4) deben colocarse **en la carpeta de nivel superior de la unidad USB**, no en subdirectorios, ya que RPi-Video-Sync-Looper solo busca archivos en la carpeta de nivel superior.


**Usar exFAT**

La unidad USB se utiliza para almacenar su archivo de video (*.mp4). La unidad USB debe estar formateada como exFAT, como se muestra en la imagen a continuación.

![](docs/images/exFAT.png)


Insertar una unidad USB con un formato diferente a exFAT resultará en un error de montaje durante el proceso de arranque, causando que se quede congelado en esta pantalla:

![](docs/images/mount-exFAT.png)


### 4. Configuración de Red

Como se mencionó anteriormente, la reproducción sincronizada requiere operar dentro de una red de área local (LAN). El método recomendado es conectar todos los dispositivos Raspberry Pi a los puertos LAN de un enrutador WiFi, como se muestra en el diagrama a continuación.

```
  +---------------+
  |  WiFi Router  |
  +-----+---------+		<<< wireless >>> [control/monitor laptop]
  | WAN |   LAN   |
  +-----+---------+
          | |...|
          | |   +----(ethernet/wireless)----[video-sync: SlaveN]---(hdml)---[monitor]
          | +--------(ethernet/wireless)----[video-sync: Slave1]---(hdml)---[monitor]
          +----------(ethernet/wireless)----[video-sync: Master]---(hdml)---[monitor]
```

![](docs/images/linksys-router.jpg)

Este enfoque ofrece varias ventajas:

* **Asignación Automática de Direcciones IP**: El enrutador WiFi asigna automáticamente direcciones IP a todos los dispositivos de reproducción Raspberry Pi conectados a él, eliminando la necesidad de configuración manual.
* **Aislamiento de Red**: Todos los dispositivos que participan en la reproducción sincronizada están en una red local separada, lo que los hace menos susceptibles a interferencias de la red del lugar, incluso si el puerto WAN del enrutador está conectado a la red del lugar.
* **Mantenimiento Remoto Fácil**: Puede controlar remotamente todos los dispositivos de reproducción conectados al enrutador conectando su laptop inalámbricamente al enrutador WiFi.
* **Conexión a la Red del Lugar**: Al conectar el enrutador WiFi a la red del lugar, puede permitir que todos los dispositivos de reproducción accedan a internet.

Además, puede conectar todos los dispositivos que participan en la reproducción sincronizada de forma inalámbrica al enrutador WiFi para crear una "red de área local inalámbrica". Sin embargo, si tiene la opción de usar conexiones Ethernet con cable durante la configuración, podría ofrecer mayor estabilidad.

**¿Qué hacer si no tiene un enrutador WiFi?**

Dado que el mecanismo de reproducción sincronizada depende de que los dispositivos Secundarios reciban información de sincronización del Principal, también es posible usar un Switch Hub si no tiene un enrutador WiFi, como se muestra en el diagrama a continuación:

```
                          +---------------+
                          |  Switch Hub   |
                          +---------------+
                          |     Ports     |
                          +---------------+
                             |     | |...|
 [control/monitor laptop]----+     | |   +----(ethernet/wireless)----[video-sync: SlaveN]---(hdml)---[monitor]
                                   | +--------(ethernet/wireless)----[video-sync: Slave1]---(hdml)---[monitor]
                                   +----------(ethernet/wireless)----[video-sync: Master]---(hdml)---[monitor]
```

![](docs/images/switch-hub.png)

Los Switch Hubs no tienen distinción entre WAN/LAN. Por defecto, todos los dispositivos bajo el Switch Hub no asignan direcciones IP. Por lo tanto, a menos que configure manualmente las direcciones IP para cada dispositivo, no podrá establecer conexiones individuales.

Si no le importan las capacidades de control remoto, la reproducción sincronizada aún puede funcionar (según los resultados de las pruebas) sin configurar manualmente las direcciones IP para cada dispositivo de reproducción. Sin embargo, desde una perspectiva de mantenimiento, se recomienda establecer direcciones IP estáticas para cada dispositivo de reproducción. Necesitará consultar el manual del Raspberry Pi para configurar direcciones IP estáticas.


**Conexión SSH**

SSH es un protocolo de comunicación de uso común para gestionar dispositivos de red. Si está usando un sistema operativo Raspbian con RPi-Video-Sync-Looper preinstalado, su sistema ya ha habilitado el servicio SSH. Si está operando su propio sistema operativo Raspbian, deberá consultar el manual de Raspberry Pi para habilitar el servicio SSH para cada dispositivo de reproducción. Por supuesto, si prefiere configurar o mantener sus dispositivos conectando un teclado directamente a ellos, es posible que no necesite usar el servicio SSH.

Además, el nombre de usuario/contraseña predeterminado para iniciar sesión en SSH en Raspberry Pi sigue siendo `pi/raspberry`. Por razones de seguridad, es posible que desee cambiar la contraseña o usar autenticación basada en claves.


### 5. Configuración de Salida de Audio

Por defecto, cada dispositivo Raspberry Pi que participe en la reproducción sincronizada emitirá audio simultáneamente a través del HDMI y del jack de auriculares de 3.5 mm.

En general, durante la reproducción sincronizada, solo necesita una única fuente de audio principal (porque todo el audio debe ser el mismo). Si su monitor ya tiene altavoces integrados, puede optar por no usar altavoces externos y dejar que el sonido provenga directamente del monitor.

En la mayoría de los casos, los artistas pueden preferir controlar la dirección de propagación del sonido en la exposición, por lo que en la mayoría de los casos, el sonido aún se emite a través de altavoces externos. Puede silenciar el monitor y seleccionar uno de los dispositivos de reproducción como dispositivo de salida de audio, conectando los altavoces al jack de auriculares de 3.5 mm del dispositivo. Ilustrado a continuación:

```
  +---------------+
  |  WiFi Router  |
  +---------------+              +---------(3.5mm audio cable)---[speaker]
     | |...|                     |
     | |   +--------[video-sync: SlaveN]---(hdml)---[monitor]
     | +------------[video-sync: Slave1]---(hdml)---[monitor]
     +--------------[video-sync: Master]---(hdml)---[monitor]
```

Nota: Al cablear, debe prestar atención a la alimentación eléctrica. Cuando demasiados monitores y dispositivos operan simultáneamente, debe evitar el sobrecalentamiento.


### 6. Proceso de Arranque al Encender

Lo único que necesita tener en cuenta es que **debe insertar la unidad USB antes de encender**. Si no inserta la unidad USB, el proceso de arranque se quedará atascado en esta pantalla:

![](docs/images/mount-USB.png)


## Operaciones Comunes

RPi-Video-Sync-Looper está diseñado para artistas y creadores para exposiciones. Las tareas más comunes durante una exposición suelen ser "reemplazar videos" y "cambiar roles de sincronización".


### Para Reemplazar los Videos de Reproducción (Unidad USB)

La tarjeta SD contiene el sistema operativo personalizado del Raspberry Pi, y la unidad USB es donde se almacenan los archivos de video. Para reemplazar videos:

1. **Apague el dispositivo** (nunca retire a la fuerza la unidad USB mientras esté en ejecución).
2. Inserte la unidad USB en su computadora y reemplace el archivo de video.
3. Inserte la unidad USB de nuevo en el dispositivo de reproducción.
4. Encienda el dispositivo de reproducción.


### Para Cambiar entre Roles Principal/Secundario (Tarjeta SD)

Para cambiar entre los roles Principal y Secundario, necesita modificar el archivo de configuración video-sync.conf, que se encuentra en la tarjeta SD. Así es como puede hacerlo:

Si está familiarizado con los comandos de Linux, puede conectarse remotamente al dispositivo de reproducción y editar el archivo de configuración usando el siguiente comando:

```
sudo vi /boot/video-sync.conf
```

o

```
sudo nano /boot/video-sync.conf
```

Alternativamente, puede hacerlo de la siguiente manera:

1. **Apague el dispositivo** (nunca retire a la fuerza la tarjeta SD mientras esté en ejecución).
2. Retire la tarjeta SD y conéctela a su computadora usando un lector de tarjetas USB.
3. Abra la partición "boot" y busque el archivo de configuración video-sync.conf.
4. Edítelo usando un editor de texto con el que esté familiarizado (por ejemplo, Bloc de notas o Notepad++).
5. Después de editar, inserte la tarjeta SD de nuevo en el dispositivo y enciéndalo.

![](docs/images/edit-config-01.png)

El contenido del archivo video-sync.conf se verá así:

```connfig
video.player=omxplayer
video.player.mode='sync_loop'
video.player.role='master'    # <= Cambiar esto
video.player.loop='1'
video.player.verbose='0'
video.player.audiodev='both'
video.player.filepath='/media/USB'
video.player.ifname='eth0'
video.player.rundemo='0'
```

Para operar como Principal, establezca:

```
video.player.role='master'
```

Para operar como Secundario, establezca:

```
video.player.role='slave'
```


## Agradecimientos Especiales

Agradecimientos especiales a estos gigantes que proporcionaron conocimientos técnicos:

* [RPi_SyncLooper](https://github.com/HsienYu/RPi_SyncLooper) (HsienYu Cheng)
* [omxplayer-sync](https://github.com/turingmachine/omxplayer-sync) (Simon Josi)

Gracias al artista (y musa) [LEE Tzu-Tung](https://www.tzutung.com/) por proporcionar inspiración y oportunidades de implementación.

Gracias a [Honki](https://www.facebook.com/honki) por la promoción y a [DAC.Taipei](https://dac.taipei/) por el patrocinio.

## Contribuciones y Contacto

Los artistas y creadores son bienvenidos a contactarme con cualquier idea, necesidad o informe de errores relacionado con este proyecto. También se agradecen las contribuciones de la comunidad de código abierto. Puede abrir un tema para discusión a través de la función [Nueva incidencia](https://github.com/andrewintw/rpi-video-sync-looper/issues).


## Licencia

El código fuente de este proyecto es de código abierto bajo la [Licencia Pública Mozilla 2.0 (MPL 2.0)](LICENSE), mientras que la documentación se comparte bajo la [CC BY-SA 4.0 DEED](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hant).

¡RPi-Video-Sync-Looper le desea una agradable experiencia de exposición! :D
