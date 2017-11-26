## UBICACIÓN-DE-VEHIÍCULOS 

El presente proyecto tiene por objetivo, el diseño y desarrollo de un sistema que suministre información de la velocidad y ubicación, además de distancia, que pueda instalarse en un vehículo, principalmente para aquellos que prestan el servicio de rutas escolares. La idea es que el padre de familia o responsable del menor tenga acceso a información respecto a estas variables, en su dispositivo móvil.
![](https://scontent.fbog3-1.fna.fbcdn.net/v/t34.0-12/24135200_10210572570292430_1546620979_n.png?oh=07b8d098cd9bc1a40f44ebe2f2171198&oe=5A1CD65C)


Para lo anterior se usarán dos módulos:

- Por una parte el sensor de ultrasonido Hc-sr04, para la medición de la distancia entre el vehículo principal y aquel que esté delante de este. 

![Sensor ultrasonido](https://scontent.fbog3-1.fna.fbcdn.net/v/t34.0-12/24099012_10210572443129251_1136525090_n.png?oh=9d6c5c3bdcbfdea13de3a066cd9d2acd&oe=5A1CC29C)

- Para las otras mediciones, tanto la posición del vehículo como la velocidad a la que este vá, se usará el módulo gps NEO 6M UBLOX

![Módulo GPS NEO 6M UBLOX](https://scontent.fbog3-1.fna.fbcdn.net/v/t34.0-12/24099042_10210572489770417_284671641_n.png?oh=089627af2307afa37499b53086aa54f0&oe=5A1CAE2E) 

***

### Diagrama Bloques

[MEDICION DE DISTANCIAS](https://upcommons.upc.edu/bitstream/handle/2099.1/9440/Proyecto-final.pdf?sequence=1)



### OBSERVACIÓN DE PUNTOS MUERTOS : Sensor de Ultrasonido 


### GPS

### ESTADO DEL ARTE

![](https://scontent-bog1-1.xx.fbcdn.net/v/t35.0-12/20747637_1200672476745717_532239614_o.png?oh=81dbece2fdaa03cd8f94927973738a07&oe=598DD30A)

MARTA: Movilidad y Automoción con Redes de Transporte Avanzadas

![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/20733064_10209837514396492_1338433054_n.png?oh=3c55c7014550ec63ba3ebba43d1cca7d&oe=598E0F21)

### TARJETA USADA

La tarjeta que se usa en el desarrollo del proyecto integra una tarjeta onion omega, y un microcontrolador STM32.

![](https://scontent.fbog3-1.fna.fbcdn.net/v/t34.0-12/24171529_10210572691575462_38516910_n.jpg?oh=699c5ead268145a4b152034eb22d0609&oe=5A1DED72)

![.](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/20750706_835413049966163_1352230297_n.png?oh=ea8237ca9fc6e5d62ab79629ed10436e&oe=598DF181)


### SENSOR RF
Comunicación inalámbrica en Arduino con módulos RF 433MHz

(emisor FS1000A) y el receptor (XY-MK-5V) $6000 MAc.
![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/20731386_835413886632746_1134725110_n.png?oh=3e6cbebc1bfb1c0487247033cb682f59&oe=598E181B)

***

### * Errores Presentados
####  unable to open mmap file
Este error se presentó al intentar cambiar la asignación de un pin en la Omega2+. Por ejemplo, al correr el código en la terminal de la omega:

`omega2-ctrl gpiomux get`

se produjó el error _unable to open mmap file_.

La causa del error es la versión del Firmware instalado en la Omega. En nuestro caso, se tenía instalado el b159. Posteriormente se llevó a cabo la actualización al b160, disponible en [Images Omega](http://repo.onion.io/omega2/images/)

##### ++ Actualización del Firmware
Se puede llevar a cabo copiando el archivo descargado correspondiente al Firmware a instalar, a la Omega. Una vez copiado allí, se procede con la ejecución de la siguiente línea, en la terminal Omega:

`sysupgrade omega2p-v0.1.10-b160.bin`

Lo anterior se llevó a cabo en la terminal de la omega, conectada a un computador por serial minicom. Aunque tambien es posible conectarse usando el wi-fi de la tarjeta, quizás la actualización del Firmware pueda deshabilitarlo en algún momento. 

**Importante:** Asegurar la conexión de la tarjeta y su alimentación de voltaje, pues se pueden producir daños mientras se realiza la actualización

Luego de aproximadamente 10 minutos, se puede verificar en la parte superior de la consola la vrsión instalada. Es posible que deba reinstalarse paquetes que no vienen con la configuración original.  
Más Info: *[omega2-ctrl gpiomux get" not working on Omega2+](https://community.onion.io/topic/1243/omega2-ctrl-gpiomux-get-not-working-on-omega2/2)  
*[Known Firmware Issues](https://docs.onion.io/omega2-docs/known-firmware-issues.html#known-firmware-issues)  
*[Fast-gpio invalid read access](http://community.onion.io/topic/1208/do_page_fault-sending-sigsegv-to-fast-gpio-for-invalid-read-access-from-00000600/5)  /*dos espacios = Salto de línea