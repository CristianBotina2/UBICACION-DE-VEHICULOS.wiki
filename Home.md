# SVRE - SISTEMA DE VIGILANCIA DE RUTAS ESCOLARES
## UBICACIÓN-DE-VEHÍCULOS 

## PROBLEMÁTICA:

Desconocimiento por parte de los padres acerca de si el conductor de la ruta escolar maneja de manera segura. Lo que ocasiona desconfianza en cuanto a la seguridad de los menores.

## OBJETIVO:
El presente proyecto tiene por objetivo, el diseño y desarrollo de un sistema que suministre información de la velocidad, ubicación y distancia de un vehículo, que pueda instalarse en el mismo, principalmente para aquellos que prestan el servicio de rutas escolares. La idea es que el padre de familia o responsable del menor tenga acceso a información respecto a estas variables, en su dispositivo móvil, o en un computador accediendo a una página web.

## DIAGRAMA GENERAL DEL FUNCIONAMIENTO:

![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/24133539_1272534699559494_1205787671_n.png?oh=dbec85cbd0e01bce1ce5ba5b9c2b1e76&oe=5A1F3B6B)

## CARACTERÍSTICAS DEL PRODUCTO:
![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/24099788_10210580711655959_2001871292_n.jpg?oh=6862c19f02d8c4914578e9f199269c5a&oe=5A1F0B61)

El sistema propuesto cuenta con las características que se mencionan a continuación:
1. Permite ver el historial del recorrido en un celular o computador.
1. Permite consultar el recorrido completado en el día (al finalizar la ruta)
1. Incluye datos de interés:
    * Posición recorrida en un mapa
    * Ver si excedió la velocidad (más de 60 Km/h)
    * Ver si se acercó demasiado a otro vehículo (distancia menor a 70 cm)  




## DESCRIPCIÓN DEL PRODUCTO:

Este producto está conformado por dos elementos de los cuales uno estará ubicado en la parte frontal de vehículo; con este se medirá la distancia entre la ruta escolar y un vehículo que se encuentre delante de este. El otro elemento estará al interior de la ruta y permitirá medir la velocidad y la posición de esta, con lo cual se podrá conocer la posición de la ruta y las veces que esta supere el límite de velocidad. 

Además de lo anterior el sistema de vigilancia de rutas escolares (SVRE) podrá comunicarse de manera inalámbrica con otros dispositivos, lo que le permitirá brindar información a los padres de los niños a través de sus teléfonos móviles o vía internet.

### INSTRUCCIONES PARA INSTALACIÓN:

Para una correcta instalación del SVRE, el elemento descrito como módulo de control ( ver imagen ) deberá conectarse mediante un cargador de celular para vehículo. El módulo de sensado de distancia deberá instalarse en la parte frontal del vehículo, preferiblemente sobre la defensa de este.

![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/24171763_10210586168232370_2041546571_n.jpg?oh=486f489c736db784d7340c5a8d7f876d&oe=5A20574F) 

![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/24171990_1273491969463767_1875365743_n.jpg?oh=8d5e3e1bf65d73a5c066e7021d72d4af&oe=5A2101A6)

## INTERFAZ PARA EL USUARIO:

![](https://scontent-bog1-1.xx.fbcdn.net/v/t35.0-12/24140084_10210581216628583_1782997335_o.png?oh=7b507b589bcbea174ac66b1f0ed2b0e6&oe=5A1F1A64)

En la imagen anterior se observa la interfaz a la cual tendrá acceso el usuario, en ella se puede observar un mapa en el cual se podrá visualizar la ruta que sigue el vehículo, por otro lado  dos indicadores que muestran las veces que excedio la velocidad, y que se acerco demasiado (más de 70 cm) al vehículo que está delante.

### INSTRUCCIONES DE USO
Para usar el dispositivo este debe estar encendido, esto se hace conectándolo a una fuente energía (cargador de 5 V para vehículo). El dispositivo una vez encendido estará tomando información de manera constante de la velocidad del vehículo, de la posición de este y de la distancia entre este y el vehículo que encuentre enfrente, así como también información acerca de la fecha y hora a la cual se tomaron dichos datos.  Para observar estos datos los usuarios podrán entrar desde sus dispositivos móviles o desde un computador a una plataforma online en la cual se podrá tener acceso a la información anteriormente mencionada. La interfaz de esta plataforma se mostrará más adelante.

![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/24135346_888761101298024_236506_n.png?oh=1b45ff0c6dd5bdaca564e6720d31af16&oe=5A2037AC)

### ESPECIFICACIONES Y COSTOS
los dos elementos que componen el dispositivo tendrán un tamaño menor a 12 cm x 10 cm x 10 cm, el dispositivo se alimentará por medio de un adaptador DC que se conectará a la fuente de 12 V ubicada al interior del vehículo y tendrá un consumo menor a 10 W.
Se estima que el costo del producto estará alrededor de USD 130.

### POSIBLES BENEFICIARIOS
Al adquirir este producto los mayores beneficiarios serán los pasajeros de la ruta escolar, ya que mediante este dispositivo se podrá brindar una mayor seguridad para estos a la hora de transportarse, debido a que se podrá vigilar la manera de conducir de los encargados de la ruta y por ende asegurarse de que estos lo harán de forma adecuada. De igual manera este dispositivo permitirá conocer a los padres si sus hijos se encuentran seguros mientras se están transportando ya que podrán conocer las veces que se cometa alguna infracción o imprudencia. Finalmente, las empresas prestadoras del servicio de rutas escolares podrían verse beneficiadas también ya que con el SVRE podrían dar un valor agregado a sus servicios.


## PROBLEMAS Y LIMITACIONES DEL PRODUCTO:

* Demora en el paso de los datos.
* Datos corruptos.
* Lecturas erróneas por multitrayectorias, es decir, posibles obstaculizaciones que podrían generar lecturas inadecuadas del ultrasonido.
* No captura de datos, o captura errónea del GPS, debido a condiciones climáticas, sitios (túneles, bajo puentes, etc.). 
* El dispositivo sólo sirve para capturar información, no permite de manera directa controlar la manera en que maneja. 





# DESCRIPCIÓN TÉCNICA DEL PRODUCTO:
## MÓDULOS USADOS:
Para lo anterior se usarán dos módulos:

- Por una parte el sensor de ultrasonido Hc-sr04, para la medición de la distancia entre el vehículo principal y aquel que esté delante de este. 

![Sensor ultrasonido](https://scontent.fbog3-1.fna.fbcdn.net/v/t34.0-12/24099012_10210572443129251_1136525090_n.png?oh=9d6c5c3bdcbfdea13de3a066cd9d2acd&oe=5A1CC29C)

- Para las otras mediciones, tanto la posición del vehículo como la velocidad a la que este vá, se usará el módulo gps NEO 6M UBLOX

![Módulo GPS NEO 6M UBLOX](https://scontent.fbog3-1.fna.fbcdn.net/v/t34.0-12/24099042_10210572489770417_284671641_n.png?oh=089627af2307afa37499b53086aa54f0&oe=5A1CAE2E) 

***

## DIAGRAMA DE BLOQUES GENERAL:

![](https://scontent.fbog3-1.fna.fbcdn.net/v/t34.0-12/24020174_10210574320496184_246945821_n.jpg?oh=f9d78058064f3f20a131cf6652349971&oe=5A1DF5D4)

## DIAGRAMA DE FLUJO GENERAL:

![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/24135518_888761554631312_1015709414_n.png?oh=9c2ec8574ef9a47565a869b20023f2f8&oe=5A20883A)

## DIAGRAMAS de SENSORES:
![](https://scontent.fbog3-1.fna.fbcdn.net/v/t35.0-12/24167395_10210574309815917_182419922_o.jpg?oh=1735aacd081b9c31460e36013d970632&oe=5A1CBDCF)


### ULTRASONIDO
#### Diagrama de flujo general del funcionamiento del ultrasonido: 

![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/24171518_10210572979262654_659572113_n.jpg?oh=33ebfe42e035c34e12d1e98daa37dfe9&oe=5A1F7E57)

#### Diagrama de flujo específico del ultrasonido:

![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/24135313_10210585295250546_647241107_n.jpg?oh=1459abff889efe7c3327b2dc30d87135&oe=5A1F9B16)

### Diagrama de bloques del ultrasonido:

![](https://scontent-bog1-1.xx.fbcdn.net/v/t35.0-12/24169525_10210585384132768_1963950779_o.jpg?oh=eecf8311df9ed9044685d24c862f51dc&oe=5A206E34)

### GPS
#### Diagrama de flujo general del funcionamiento de GPS:

![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/24171777_10210581487075344_1691632452_n.jpg?oh=3efcf4cc425306681b4c1edd85d0b679&oe=5A1ED2FF)

#### Diagrama de flujo específico del GPS:

![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/24133456_10210581491675459_1645374346_n.jpg?oh=63f599211b8d251417f011d90b710a60&oe=5A1EB867)

#### Diagrama de bloques del GPS:
![](https://scontent-bog1-1.xx.fbcdn.net/v/t35.0-12/24197279_10210586343436750_119828856_o.jpg?oh=fad331109a71a8d41570678df4c9b00d&oe=5A2052FB)



## Salida por minicom de los datos obtenidos:

![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/24171941_1272970562849241_824073674_n.png?oh=c7490b3b6381d2a1a68870f12eaab687&oe=5A1F7FB5)

En la imagen anterior se observa, los datos suministardos tanto por el ultrasonido y el GPS. 
`distancia` hace referencia al valor de la distancia medida en cm por el ultrasonido, 
`info` muestra los datos leidos serialmente del GPS (NMEA), 
`tamano` muestra la cantidad de bytes recibidos del GPS. Las demás variables son usadas para comprobar el funcionamientos de algunas partes del código.  


## Periférico serial drive

El módulo GPS suministra datos a través de protocolo serial, envía tramas de 1 byte para representar un carácter del códico ASCCI, dichas tramas son obtenidas haciendo uso de la capa de abstracción de hardware (hal), mediante el uso del periférico serial drive. 


![](https://scontent.fbog3-1.fna.fbcdn.net/v/t34.0-12/24133768_1271828639630100_185132297_n.png?oh=5c66b9c2ae84927acc85a74a97d4b0a7&oe=5A1DC9BD) 

La anterior máquina de estados describe el comportamiento del periférico, por lo que se inicializa el driver con la función:

`sdStart (SerialDriver *sdp, const SerialConfig *config)`


Además la función:

`sdStop (SerialDriver *sdp)`

No obstante se han usado las siguientes funciones para leer los datos enviados por el GPS, pero no han surtido el efecto esperado:


`msg_t 	sdRequestDataI (SerialDriver *sdp)`  `sdRead(sdp, b, n)`   `sdReadTimeout(sdp, b, n, t)`

Se ha obtenido el primer caracter que suministra el GPS con la función siguiente:

![](https://scontent.fbog3-1.fna.fbcdn.net/v/t34.0-12/24099484_1271832102963087_671288920_n.png?oh=30c9989dc59af3fc3a958c2779bda0d8&oe=5A1DE25C)

Para verificar el correcto funcionamiento del módulo GPS, se procedió a observar a través del osciloscopio los datos generados en el módulo:

![](https://scontent.fbog3-1.fna.fbcdn.net/v/t34.0-12/24099611_887708744736593_1385233390_n.jpg?oh=b20867885caef494492e19c370483356&oe=5A1D6A2F)

En la anterior imagen se observa que el caracter empieza cuando se dá el flanco de bajada, la trama corresponde a 10 bits, dos de los cuales (primero y último) se usan para determinar cuando empieza y termina los bits correspondientes a un caracter, el primer caracter corresponde a  `0001001001`, el módulo envía primero el bit menos significativo, por lo cual la anterior trama corresponde (quitando los bit de los extremos que son los de inicio y final del caracter) el número `001001` que corresponde al signo $ primer caracter que envía el módulo.



![](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/20733064_10209837514396492_1338433054_n.png?oh=3c55c7014550ec63ba3ebba43d1cca7d&oe=598E0F21)

### TARJETA USADA

La tarjeta que se usa en el desarrollo del proyecto integra una tarjeta onion omega, y un microcontrolador STM32.

![](https://scontent.fbog3-1.fna.fbcdn.net/v/t34.0-12/24171529_10210572691575462_38516910_n.jpg?oh=699c5ead268145a4b152034eb22d0609&oe=5A1DED72)

![.](https://scontent-bog1-1.xx.fbcdn.net/v/t34.0-12/20750706_835413049966163_1352230297_n.png?oh=ea8237ca9fc6e5d62ab79629ed10436e&oe=598DF181)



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

Lo anterior se llevó a cabo en la terminal de la omega, conectada a un computador por serial minicom. Aunque también es posible conectarse usando el wi-fi de la tarjeta, quizás la actualización del Firmware pueda deshabilitarlo en algún momento. 

**Importante:** Asegurar la conexión de la tarjeta y su alimentación de voltaje, pues se pueden producir daños mientras se realiza la actualización

Luego de aproximadamente 10 minutos, se puede verificar en la parte superior de la consola la versión instalada. Es posible que deba reinstalarse paquetes que no vienen con la configuración original.  
Más Info: *[omega2-ctrl gpiomux get" not working on Omega2+](https://community.onion.io/topic/1243/omega2-ctrl-gpiomux-get-not-working-on-omega2/2)  
*[Known Firmware Issues](https://docs.onion.io/omega2-docs/known-firmware-issues.html#known-firmware-issues)  
*[Fast-gpio invalid read access](http://community.onion.io/topic/1208/do_page_fault-sending-sigsegv-to-fast-gpio-for-invalid-read-access-from-00000600/5)  /*dos espacios = Salto de línea