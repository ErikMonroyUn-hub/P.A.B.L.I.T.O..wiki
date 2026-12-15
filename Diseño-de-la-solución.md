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
        S3["Indicadores de Estado<br/>(Nivel de Batería y Operación)"]
    end

    E1 --> SISTEMA
    E2 --> SISTEMA
    E3 --> SISTEMA
    SISTEMA --> S1
    SISTEMA --> S2
    SISTEMA --> S3

    style SISTEMA fill:#1f6feb,stroke:#58a6ff,stroke-width:2px,color:#ffffff