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