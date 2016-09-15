# Wiki {#wiki}

Revisión 0.1 2016

Manual

![https://scontent-atl3-1.xx.fbcdn.net/t31.0-8/12657171_1692449917701307_2638364303080574747_o.png](export/assets/httpsscontent-atl3-1xxfbcdnne.png)

CONTENIDO:

**INDEX**

GLOSARIO

1.- INTRODUCCIÓN

1.1.- Satélite

1.2.- CanSat

2.- DEFINICIÓN DE LA MISIÓN

3.- SEGMENTO DE VUELO

3.1.- Carga útil (PL)

3.2.- Subsistema de plataforma (Bus)

3.3.- Subsistema de transmisión y comunicaciones (telemetría)

3.4.- Subsistema de alimentación eléctrica

3.5.- Subsistema de administración de datos y computadora de vuelo (Command and Data Handling ó C&amp;DH)

3.6.- Subsistema de soporte mecánico y estructura de contención

3.7.- Estación Terrena

4.- VIDA DE LA MISIÓN

4.1.- Simulación

4.2.- Preparación

4.3.- Lanzamiento

4.4.- Recuperación

5.- RESTRICCIONES

6.- DETALLE TÉCNICO

CatSat

6.1 Componentes electrónicos y sensores

6.2 Especificaciones y requerimientos

6.2.1.- Arduino Pro Mini

6.2.2.-Convertidor USB Serial FTDI

6.2.3.- Sensor DHT22

6.2.4.- Sensor GY-87

6.2.5.- Módulo GPS L80

6.2.6.- Módulo Lora RFM25

6.2.7.- Antena omnidireccional 915 Mhz

6.2.8.- Batería Lon-Litio

6.2.9.- Cargador Lon-Litio

6.2.10.- Globo atmosférico

6.2.11.- Cámara (opcional)

6.3 Diagramas de la PCB

6.4 Programa de control

6.5 Metodología de ensamblado

6.6 Metodología de soldado

6.7 Integración del CatSat

Estación terrena

6.8 Componentes electrónicos

6.9 Especificaciones y requerimientos

6.9.1.- Antena Yagi y cable.

6.9.2.- Convertidor DC-DC Buck

6.10 Diagramas de la PCB

6.11 Programa de control

6.12 Metodología de ensamblado

6.13 Metodología de soldado

6.14 Integración de la estación terrena

_7.- SEGMENTO TERRESTRE_

_8.- INICIANDO CON CATSAT1_

9.- CONSEJOS PARA DESARROLLAR LA MISIÓN

10.- ¿CÓMO FONDEAR TU MISIÓN?

11.- PREGUNTAS Y RESPUESTAS FRECUENTES

12.- BIBLIOGRAFÍAS

**GLOSARIO**

| **Palabra** | **Descripción** |
| --- | --- |
| **LORA WAN** | Red de bajo consumo y largo alcance que permite una comunicación de nodo a nodo o de gateway a múltiples nodos. |
| **GATEWAY LORA** | Su propósito es conectar a los nodos con tecnología LoRa Wan, y permitirles la “entrada” a una red de protocolo TCP/IP. |
| **SENSOR** | Dispositivo que nos permite tomar una medida de alguna variable física específica en un momento del tiempo para su posterior procesamiento. |
| **HARDWARE LIBRE** | Se refiere al diseño de Hardware cuyas especificaciones y diagramas esquemáticos son compartidos y/o de acceso público. |
| **MAGNETÓMETRO** | Sensor que nos permite cuantificar en fuerza o dirección la señal magnética de muestra. |
| **IMU** | Unidad de medición inercial. |
| **TRANSCEPTOR** | Un transceptor es un dispositivo que cuenta con un transmisor y un receptor que comparten parte de la circuitería. |

**BIENVENIDA**

Bienvenido al CatSat1, la misión suborbital especialmente diseñada para ti estudiante o entusiasta apasionado por el espacio, esta es una misión que te permitirá experimentar y recrear todos los pasos necesarios para realizar una misión espacial.

Nuestro kit cuenta con todo lo necesario para construir un “pico-satélite”, mejor conocido como satélite “lata” ó CanSat. El **CaTSat1** cuenta con una serie de módulos integrados por la _computadora de vuelo, sensores y comunicaciones,_ los cuales te dan las herramientas necesarias para realizar una serie de experimentos y mediciones en la estratosfera de nuestro planeta; para que te des una idea, tienes en tus manos más poder de procesamiento que el usado en la misión espacial **Apolo I.**

Este documento es una guía para que des los pasos adecuados en la realización y conclusión con éxito de la misión, desde la teoría hasta el armado, planeación y recuperación de la misión.

Te recordamos que todo el diseño del **CatSat1** es _hardware libre_, así que puedes estudiarlo, modificarlo y hasta crear tus propios módulos de carga. Toda esta información puedes encontrarla en el repositorio del proyecto en **GitHub**, no olvides dejar ahi tambien tus preguntas.

¿Estás emocionado?

¡Nosotros también! en Electronic Cats te deseamos éxito en la misión, que aprendas mucho, pero que sobretodo ¡te diviertas!

_“Al infinito y más allá” -Buzz Lightyear_

Electronic Cats.

**1.- INTRODUCCIÓN**

1.1.- SATÉLITE: Cuerpo que orbita o circula alrededor de otro de mayor tamaño. Se pueden clasificar en dos tipos; artificiales y naturales.

Se atribuye el concepto de satélite artificial a un artefacto generado por el hombre que a diferencia del natural, como su nombre lo indica ha sido creado por la naturaleza. Un claro ejemplo de este último es la luna que gira en torno a nuestro planeta. [1]

Los satélites se pueden implementar para cumplir diferentes tareas como lo son:

*   Comunicación.
*   Observación.
*   Navegación.

Y aplicado en muchas áreas como lo son:

*   Astronomía.
*   Física espacial.
*   Militar.
*   Prueba de tecnología.
*   Comunicaciones.

Entre muchas otras.

1.2.- CanSat: Es un satélite de simulación real, denotando como principal característica su contenedor en forma de lata de refresco. CanSat se ha convertido ya en un estándar para todas aquellos entusiastas que quieren comenzar a experimentar con pequeños satélites. [1]

Integra 3 tipos de carga útil:

*   Bateria y control.
*   Sensores.
*   Telemetría y GPS.

**2.- DEFINICIÓN DE LA MISIÓN**

El diseño de cada CanSat dependerá de los objetivos que deba cumplir en la misión.

Teniendo en cuenta que éstos serán lanzados a ciertas alturas se pueden determinar parámetros comunes de medición tales como:

*   Temperatura
*   Humedad ambiental
*   Altura
*   Presión barométrica
*   Aceleración
*   Fuerza y dirección de campo magnético
*   Ubicación, entre otros

Que medidos durante la misión y procesados en la estación terrena permiten determinar más información, como:

*   La velocidad de Ascenso
*   Punto más alto alcanzado
*   Velocidad de descenso
*   Posible punto de caída
*   Velocidad y fuerza de impacto, entre otros
*   Coordenadas para la recuperación del dispositivo

En ésta misión, si decides aceptarla como se plantea, deberás:

1.  Prepararte para la elevación (lanzamiento) del dispositivo mediante un globo estratosférico.
2.  Preparar al CaTSat1 para transmitir datos de temperatura, humedad, presión, aceleración, magnetómetro, giroscopio e información del GPS a la estación terrena.
3.  Desarrollar la “interfaz” de visualización de datos que recoge la estación terrena.
4.  Calcular con la información recibida, la velocidad de ascenso, descenso, velocidad de impacto, y punto de caída del dispositivo.
5.  Deberás personalizar el CaTSat para que facilite su recuperación e identificación.

**3.- SEGMENTO DE VUELO**

3.1.- Carga útil (Pay Load)

En sistemas espaciales se tiene por ejemplo, en los satélites de comunicaciones, que la carga útil corresponde a las antenas, amplificadores, guías de onda, alimentadores, filtros, cable coaxial, polarizadores, convertidores de frecuencia, switches, matrices de interconexión y demás elementos que reciben y envían las señales de RF en el satélite. Otro ejemplo de carga útil es por ejemplo, en los telescopios espaciales, la óptica y sensores donde se forma la imagen y los elementos encargados de procesar; otro tipo de carga útil consiste en los robots exploradores (rovers) y su carga de experimentos que realizarán la misión para la que son diseñados. En el caso del CanSat en cuestión, este subsistema estará conformado por los sensores de presión, temperatura y receptor GPS, los cuales se encargaran de hacer las mediciones respectivas. [1]

Para nuestro caso, la carga útil la definiremos como: El conjunto de sensores y experimentos que se envían en el dispositivo de vuelo para desarrollar el objetivo de la misión.

3.2.- Subsistema de plataforma (Bus)

Es la estructura compuesta por diferentes subsistemas que le dan soporte a la Carga Útil para que lleve a cabo su objetivo, por ejemplo:

*   Subsistema eléctrico,
*   el subsistema de comunicaciones,
*   el subsistema de manejo de datos (C&amp;DH Command and Data Handling)
*   la computadora de vuelo;
*   la estructura de contención, entre otros.

todos ellos encargados de dar soporte para cumplir el objetivo de la misión para el cual fue diseñado. A diferencia de la carga útil, la plataforma puede contener sensores que son utilizados, no para la realización de la misión, sino para permitir que la carga útil opere adecuadamente y la misión pueda llevarse a cabo. [1]

3.3- Subsistema de transmisión y comunicaciones (telemetría)

Este sistema se conforma de la antena o antenas de transmisión y recepción (telemetría y comandos), así como de las etapas encargadas de codificar y enviar las señales de radio.

Para nuestro caso, se conforma de un transreceptor **LoRa** y una antena de omnidireccional a 915 MHz que conectará con la computadora de vuela, la cual enviará la información de los sensores a transmitirse. [1]

3.4- Subsistema de alimentación eléctrica

Este subsistema se encarga de proporcionar la alimentación a todos los demás subsistemas del CanSat como lo son la computadora de vuelo, el transmisor, los sensores y el receptor GPS. Se conforma de una batería de litio de 3.7V que representa la fuente de energía, así como de las etapas de regulación de tensión y potencia que permitirán operar a todos los circuitos. [1]

3.5- Subsistema de administración de datos y computadora de vuelo

(Command and Data Handling ó C&amp;DH)

Este es el sistema encargado de administrar toda la información de los diferentes sensores/actuadores que contiene tanto la parte de la plataforma (Bus) como de la carga útil (Payload). Consiste en un subsistema que maneja directamente el “bus” físico por donde circulan los datos de los diferentes subsistemas, así como el software asociado a éste. Por la simplicidad del diseño de un CanSat, la computadora de vuelo forma parte de este subsistema (software de control) y no requiere un tratamiento por separado, aunque en misiones de mayor complejidad, es común tratar a la computadora de vuelo de manera independiente. [1]

3.6.- Subsistema de soporte mecánico y estructura de contención

Este subsistema se conforma de la estructura mecánica de contención y de toda la plataforma y carga útil del CanSat.

Consiste en la lata misma y las adecuaciones realizadas para permitir alojar convenientemente y de manera segura a todas las etapas de los diferentes subsistemas.

Un diseño correcto, así como un desempeño favorable garantizarán en buena medida la seguridad y vida de la misión. [1]

3.7.- Estación terrena

Sistema donde se recibe la telemetría para su procesamiento y despliegue. Consiste de:

*   Transceptor LoRa, conformado por una antena y el dispositivo que decodifica la señal de radiofrecuencia a 915Mhz
*   Sistema de conversión y comunicación con PC, que permite obtener la información, así como enviar comandos (si bien esta característica no será requerida) que se reciben por la antena y el transreceptor
*   Computadora con software que permita el despliegue, procesamiento y análisis de datos. [1]

**4.- VIDA DE LA MISIÓN**

El ciclo de vida de la misión se basa en las actividades de preparación previas al lanzamiento, momento del lanzamiento, rastreo y recuperación post aterrizaje.

4.1.- Simulación

Por medio de software se realizarán algunas simulaciones para obtener los datos de llenado y altura máxima deseada del globo y así como posible trayectoria del CatSat para facilitar su recuperación.

4.2.- Preparación

disposición del lanzador que será utilizado para la elevación del dispositivo, dependiendo del tipo de lanzador, deberá ser preparado para asegurar la correcta elevación del CanSat, en este caso se debe asegurar un ascenso de al menos 5 m/s. En este caso específico, se debe calcular la cantidad de gas helio a utilizar para asegurar la altura adecuada que permita asegurar las telecomunicaciones y no perder el dispositivo tras su elevación.

4.3.- Lanzamiento (elevación)

Se refiere a la elevación del dispositivo, se debe asegurar un ascenso de al menos 5 m/s para esta misión. durante el vuelo el CanSat debe realizar transmisión de las variables de los sensores al panel de control.

4.4.- Recuperación

Tras llegar a su altura máxima, el lanzador se desprenderá del dispositivo, lo que ocasionará su descenso, el cual puede ser controlado o no; El ingeniero de Sistemas Espaciales deberá disponer de un equipo de recuperación en base a la última información de rastreo emitida por el CanSat, proceda a la recuperación del dispositivo y la información almacenada en él.

**5.- RESTRICCIONES**

Las restricciones para la creación del prototipo se encuentran marcadas por los siguientes parámetros:

*   **Costo**: El costo total del sistema se ha tratado de mantener lo más bajo posible con la intención de volverlo accesible a la mayor cantidad de entusiastas e interesados en el tema espacial.
*   **Tiempo de desarrollo**: el tiempo requerido para desarrollar el prototipo final debe ser de al menos 1 mes, cuando se dispone ya de una primer versión trabajada (herencia de diseño).
*   **Acceso a componentes**: Este kit contiene todos los componentes utilizados para el desarrollo de la misión de un CanSat de telemetría.
*   **Espacio**: el espacio de contención del segmento de vuelo deberá apegarse a los lineamientos CanSat, es decir, se deberá contener todo en una lata de 355ml. La antena para comunicación puede colocarse por fuera de la lata, sin embargo, su dimensión máxima debe ser menor que la dimensión más grande de la lata.
*   **Masa**: La masa de este CanSat no debe sobrepasar los 500 gr. dado que el globo a utilizar puede elevar a una velocidad de 5m/s la masa mencionada.
*   **Paracaídas**: Este kit no incluye paracaídas, por lo que se recomiendo a los usuarios integrar un mecanismo de descenso o de resistencia a impacto al dispositivo para evitar su destrucción al aterrizaje.
*   **Banda de comunicación**: se utilizará una banda de comunicación ISM de 900-1000 MHz (Industrial, Scientific and Medical), que es una banda reservada internacionalmente para uso no comercial de radiofrecuencia, conforme a regulación de la ITU (International Telecommunications Union). Esto con la finalidad de evitar interferencias. Para lograr esto la tecnología usada para este fin será LoRaWAN (Long Range Wide Area Network) que trabaja a la frecuencia de 915 Mhz.

**6.- DETALLES TÉCNICOS**

A continuación describiremos los elementos que integran el kit educativo CatSat1, hablaremos de sus características técnicas y cómo se integran en los subsistemas que componen la misión.

6.1 Componentes electrónicos y sensores

Lista detallada de componentes electrónicos, sensores y módulos que integran el CatSat:

| **Cantidad** | **Descripción** | **Número de parte** |
| --- | --- | --- |
| **3** | PCBs módulo de carga útil. | S/N |
| **2** | Arduino Pro Mini 3.3v. | S/N |
| **1** | Sensor de temperatura y humedad. | DHT22 |
| **1** | Módulo múltiple; acelerómetro, barómetro, giroscopio, magnetómetro. | GY-87 |
| **1** | Módulo GPS. | L80 |
| **1** | Módulo Lora. | RFM95 |
| **1** | Antena omnidireccional 915 Mhz. | S/N |
| **1** | Batería Lipo 3.7v 2200 mAh. | S/N |
| **1** | Cargador de batería Lipo. | S/N |
| **1** | Globo atmosférico. | S/N |
| ***Opcional** | Cámara Mini HD 720 5 horas de grabación. | T186 |

6.2 Especificaciones y requerimientos

| **PRECAUCIÓN:** La mayoría de los componentes del CatSat están preparados para trabajar solo a 3.3V, si usted piensa usar una fuente externa o ajena a la que incluye el kit por favor revisar voltaje antes de conectar. |
| --- |

Las hojas técnicas de cada componente nos proveen información suficiente para trabajar con todos los elementos de nuestro CanSat, a continuación te dejamos los enlaces a cada una de ellas.

6.2.1.- **Arduino Pro Mini 328 - 3.3V/8MHz**

Se trata de un Arduino muy similar al Arduino UNO R3 con enfoque minimalista a 3.3V a una frecuencia de trabajo de 8 Mhz, excelente para mantener el pequeño tamaño del CatSat, podríamos decir que es la “computadora de vuelo” de nuestro pequeño satélite.

Getting Started [[2](http://es.slideshare.net/ignacioalanmorenoalvarez/uso-de-los-corchetes)[]](http://es.slideshare.net/ignacioalanmorenoalvarez/uso-de-los-corchetes)

Datasheet [[3]](http://es.slideshare.net/ignacioalanmorenoalvarez/uso-de-los-corchetes) [[4]](http://es.slideshare.net/ignacioalanmorenoalvarez/uso-de-los-corchetes)

6.2.2.- Convertidor USB-Serial FTDI

Este es un dispositivo de comunicación serial es necesario para la programación, comunicación y depuración del Arduino Pro Mini via USB con la computadora (PC).

Características:

*   Voltaje: 3.3-5V
*   Comunicación: Serial (UART)

PRECAUCIÓN: Asegurarse que el interruptor esté siempre en 3.3V cuando se trabaja con el CatSat

![IMG_20160906_170149043.jpg](export/assets/img20160906_170149043_jpg.jpeg)

Figura 1: FTDI switch en 3.3V

6.2.3.- Sensor DHT22

El DHT 22 es un sensor digital de temperatura y humedad de bajo costo. Se utiliza un sensor de humedad capacitivo y un termistor para medir el aire circundante, y arroja una señal digital en el pin de datos (no son necesarios pines de entrada analógica). Este sensor puede obtener nuevos datos una vez cada 2 segundos.

Características:

*   Humedad: 0 a 100% (relativa)
*   Temperatura: -40 a 80 ºC
*   Voltaje: 3.3-6V
*   Comunicación: Digital
*   Frecuencia de lectura: 0.5Hz

Datasheet [[5]](http://es.slideshare.net/ignacioalanmorenoalvarez/uso-de-los-corchetes)

6.2.4.- Sensor GY-87

Módulo que integra varios sensores, llamada unidad de medición inercial (IMU) cuenta con:

MPU6050

*   Acelerómetro digital de 3 ejes (sensor de movimiento o caída), medición hasta ±16g
*   Giroscopio digital de 3 ejes (sensor de inclinación o ángulo), medición hasta ±2000 º/s

HCM5883L

*   Magnetómetro digital de 3 ejes (brújula digital), medición hasta ±8 Gauss

BMP180

*   Barómetro de presión absoluta (sensor de presión atmosférica digital), medición de 300 hPa a 1100 hPa.

Características:

*   Voltaje: 3.3-5V
*   Comunicación: I2C

Datasheet [[6]](http://es.slideshare.net/ignacioalanmorenoalvarez/uso-de-los-corchetes)[[7] [8]](http://es.slideshare.net/ignacioalanmorenoalvarez/uso-de-los-corchetes)

6.2.5.- Módulo GPS L80

El GPS L80 es un circuito integrado de 15X15X4 mm con antena incluìda de alta sensibilidad con opción a antena externa, cuenta con interfaz UART configurable. Protocolo NMEA.

*   Voltaje: 3- 4.3V
*   Comunicación: Serial (UART), 9600 baudios
*   66 canales adquisicion, 22 ganeles de tracking
*   Modo Balon para altas altitudes arriba de 80km

Para saber más acerca de sistemas de Sistemas de navegacion por satelite (GNSS) consulte [[9]](http://es.slideshare.net/ignacioalanmorenoalvarez/uso-de-los-corchetes)

Acerca del protocolo NMEA consulte [[10]](http://es.slideshare.net/ignacioalanmorenoalvarez/uso-de-los-corchetes)

DataSheet [[11]](http://es.slideshare.net/ignacioalanmorenoalvarez/uso-de-los-corchetes)

Documentación disponible en [[12]](http://es.slideshare.net/ignacioalanmorenoalvarez/uso-de-los-corchetes)

6.2.6.- Módulo RFM95

El transceptor RFM95 cuenta con un modem de largo alcance LoRa, el cual transmite a una frecuencia de 915 Mhz , gracias a la técnica de modulación “LoRa” el transceptor RFM95 alcanza una sensibilidad muy alta usando componentes electrónicos de bajo costo, además de inmunidad alta a la interferencia, mientras que minimiza el consumo de corriente.

Seleccionamos este módulo por su bajo costo, sensibilidad de recepción y potencia de transmisión logrando comunicación hasta por 22Km en tierra y 30 en la atmósfera, entre nodo y nodo.

Figura 2: Pines de conexión módulo Lora

*   Características:
*   Voltaje: 2.4-3.7V
*   Comunicación: SPI

DataSheet[[13]](http://es.slideshare.net/ignacioalanmorenoalvarez/uso-de-los-corchetes)

6.2.7.- Antena Dipolo omnidireccional 915 Mhz

La antena omnidireccional incluida en el kit es una [antena](https://es.wikipedia.org/wiki/Antena) tipo dipolo la cual es empleada para transmitir o recibir ondas de radiofrecuencia. Cuenta con un conector SMA macho, está diseñada para transmitir a una frecuencia de 915mhz y es capaz de transmitir a cualquier dirección más se recomienda la transmisión con la antena en horizontal.

Características:

*   Ganancia de 4dBi
*   Potencia maxima 1w
*   Largo de antena 16.9 cm (¼ de onda de 915 mhz)
*   Impedancia 50 ohms

DataSheet [[14]](http://es.slideshare.net/ignacioalanmorenoalvarez/uso-de-los-corchetes)

6.2.8.- Cargador bateria Lipo

El TP4056 es un completo cargador de baterías tipo Li-lon, cuenta con dos leds para indicar el estado de cargando y carga completa.

Características:

*   Corriente de carga: 1A adjustable
*   Voltaje de Entrada: 4.5V-5.5V
*   Voltaje de carga completa: 4.2V
*   Indicador de Carga: Led rojo Red cargando, led verde carga completa

DataSheet [[15]](http://es.slideshare.net/ignacioalanmorenoalvarez/uso-de-los-corchetes)

6.2.9.- Batería Lon-Litio

Una batería recargable tipo Lipo, en pruebas tiene una duración de hasta 6 hrs. PRECAUCIÓN: No perforar, calentar o colocar a altas presiones, flameable.

Características:

*   Voltaje: 3.7V
*   Corriente: 2600 mAh
*   Voltaje de carga completa: 4.2V
*   Temperatura mínima de trabajo: - 50ºC

Datasheet [15]

6.2.10.- Globo atmosférico

Utilizado como lanzador, el globo de latex de 350gr, permite elevar una carga de hasta 500grs asegurando una altura para que reviente a 22,000mts. lo que permitirá que el dispositivo no se desplace demasiado en su ascenso y descenso

Características:

*   Peso: 350gr
*   Material: Latex

6.2.11.- Cámara (opcional)

Esta cámara con su pequeño tamaño te ayudará a grabar cada momento de la misión desde el despegue hasta la recuperación del dispositivo.

Características:

Modelo: T186

*   Full HD 1080, independencia de hasta 2 hs. en video
*   Full HD 720, independencia de hasta 5 hrs. en video
*   Soporta memoria SD de hasta 32 GB
*   Batería 1800mAh, independencia de hasta 17 hrs

Referencia manual camara [[16]](http://es.slideshare.net/ignacioalanmorenoalvarez/uso-de-los-corchetes)

6.3.- Diagramas de la PCB

El CatSat1 está diseñado de tal manera que puedas colocar una tarjeta encima de otra en cualquier orden y trabajar de forma normal, esta seccion encontraras los diagramas de las conexiones internas que te ayudarán a comprender de una mejor manera su funcionamiento.

Figura 3: Esquemático

![MainBoard_PCB.png](export/assets/mainboardpcb.png)

Figura 4: Main Board

Figura 5: Esquemático tarjeta sensores

![Sensores PCB.png](export/assets/sensores_pcb.png)

Figura 6: Sensor Board

Figura 7: Esquemático Telemetría

![Telemetria_PCB.png](export/assets/telemetriapcb.png)

Figura 8: Telemetry Board

6.4.- Programa de control

El código fuente del programa de control se encuentra disponible en GitHub,el cual, tiene como objetivo configuración básica y la puesta en marcha del sistema, podrás modificar dicho código si así se requiere dependiendo las características de la misión. A continuación se muestra el diagrama de flujo del código:

Figura 9: Diagrama de flujo

6.5.- Metodología de ensamblado

Una vez que has entendido cómo funciona tu CanSat es momento de ensamblarlo. El CanSat se compone principalmente de 3 placas electrónicas:

1) Principal; que contiene el procesador o computadora de vuelo y el módulo para controlar la energía al momento de cargar la batería.

2) Sensores; que contiene los componentes para captar información como temperatura, humedad y posicionamiento en X, Y, Z.

3) Comunicaciones (o telemetría): la cual contiene el módulo GPS y el módulo de transmisión por radiofrecuencia el cual envía y recibe datos.

Para el fácil ensamblado del CatSat te recomendamos separes piezas por placas electrónicas de esta manera:

1.  Placa principal
    1.  2 x Tira de 7 pines hembra
    2.  2 x Tira de 4 pines hembra
    3.  1 x Tira de 2 pines macho en ángulo
    4.  1 x Arduino mini pro
    5.  1 x Cargador LiPo
    6.  1 x Diodo
    7.  1 x Capacitor 10μF
2.  Placa de sensores
    1.  2 x Tira de 7 pines hembra extra largos
    2.  2 x Tira de 4 pines hembra extra largos
    3.  1 x Sensor DHT22
    4.  1 x Sensor GY-87
    5.  1 x Capacitor 10μF
3.  Placa de comunicación
    1.  2 x Tira de 7 pines hembra extra largos
    2.  2 x Tira de 4 pines hembra extra largos
    3.  1 x Módulo GPS L-80
    4.  1 x Módulo RFM95
    5.  2 x Resistencias 10K ohms
    6.  1 x Conector hembra sma

6.6.- Metodología de soldado

Para facilitar el proceso de soldado, te recomendamos que sigas esta lista de orden de soldado de tus piezas

1.  Placa principal
    1.  Capacitor ( C2 )
    2.  Tira de 2 pines ( ON ) *En cara posterior
    3.  Diodo ( D1 )
    4.  Cargador LiPo ( U1 )
    5.  Arduino Mini Pro (ARDUPROMINI)
    6.  Tiras de 7 pines (P1, P13)
    7.  Tiras de 4 pines (P8, P14)
    8.  Soldar un cable (entre el negativo de la batería y el pin 20 (GND) del arduino)
2.  Placa de sensores
    1.  Capacitor ( C1 )
    2.  GY-87 ( P16 )
    3.  DHT22 ( P15 )
    4.  Tiras de 7 pines extra largos (P11, P10)
    5.  Tiras de 4 pines extra largos (P2, P3)
3.  Placa de comunicación
    1.  Módulo GPS ( L80-M39 )
    2.  Módulo RFM95 (U2)
    3.  Capacitor ( C3 )
    4.  Resistencias ( R1, R2 )
    5.  Conector antena (ANT)
    6.  Tiras de 7 pines extra largos (P4, P7)
    7.  Tiras de 4 pines extra largos (P12, P9)

6.7.- Integración del CatSat

Una vez soldado todo el CatSat es hora de unir todo, la integración del CatSat es muy sencilla ya que lo único que tienes que hacer es conectar sobre la placa principal la placa de sensores, pin con pin no debe sobrar ninguno, hecho esto, tendrás que poner la placa de comunicación sobre la placa de sensores que ya está sobre la principal, integrando así todo el CatSat

**7.- Segmento terrestre**

Veamos cómo está integrada la Estación terrena

7.2.- Componentes electrónicos

Lista detallada de componentes electrónicos, sensores y módulos que integran la estación terrena:

| **Cantidad** | **Descripción** | **Número de parte / Modelo** |
| --- | --- | --- |
| **1** | Antena Yagi 915 Mhz. | S/N |
| **1** | Cable para antena conector N macho a SMA macho 36”. | S/N |
| **1** | PCB de estación terrena. | S/N |
| **1** | Convertidor DC-DC Buck. | S/N |
| **2** | Diodos | 1N400X |
| **1** | Módulo | RFM95 |

7.2.- Especificaciones y de los elementos electrónicos.

A continuación se detalla la información de cada uno de los elementos que conforman La estación terrena para la misión CatSat1

7.2.1.- Antena Yagi y cable.

La antena Yagi PC904 está diseñada para trabajar en un rango de frecuencias de 896 - 980 mhz, con una impedancia de 50 ohms, los 4 elementos que la componen le dan 8.2 dBm de ganancia, este tipo de antena es casi totalmente direccional con 20º de apertura, usa un conector N hembra.

Características:

*   Ganancia de 8.2 dBm
*   Impedancia de 50 Ohms
*   20º de apertura

DataSheet [[17]](http://es.slideshare.net/ignacioalanmorenoalvarez/uso-de-los-corchetes)

7.2.2.- Cable Estación Terrena

El cable de conexión antena - Estación terrena consta de un conector N macho y un SMA macho conectados por un cable coaxial de 50 ohms de impedancia.

Características:

*   Largo: 36”
*   Impedancia de 50 Ohms
*   Conector N a SMA

7.2.3.- Módulo Convertidor DC-DC Buck LM2596

Este módulo convertidor DC-DC Step Down permite una alimentación externa para la estación terrena de hasta 35V 2A. Esto proporciona una mayor corriente por si en alguna ocasión es necesario transmitir al CaTSat.

Características:

*   Voltaje Entrada: 4.5- 35V (ajustable)
*   Voltaje Salida: 1.5- 35V
*   Corriente de Salida: 2A, Máximo 3A (Disipador adicional requerido)

DataSheet [[18]](http://es.slideshare.net/ignacioalanmorenoalvarez/uso-de-los-corchetes)

7.3.- Diagramas de la PCB de la estación terrena

La estación terrena está diseñada de tal manera para que puedas tenerla junto a tu computadora y conectar de manera sencilla los componentes necesarios para la comunicación, además cuenta con un convertidor DC-DC que permite conectar una fuente externa para proporcionar suficiente corriente en caso de que quieras transmitir datos al satélite, en esta sección encontrarás los diagramas de las conexiones internas que te ayudarán a comprender de una mejor manera su funcionamiento.

Figura 10: Esquemático estación terrena

![Estacion Terrena.png](export/assets/estacion_terrena.png)

Figura 11: Earth Station Board

7.4.- Programa de control

El código fuente del programa de control para la estación terrena también se encuentra disponible en GitHub,el cual, tiene como objetivo configuracion basica y la puesta en marcha del sistema, podrás modificar dicho código si así se requiere dependiendo las características de la misión. A continuación se muestra el diagrama de flujo del código de la estación terrena:

Figura 12: Diagrama de flujo

7.5.- Metodología de ensamblado

Una vez armado el CatSat las piezas que tendras seran unicamente las de la estación terrena, por tanto no tendremos que separar, más es recomendable confirmar que tenemos todas las piezas, las cuales son:

1.  1 x Arduino Mini Pro
2.  1 x Módulo RFM95
3.  1 x DC-DC Buck LM2596
4.  2 x Diodos
5.  1 x Conector hembra SMA
6.  1 x Capacitor 10uF (Electrolitico)
7.  1 x Conector tornillo

7.6.- Metodología de soldado

Aunque el orden de soldado de los componentes no afecta la funcionalidad del dispositivo, te recomendamos soldarlos según el orden de la siguiente lista, ya que los hemos ordenado por orden de complejidad y de esta manera completar más fácilmente todo en la placa.

1.  Diodos (D1, D2)
2.  Capacitor ( C1 )
3.  Conector tornillo ( P1 )
4.  Conector hembra SMA ( ANT )
5.  Módulo RFM95 ( U2 )
6.  Arduino Mini Pro ( U1 )
7.  DC-DC buck LM2596 ( U3 )

7.7.- Conexión de la estación terrena

Una vez ensamblada, solo es necesario conectar el FTDI a tu computadora en un puerto USB para establecer la conexión “Serial” y de esta manera transferir los datos recibidos al software que funcionará como tablero de control y despliegue de los datos de la misión.

**_8.- INICIANDO CON EL CATSAT1_**

Ahora que ya conoces todos los componentes del CatSat1 vamos a comenzar con la instalación del software necesario para su correcto funcionamiento.

**Arduino IDE**

La computadora de vuelo del CatSat1 está basada Arduino, por lo que la interfaz que puedes utilizar para programar es: Arduino IDE,

Te recomendamos instalar en tu computadora, la versión que sea compatible con tu sistema operativo, la puedes descargar del siguiente enlace.[ [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software) ]

**Bibliotecas**

Para facilitar el aprendizaje y el uso de todos los sensores que se integran en el CatSat1, hemos incluido varias bibliotecas de uso libre y abierto con las cuales podrás leer todas variables de los sensores.

**Library manager**

La manera indicada de instalar bibliotecas en Arduino:

Ir a la sección de Programa → Incluir Librerías → Gestionar Librerías.

![Captura de pantalla 2016-09-05 a la(s) 12.03.44 p.m..png](export/assets/captura_de_pantalla_2016-09-05_a_la.png)

Te aparecerá una ventana como la siguiente:

![Captura de pantalla 2016-09-05 a la(s) 12.07.28 p.m..png](export/assets/captura_de_pantalla_2016-09-05_a_la.png)

Ahora solo debes colocar en el buscador las siguientes bibliotecas:

*   Adafruit Unified Sensor
*   Adafruit HMC5883 Unified
*   Adafruit BMP085 Unified
*   Adafruit DHT Unified

Y pulsar en el botón instalar y con eso tendrás estarán listas para ser utilizadas (no es necesario reiniciar el IDE)

Las siguientes bibliotecas se deben instalar manualmente en el Arduino IDE, si no sabes como hacerlo puedes encontrar un excelente tutorial que habla de ello en [Adafruit](https://learn.adafruit.com/adafruit-all-about-arduino-libraries-install-use/arduino-libraries)

*   **_Bibliotecas I2CDev and MPU6050_**Esta biblioteca te ayudará a leer todas las variables del MPU6050[https://github.com/jrowberg/i2cdevlib](https://github.com/jrowberg/i2cdevlib)
*   **_Biblioteca TinyGPS++_**Una útil biblioteca para leer los datos arrojados por el GPS L80[https://github.com/mikalhart/TinyGPSPlus](https://github.com/mikalhart/TinyGPSPlus)
*   **_Biblioteca LoRa Radio_**Una fácil biblioteca para hacer uso de los radio Lora RFM95[http://www.airspayce.com/mikem/arduino/RadioHead/index.html](http://www.airspayce.com/mikem/arduino/RadioHead/index.html)

Una vez instaladas todas las bibliotecas manualmente, no olvides que debes reiniciar el Arduino IDE.

**Scketch Ejemplo CatSat1**

Ahora que tienes instalado todo lo necesario para compilar el firmware que irá dentro de tu CatSat, deberás descargar el sketch de ejemplo que hemos preparado para ti, con este ejemplo podrás verificar que todo está funcionando correctamente en el dispositivo.

El Sketch puedes encontrarlo dentro del repositorio oficial del proyecto de github

[https://github.com/ElectronicsCats/CatSat](https://github.com/ElectronicsCats/CatSat)

Dentro de la carpeta _FirmwareArduino → CatSat_

**Subir firmware**

Antes de cargar el firmware al dispositivo deberás seleccionar la tarjeta para trabajar en el Arduino IDE

_Herramientas → Placa → Arduino Pro o Pro Mini_

![Captura de pantalla 2016-09-05 a la(s) 2.04.06 p.m..png](export/assets/captura_de_pantalla_2016-09-05_a_la.png)

También deberás seleccionar la versión de Arduino Pro Mini que estamos utilizando que es “Atmega328 Mini 3.3V 8Mhz”

![Captura de pantalla 2016-09-05 a la(s) 2.06.09 p.m..png](export/assets/captura_de_pantalla_2016-09-05_a_la.png)

Por último deberás seleccionar el puerto serial al que está conectado el CatSat (dependiendo tu sistema operativo puede varias el nombre del puerto)

![Captura de pantalla 2016-09-05 a la(s) 2.31.47 p.m..png](export/assets/captura_de_pantalla_2016-09-05_a_la.png)

**Sketch ejemplo Estación Terrena**

La estación terrena también requiere un firmware para poder recibir todos los datos que envía el CatSat, deberás descargar el sketch de ejemplo que hemos preparado para ti, con este ejemplo podrás verificar que todo está funcionando correctamente en la estación.

El Sketch puedes encontrarlo dentro del repositorio oficial del proyecto de github

[https://github.com/ElectronicsCats/CatSat](https://github.com/ElectronicsCats/CatSat)

Dentro de la carpeta _FirmwareArduino → CatTack/EartStation_

Los pasos para cargar firmware a la estación terrena son los mismo que para el satélite.

**Prueba Comunicación**

Una vez cargado el firmware correspondiente para el satélite y la estación terrena deberás asegurarte que exista una correcta comunicación entre ellos, al abrir el monitor serial deberás ver lo siguiente:

CatSat:

Estación Terrena:

**Carga de Batería**

Una parte importante del éxito de la misión es la vida de la batería, hemos dotado al CatSat1 de una batería Lipo de 2600mAh recargable, en nuestros experimentos esto le da una independencia sin recarga de aproximadamente 6 hrs esto lo logramos haciendo una lectura y envío de datos de sensores cada 2 segundos. Si tu deseas alargar la duración de la batería lo puedes hacer realizando la lectura y envío de los datos durante periodos más largos.

**Problemas frecuentes**

No logro cargar el firmware al CatSat o Estación Terrena

_Tengo un error &quot;LoRa radio init failed&quot;_

Este error puede ocurrir por dos razones, por un falso contacto en las conexiones del módulo LoRa o bien por daño al mismo módulo.

_Tengo un error &quot;No GPS detected: check wiring.&quot;_

Este error puede ocurrir por un falso contacto en las conexiones del GPS L-80, intenta revisando soldaduras y ensamble.

_Tengo un error “HMC5883 detected ... Check your wiring!”_

Este error puede ocurrir por un falso contacto en las conexiones del módulo GY87, intenta revisando soldaduras y ensamble

_Tengo un error “no BMP085 detected ... Check your wiring or I2C ADDR!”_

Este error puede ocurrir por un falso contacto en las conexiones del módulo GY87, intenta revisando soldaduras y ensamble

_Tengo un error “Error reading humidity!”_

Este error puede ocurrir porque la lectura del dato humedad se está haciendo en un ciclo menor a 0.5 Hz (2 seg.) o bien porque el sensor DHT no está siendo detectado intenta revisar las conexiones.

_Tengo un error ”Error reading Temperature!”_

Este error puede ocurrir porque la lectura del dato temperatura se está haciendo en un ciclo menor a 0.5 Hz (2 seg.) o bien porque el sensor DHT no está siendo detectado intenta revisar las conexiones.

_No logro comunicar la estación terrena con el CatSat_

Este error puede ocurrir por un falso contacto en el módulo LoRa revisar que esté conectada la antena o la soldadura del conector del satélite o la estación terrena.

**9.- CONSEJOS PARA DESARROLLAR LA MISIÓN**

9.1.- Simulación

Antes de elevar el CatSat1 con un globo a la estratosfera, te recomendamos realizar algunas simulaciones para que puedas predecir cuál sería la trayectoria de viaje, predecir dónde puede reventar el globo y cuál sería el punto de caída.

NOTA: Te recomendamos siempre realizar cálculos previos o simulaciones antes de desarrollar la misión, para poder así incrementar las posibilidades de éxito de la misión y/o evitar la pérdida de tu CaTSat.

Para simular las trayectorias de los globos estratosféricos y sus cargas útiles te recomendamos utilizar:

_Predic Habhub_

En esta página podrás jugar con los datos que alimentan la aplicación y poder así simular lo que sucedería con tu experimento si lo fuera realizado en la fecha actual y con una ventana de tiempo de hasta 8 días en el futuro:

[http://predict.habhub.org/](http://predict.habhub.org/)

_Weather Uwyo_

Otra página con la que podrás predecir el vuelo de la misión hasta 8 días antes del lanzamiento solo es necesario:

[**http://weather.uwyo.edu/polar/balloon_traj.html**](http://weather.uwyo.edu/polar/balloon_traj.html)

_Simulación del llenado del globo_

Para lograr que la misión concluya de una manera adecuada es importante que el globo sea llenado con cierta cantidad de helio, con esto se lograra la velocidad adecuada de subida (5 m/s) y la altura necesaria (22 Km).

[http://habhub.org/calc/](http://habhub.org/calc/)

![habitat burst calculator.png](export/assets/habitat_burst_calculator.png)

Solo deberás llenar los espacios con los datos de tu misión y tendrás los valores de la cantidad de helio con la que debes llenar el globo y la altura a la que tronara el globo.

9.2.- Preparación

Antes de realizar el lanzamiento recuerda hacer una revisión del correcto funcionamiento de todos los sistemas:

*   Sensores funcionando
*   Batería cargada al 80%
*   Comunicación con la estación terrena
*   Globo
*   Paracaídas
*   Helio
*   Automóvil para recuperación del satélite

Durante el lanzamiento el globo no debe tocar el suelo para disminuir la probabilidad que de este pinchado.

9.3.- Lanzamiento

El globo que utilizaremos para elevar la misión CatSat1 tiene la especificación de estar diseñado para cargas utiles de 350g, utilizaremos este globo a pesar de ser para un peso menor que el de nuestro dispositivo (500gr) ya que inyectado 1.5 metros cubicos de Helio, se garantiza que el momento en el que revienta, es a una altura de 22,000 metros aproximadamente.

PRECAUCIÓN: Recuerda que el gas helio es más ligero que el aire, el globo puede escapar de tu manos fácilmente, ten mucho cuidado al sujetarlo.

Te recomendamos comenzar a grabar desde este momento para que cuentes con una memoria completa del lanzamiento de tu misión.

9.4.- Rastreo

Es de vital importancia tener un rastreo del CaTSat para su posterior recuperación, en Electronic Cats hemos desarrollado un pequeño software de ejemplo que te servirá para realizar un sencillo tracking durante las pruebas.

**TrackingCat Ejemplo**

Hemos diseñado un ejemplo de programa para el rastreo del CatSat durante la misión, está basado en nodejs, puede correr sobre cualquier sistema operativo y solo es necesario tener un navegador web con internet para que funcione correctamente

Puedes descargar el ejemplo desde el repositorio en github

[https://github.com/ElectronicsCats/TrackingCatSatI](https://github.com/ElectronicsCats/TrackingCatSatI)

Basado en nodejs hemos incluido varios ejemplos que desglosan su funcionamiento para que sea más fácil de comprender, si quieres ir directo a la acción solo deberás cambiar la variable el puerto serial correspondiente que debería ser algo así dependiendo tu sistema operativo:

Para MacOS:

var port = new serialport(&#039;/dev/cu.usbserialxxx&#039;, {

Para Windows OS:

var port = new serialport(&#039;COM20&#039;, {

9.5.- Recuperación

Las consideraciones que debes tomar al momento de la recuperación son:

*   Localización aproximada del satélite, basado en el tracking
*   Automóvil para llegar al lugar del choque
*   Si el satélite ha caído en propiedad privada por favor solicita permiso para acceder.
*   Etiqueta el satélite con tus datos por si alguna persona llega a encontrar el dispositivo, pueda contactarte y devolverlo.

**10.- ¿CÓMO FONDEAR TU MISIÓN?**

Uno de los problemas que nos solemos enfrentar son las ganas de querer comenzar algo con la única limitante de no contar con los suficientes recursos para llevarlo a cabo.

Actualmente existen diferentes opciones que nos pueden ser de mucha ayuda, una de ellas el crowdfunding; plataformas que permiten que los desarrolladores soliciten apoyo económico a usuarios finales, brindándoles una exposición técnica y comercial del prototipo a generar, con el fin de convencer a estos usuarios de que su proyecto es factible y se puede llevar a cabo, por un lado el desarrollador obtiene como beneficio, (además del apoyo económico en caso de que se cumpla el objetivo económico establecido por el en la plataforma que haya elegido), una retroalimentación de los usuarios finales quienes pueden comentar acerca del proyecto y por último una valoración del interés real de los usuarios por adquirir dicho prototipo.

Por otra parte los usuarios obtendrán como beneficio, “premios” que el desarrollador define previamente en la plataforma y que pueden varias dependiendo de la cantidad con la que se apoye, siendo estos souvenirs de marca hasta prototipos beta o finales del producto.

Algunas plataformas son:

*   Kickstarter
*   Fondeadora

Otra manera de poder costear tu misión es a través de diversos apoyos que ofrecen instituciones dedicadas a fomentar la cultura basada en ciencia, tecnología e investigación.

**11.- PREGUNTAS Y RESPUESTAS FRECUENTES**

_¿Debo solicitar un permiso para lanzar un CatSat1?_

Hasta el momento de escribir este manual no existe algo oficial en México, lo que te recomendamos es hablar a la torre de control de tu aeropuerto más cercano y avisar proporcionando la fecha, hora y ubicación del lanzamiento para que ellos puedan avisar a los pilotos.

_¿Electronic Cats realiza talleres sobre CanSats?_

Electronic Cats no realiza talleres, pero los amigos de The Inventor’s House si, puedes ponerte en contacto con ellos al correo contacto[at]theinventorhouse[dot]org

_¿Puedo crear mi propio módulo de carga para el CatSat?_

Claro que sí, recuerda que el CaTSat es hardware libre, nos encantaría ver los módulos que hayas creado de detección de Gas, Monóxido de Carbono o partículas en el aire, envíalo a nuestras redes sociales, tal vez podamos ayudar en algo si tienes problemas.

_¿A que se refieren con Hardware Libre u Open Source?_

Todos los esquemáticos están libres para su estudio, investigación y modificación siéntete libre de mejorar nuestro diseño,

_¿Puedo hacer mi propio CatSat?_

Si, con los conocimientos necesarios podrás realizar, nos encantaría ver tu versión de CaTSat enviar fotos por favor.

_¿Mi satélite orbita?_

No, los pico-satelites o CanSat no salen de la atmósfera

_Si soy un gato ¿puedo manejarlo?_

Si, si has logrado pasar inadvertido para lo humanos y pudiste comprar unos de los kits lo mereces, por favor enviar fotos del vuelo.

**12.- BIBLIOGRAFÍAS**

**[1] Agencia Espacial** AEM &amp; UNAM/RUE. (2013). Ingeniería de sistemas espaciales aplicado a una misión CANSAT. Septiembre 7 ,2016, de AEM Sitio web: [http://rue.unam.mx/Eventos/Realizados/CANSAT_II/Manual_Cansat_RUE_AEM.pdf](http://rue.unam.mx/Eventos/Realizados/CANSAT_II/Manual_Cansat_RUE_AEM.pdf)

**[2] Arduino.cc.** (2016). Arduino Pro Mini. Septiembre 7, 2016, de Arduino.cc Sitio web:[https://www.arduino.cc/en/Main/ArduinoBoardProMini](https://www.arduino.cc/en/Main/ArduinoBoardProMini)

**[3] Sparkfun.** (2016). Arduino Pro Mini (DEV-11114). Septiembre 7, 2016, de Sparkfun Sitio web:[https://github.com/ElectronicsCats/CatSat/blob/master/PDF&#039;s/1-%20Datasheet%20ProMini8MHzv1.pdf](https://github.com/ElectronicsCats/CatSat/blob/master/PDF%27s/1-%20Datasheet%20ProMini8MHzv1.pdf)

**[4] Sparkfun.** (2016). Arduino-Pro-Mini. Septiembre 7, 2016, de Sparkfun Sitio web:[https://github.com/ElectronicsCats/CatSat/blob/master/PDF&#039;s/2-%20Datasheet%20%20Arduino-Pro-Mini-v14.pdf](https://github.com/ElectronicsCats/CatSat/blob/master/PDF%27s/2-%20Datasheet%20%20Arduino-Pro-Mini-v14.pdf)

**[5] Aosong Electronics Co.,Ltd.** (2016). Digital-output relative humidity &amp; temperature sensor/module DHT22\. Septiembre 7 ,2016, de Aosong Electronics Co.,Ltd Sitio web:[https://github.com/ElectronicsCats/CatSat/blob/master/PDF&#039;s/3-%20Datasheet%20%20DHT22.pdf](https://github.com/ElectronicsCats/CatSat/blob/master/PDF%27s/3-%20Datasheet%20%20DHT22.pdf)

**[6] InvenSense.** (2016). MPU-6000 and MPU-6050\. Septiembre 7 ,2016,, de InvenSense Sitio web:[https://github.com/ElectronicsCats/CatSat/blob/master/PDF&#039;s/4-%20Datasheet%20%20GY-87.pdf](https://github.com/ElectronicsCats/CatSat/blob/master/PDF%27s/4-%20Datasheet%20%20GY-87.pdf)

**[7] Honeywell.** (2016). Axis Digital Compass IC HMC5883L. Septiembre 7 ,2016, de Honeywell Sitio web:[https://github.com/ElectronicsCats/CatSat/blob/master/PDF&#039;s/5-%20Datasheet%20%20GY-87%20HMC5883L.pdf](https://github.com/ElectronicsCats/CatSat/blob/master/PDF%27s/5-%20Datasheet%20%20GY-87%20HMC5883L.pdf)

**[8]** **Bosch.** (2016). BMP180 Digital pressure sensor. Septiembre 7 ,2016, de Bosh Sitio web:[https://github.com/ElectronicsCats/CatSat/blob/master/PDF&#039;s/6-%20Datasheet%20%20GY-87%20BMP180.pdf](https://github.com/ElectronicsCats/CatSat/blob/master/PDF%27s/6-%20Datasheet%20%20GY-87%20BMP180.pdf)

**[9] Wikipedia.** (2016). Sistema global de navegación por satélite. Septiembre 7 ,2016, de Wikipedia Sitio web:[https://es.wikipedia.org/wiki/Sistema_global_de_navegaci%C3%B3n_por_sat%C3%A9lite](https://es.wikipedia.org/wiki/Sistema_global_de_navegaci%C3%B3n_por_sat%C3%A9lite)

**[10] Gps Information.** (2016). NMEA data. Septiembre 7 ,2016, de Gps Information Sitio web:[http://www.gpsinformation.org/dale/nmea.htm](http://www.gpsinformation.org/dale/nmea.htm)

**[11] Quectel.** (2016). Compact GPS Module Integrated with Patch Antenna . Septiembre 7 ,2016, de Quectel Sitio web:[https://github.com/ElectronicsCats/CatSat/blob/master/PDF&#039;s/7-%20Datasheet%20%20GPS%20L80%20Quectel_L80_GPS_Specification_V1.2.pdf](https://github.com/ElectronicsCats/CatSat/blob/master/PDF%27s/7-%20Datasheet%20%20GPS%20L80%20Quectel_L80_GPS_Specification_V1.2.pdf)

**[12] Quectel.** (2016). GPS L80\. Septiembre 7 ,2016, de Quectel Sitio web: [https://github.com/ElectronicsCats/CatSat/blob/master/PDF&#039;s/12-%20RFM95.pdf](https://github.com/ElectronicsCats/CatSat/blob/master/PDF%27s/12-%20RFM95.pdf)

**[13]** **HOPERF.** (2016). RFM95/96/97/98(W) - Low Power Long Range Transceiver Module V1.0\. Septiembre 7 ,2016, de HOPERF Sitio web:[https://github.com/ElectronicsCats/CatSat/blob/master/PDF&#039;s/8-%20Datasheet%20Lora%20RFM95_96_97_98W.pdf](https://github.com/ElectronicsCats/CatSat/blob/master/PDF%27s/8-%20Datasheet%20Lora%20RFM95_96_97_98W.pdf)

**[14]** **Taoglas antenna solutions.** (2016). Especificaciones TI.09.A.01111\. Septiembre 7 ,2016, de Taoglas antenna solutions Sitio web:[https://github.com/ElectronicsCats/CatSat/blob/master/PDF&#039;s/9-%20Datasheet%20%20Antena%20Dipolo%20TI.09.0111%20915MHz%200dBi%20%20090409-19100.pdf](https://github.com/ElectronicsCats/CatSat/blob/master/PDF%27s/9-%20Datasheet%20%20Antena%20Dipolo%20TI.09.0111%20915MHz%200dBi%20%20090409-19100.pdf)

**[15] NanJing Top Power ASIC Corp.** (2016). 1A Standalone Linear Li-lon Battery Charger with Thermal . Septiembre 7 ,2016, de NanJing Top Power ASIC Corp. Sitio web:[https://github.com/ElectronicsCats/CatSat/blob/master/PDF&#039;s/10-%20Datasheet%20Cargador%20bateria%20Lipo.pdf](https://github.com/ElectronicsCats/CatSat/blob/master/PDF%27s/10-%20Datasheet%20Cargador%20bateria%20Lipo.pdf)

**[16] WiseUpShop.** (2016). T187 Operating Instruction. Septiembre 7 ,2016, de WiseUpShop Sitio web:[https://github.com/ElectronicsCats/CatSat/blob/master/PDF&#039;s/T187%20Spy%20Camera%20Button%20User%20Manual%20.pdf](https://github.com/ElectronicsCats/CatSat/blob/master/PDF%27s/T187%20Spy%20Camera%20Button%20User%20Manual%20.pdf)

**[17] Digi International.** (2016). Digi International A09-Y8NF. Septiembre 7 ,2016, de Mouser Electronics Sitio web:[http://www.mouser.mx/ProductDetail/Digi-International/A09-Y8NF/?qs=zorda86t5M%252b5i%2fVV%252b1pNAg%3d%3d](http://www.mouser.mx/ProductDetail/Digi-International/A09-Y8NF/?qs=zorda86t5M%252b5i%2fVV%252b1pNAg%3d%3d)

**[18] Texas Instruments.** (2016). LM2596 SIMPLE SWITCHER® Power Converter 150-kHz 3-A Step-Down Voltage Regulator. Septiembre 7 ,2016, de Texas Instruments Sitio web:[https://github.com/ElectronicsCats/CatSat/blob/master/PDF&#039;s/11-%20Mo%CC%81dulo%20Convertidor%20DC-DC%20Buck%20%20LM2596.pdf](https://github.com/ElectronicsCats/CatSat/blob/master/PDF%27s/11-%20Mo%CC%81dulo%20Convertidor%20DC-DC%20Buck%20%20LM2596.pdf)

**[19] Dave Akerman.** (2016). Satelites. Septiembre 7 ,2016, de Dave Akerman Sitio web: [http://www.daveakerman.com/?p=1732](http://www.daveakerman.com/?p=1732)