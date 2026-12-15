## Problemática

_Contexto de los incendios forestales_

Un incendio forestal es un fuego no controlado que se extiende por bosques, pastizales u otras zonas con vegetación. Puede originarse por causas naturales, como la caída de rayos, o por actividades humanas, como fogatas mal apagadas y colillas de cigarrillos. Las altas temperaturas, los vientos fuertes y la baja humedad favorecen su propagación. El cambio climático también puede incrementar la frecuencia y gravedad de estos eventos.

La presentación del proyecto señala que durante 2026 la crisis ambiental en el Tolima puso de manifiesto la urgencia de mitigar los incendios forestales. Allí se reporta un aumento del 164 % y episodios que se extendieron por más de 50 días, asociados a El Niño y a la sequía, con afectaciones sobre la biodiversidad, la infraestructura y la salud. También se presentan cifras de 100.000 hectáreas para Colombia y 70.000 hectáreas para el Tolima. Estas cifras se conservan como datos consignados en la presentación y requieren una fuente estadística verificable antes de su publicación definitiva.

_Efectos sobre el suelo_

Después de un incendio, el fuego puede alterar las propiedades físicas, químicas, biológicas y mineralógicas del suelo. Entre sus posibles consecuencias se encuentran la disminución de la diversidad de microorganismos, la reducción de la infiltración del agua y el aumento de la erosión. Estos cambios pueden dificultar la regeneración de la vegetación y afectar el uso agrícola posterior del terreno.

La presentación indica que el Instituto Geográfico Agustín Codazzi (IGAC) recomienda analizar muestras de las zonas afectadas para estimar su recuperación y orientar la regeneración vegetal.

_Población y territorio afectados_

La problemática se concentra en las zonas rurales de Ibagué y otros municipios del Tolima expuestos a incendios forestales. Puede afectar a productores rurales, asociaciones campesinas, viveros y proyectos de restauración, además de los ecosistemas y comunidades que dependen de ellos.

_El problema que aborda el proyecto_

En el contexto del Tolima se necesitan datos que ayuden a reconocer cuándo un suelo presenta condiciones más favorables para iniciar procesos de recuperación o volver a cultivarse. La dificultad principal es la falta de mediciones accesibles y periódicas que permitan observar las condiciones del suelo después del fuego, y de una forma sencilla de interpretar esas mediciones para quien no es especialista.

_Relevancia_

Contar con información básica y comparable puede apoyar el seguimiento de los suelos afectados y contribuir a decisiones de restauración. Sin embargo, una lectura aislada de humedad, pH o temperatura no basta para determinar la fertilidad ni para autorizar una siembra. La información debe interpretarse junto con observaciones de campo, muestras de referencia y asesoría especializada.

## Objetivos

_Objetivo general_

Desarrollar y validar un prototipo portátil que mida en terreno la humedad, el pH, la temperatura y, de forma estimada, la conductividad eléctrica del suelo, y que presente los resultados por Bluetooth en una página web con una interpretación sencilla, para apoyar el seguimiento de suelos afectados por incendios forestales en Ibagué y el Tolima.

_Objetivos específicos_

1. **Diseñar e integrar la estación de medición:** un ESP32 con sensores de humedad, pH, temperatura y conductividad, una placa de circuito impreso propia y alimentación por batería, para que el dispositivo sea portátil.
2. **Calibrar los sensores** con referencias conocidas: soluciones buffer de pH 7.00 y 4.01, puntos de referencia en aire y en agua para la humedad, y un conductímetro de referencia para la conductividad.
3. **Transmitir y visualizar los datos:** enviar las mediciones por Bluetooth de bajo consumo (BLE) y mostrarlas en tiempo real en una página web que las interprete y ofrezca un asistente, adaptado al cultivo y a la región de Colombia elegidos por la persona usuaria.
4. **Validar las mediciones en campo,** comparándolas con muestras de referencia y con la orientación de especialistas.
5. **Documentar el proyecto** (wiki, repositorio y manual de uso) para que otras personas puedan replicarlo y usarlo.

_Marco de referencia: ODS 15_

El proyecto se articula con el Objetivo de Desarrollo Sostenible 15 (ODS 15), orientado a proteger, restaurar y promover el uso sostenible de los ecosistemas terrestres. En particular, se relaciona con la Meta 15.3, que aborda la lucha contra la desertificación, la rehabilitación de tierras y suelos degradados y la aspiración de lograr un mundo sin degradación del suelo.

La relación con la problemática local se concreta en tres aportes:

- El dispositivo permite observar cambios en el suelo después de un incendio mediante mediciones en terreno.
- El registro de estas variables puede ofrecer indicadores preliminares para acompañar el seguimiento de la recuperación y orientar la necesidad de evaluaciones complementarias.
- La información obtenida puede aportar evidencia local para apoyar iniciativas de restauración en Ibagué y el Tolima.

El prototipo no pretende resolver por sí solo la degradación del suelo, sino ofrecer una herramienta de monitoreo preliminar que contribuya a los procesos de observación y recuperación de los ecosistemas terrestres.

## Alcance

_Qué incluye el proyecto_

- Medición puntual, en terreno, de humedad, pH, temperatura y conductividad eléctrica estimada.
- Un dispositivo portátil con ESP32, placa de circuito impreso propia y alimentación por batería.
- Envío de datos por Bluetooth de bajo consumo (BLE), una vez por segundo.
- Una página web que se conecta al dispositivo, muestra las medidas en tiempo real, resume la calidad del suelo y ofrece un asistente (P.A.B.L.I.T.O.) con selección de cultivo y región de Colombia.
- Calibración de los sensores y pruebas de validación.
- Documentación: wiki, repositorio de GitHub y manual de uso para personas sin conocimientos técnicos.

_Qué no incluye_

- Un diagnóstico de fertilidad ni la autorización de una siembra: las lecturas son una referencia preliminar.
- Análisis de laboratorio, como nutrientes, materia orgánica o microorganismos.
- Monitoreo continuo con envío remoto de datos: el dispositivo se conecta por Bluetooth, que es de corto alcance, y no por Wi-Fi ni internet.
- Detección o predicción de incendios.
- Reemplazar la asesoría especializada ni las recomendaciones de entidades como el IGAC.

_Supuestos y limitaciones_

- El pH requiere calibración con soluciones buffer; mientras no esté calibrado, sus valores son solo referenciales.
- La conductividad es una estimación y debe contrastarse con un instrumento de referencia.
- El porcentaje de humedad es relativo a la calibración del sensor y no equivale al contenido volumétrico de agua.
- Cada medición es puntual: no representa necesariamente toda la parcela.
- Los sensores resistivos se desgastan con el uso y requieren limpieza y revisión.
- La conexión desde la página web exige un navegador compatible con Bluetooth web.

## Ruta de trabajo (roadmap)

El estado de cada fase se actualizará a medida que avance el proyecto.

| Fase | Qué se hace | Estado |
|---|---|---|
| 1. Definición | Problemática, objetivos, alcance y marco de referencia (ODS 15) | Hecho |
| 2. Diseño electrónico | Esquemático en KiCad con el ESP32, los sensores y la alimentación por batería | Hecho |
| 3. Placa de circuito impreso | Diseño circular, primera versión impresa y nueva versión ajustada a los mínimos del fabricante | En curso |
| 4. Firmware y Bluetooth | Lectura de los sensores y envío de los datos por BLE; prueba de avance funcionando con el pH simulado | En curso |
| 5. Página web | Conexión por Bluetooth, selección de cultivo y región, resumen de calidad del suelo y asistente P.A.B.L.I.T.O. | Primera versión en línea |
| 6. Calibración | pH real con buffers, humedad (aire y agua) y conductividad contra un instrumento de referencia | Pendiente |
| 7. Pruebas de campo y validación | Mediciones en terreno y comparación con muestras de referencia | Pendiente |
| 8. Documentación | Wiki, manual de uso y guía de ensamblaje en el repositorio | En curso |
| 9. Mejoras futuras | Registro histórico de mediciones, nuevas variables y carcasa de protección | Por definir |

## Paso 4. Definir el prototipo que responde a la problemática

**_Solución propuesta_**

Se propone construir una estación portátil de monitoreo que permita medir directamente en terreno tres variables del suelo: humedad, pH y temperatura. El dispositivo estará diseñado para trasladarse entre parcelas y registrar mediciones in situ. Un microcontrolador ESP32 recibirá las señales de los sensores, las procesará y preparará los valores para su visualización y registro.
