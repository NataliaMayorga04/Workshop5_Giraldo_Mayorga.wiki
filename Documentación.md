Los códigos del ESP32 y el ARDUINO UNO se compilaron desde el Arduino IDE 2.3.3

# ESP32
El ESP32 fue el encargado de mandar la información de la temperatura por medio de WiFi a Thinckercad. Es importante recalcar que para que el ESP32 fuera detectado en el computador se tuvo que hacer la instalación del driver CP2102 para Windows, de allí en administrador de dispositivos se agregaba la carpeta que se descargaba y de allí ya se podía elegir el puerto desde el Arduino IDE, en nuestro caso el puerto COM3 fue el asignado para la entrada del ESP32. De igual forma dentro del ARDUINO IDE se tuvo que hacer la instalación de la librería de ThingSpeak por MathWorks.

En primer lugar se incluyen las librerías que se necesitan para el código.

![image](https://github.com/user-attachments/assets/9162ab7c-390c-4787-81a3-d5e615bc5bc3)

Se define que en el ESP32 el pin 15 es el encargado del LED, en el ssid se pone el nombre de la red WiFi a la que se va a conectar el dispositivo, en password la respectiva contraseña, en cuanto al myChannelNumber es aquel que sale en ThingSpeak como Channel ID y el myWriteAPIKey también se encuentra en ThingSpeak en la sección de API Keys.

const int LEDPin = 15;
const char* ssid = "Nombre de la red";
const char* password = "Contraseña";
unsigned long myChannelNumber = 2724542;
const char* myWriteAPIKey = "I5VATHUNYST5K0O0";

A continuación se crea el objeto WiFiClient llamado client para poder manejar las conexiones necesarias en ThingSpeak, en la función de setup() se configura el pin del LED como salida y comienza la comunicación serial. Después se inicializa el I2C como master y permitir la comunicación con slaves como el ARDUINO UNO por medio de I2C. Luego se inicia la conexión WiFi con el ssid y la contraseña. En el while se espera hasta que el ESP32 se conecte a la red WiFi, imprimiendo el estado de la conexión en el Monitor Serial, cuando se establece la conexión se imprime "connected". Por último, se inicializa la comunicación con ThingSpeak y se prepara el ESP32 para enviar datos a ThingSpeak.

![image](https://github.com/user-attachments/assets/d059befd-7819-4825-988e-94b9dccff14a)


La función loop() se encarga de leer y procesar los datos de temperatura, primero pide un byte de datos al slave con la dirección I2C número 8, el ARDUINO UNO. Si hay datos, lee el byte recibido y lo convierte en float para poder representar la temperatura en grados Celsius, después imprime esa temperatura en el Monitor Serial. Luego, verifica sí la temperatura es mayor o igual a 25 grados Celsius, en caso de que si, enciende el LED para indicar que se ha excedido la temperatura, de lo contrario el LED no se prende. Sigue con la preparación del valor de la temperatura para enviarlo a ThingSpeak, manda los datos a la plataforma IoT a través del número de canal y la API key, en el Monitor Serial se imprime un mensaje confirmando si el envio fue exitoso o no. Por último, espera un segundo antes de repetir todo el proceso. Cabe resaltar que hasta que el dato no cambie no va a aparecer que fue enviado con éxito, en el momento que se detecta una variación en la temperatura aparece el mensaje de enviado con éxito.

![image](https://github.com/user-attachments/assets/f5546234-1d11-4c41-b3db-9378aae36c62)


# ARDUINO UNO

El ARDUINO UNO se utiliza como slave, es aquel que capta la temperatura de forma analógica. El puerto utilizado para esto fue el COM4.

Para comenzar se incluye la biblioteca Wire.h para así poder habilitar la comunicación I2C hacia otros dispositivos, luego se declara una constante tempSensorPin que asigna el pin analógico A0 al sensor LM35 (sensor de temperatura), también se inicializa una variable float temperatureC en 0, con el fin de que pueda guardar el valor de la temperatura en grados Celsius que se obtendrá del LM35.

![image](https://github.com/user-attachments/assets/6e94b99f-8321-4a63-bf6e-5c7b367854e4)

En la función setup() el ARDUINO inicia la comunicación serial, luego se une al I2C como slave con la dirección 8 usando Wire.begin(8) haciendo la prepación para conectarse con el master(ESP32) y por medio de la función requestEvent cada vez que el master solicite datos vía I2C, la función se ejecuta para enviar la temperatura.

![image](https://github.com/user-attachments/assets/ed723919-603e-400e-b3e7-dad8d66caef4)

En la función loop(), el ARDUINO lee el valor del LM35, primero utiliza analogRead(tempSensorPin) para la lectura analógica y la convierte a voltaje por medio de voltage = sensorValue * (5.0 / 1023.0). Después, calcula la temperatura en grados Celsius, imprime ese valor y espera un segundo antes de repetir el proceso.

![image](https://github.com/user-attachments/assets/86599020-1bcc-4322-92d3-427af6bcc586)

Finalmente, la función requestEvent() se ejecuta cuando el master I2C solicita datos, por lo tanto el ARDUINO convierte la temperatura actual guardada en temperatureC a un byte y la asigna a tempByte. Luego, envía ese byte al master, permitiendo que el master reciba el valor de la temperatura a través de I2C.

![image](https://github.com/user-attachments/assets/bdcc84e5-e26c-47b2-a81c-917d371e9445)

