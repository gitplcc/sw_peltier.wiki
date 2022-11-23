# Cámara termostática

## Módulo de control

## Pantalla táctil
* [2.8" TFT 240xRGBx320 (14P)](https://es.aliexpress.com/item/4000210180957.html?gatewayAdapt=glo2esp&spm=a2g0o.productlist.0.0.3fde5c767GLh0O&algo_pvid=808a381d-f54c-41a1-a38d-9a9940994011&aem_p4p_detail=202109261114373045022969785220013770958&algo_exp_id=808a381d-f54c-41a1-a38d-9a9940994011-1&pdp_ext_f=%7B%22sku_id%22%3A%2212000025265833429%22%7D)
* [ILI9341](https://cdn-shop.adafruit.com/datasheets/ILI9341.pdf)
* [ST7789V](https://newhavendisplay.com/content/datasheets/ST7789V.pdf)

<img src="https://ae01.alicdn.com/kf/S808ab43508bd4a3db1bb34fb151e1e74N.jpg" alt="Pinout1" height="1569px" width="800px"/>
<img src="https://ae01.alicdn.com/kf/S8cbcba0af92943c9b9bd15ef53112865e.jpg" alt="Pinout2" height="1569px" width="800px"/>
<img src="https://ae01.alicdn.com/kf/S52f120238cef41d7844f65b30894f3ec2.jpg" alt="Pinout3" height="1569px" width="800px"/>
<img src="https://ae01.alicdn.com/kf/S8a58e3a148d546c9903749eae4a0a6c4W.jpg" alt="Pinout4" height="1569px" width="800px"/>

## Módulo puente H
* [Controlador 2 Motores con L298 - 2,0 A](https://www.electronicaembajadores.com/es/Productos/Detalle/LCMM037/modulos-electronicos/modulos-driver-controladores-de-motores/controlador-2-motores-paso-a-paso-con-l298-2-0-a)

### Especificación

[Hoja de características](https://www.electronicaembajadores.com/Datos/pdf1/sm/smci/l298.pdf)

## Sensor de corriente módulo Peltier

Basado en el circuito integrado [ACS712ELC-20A](https://www.farnell.com/datasheets/2353988.pdf). Respuesta típica:

$$V_{out} = 0,5 \text{V} + 0,185 \frac{\text{V}}{\text{A}} \times I_{in}$$

Para $I_{in} \in [0, 3] \text{A}$, $V_{out} \in [0,5, 1,055] \text{V}$. Dentro del rango del ADC del ESP32.

<img src="https://m.media-amazon.com/images/I/61ToLpCjKEL._SL1500_.jpg" alt="Current sensor" height="400px" width="400px"/>

## Sensor de temperatura

Basado en el circuito integrado [LM335Z](https://www.electronicaembajadores.com/datos/pdf1/ss/sste/lm335.pdf). Respuesta típica:

$$V_{out} = 2,98 \text{V} + 0,01 \frac{\text{V}}{\text{ºC}} \times T$$

Para $T \in [-40, 70] \text{ºC}$, $V_{out} \in [2,58, 3,68] \text{V}$. ***Fuera del rango*** del ADC del ESP32.

## Enlaces de interés

### APIs
* [Arduino-ESP32 Online Documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/)
* [ESP32 Arduino core GitHub project](https://github.com/espressif/arduino-esp32)

### Conversión analógico-digital

* [API Arduino ADC](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/adc.html)
* [API ESP-IDF ADC](https://docs.espressif.com/projects/esp-idf/en/release-v4.3/esp32/api-reference/peripherals/adc.html#analog-to-digital-converter)
* [API ESP-IDF Conversión ADC continua](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/adc_continuous.html)
* [ESP32 ADC – Read Analog Values with Arduino IDE](https://randomnerdtutorials.com/esp32-adc-analog-read-arduino-ide)
* [Working with ESP32 Audio Sampling](https://www.toptal.com/embedded/esp32-audio-sampling)
* [ESP32 ADC DMA scanning through I2S](https://github.com/espressif/arduino-esp32/blob/master/libraries/ESP32/examples/I2S/HiFreq_ADC/HiFreq_ADC.ino)
* [ESP32 Inter-IC Sound (I2S)](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/i2s.html)

### Interfaz gráfica

* [LVGL-Arduino](https://docs.lvgl.io/master/get-started/platforms/arduino.html)
* [Using TFT_eSPI library on esp32](https://iotips.tech/using-tft_espi-library-on-esp32/)
* Portabilidad LVGL:
    * [Display](https://docs.lvgl.io/master/porting/display.html#display-interface)
    * [Dispositivo de entrada](https://docs.lvgl.io/master/porting/indev.html#input-device-interface)
* Programa de ejemplo [inicialización](https://github.com/lvgl/lvgl/blob/master/examples/arduino/LVGL_Arduino/LVGL_Arduino.ino) LVGL en Arduino.
* Programa de ejemplo [calibración](https://github.com/Bodmer/TFT_eSPI/blob/master/examples/Generic/Touch_calibrate/Touch_calibrate.ino) de la pantalla táctil.
### Gestión de la memoria

* [ESP32 Memory Types](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-guides/memory-types.html)
* [ESP32 Heap Memory Allocation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/system/mem_alloc.html)

### Multitarea

* [Multitasking con FreeRTOS, ESP32 y Arduino](https://savjee.be/blog/multitasking-esp32-arduino-freertos)
* [TaskScheduler](https://github.com/arkhipenko/TaskScheduler)
* [Ejemplo FreeRTOS ESP32](https://github.com/espressif/arduino-esp32/blob/master/libraries/ESP32/examples/FreeRTOS/FreeRTOS.ino)

### Test y logging

* [ArduinoLog](https://github.com/thijse/Arduino-Log)
* [ArduinoUnit](https://github.com/mmurdoch/arduinounit)

### Documentación

* [Documenting Code](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s2/contribute/documenting-code.html)
