# Documentación Técnica y Ambiental — Proyecto PABLITO

**PABLITO** (**P**rototipo de **A**nálisis, **B**iomonitoreo y **L**ectura de **I**ndicadores del **T**erreno **O**ligotrófico) es una estación portátil de diagnóstico edafológico diseñada para evaluar la calidad y recuperación de suelos afectados por incendios forestales.

El dispositivo integra **4 sensores físicos** sobre una PCB personalizada y envía las lecturas procesadas para su interpretación y visualización ecológica en la plataforma web oficial: **[https://p-a-b-l-i-t-o.netlify.app/](https://p-a-b-l-i-t-o.netlify.app/)**.

---

## 1. Diagrama de Caja Negra

Abstrae el comportamiento global de **PABLITO**, delimitando las entradas físicas, químicas y energéticas del entorno posincendio, la caja del sistema y las salidas entregadas al usuario y a la aplicación web.

```mermaid
flowchart LR
    subgraph Entradas ["Entradas del Sistema"]
        E1["Variables Edafológicas del Suelo<br/>(Temperatura, pH, Humedad Volumétrica y Salinidad/EC)"]
        E2["Suministro Energético<br/>(Celda Li-Ion 18650 3.7V / Carga USB)"]
        E3["Interacción de Operación<br/>(Encendido y Toma de Muestra en Campo)"]
    end

    SISTEMA(("<b>PABLITO</b><br/><br/>Prototipo de Análisis, Biomonitoreo<br/>y Lectura de Indicadores del<br/>Terreno Oligotrófico"))

    subgraph Salidas ["Salidas del Sistema"]
        S1["Trama de Datos Calibrados<br/>(Temp. °C, pH, Humedad %, EC dS/m)"]
        S2["Diagnóstico de Restauración<br/>(Interpretación en p-a-b-l-i-t-o.netlify.app)"]
        S3["Estado del Dispositivo<br/>(Indicadores de Carga y Operación)"]
    end

    E1 --> SISTEMA
    E2 --> SISTEMA
    E3 --> SISTEMA
    SISTEMA --> S1
    SISTEMA --> S2
    SISTEMA --> S3

    style SISTEMA fill:#1f6feb,stroke:#58a6ff,stroke-width:2px,color:#ffffff
```

---

## 2. Diagrama Tecnológico (Arquitectura de Hardware, Software y Plataforma Web)

Representa la arquitectura definitiva implementada en la PCB diseñada en KiCad con exactamente **4 sensores**, destacando cómo el sensor resistivo **HD-38** es aprovechado mediante un modelo matemático para estimar la **conductividad eléctrica (EC)**, complementando al sensor **capacitivo v1.2** (humedad pura), el **DS18B20** (temperatura) y la sonda de **pH**.

```mermaid
flowchart TB
    subgraph Potencia ["Subsistema de Alimentación y Gestión Energética"]
        BAT["Celda Li-Ion 18650 (3.7V)"] <--> J5019["Módulo Cargador / Elevador J5019<br/>(Regulación Boost a 5V estables)"]
        J5019 --> BUS["Bus de Alimentación PCB (5V / 3.3V)"]
    end

    subgraph Sensores ["Subsistema de Adquisición (4 Sensores Físicos)"]
        S_TEMP["<b>1. Sensor DS18B20</b><br/>Temperatura del Suelo<br/>+ Resistencia Pull-Up R1 (4.7 kΩ)"]
        S_PH["<b>2. Sonda Analógica de pH</b><br/>Acidez / Alcalinidad<br/>+ Divisor de Tensión R2/R3 (10 kΩ)"]
        S_HUM["<b>3. Sensor Capacitivo v1.2</b><br/>Humedad Volumétrica del Suelo<br/>(Inmune a sales disueltas)"]
        S_EC["<b>4. Sensor Resistivo HD-38</b><br/>Conductividad Eléctrica (EC)<br/>(Cálculo por relación matemática)"]
    end

    subgraph Control ["Unidad de Procesamiento y Firmware (ESP32)"]
        ESP["<b>Microcontrolador ESP32</b><br/>Firmware en MicroPython"]
        ADC["Lectura ADC (12-bit) &<br/>Protocolo Digital 1-Wire"]
        MATH["Motor de Calibración y Modelo Matemático<br/>• Compensación térmica de pH y EC<br/>• Conversión Resistencia (HD-38) → EC"]
    end

    subgraph Plataforma ["Interpretación y Visualización Web"]
        WEB["<b>Aplicación Web PABLITO</b><br/>[https://p-a-b-l-i-t-o.netlify.app/](https://p-a-b-l-i-t-o.netlify.app/)<br/>Diagnóstico de Terreno Oligotrófico y<br/>Recomendaciones de Restauración"]
    end

    BUS --> ESP
    BUS --> Sensores

    S_TEMP -- "Bus 1-Wire (Digital)" --> ADC
    S_PH -- "Señal Acondicionada (0 - 3.3V)" --> ADC
    S_HUM -- "Señal Analógica (Humedad)" --> ADC
    S_EC -- "Señal Analógica (Conductancia)" --> ADC

    ADC --> ESP
    ESP <--> MATH
    ESP -- "Envío / Sincronización de Datos" --> WEB

    style ESP fill:#238636,stroke:#3fb950,stroke-width:2px,color:#ffffff
    style J5019 fill:#9e6a03,stroke:#d29922,stroke-width:2px,color:#ffffff
    style WEB fill:#1f6feb,stroke:#58a6ff,stroke-width:2px,color:#ffffff
```

---

## 3. Diagrama de Flujo del Proyecto (Ruta de Desarrollo Completada)

Describe el ciclo completo de ingeniería ejecutado para **PABLITO**, desde la conceptualización del problema en terrenos oligotróficos quemados hasta la integración con la plataforma web y la validación final.

```mermaid
flowchart TD
    F1(["<b>Fase 1: Definición del Problema y Alcance</b><br/>Estudio de suelos oligotróficos posincendio<br/>Definición de 4 indicadores clave: Temp, pH, Humedad y EC"]) --> F2

    F2["<b>Fase 2: Selección e Ingenierización de Sensores</b><br/>Elección de 4 sensores: DS18B20, Sonda pH, Capacitivo v1.2 y HD-38<br/>Formulación matemática para obtener EC a partir del sensor HD-38"] --> F3

    F3["<b>Fase 3: Prototipado y Acondicionamiento en Protoboard</b><br/>Cálculo de pull-up (4.7 kΩ) y divisor de tensión (10 kΩ)<br/>Pruebas de adquisición en MicroPython sobre ESP32"] --> F4

    F4{"¿Lecturas estables y<br/>correlación EC validada?"}
    F4 -- "No (Recalibrar curvas)" --> F3
    F4 -- "Sí" --> F5

    F5["<b>Fase 4: Diseño de Esquemático y PCB en KiCad</b><br/>Creación de huella custom para J5019 (Librerias.pretty)<br/>Integración de portabatería 18650, pistas y verificación DRC"] --> F6

    F6["<b>Fase 5: Ensamblaje de Hardware</b><br/>Soldadura de componentes en PCB definitiva<br/>Conexión de los 4 sensores y módulo J5019"] --> F7

    F7["<b>Fase 6: Firmware Final e Integración Web</b><br/>Implementación de algoritmos de lectura en MicroPython<br/>Despliegue y enlace con [https://p-a-b-l-i-t-o.netlify.app/](https://p-a-b-l-i-t-o.netlify.app/)"] --> F8

    F8{"¿Cumple todos los<br/>requerimientos técnicos?"}
    F8 -- "Ajustes menores" --> F7
    F8 -- "Sí" --> F9(["<b>Fase 7: Proyecto Finalizado y Operativo</b><br/>PABLITO validado en campo y conectado a plataforma web"])

    style F1 fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    style F9 fill:#238636,stroke:#3fb950,color:#ffffff
```

---

## 4. Impacto Ambiental y Acciones de Mitigación

### Balance Ambiental de PABLITO

**Impacto Positivo (Restauración de Terrenos Oligotróficos Posincendio):**
* **Prevención de sobre-fertilización:** Los terrenos oligotróficos son naturalmente pobres en nutrientes y muy sensibles a alteraciones químicas. Medir con precisión el **pH** y la **conductividad eléctrica (EC)** evita aplicar dosis excesivas de cal agrícola o fertilizantes que podrían intoxicar la microbiota nativa y contaminar fuentes hídricas por escorrentía.
* **Gestión hídrica focalizada:** Al separar la medición de humedad real (sensor **capacitivo v1.2**) de la concentración salina (sensor **HD-38**), la plataforma **[https://p-a-b-l-i-t-o.netlify.app/](https://p-a-b-l-i-t-o.netlify.app/)** permite identificar zonas con estrés hídrico real frente a zonas con acumulación de cenizas, optimizando el riego de restauración.
* **Optimización de hardware:** Utilizar el sensor **HD-38** mediante modelado matemático para estimar la EC elimina la necesidad de adquirir e integrar una quinta sonda industrial de conductividad, reduciendo el consumo de materiales electrónicos y metales pesados.

**Impactos Negativos Potenciales del Ciclo de Vida:**
1. **Generación de Residuos Electrónicos (RAEE):** Descarte inadecuado de la PCB, el ESP32 o sensores desgastados tras campañas prolongadas en suelos abrasivos.
2. **Riesgo Electroquímico de Batería:** Degradación o daño mecánico de la celda **Li-Ion 18650** durante el transporte o trabajo en campo.
3. **Corrosión del Sensor Resistivo (HD-38):** Al operar mediante paso de corriente directa/pulsada en suelos húmedos con ceniza, sus pistas sufren electrólisis progresiva, liberando trazas metálicas si no se controla el ciclo de lectura.
4. **Riesgo de Derrame en Sonda de pH:** Fractura del bulbo de vidrio y liberación de la solución interna de cloruro de potasio ($KCl$).

---

### Matriz de Riesgos y Acciones de Mitigación

| Aspecto Ambiental | Riesgo Identificado | Acción de Mitigación Implementada / Propuesta |
| :--- | :--- | :--- |
| **Control de Electrólisis (HD-38)** | Degradación de las pistas del sensor resistivo y liberación de iones metálicos al suelo al medir EC. | **Alimentación pulsada por GPIO:** El ESP32 energiza el sensor HD-38 únicamente durante los milisegundos exactos de muestreo y lo apaga inmediatamente después, multiplicando su vida útil y evitando electrólisis continua. |
| **Gestión Energética** | Residuos tóxicos por uso de baterías desechables. | Uso de **celda recargable Li-Ion 18650** gestionada por el módulo **J5019**, eliminando pilas alcalinas descartables e incorporando modos de bajo consumo (*Deep Sleep*). |
| **Reducción de Componentes** | Mayor huella de fabricación por exceso de sondas. | **Fusión sensorial matemática:** Aprovechamiento del HD-38 para calcular EC junto al capacitivo v1.2, reduciendo el hardware a solo 4 sensores sin sacrificar variables de diagnóstico. |
| **Integridad de Sondas** | Rotura del electrodo de vidrio del sensor de pH en suelos pedregosos posincendio. | Uso obligatorio de capuchón protector con solución de almacenamiento durante el traslado y protocolo de punzonado previo del suelo antes de insertar la sonda. |
| **Encapsulado y Fin de Vida (RAEE)** | Acumulación de plásticos y chatarra electrónica al concluir el proyecto. | Carcasa modular desmontable (sin adhesivos permanentes) y uso de **headers/borneras en la PCB** para recuperar el ESP32 y el módulo J5019; disposición de sensores agotados en puntos certificados RAEE. |

### Esquema de Economía Circular y Mitigación en Campo

```mermaid
flowchart LR
    M1["<b>1. Ecodiseño y Reducción</b><br/>Solo 4 sensores (EC calculada vía HD-38)<br/>PCB modular con headers reutilizables"] --> M2
    M2["<b>2. Muestreo Pulsado y Energía Limpia</b><br/>Lectura intermitente anticorrosión<br/>Celda 18650 recargable con J5019"] --> M3
    M3["<b>3. Diagnóstico Ecológico Preciso</b><br/>Análisis en p-a-b-l-i-t-o.netlify.app<br/>Cero sobre-fertilización en suelo oligotrófico"] --> M4
    M4["<b>4. Cierre de Ciclo (RAEE)</b><br/>Recuperación de ESP32 y J5019<br/>Disposición segura de sensores agotados"]
    M4 -. "Reutilización de módulos" .-> M1

    style M1 fill:#238636,stroke:#3fb950,color:#ffffff
    style M3 fill:#1f6feb,stroke:#58a6ff,color:#ffffff
```