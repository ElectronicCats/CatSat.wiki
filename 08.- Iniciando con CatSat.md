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
