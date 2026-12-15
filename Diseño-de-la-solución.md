## Diagrama de Caja Negra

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
        S3["Indicadores generales<br/>(Información relevante)"]
    end

    E1 --> SISTEMA
    E2 --> SISTEMA
    E3 --> SISTEMA
    SISTEMA --> S1
    SISTEMA --> S2
    SISTEMA --> S3

    style SISTEMA fill:#1f6feb,stroke:#58a6ff,stroke-width:2px,color:#ffffff



### 2. Diagrama Tecnológico (Arquitectura de Hardware y Software)

Refleja la arquitectura real implementada en el diseño de la PCB en KiCad, integrando el microcontrolador **ESP32** (programado en MicroPython), el sistema de gestión de energía con el módulo **J5019** y la etapa de acondicionamiento de cada sensor (DS18B20, sonda de pH, conductividad EC y sensores capacitivos/resistivos de humedad).

```markdown
## Diagrama Tecnológico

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


### 3. Diagrama de Flujo del Proyecto (Ruta de Desarrollo Completada)

Representa la hoja de ruta ejecutada desde la definición del problema ambiental hasta la validación final del prototipo funcional.

```markdown
## Ruta de Desarrollo del Proyecto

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
    H -- "Sí" --> I(["<b>Fase 7: Proyecto Finalizado y Validado</b><br/>Dispositivo Pablito 100% operativo en campo"])

    style A fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    style I fill:#238636,stroke:#3fb950,color:#ffffff


### 4. Impacto Ambiental y Acciones de Mitigación

Esta sección combina una matriz estructurada de riesgos/beneficios con un diagrama visual de ciclo de mitigación, ideal para la sección de sostenibilidad de la Wiki.

```markdown
## Impacto Ambiental y Plan de Mitigación

### Balance Ambiental del Proyecto

**Impacto Positivo (Restauración Ecológica):**
* **Diagnóstico preciso posincendio:** Evita la aplicación indiscriminada de fertilizantes o enmiendas químicas (como cal agrícola) al medir exactamente el grado de alcalinización (pH) y pérdida de nutrientes (conductividad) tras la quema de biomasa.
* **Optimización del recurso hídrico:** Las mediciones de humedad en distintas profundidades/sensores permiten programar riegos de recuperación únicamente en zonas críticas de estrés hídrico, acelerando la recolonización vegetal y frenando la erosión del suelo desnudo.

**Impactos Negativos Potenciales del Ciclo de Vida del Dispositivo:**
1. **Residuos Electrónicos (RAEE):** Descarte inadecuado de la PCB, el ESP32 o sensores deteriorados por la abrasión y acidez del suelo.
2. **Riesgo Químico de Baterías:** Posible fuga de electrolitos o metales pesados si la celda Li-Ion sufre perforación mecánica o sobrecalentamiento en campo.
3. **Contaminación por Sondas de pH:** El electrodo de vidrio contiene solución interna de cloruro de potasio ($KCl$) que puede derramarse en caso de ruptura.
4. **Uso de Materiales de Fabricación:** Plásticos del encapsulado y químicos empleados en el grabado/fabricación de la placa de circuito impreso.

---

### Acciones Propuestas para la Mitigación

| Aspecto Ambiental | Riesgo Identificado | Acción de Mitigación Implementada / Propuesta |
| :--- | :--- | :--- |
| **Gestión Energética** | Consumo excesivo de baterías desechables y riesgo de residuos tóxicos. | Integración de sistema recargable **Li-Ion con módulo J5019**, eliminando pilas alcalinas de un solo uso y implementando modos *Deep Sleep* en el ESP32 para extender la autonomía. |
| **Protección de Hardware** | Corrosión acelerada de sensores (especialmente en suelos con ceniza alcalina) y fallos prematuros. | Uso de **sensores capacitivos (v1.2)** resistentes a la corrosión galvánica frente a los resistivos tradicionales, además de aplicar barniz dieléctrico (*conformal coating*) sobre la PCB. |
| **Seguridad de Sondas** | Rotura del bulbo de vidrio del sensor de pH en suelos pedregosos o compactados. | Incorporación de capuchón protector con solución de almacenamiento durante el transporte y protocolo de perforación previa del suelo antes de insertar la sonda. |
| **Encapsulado** | Degradación por radiación UV y dispersión de microplásticos en zonas naturales. | Diseño de carcasa modular con tornillería (sin pegamentos permanentes) impresa en **PETG reciclado o PLA biodegradable** de alta resistencia mecánica. |
| **Fin de Vida Útil (RAEE)** | Acumulación de chatarra electrónica al finalizar las campañas de monitoreo. | Arquitectura modular en la PCB (uso de *headers* y borneras) que permite reutilizar el ESP32 y el módulo J5019 en futuros proyectos, canalizando los sensores agotados a puntos autorizados de recolección RAEE. |

### Esquema de Economía Circular y Mitigación en Campo

```mermaid
flowchart LR
    M1["<b>1. Diseño Modular</b><br/>PCB con headers desmontables<br/>Reutilización de ESP32 y J5019"] --> M2
    M2["<b>2. Energía Limpia y Recargable</b><br/>Batería Li-Ion de ciclo largo<br/>Gestión eficiente (Deep Sleep)"] --> M3
    M3["<b>3. Operación Segura en Suelo</b><br/>Sensores capacitivos anticorrosión<br/>Protección de sonda pH"] --> M4
    M4["<b>4. Disposición Responsable</b><br/>Carcasa desmontable reciclable<br/>Entrega de sensores en puntos RAEE"]
    M4 -. "Recuperación de componentes" .-> M1

    style M2 fill:#238636,stroke:#3fb950,color:#ffffff
    style M4 fill:#1f6feb,stroke:#58a6ff,color:#ffffff