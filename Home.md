
**#  PROPUESTA ACADÉMICA**

## MONITOREAR LA SALUD DEL SUELO

##     Propuesta de innovación ambiental para Ibagué y el departamento del Tolima

##     Noviembre de 2026

Resumen del proyecto


El proyecto propone diseñar y construir una estación portátil de bajo costo para realizar mediciones preliminares de humedad, pH, temperatura y minerales en suelos afectados por incendios forestales. La iniciativa busca aportar información local que permita observar cambios en las condiciones del suelo y acompañar los procesos de recuperación y restauración.

El dispositivo empleará un microcontrolador ESP32 y sensores de bajo costo. Sus lecturas se entienden como señales parciales que deben contrastarse con suelos de referencia y, cuando corresponda, con análisis de laboratorio y criterio agronómico.

El alcance inicial es académico y demostrativo: integrar los sensores, procesar sus señales, mostrar las lecturas y conservar un registro de prueba. Por tanto, el prototipo no constituye un diagnóstico definitivo de fertilidad ni reemplaza los análisis especializados.

Paso 1. Conformar el equipo y distribuir roles

El proyecto se desarrolla mediante un equipo de trabajo con responsabilidades distribuidas entre el diseño físico, la programación, la integración electrónica, las pruebas y la documentación. Esta división permite organizar las tareas y reunir los conocimientos necesarios para construir y evaluar la estación de monitoreo.

# Integrante & Rol & Responsabilidades |

Erik Monroy| & Diseño físico y prototipado & Modelado funcional, arquitectura de la carcasa y ergonomía para trabajo de campo. |

Stiven| Programación e integración & Procesamiento de datos, comunicación y despliegue inicial de variables. |

Sara Martínez| Programación y firmware & Integración del microcontrolador ESP32 y captura de señales analógicas. |

Luis Cortes| Diseño y pruebas & Protección operativa de los sensores y adaptación a las condiciones del terreno. |

Andrés Avellaneda| Diseño de producto & Estructuración física de los componentes y usabilidad para el productor rural. |

Simón Cediel| Rol por definir & Articulación técnica, apoyo en validaciones de campo y documentación. |

# Paso 2. Identificar la problemática local

Contexto de los incendios forestales

Un incendio forestal es un fuego no controlado que se extiende por bosques, pastizales u otras zonas con vegetación. Puede originarse por causas naturales, como la caída de rayos, o por actividades humanas, como fogatas mal apagadas y colillas de cigarrillos. Las altas temperaturas, los vientos fuertes y la baja humedad favorecen su propagación. El cambio climático también puede incrementar la frecuencia y gravedad de estos eventos.

La presentación del proyecto señala que durante 2026 la crisis ambiental en el Tolima puso de manifiesto la urgencia de mitigar los incendios forestales. Allí se reporta un aumento del 164\,% y episodios que se extendieron por más de 50 días, asociados a El Niño y a la sequía, con afectaciones sobre la biodiversidad, la infraestructura y la salud. También se presentan cifras de 100.000 hectáreas para Colombia y 70.000 hectáreas para el Tolima. Estas cifras se conservan como datos consignados en la presentación y requieren una fuente estadística verificable antes de su publicación definitiva.

Efectos sobre el suelo

Después de un incendio, el fuego puede alterar las propiedades físicas, químicas, biológicas y mineralógicas del suelo. Entre sus posibles consecuencias se encuentran la disminución de la diversidad de microorganismos, la reducción de la infiltración del agua y el aumento de la erosión. Estos cambios pueden dificultar la regeneración de la vegetación y afectar el uso agrícola posterior del terreno.

La presentación indica que el Instituto Geográfico Agustín Codazzi (IGAC) recomienda analizar muestras de las zonas afectadas para estimar su recuperación y orientar la regeneración vegetal. En el contexto del Tolima, se identifica la necesidad de contar con datos que ayuden a reconocer cuándo un suelo presenta condiciones más favorables para iniciar procesos de recuperación o volver a cultivarse.

Población y territorio afectados

La problemática se concentra en las zonas rurales de Ibagué y otros municipios del Tolima expuestos a incendios forestales. Puede afectar a productores rurales, asociaciones campesinas, viveros y proyectos de restauración, además de los ecosistemas y comunidades que dependen de ellos. La dificultad principal abordada por el proyecto es la falta de mediciones accesibles y periódicas que permitan observar las condiciones del suelo después del fuego.

Relevancia de la problemática

Contar con información básica y comparable puede apoyar el seguimiento de los suelos afectados y contribuir a decisiones de restauración. Sin embargo, una lectura aislada de humedad, pH o temperatura no basta para determinar la fertilidad ni para autorizar una siembra. La información debe interpretarse junto con observaciones de campo, muestras de referencia y asesoría especializada.

Paso 3. Seleccionar un marco de referencia global y justificar su relación

El proyecto se articula con el Objetivo de Desarrollo Sostenible 15 (ODS 15), orientado a proteger, restaurar y promover el uso sostenible de los ecosistemas terrestres. En particular, se relaciona con la Meta 15.3, que aborda la lucha contra la desertificación, la rehabilitación de tierras y suelos degradados y la aspiración de lograr un mundo sin degradación del suelo.

La relación entre el ODS 15 y la problemática local se concreta en tres aportes. Primero, el dispositivo permite observar cambios en el suelo después de un incendio mediante mediciones de humedad, pH y temperatura. Segundo, el registro de estas variables puede ofrecer indicadores preliminares para acompañar el seguimiento de la recuperación y orientar la necesidad de evaluaciones complementarias. Tercero, la información obtenida puede aportar evidencia local para apoyar iniciativas de restauración en Ibagué y el Tolima.

De esta manera, el prototipo no pretende resolver por sí solo la degradación del suelo, sino ofrecer una herramienta de monitoreo preliminar que contribuya a los procesos de observación y recuperación de los ecosistemas terrestres.

Paso 4. Definir el prototipo que responde a la problemática

# Solución propuesta

Se propone construir una estación portátil de monitoreo que permita medir directamente en terreno tres variables del suelo: humedad, pH y temperatura. El dispositivo estará diseñado para trasladarse entre parcelas y registrar mediciones in situ. Un microcontrolador ESP32 recibirá las señales de los sensores, las procesará y preparará los valores para su visualización y registro.

Componentes y tecnologías


Componente & Función dentro del prototipo |

Sensor de humedad & Identificar si el sustrato retiene agua, está seco o presenta condiciones favorables para la germinación. |
Sensor de pH & Estimar la acidez o alcalinidad del suelo, variable relacionada con la disponibilidad de nutrientes. |
Sensor de temperatura & Registrar variaciones térmicas que pueden condicionar la actividad de los microorganismos. |
Microcontrolador ESP32 & Captar y digitalizar las señales, gestionar la calibración definida por código y habilitar una posible transmisión inalámbrica. |
Gabinete y alimentación & Alojar y proteger los componentes mediante una carcasa, cableado reforzado y batería autónoma. |

Tecnologías de código abierto

La arquitectura propuesta se apoya en el ESP32 y en herramientas de desarrollo de software y firmware que pueden implementarse con tecnologías abiertas. La presentación identifica el microcontrolador y la programación del sistema, pero no especifica nombres concretos de bibliotecas, entornos de desarrollo ni licencias. Por ello, estos elementos deberán documentarse en la etapa de implementación, indicando las herramientas y versiones efectivamente utilizadas.

Alcance como producto mínimo viable

La primera versión funcional (producto mínimo viable) comprenderá la integración del ESP32 con los sensores de humedad, pH y temperatura; la captura y conversión de las señales; la visualización de las tres lecturas con su unidad o escala; y el almacenamiento de al menos diez registros consecutivos durante una sesión de prueba. Se contempla una carcasa sencilla y alimentación por batería para sesiones cortas. El envío inalámbrico de datos se considera una mejora opcional si no alcanza a integrarse en esta versión.

El prototipo tendrá un propósito educativo y de monitoreo preliminar. No medirá por sí solo todos los nutrientes, minerales ni la fertilidad del suelo. Para esos aspectos se necesitarían sensores específicos, pruebas de laboratorio o análisis complementarios. En investigaciones sobre agroecosistemas del Tolima se mencionan, además, el carbono orgánico y la respiración basal como indicadores de calidad y salud del suelo.

Paso 5. Requerimientos funcionales

RF1 & El sistema debe leer las variables de humedad, pH y temperatura mediante los sensores conectados al ESP32. & En una prueba de banco se muestran las tres lecturas, sin dejar campos vacíos. |
RF2 & El ESP32 debe convertir las señales recibidas en valores digitales y aplicar la calibración definida para cada sensor. & Cada lectura se presenta con su unidad o escala correspondiente. |
RF3 & El sistema debe registrar cada medición con fecha y hora y permitir consultar los datos obtenidos. & Una sesión de prueba conserva al menos diez registros consecutivos y permite revisarlos. |

Estos requerimientos corresponden a la versión inicial. La transmisión inalámbrica puede incorporarse posteriormente si no forma parte de la primera integración.

Paso 6. Requerimientos no funcionales

Los requerimientos no funcionales establecen condiciones de calidad y restricciones que debe cumplir el dispositivo para resultar útil durante su utilización en campo.


Código y atributo & Condición requerida & Verificación |

RNF1 -- Portabilidad & El conjunto debe poder transportarse manualmente por una persona y desplazarse entre puntos de una parcela. & Realizar una prueba de transporte y despliegue sin herramientas especiales. |
RNF2 -- Autonomía & El prototipo debe operar con batería, sin conexión permanente a la red eléctrica, durante una sesión de medición de al menos dos horas. & Ejecutar una prueba cronometrada y comprobar que el sistema permanece operativo durante el periodo establecido. |
RNF3 -- Protección & La carcasa debe reducir la exposición de la electrónica al polvo y a las salpicaduras durante el uso normal en campo. & Realizar una inspección visual y una prueba controlada. No se declara que el dispositivo sea impermeable. |
RNF4 -- Legibilidad y actualización & Las lecturas deben mostrarse con el nombre de la variable y su unidad o escala, con una actualización máxima de cinco segundos después de la captura. & Medir el tiempo con un cronómetro y revisar la información presentada en pantalla. |

Los valores de dos horas de autonomía y cinco segundos de actualización son metas propuestas para evaluar el prototipo; no representan resultados ya comprobados.

Paso 7. Evaluar la viabilidad de los requerimientos

Prototipo académico & Producto final |

- Integrar el ESP32 con sensores de humedad, pH y temperatura.

- Mostrar lecturas básicas y guardar un registro de prueba.

- Utilizar una carcasa sencilla y batería para sesiones cortas.

- Comparar lecturas entre suelo quemado y suelo de referencia.

- Realizar calibración trazable frente a instrumentos patrón y análisis de laboratorio.

- Desarrollar una carcasa robusta con protección ambiental certificada.

- Alcanzar autonomía extendida, conectividad estable y una plataforma de datos.

- Validar el equipo en distintos suelos, temporadas y condiciones de campo.

- Incorporar interpretación agronómica revisada por especialistas.



Evaluación general. El prototipo se considera técnicamente viable como herramienta educativa de monitoreo preliminar, siempre que se limite a las variables planteadas y se verifique su funcionamiento mediante pruebas. En cambio, su uso como instrumento de diagnóstico confiable para decisiones agrícolas requeriría calibración, validación en campo, análisis complementarios y acompañamiento de especialistas. Por tanto, no debe presentarse como diagnóstico definitivo de fertilidad ni como sustituto de los análisis de laboratorio.

Paso 8. Model Canvas

Socios clave & Universidad y docentes; agrónomos; productores rurales; proveedores de sensores; laboratorios de suelos, como el IGAC. |
Actividades clave & Diseñar y ensamblar el dispositivo; programar y calibrar; realizar pruebas en parcelas; registrar datos; capacitar y documentar. |
Recursos clave & ESP32 y sensores; carcasa y batería; software; equipo de trabajo; conocimiento técnico y acompañamiento agronómico. |
Propuesta de valor & Estación portátil y de bajo costo para observar humedad, pH y temperatura en suelos afectados por incendios y apoyar su seguimiento. |
Relación con usuarios & Acompañamiento durante la instalación; capacitación básica; soporte y mantenimiento; entrega clara de registros y explicación de las limitaciones. |
Canales & Asociaciones de productores; visitas y demostraciones en parcelas; universidad; entidades ambientales y agrícolas; medios digitales. |
Segmentos de clientes & Pequeños productores del Tolima; asociaciones campesinas; viveros y proyectos de restauración; instituciones educativas y ambientales. |
Estructura de costos & Sensores y ESP32; batería y carcasa; cableado; fabricación; calibración; transporte; mantenimiento y capacitación. |
Fuentes de ingresos & Posible venta o alquiler de equipos; servicio de monitoreo por parcela; mantenimiento y capacitación; convenios o proyectos de investigación. |

El Canvas es hipotético: la aceptación de los segmentos propuestos, la efectividad de los canales y la viabilidad de las fuentes de ingresos deben comprobarse con usuarios y aliados reales. La estructura de los nueve bloques sigue el modelo Business Model Canvas difundido por Strategyzer; el IGAC se incorpora como referente técnico para análisis complementarios.

# Consideraciones metodológicas para el uso del prototipo

Para convertir las lecturas en información útil para el territorio, se propone una secuencia de cinco etapas:

- Medir en puntos identificados de la parcela.

- Registrar los datos junto con la fecha, la hora y las condiciones climáticas locales.

- Comparar los resultados con los de un suelo testigo no quemado.

- Validar la interpretación con docentes y profesionales de agronomía.

- Utilizar la información, junto con el conocimiento local, para apoyar decisiones de manejo sostenible y recuperación.

Como principio de trabajo, ningún dato numérico aislado debe considerarse autorización suficiente para sembrar. Las decisiones deben contrastarse con el criterio de los productores locales y de especialistas.

# Impacto esperado

La estación puede facilitar la comparación entre zonas afectadas por incendios y zonas de referencia, así como el seguimiento temporal de la humedad, el pH y la temperatura. Cuando sea necesario, las mediciones deberán complementarse con análisis de nutrientes y minerales. Compartir los resultados con docentes, expertos y comunidades puede contribuir a orientar decisiones de restauración y recuperación del agroecosistema.


Hoja de ruta para la validación

Como siguientes actividades se plantean:

- Entrevistar a agricultores de la zona para priorizar sus necesidades y las variables agronómicas más relevantes.

- Calibrar los sensores y contrastar sus resultados con instrumentos estándar de laboratorio y muestras conocidas.

- Realizar una prueba piloto en una parcela rural de Ibagué o de municipios vecinos con antecedentes de incendios.

- Documentar los hallazgos y compartirlos con la comunidad educativa para mejorar el software y la estructura física del dispositivo.

Conclusión

La propuesta busca responder a una necesidad territorial concreta mediante una solución tecnológica de bajo costo y alcance académico. La estación portátil permitiría obtener y organizar mediciones preliminares de humedad, pH y temperatura en suelos afectados por incendios forestales. Su principal aporte consiste en facilitar el seguimiento y la comparación de condiciones del suelo, sin exceder las capacidades reales de los sensores incorporados. Para avanzar hacia un producto confiable será indispensable validar el dispositivo en campo, calibrar sus mediciones y complementar la información con análisis especializados y conocimiento agronómico.