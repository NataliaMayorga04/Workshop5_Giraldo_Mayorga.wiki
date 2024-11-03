## Activity Diagram

El flujo de funcionamiento del sistema comienza con el Arduino UNO (naranja oscuro), que está conectado a un sensor de temperatura LM35. Este sensor detecta la temperatura ambiental y produce una señal analógica, luego convierte esta señal analógica en un valor digital utilizando su convertidor analógico a digital (ADC). Posteriormente, el Arduino UNO envía estos datos al ESP32 (naranja medio) utilizando comunicación I2C. En esta configuración, el Arduino actúa como un dispositivo periférico que captura la información de temperatura y la transmite al ESP32, que cumple la función de controlador principal en el sistema. 

El ESP32 recibe los datos de temperatura enviados por el Arduino y los guarda para análisis. Paralelamente, el ESP32 establece una conexión Wi-Fi, que es esencial para la transmisión de datos a la plataforma ThingSpeak (naranja claro) en la nube. Una vez que el ESP32 tiene los datos de temperatura, procede a verificar si la temperatura registrada es igual o mayor a 30°C. Si la temperatura es menor a 30°C, el sistema interpreta que las condiciones son normales, establece el estado de alerta como “Normal” y se prepara para enviar estos datos a ThingSpeak. En cambio, si la temperatura es igual o mayor a 30°C, el sistema lo considera una situación de alerta y responde activando un LED para indicar visualmente que la temperatura ha superado el umbral seguro. Además, el ESP32 ajusta el estado de alerta a “Alto” y también envía esta información a ThingSpeak.

Por último,  el ESP32, utilizando su conexión a Internet, transmite los datos de temperatura junto con el estado de alerta (ya sea "Normal" o "Alto"). ThingSpeak recibe esta información y la muestra en un tablero de monitoreo en tiempo real, permitiendo a los usuarios supervisar el estado de la temperatura desde cualquier dispositivo con acceso a Internet. Este proceso de monitoreo y transmisión de datos se repite cada segundo, asegurando que el sistema mantenga un flujo constante de información sobre el estado de la temperatura. 



![image](https://github.com/user-attachments/assets/7a1a1ebe-04f8-45cb-aa21-53c9e94b9c4d)
