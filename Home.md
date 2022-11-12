# Cámara termostática

## Módulo de control


## Módulo puente H

[DBH-12V](https://www.amazon.es/Conductor-Controlador-Velocidad-Autom%C3%B3viles-corriente/dp/B07XL418WW)

### Descripción

Esta placa de controlador está especialmente diseñada para motores sin núcleo y funcionará muy bien con motores sin núcleo. Admite control de motor hacia adelante y hacia atrás y control de velocidad PWM. Esta placa utiliza MOSFET con una resistencia interna extremadamente baja, con control de banda muerta que minimiza las pérdidas del interruptor MOSFET y mejora la tasa de utilización de la fuente de alimentación. El chip controlador MOSFET tiene una función de freno de hardware incorporada y una función de retroalimentación de energía. Es una buena opción para motores CC ordinarios y motores sin núcleo, etc.

### Especificación

* Modelo: DBH-1A
* Voltaje nominal: 5-12 V / DC (14.6 V máx.)
* Corriente de reposo: <30mA ± 5mA
* Corriente de operación: 0A-30A por canal Máx.
* Resistencia interna (por canal): 12mΩ
* Carga de impedancia: 200 kHz
* Ciclo de trabajo de control PWM: 0% ~ 98%
* Frecuencias recomendadas:
    - Motor normal: 16 kHz
    - Motor sin núcleo: 80 kHz
    - Refrigeración de semiconductores: 500hz ~ 80kHz
* Nivel de voltaje de entrada:
    - Nivel de voltaje inferior: 0 a 5V
    - Nivel de voltaje más alto: 2.5-13 V (la placa es compatible con los típicos 3.3 V, 5 V, 12 V)
* Corriente de salida muestreada:
    - Corriente de potencia de salida muestreada para muestreo de microcontroladores de un solo chip
      para hacer un procesamiento de limitación de corriente.

* Voltaje de salida CT (V) = Corriente (A) x 0.155

* Tamaño: 7.2 x 5.7 x 2cm / 2.83 x 2.24 x 0.78 "


## Sensor de corriente módulo Peltier

Basado en el circuito integrado [ACS712ELC-20A](https://www.farnell.com/datasheets/2353988.pdf)

## Sensor de temperatura

[LM335Z](https://www.electronicaembajadores.com/datos/pdf1/ss/sste/lm335.pdf)

## Enlaces de interés

* [ESP32 Arduino core GitHub project](https://github.com/espressif/arduino-esp32).
* [ESP32 ADC – Read Analog Values with Arduino IDE](https://randomnerdtutorials.com/esp32-adc-analog-read-arduino-ide)
* [Working with ESP32 Audio Sampling](https://www.toptal.com/embedded/esp32-audio-sampling)
* [HiFreq_ADC.ino](https://github.com/espressif/arduino-esp32/blob/master/libraries/ESP32/examples/I2S/HiFreq_ADC/HiFreq_ADC.ino)
* [LVGL-Arduino](https://docs.lvgl.io/master/get-started/platforms/arduino.html)