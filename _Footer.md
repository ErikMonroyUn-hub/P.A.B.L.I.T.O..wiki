## Explicación por bloques del firmware (ESP32 + BLE)

Este firmware en C++ (Arduino/ESP32) corresponde a la prueba de avance del monitor de suelo **P.A.B.L.I.T.O.** Su función es leer variables físicas del suelo, procesarlas/calibrarlas y transmitirlas por **Bluetooth Low Energy (BLE)** hacia una interfaz web o cliente compatible cada segundo.

### Resumen general de operación
* **Qué monitorea:** Humedad del suelo (sensor capacitivo), conductividad eléctrica estimada (sensor resistivo), temperatura del suelo (`DS18B20`) y pH (`PH-4502C`, con opción de simulación para demostración).
* **Cómo lo hace:** Promedia lecturas analógicas (`analogRead` / `analogReadMilliVolts`) para reducir ruido, consulta el sensor digital `DS18B20` de forma no bloqueante y aplica ecuaciones de calibración/compensación (aire/agua, divisor resistivo, soluciones buffer y corrección térmica).
* **A dónde envía los datos:** Imprime la trama en formato JSON por el puerto **Serial** (`115200 baudios`) para depuración y envía notificaciones BLE (`NOTIFY`) en JSON a través de la característica GATT configurada hacia el **cliente BLE conectado** (como la página web con Web Bluetooth).

---

### Recorrido línea por línea (por bloques)

* **Líneas 1–13 (Encabezados y UUIDs):** Carga las librerías de BLE (`BLEDevice`, `BLEServer`, `BLEUtils`, `BLE2902`), `OneWire` y `DallasTemperature`, y define los identificadores únicos (`SERVICE_UUID` y `CHAR_UUID`) del servicio y la característica BLE.
* **Líneas 15–43 (Pines y parámetros de calibración):** Asigna los pines del ESP32 (`34` para humedad, `35` para conductividad/EC, `18` para temperatura y `32` para pH) y concentra los parámetros de calibración: bandera `SIMULAR_PH`, valores del divisor resistivo de pH, voltajes de buffer `pH 7.00` y `pH 4.01`, puntos de humedad en seco/húmedo (`2822` y `1198`) y constantes para estimar conductividad.
* **Líneas 45–71 (Objetos y configuración BLE):** Instancia `OneWire`, `DallasTemperature` y la característica BLE; define los callbacks de conexión/desconexión (reiniciando el *advertising* al desconectarse) e implementa `iniciarBLE()` para crear el servidor GATT, habilitar notificaciones y anunciar el dispositivo `"ESP32-Sensores"`.
* **Líneas 73–93 (Formato y envío de datos):** `formatear()` convierte números flotantes a texto o `"null"` si son `NaN`; `enviarDatos()` arma el JSON `{"ph":...,"hum":...,"temp":...,"ec":...}`, lo muestra por `Serial` y lo notifica por BLE si hay un cliente conectado.
* **Líneas 95–116 (Promedio ADC, humedad y temperatura):** `leerPromedio()` toma 20 muestras espaciadas `2 ms` para filtrar ruido; `leerHumedad()` mapea y limita el porcentaje de `0` a `100`; `leerTemperatura()` lee la conversión previa del `DS18B20` y dispara la siguiente sin bloquear el ciclo.
* **Líneas 118–149 (Estimación de conductividad eléctrica - EC):** `estimarEC()` lee el canal resistivo, descarta lecturas extremas (`<= 10` o `>= 4085`), calcula la resistencia de la sonda y la conductividad aparente, compensa por temperatura (`25 °C`), aplica corrección por humedad si supera `HUM_MIN` y multiplica por `K_CELDA`.
* **Líneas 151–183 (Lectura real y simulación de pH):** `leerPH()` promedia 40 lecturas en milivoltios, reconstruye el voltaje en `Po` usando `DIVISOR_PH`, verifica rangos válidos y calcula el pH mediante interpolación entre `pH 7` y `pH 4` con compensación por temperatura; `simularPH()` genera un valor de prueba suave entre `PH_SIM_MIN` y `PH_SIM_MAX` cuando `SIMULAR_PH` está activo.
* **Líneas 185–210 (`setup()` y `loop()`):** `setup()` inicia el puerto serial, la semilla aleatoria, la conversión no bloqueante del `DS18B20` y el servidor BLE; `loop()` ejecuta cada `1000 ms` (`millis()`) la lectura de humedad, temperatura, EC y pH (real o simulado) y llama a `enviarDatos()`.