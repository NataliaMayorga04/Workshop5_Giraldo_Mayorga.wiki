## Diseño en Tinkercad

Para el diseño de este sistema se utilizaron dos arduinos UNO debido a que en la aplicación de Tinkercad no está disponible el microcontrolador ESP32, el cual se utilizó para la implementación final del sistema. El arduino que actúa como periférico (arduino inferior) se conecta a tierra (cable amarillo), y se conecta al sensor de temperatura LM35 con los pines de 5V (cable azul), tierra (cable morado) y A0 (cable naranja) a los pines de potencia, tierra y Vout del sensor, respectivamente. Por otro lado, el arduino que actúa como controlador (arduino superior), de la misma manera que el arduino periférico, se conecta a tierra (cable verde). Este arduino controlador a la vez se conecta al ánodo del led mediante el pin de salida digital 7 (cable naranja), y el cátodo del led se conecta directamente a tierra (cable rosa). Por último, ambos arduinos se conectan mediante el protocolo de comunicación I2C, a través de los pines A4 (Serial Data Line) y A5 (Serial Clock Line) (cables gris y café respectivamente).





![image](https://github.com/user-attachments/assets/22af6261-fd38-4c6e-a9f8-f2dabd11f755)
