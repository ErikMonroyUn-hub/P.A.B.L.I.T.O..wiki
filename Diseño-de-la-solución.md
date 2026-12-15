# Documentación Técnica y Ambiental — Proyecto Pablito

**Pablito** es una estación portátil de diagnóstico edafológico diseñada para medir **pH, conductividad eléctrica (EC), humedad y temperatura del suelo**, facilitando la toma de decisiones para la restauración ecológica de terrenos afectados por incendios.

---

## 1. Diagrama de Caja Negra

Abstrae el funcionamiento interno del sistema, mostrando las entradas físicas y energéticas del entorno posincendio frente a las salidas de información generadas.

```mermaid
flowchart LR
    subgraph Entradas ["Entradas del Sistema"]
        E1["Parámetros Físico-Químicos del Suelo<br/>(pH, Conductividad, Humedad, Temperatura)"]
        E2["Energía Eléctrica<br/>(Batería Li-Ion / Recarga USB-C)"]
        E3["Interacción de Usuario<br/>(Encendido / Solicitud de Lectura)"]
    end

    SISTEMA(("<b>PROYECTO PABLITO</b><br/><br/>Estación Portátil de<br/>Diagnóstico Edafológico<br/>Posincendio"))

    subgraph Salidas ["Salidas del Sistema"]
        S1["Datos Procesados de Suelo<br/>(Lecturas Calibradas en Tiempo Real)"]
        S2["Diagnóstico de Restauración<br/>(Estado de Fertilidad y Salinidad)"]
        S3["Indicadores de Estado<br/>(Nivel de Batería y Operación)"]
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

## 2. Diagrama Tecnológico (Arquitectura de Hardware y Software)

Detalla la integración electrónica implementada en la PCB diseñada en KiCad, el sistema de alimentación con el módulo elevador **J5019**, la etapa de acondicionamiento de sensores y el procesamiento en el **ESP32** bajo MicroPython.

```mermaid
flowchart TB
    subgraph Energia ["Subsistema de Potencia y Gestión Energética"]
        BAT["Batería Li-Ion 3.7V"] <--> J5019["Módulo Cargador/Boost J5019<br/>(Elevación a 5V estables)"]
        J5019 --> REG["Regulación 3.3V / 5V<br/>Distribución PCB"]
    end

    subgraph Sensores ["Subsistema de Adquisición y Acondicionamiento"]
        TEMP["Sensor Temperatura DS18B20<br/>+ Resistencia Pull-Up 4.7 kΩ"]
        PH["Sensor de pH Analógico<br/>+ Divisor de Tensión (R2/R3 10 kΩ)"]
        HUM1["Sensor Humedad Capacitivo v1.2"]
        HUM2["Sensor Humedad HD-38"]
        COND["Sensor de Conductividad Eléctrica (EC)"]
    end

    subgraph Procesamiento ["Unidad de Control y Procesamiento (PCB KiCad)"]
        ESP["<b>ESP32 DevKit</b><br/>Firmware en MicroPython"]
        ADC["Conversión ADC (12-bit) &<br/>Protocolo 1-Wire"]
        CAL["Filtrado Digital y Curvas<br/>de Calibración"]
    end

    subgraph Interfaz ["Salida y Visualización"]
        OUT["Interfaz Serial / Telemetría<br/>Reporte de Parámetros del Suelo"]
    end

    REG --> ESP
    REG --> Sensores

    TEMP -- "Bus 1-Wire (Digital)" --> ADC
    PH -- "Señal Acondicionada (0-3.3V)" --> ADC
    HUM1 -- "Señal Analógica" --> ADC
    HUM2 -- "Señal Analógica" --> ADC
    COND -- "Señal Analógica" --> ADC

    ADC --> ESP
    ESP <--> CAL
    ESP --> OUT

    style ESP fill:#238636,stroke:#3fb950,stroke-width:2px,color:#ffffff
    style J5019 fill:#9e6a03,stroke:#d29922,stroke-width:2px,color:#ffffff
```

---

## 3. Diagrama de Flujo del Proyecto (Ruta de Desarrollo)

Hoja de ruta ejecutada desde el análisis del problema ambiental hasta la entrega y validación del prototipo funcional.

```mermaid
flowchart TD
    A(["<b>Fase 1: Definición y Requerimientos</b><br/>Análisis de suelos afectados por incendios<br/>Selección de variables: pH, EC, Humedad y Temp."]) --> B

    B["<b>Fase 2: Selección de Componentes</b><br/>ESP32, DS18B20, Sonda pH, HD-38, Humedad v1.2,<br/>Sensor EC y Módulo de potencia J5019"] --> C

    C["<b>Fase 3: Prototipado y Pruebas en Protoboard</b><br/>Validación de divisores de tensión (10 kΩ) y pull-up (4.7 kΩ)<br/>Pruebas unitarias de lectura en MicroPython"] --> D

    D{"¿Lecturas estables<br/>y sin ruido?"}
    D -- "No" --> C
    D -- "Sí" --> E

    E["<b>Fase 4: Diseño de Esquemático y PCB (KiCad)</b><br/>Creación de huella custom para J5019 (Librerias.pretty)<br/>Enrutamiento de pistas, planos de tierra y verificación DRC"] --> F

    F["<b>Fase 5: Fabricación y Ensamblaje</b><br/>Soldadura de componentes, integración de batería<br/>y montaje de conectores para sondas de campo"] --> G

    G["<b>Fase 6: Desarrollo de Firmware Final</b><br/>Integración multisensor en MicroPython<br/>Calibración con soluciones buffer y muestras de suelo"] --> H

    H{"¿Cumple todos los<br/>requerimientos?"}
    H -- "Ajustes" --> G
    H -- "Sí" --> I(["<b>Fase 7: Proyecto Finalizado y Validado</b><br/>Dispositivo Pablito 100% operativo