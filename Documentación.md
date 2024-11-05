Los códigos del ESP32 y el ARDUINO UNO se compilaron desde el Arduino IDE 2.3.3

# ESP32
El ESP32 fue el encargado de mandar la información de la temperatura por medio de WiFi a Thinckercad. Es importante recalcar que para que el ESP32 fuera detectado en el computador se tuvo que hacer la instalación del driver CP2102 para Windows, de allí en administrador de dispositivos se agregaba la carpeta que se descargaba y de allí ya se podía elegir el puerto desde el Arduino IDE, en nuestro caso el puerto COM3 fue el asignado para la entrada del ESP32. De igual forma dentro del ARDUINO IDE se tuvo que hacer la instalación de la librería de ThingSpeak por MathWorks.

En primer lugar se incluyen las librerías que se necesitan para el código.

#include <Wire.h>
#include <WiFi.h>
#include "ThingSpeak.h"

Se define que en el ESP32 el pin 15 es el encargado del LED, en el ssid se pone el nombre de la red WiFi a la que se va a conectar el dispositivo, en password la respectiva contraseña, en cuanto al myChannelNumber es aquel que sale en ThingSpeak como Channel ID y el myWriteAPIKey también se encuentra en ThingSpeak en la sección de API Keys.

const int LEDPin = 15;
const char* ssid = "Nombre de la red";
const char* password = "Contraseña";
unsigned long myChannelNumber = 2724542;
const char* myWriteAPIKey = "I5VATHUNYST5K0O0";

A continuación se crea el objeto WiFiClient llamado client para poder manejar las conexiones necesarias en ThingSpeak, en la función de setup() se configura el pin del LED como salida y comienza la comunicación serial. Después se inicializa el I2C como master y permitir la comunicación con slaves como el ARDUINO UNO por medio de I2C. Luego se inicia la conexión WiFi con el ssid y la contraseña. En el while se espera hasta que el ESP32 se conecte a la red WiFi, imprimiendo el estado de la conexión en el Monitor Serial, cuando se establece la conexión se imprime "connected". Por último, se inicializa la comunicación con ThingSpeak y se prepara el ESP32 para enviar datos a ThingSpeak.

WiFiClient client;

void setup() {
  pinMode(LEDPin, OUTPUT);
  Serial.begin(115200);
  Wire.begin(); 

  WiFi.begin(ssid, password);
  Serial.print("Connecting to WiFi...");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(WiFi.status());
  }
  Serial.println(" connected");

  ThingSpeak.begin(client); 
}

La función loop() se encarga de leer y procesar los datos de temperatura, primero pide un byte de datos al slave con la dirección I2C número 8, el ARDUINO UNO. Si hay datos, lee el byte recibido y lo convierte en float para poder representar la temperatura en grados Celsius, después imprime esa temperatura en el Monitor Serial. Luego, verifica sí la temperatura es mayor o igual a 25 grados Celsius, en caso de que si, enciende el LED para indicar que se ha excedido la temperatura, de lo contrario el LED no se prende. Sigue con la preparación del valor de la temperatura para enviarlo a ThingSpeak, manda los datos a la plataforma IoT a través del número de canal y la API key, en el Monitor Serial se imprime un mensaje confirmando si el envio fue exitoso o no. Por último, espera un segundo antes de repetir todo el proceso. Cabe resaltar que hasta que el dato no cambie no va a aparecer que fue enviado con éxito, en el momento que se detecta una variación en la temperatura aparece el mensaje de enviado con éxito.

void loop() {
  Wire.requestFrom(8, 1); 

  if (Wire.available()) {
    byte tempByte = Wire.read();
    float temperatureC = (float)tempByte; 

    Serial.print("Temperature: ");
    Serial.print(temperatureC);
    Serial.println(" C");

    if (temperatureC >= 25.0) {
      digitalWrite(LEDPin, HIGH);
    } else {
      digitalWrite(LEDPin, LOW);
    }

    ThingSpeak.setField(1, temperatureC);

    int x = ThingSpeak.writeFields(myChannelNumber, myWriteAPIKey);
    if (x == 200) {
      Serial.println("Data sent to ThingSpeak.");
    } else {
      Serial.println("Failed to send data to ThingSpeak.");
    }
  }

  delay(1000); 
}

2. ARDUINO UNO