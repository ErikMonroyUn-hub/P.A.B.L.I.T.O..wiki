# Diseño e implementación de software (Página 6):

Esta sección documenta el software del prototipo **P.A.B.L.I.T.O.** para el monitoreo preliminar de suelos afectados por incendios forestales en Ibagué y el Tolima, organizando el flujo de tareas, las pruebas unitarias, la comunicación con otras interfaces y el ecosistema de herramientas utilizadas.

---

## 1. Diagramas de flujo del proyecto (Nivel de solución)

### 1.1 Flujo general de tareas de la solución P.A.B.L.I.T.O.
Representa la secuencia integral desde la captura de señales en el terreno hasta la visualización e interpretación preliminar en la interfaz web.

```mermaid
flowchart TD
    A([Inicio / Encendido del equipo]) --> B[Inicializar pines de sensores y bus OneWire en ESP32]
    B --> C[Iniciar servidor BLE y anunciar dispositivo]
    C --> D{¿Cliente conectado por BLE?}
    D -- No --> E[Esperar conexión del navegador o cliente]
    E --> D
    D -- Sí --> F[Leer humedad, conductividad, temperatura y pH cada 1 s]
    F --> G[Aplicar calibración, compensaciones y formatear JSON]
    G --> H[Enviar JSON por Serial y notificar característica BLE]
    H --> I[Página web actualiza métricas y asistente según cultivo y región]
    I --> J{¿Continúa la sesión?}
    J -- Sí --> F
    J -- No --> K([Fin de medición / Apagado])
```

### 1.2 Flujo del ciclo periódico en el ESP32
Detalla las tareas que ocurren cada segundo dentro del firmware del microcontrolador.

```mermaid
flowchart TD
    A([¿Han pasado >= 1000 ms desde el último envío?]) -- No --> A
    A -- Sí --> B[Promediar lecturas ADC de humedad y conductividad]
    B --> C[Leer temperatura del DS18B20 y solicitar nueva conversión]
    C --> D[Estimar conductividad eléctrica con correcciones]
    D --> E[Obtener pH: simulado si SIMULAR_PH es true o real calibrado]
    E --> F[Construir trama JSON y transmitir por Serial y BLE]
    F --> A
```

---

## 2. Explicación del código del firmware por bloques (Wiki)

El código proporcionado implementa la prueba de avance en **ESP32 + BLE** para leer variables del suelo, procesarlas y enviarlas periódicamente.

### Resumen operativo: qué monitorea, cómo lo hace y a dónde envía los datos
* **Qué monitorea:** Monitorea la humedad del suelo (sensor capacitivo en pin `34`), la conductividad eléctrica estimada (sensor resistivo en pin `35`), la temperatura (sensor `DS18B20` en pin `18`) y el pH (módulo `PH-4502C` en pin `32`, o un valor simulado entre `5.0` y `7.0` cuando `SIMULAR_PH` está activo).
* **Cómo lo hace:** Promedia múltiples muestras del ADC para reducir el ruido eléctrico, lee el `DS18B20` sin bloquear el ciclo principal (`setWaitForConversion(false)`) y aplica ecuaciones de calibración (límites de humedad en seco/húmedo, divisor de voltaje y puntos de buffer `pH 7.00` / `pH 4.01` con compensación térmica y de humedad).
* **A dónde envía los datos:** Imprime la trama JSON por el puerto **Serial** a `115200` baudios para depuración local y la envía mediante notificaciones **BLE** (`NOTIFY`) a través de la característica GATT hacia el cliente conectado (como una interfaz web con Web Bluetooth).

### Recorrido por rangos de líneas (mínimo 3 renglones por explicación)
* **Líneas 1–13 (Librerías e identificadores BLE):** Incluye las cabeceras de `BLEDevice`, `BLEServer`, `BLEUtils` y `BLE2902` para la comunicación inalámbrica, junto con `OneWire` y `DallasTemperature` para el sensor térmico. Asimismo, define `SERVICE_UUID` y `CHAR_UUID`, que identifican el servicio y la característica GATT usados para transmitir los datos hacia el cliente.
* **Líneas 15–43 (Pines y constantes de calibración):** Asigna los pines físicos del ESP32 para humedad (`34`), conductividad (`35`), temperatura (`18`) y pH (`32`), y agrupa los parámetros de calibración y prueba. Incluye la bandera `SIMULAR_PH`, las resistencias del divisor para pH, los voltajes de referencia en buffer `7.00` y `4.01`, los valores de humedad en seco/húmedo y las constantes para estimar la conductividad eléctrica.
* **Líneas 45–71 (Objetos, callbacks y `iniciarBLE()`):** Instancia los objetos de `OneWire`, `DallasTemperature` y la característica BLE, además de llevar el estado `conectado`. Define los callbacks de conexión y desconexión (reiniciando el anuncio al desconectarse) y configura en `iniciarBLE()` el servidor GATT, el descriptor `BLE2902` para notificaciones y el anuncio del dispositivo `"ESP32-Sensores"`.
* **Líneas 73–93 (Formateo JSON y `enviarDatos()`):** La función `formatear()` convierte valores numéricos a texto con el número de decimales indicado o escribe `"null"` si el dato es `NaN`. Luego, `enviarDatos()` construye el JSON `{"ph":...,"hum":...,"temp":...,"ec":...}`, lo imprime por `Serial` y, si hay un cliente conectado, actualiza y notifica la característica BLE.
* **Líneas 95–116 (`leerPromedio()`, `leerHumedad()` y `leerTemperatura()`):** `leerPromedio()` toma 20 lecturas del pin analógico con pausas de `2 ms` para suavizar el ruido, mientras `leerHumedad()` mapea y acota el porcentaje entre `0` y `100` según `valorSeco` y `valorHumedo`. Por su parte, `leerTemperatura()` obtiene la temperatura de la conversión previa del `DS18B20`, solicita la siguiente sin bloquear y retorna `NAN` si el sensor está desconectado.
* **Líneas 118–149 (`estimarEC()`):** Lee el promedio del canal resistivo y descarta lecturas extremas (`<= 10` o `>= 4085`) que evidencian desconexión, corto o saturación, informando por `Serial`. Calcula la resistencia equivalente de la sonda, obtiene la conductividad aparente, compensa por temperatura (`25 °C`), aplica corrección por humedad si supera `HUM_MIN` y multiplica por `K_CELDA`.
* **Líneas 151–183 (`leerPH()` y `simularPH()`):** `leerPH()` promedia 40 lecturas en milivoltios, multiplica por `DIVISOR_PH` para hallar el voltaje real en `Po`, valida rangos seguros y calcula el pH mediante interpolación entre `pH 7` y `pH 4` ajustada por temperatura. En paralelo, `simularPH()` genera un valor de demostración con pequeñas variaciones por segundo dentro del rango `[PH_SIM_MIN, PH_SIM_MAX]` cuando `SIMULAR_PH` es `true`.
* **Líneas 185–210 (`setup()` y `loop()`):** `setup()` inicializa el puerto serial a `115200` baudios, fija la semilla aleatoria, configura el `DS18B20` sin espera bloqueante y arranca el BLE. En `loop()`, cada `1000 ms` (`millis()`), el programa lee humedad, temperatura, EC y pH (simulado o real) y envía los resultados mediante `enviarDatos()`.

---

## 3. Código de pruebas unitarias de sensores y actuadores

En el prototipo **P.A.B.L.I.T.O.** no hay actuadores físicos (como motores, válvulas o relés); la interacción externa ocurre mediante la notificación BLE hacia la interfaz del usuario. A continuación se presentan pruebas unitarias aisladas en estilo Arduino/ESP32 para verificar cada sensor por separado.

### 3.1 Prueba unitaria: Sensor de humedad capacitivo (`PIN 34`)
```cpp
const int PIN_HUMEDAD = 34;
const int valorSeco   = 2822;
const int valorHumedo = 1198;

void setup() {
  Serial.begin(115200);
}

void loop() {
  long suma = 0;
  for (int i = 0; i < 20; i++) {
    suma += analogRead(PIN_HUMEDAD);
    delay(2);
  }
  int raw = suma / 20;
  int hum = constrain(map(raw, valorSeco, valorHumedo, 0, 100), 0, 100);

  Serial.print("Raw Humedad: ");
  Serial.print(raw);
  Serial.print(" | Humedad (%): ");
  Serial.println(hum);
  delay(1000);
}
```

### 3.2 Prueba unitaria: Sensor de temperatura `DS18B20` (`PIN 18`)
```cpp
#include <OneWire.h>
#include <DallasTemperature.h>

const int PIN_TEMP = 18;
OneWire oneWire(PIN_TEMP);
DallasTemperature ds18b20(&oneWire);

void setup() {
  Serial.begin(115200);
  ds18b20.begin();
}

void loop() {
  ds18b20.requestTemperatures();
  float tempC = ds18b20.getTempCByIndex(0);

  if (tempC == DEVICE_DISCONNECTED_C) {
    Serial.println("Error: DS18B20 no detectado");
  } else {
    Serial.print("Temperatura (C): ");
    Serial.println(tempC, 2);
  }
  delay(1000);
}
```

### 3.3 Prueba unitaria: Sensor resistivo para estimación de EC (`PIN 35`)
```cpp
const int PIN_EC = 35;
const float R_FIJA = 10000.0;

void setup() {
  Serial.begin(115200);
}

void loop() {
  long suma = 0;
  for (int i = 0; i < 20; i++) {
    suma += analogRead(PIN_EC);
    delay(2);
  }
  int raw = suma / 20;

  if (raw <= 10 || raw >= 4085) {
    Serial.println("Lectura EC fuera de rango");
  } else {
    float res = R_FIJA * raw / (4095.0 - raw);
    float ecAparente = 1000000.0 / res;
    Serial.print("ADC: ");
    Serial.print(raw);
    Serial.print(" | EC aparente (uS/cm): ");
    Serial.println(ecAparente, 1);
  }
  delay(1000);
}
```

### 3.4 Prueba unitaria: Sensor de pH `PH-4502C` (`PIN 32`)
```cpp
const int PIN_PH = 32;
const float R_ARRIBA_PH = 10000.0;
const float R_ABAJO_PH  = 5600.0;
const float DIVISOR_PH  = (R_ARRIBA_PH + R_ABAJO_PH) / R_ABAJO_PH;

void setup() {
  Serial.begin(115200);
}

void loop() {
  long suma = 0;
  for (int i = 0; i < 40; i++) {
    suma += analogReadMilliVolts(PIN_PH);
    delay(2);
  }
  float vAdc = (suma / 40.0) / 1000.0;
  float vMod = vAdc * DIVISOR_PH;

  Serial.print("V_ADC: ");
  Serial.print(vAdc, 3);
  Serial.print(" V | V_Po estimado: ");
  Serial.print(vMod, 3);
  Serial.println(" V");
  delay(1000);
}
```

---

## 4. Interacción con otras interfaces (BLE y Página Web)

El firmware interactúa principalmente con el **Monitor Serial** (para pruebas y calibración) y con una **interfaz web mediante Web Bluetooth** a través del perfil **GATT** de BLE.

### Diagrama de interacción entre componentes
```mermaid
sequenceDiagram
    participant ESP32 as ESP32 (Servidor GATT BLE)
    participant Serial as Consola Serial (115200 bps)
    participant Web as Interfaz Web (Web Bluetooth)

    ESP32->>ESP32: iniciarBLE() y anuncia "ESP32-Sensores"
    Web->>ESP32: Solicita conexión y emparejamiento BLE
    ESP32-->>Web: Conexión establecida (onConnect)
    loop Cada 1000 ms
        ESP32->>Serial: Imprime JSON {"ph":...,"hum":...,"temp":...,"ec":...}
        ESP32->>Web: pChar->notify() con payload JSON
        Web->>Web: Parsea JSON, muestra métricas y guía del asistente
    end
```

### Explicación de la interacción
* **Canal de depuración (Serial):** Cada segundo se imprime la misma cadena JSON que se transmite por radio, permitiendo verificar si algún sensor retorna `null` o revisar voltajes/valores crudos (`ADC resistivo`, `V en modulo (Po)`).
* **Canal inalámbrico (BLE GATT):** El ESP32 expone el servicio `4fafc201-1fb5-459e-8fcc-c5c9c331914b` y la característica `beb5483e-36e1-4688-b7f5-ea07361b26a8` con notificación (`PROPERTY_NOTIFY` + descriptor `BLE2902`), enviando el JSON cada `1000 ms` sin depender de Wi-Fi ni internet en campo.

---

## 5. Otros códigos y plataformas usadas

Además del firmware en el ESP32, la solución se apoya en una **página web con Web Bluetooth** para la visualización e interpretación preliminar, y en herramientas del entorno de desarrollo y documentación del proyecto.

### Ejemplo de recepción en interfaz web (JavaScript / Web Bluetooth API)
```javascript
const SERVICE_UUID = "4fafc201-1fb5-459e-8fcc-c5c9c331914b";
const CHAR_UUID    = "beb5483e-36e1-4688-b7f5-ea07361b26a8";

async function conectarESP32() {
  const device = await navigator.bluetooth.requestDevice({
    filters: [{ name: "ESP32-Sensores" }],
    optionalServices: [SERVICE_UUID]
  });

  const server = await device.gatt.connect();
  const service = await server.getPrimaryService(SERVICE_UUID);
  const characteristic = await service.getCharacteristic(CHAR_UUID);

  await characteristic.startNotifications();
  characteristic.addEventListener("characteristicvaluechanged", (event) => {
    const texto = new TextDecoder("utf-8").decode(event.target.value);
    const datos = JSON.parse(texto);
    console.log("Lectura recibida:", datos);
  });
}
```

### Plataformas y herramientas del ecosistema
* **Arduino IDE / Librerías ESP32 (`OneWire`, `DallasTemperature`, BLE):** Entorno de programación y librerías usadas para compilar y cargar el firmware en el ESP32.
* **Página Web + Web Bluetooth API:** Interfaz de usuario en navegador para conectar por BLE, mostrar las variables en tiempo real y ofrecer el asistente **P.A.B.L.I.T.O.** adaptado al cultivo y la región.
* **GitHub (Repositorio y Wiki):** Plataforma empleada para alojar el código, documentar el diseño y centralizar las guías del proyecto (sin requerir servicios en la nube como Node.js o App Inventor para el flujo principal descrito).