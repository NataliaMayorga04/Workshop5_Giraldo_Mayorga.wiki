Los códigos del ESP32 y el ARDUINO UNO se compilaron desde el Arduino IDE 2.3.3

# ESP32
El ESP32 fue el encargado de mandar la información de la temperatura por medio de WiFi a Thinckercad. Es importante recalcar que para que el ESP32 fuera detectado en el computador se tuvo que hacer la instalación del driver CP2102 para Windows, de allí en administrador de dispositivos se agregaba la carpeta que se descargaba y de allí ya se podía elegir el puerto desde el Arduino IDE, en nuestro caso el puerto COM3 fue el asignado para la entrada del ESP32. De igual forma dentro del ARDUINO IDE se tuvo que hacer la instalación de la librería de ThingSpeak por MathWorks.

En primer lugar se incluyen las librerías que se necesitan para el código.

#include <Wire.h>
#include <WiFi.h>
#include "ThingSpeak.h"

Se define que en el ESP32 el pin 15 es el encargado del LED, en el ssid se pone el nombre de la red WiFi a la que se va a conectar el dispositivo, en passwrod la respectiva contraseña, en cuanto al myChannelNumber es aquel que sale en ThingSpeak como Channel ID y el myWriteAPIKey también se encuentra en ThingSpeak en la sección de API Keys.

const int LEDPin = 15;
const char* ssid = "Nombre de la red";
const char* password = "Contraseña";
unsigned long myChannelNumber = 2724542;
const char* myWriteAPIKey = "I5VATHUNYST5K0O0";

A continuación se crea el objeto WiFiClient llamado client para poder manejar las conexiones necesarias en ThingSpeak, en la función de setup() se configura el pin del LED como salida y comienza la comunicación serial. Después se inicializa el I2C como master y permitir la comunicación con slaves como el ARDUINO UNO por medio de I2C. Luego se inicia la conexión WiFi con el ssid y la contraseña. En el while se espera hasta que el ESP32 se conecte a la red WiFi, imprimiendo el estado de la conexión en el Monitor Serial, cuando la conexión e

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

  ThingSpeak.begin(client); // Initialize ThingSpeak
}

2. ARDUINO UNO