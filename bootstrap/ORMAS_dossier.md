# ORMAS — Optical Race Management Assistance System

## Identificación óptica pasiva y asistencia al comité de regatas de vela ligera

**Dossier de concepto, viabilidad y propuesta de I+D**  
**Versión:** 0.1 · 16 de diciembre de 2026  
**Estado:** propuesta preliminar para discusión técnica; no constituye un producto validado.  
**Ámbito inicial:** clase Snipe; extensible a otras clases de vela ligera.

> *Low-cost, passive optical identification and AI-assisted race management for dinghy sailing.*

---

## 1. Resumen ejecutivo

Las salidas de regatas de vela ligera con flotas numerosas presentan un problema operativo recurrente: el comité puede observar que varias embarcaciones están adelantadas, pero no siempre consigue identificarlas inequívocamente mediante los números de proa o de vela. La revisión manual de vídeo ayuda, pero consume tiempo y sigue estando condicionada por la visibilidad y las oclusiones.

El proyecto ORMAS propone mejorar este procedimiento mediante **dos identificadores ópticos pasivos adheridos a la proa de cada barco —uno a babor y otro a estribor—, cámaras situadas en los extremos de la línea y software de reconocimiento, seguimiento e indexación audiovisual**. La decisión deportiva permanece en manos del oficial de regatas.

A diferencia de los sistemas de posicionamiento individual, no se pretende conocer las coordenadas precisas de toda la flota ni instalar sensores electrónicos en cada embarcación. La prioridad es identificar correctamente más barcos en menos tiempo, aportar evidencia verificable y reducir las llamadas generales evitables y el trabajo asociado a las penalizaciones de salida.

El enfoque está conceptualmente alineado con **ARMS Category 1** de World Sailing, correspondiente a sistemas de apoyo a la decisión. Las pruebas iniciales deben ejecutarse sin efecto en los resultados, siguiendo la filosofía de Category 0. El proyecto no dispone actualmente de reconocimiento oficial.

La hipótesis principal es que la lectura automatizada de un marcador diseñado para visión artificial puede superar la identificación convencional de números de proa o vela a larga distancia, sin incrementar materialmente el coste por participante. Las oclusiones no desaparecen: la comparación relevante es contra el procedimiento real del comité, no contra un sistema perfecto.

**Objetivos preliminares, no prestaciones demostradas:** flotas de 50–100 barcos, líneas de hasta 800 m, lectura de marcadores a 300–500 m, coste de dos adhesivos inferior a 5 € por barco en serie, infraestructura compartida reutilizable y funcionamiento local sin Internet.

## 2. Contexto y oportunidad

### 2.1. Problema actual

En una salida numerosa, el oficial y sus colaboradores observan la línea, cantan números de vela o proa, realizan anotaciones y, en ocasiones, revisan grabaciones realizadas desde el comité y el visor. La dificultad aumenta con la concentración de barcos en un extremo, el oleaje, las variaciones de viento, el contraluz y la superposición de cascos y velas.

Las consecuencias pueden ser:

- Llamadas generales por imposibilidad de identificar a todos los barcos relevantes.
- Tiempo perdido en reiniciar secuencias de salida y en revisar penalizaciones BFD/UFD.
- Riesgo de confundir números de vela o proa, o de no identificar a un infractor.
- Menos oportunidades de navegar durante ventanas meteorológicas limitadas.
- Mayor carga cognitiva y operativa para el comité.

No se pretende eliminar todas las llamadas generales: algunas responden a errores del procedimiento u otras razones distintas de la identificación.

### 2.2. Antecedente directo en Snipe

Pietro Fantoni describe en SnipeTonight (2 de diciembre de 2024) el uso de cámaras enfrentadas en el Mundial Snipe de Gamagori de 2005 y su utilización para comprobar números de vela en el Mundial Junior de 2024. También advierte de que los barcos ocultos pueden seguir sin identificarse [R3]. Es un testimonio publicado, no un estudio cuantitativo de rendimiento.

En marzo de 2026, Fantoni plantea en SnipeToday un estándar abierto para OCS y una versión simplificada de transpondedor [R4]. Su propuesta evidencia el interés por reducir costes y dependencia de ecosistemas propietarios. ORMAS comparte la motivación, pero apuesta por eliminar la electrónica de los barcos. El artículo incluye correcciones del fabricante Vakaros: no se debe asumir que RaceSense usa LoRa o que las regatas Snipe emplearon RTK.

### 2.3. Dimensiones de diseño

Para dimensionar la solución se adopta, exclusivamente como escenario de ingeniería, una eslora Snipe de aproximadamente 4,72 m y un factor ilustrativo de 1,5 esloras por embarcación. La longitud efectiva la determina el comité según las condiciones.

| Flota | Longitud ilustrativa |
|---:|---:|
| 30 | 212 m |
| 50 | 354 m |
| 60 | 425 m |
| 80 | 566 m |
| 100 | 708 m |

Se propone validar líneas de 200–800 m sin elementos intermedios que condicionen su instalación. En una línea recta de 800 m, un punto sobre ella queda a un máximo de 400 m del extremo más cercano; esto no garantiza que el barco sea visible desde ese extremo. Puede ser necesario observarlo desde el extremo lejano, y los barcos fuera de línea también pueden estar a mayor distancia.

## 3. Marco deportivo y normativo: ARMS

### 3.1. World Sailing

La denominación oficial es **Augmented Race Management Systems (ARMS)**, no AMDR. World Sailing ha establecido un marco de reconocimiento mediante su Policy D12 [R1, R2]. La página oficial describe las siguientes categorías para 2026:

| Categoría | Finalidad | Uso de resultados |
|---|---|---|
| 0 | Ensayos y evaluación | No determinan cumplimiento ni resultados deportivos. |
| 1 | Apoyo a las decisiones de los oficiales | Información en tiempo real y evidencias; la autoridad permanece en los oficiales. |
| 2 | Determinación automatizada de funciones autorizadas | Puede ser determinante para funciones concretas; requiere las adaptaciones reglamentarias correspondientes. |

El marco se dirige a clases olímpicas y organizadores de sus eventos. Su aplicación formal a Snipe u otras clases no debe presuponerse. La página oficial recoge, entre otros, sistemas de Vakaros reconocidos en categorías 0 y 1 y modelos en evaluación para categoría 2. Por tanto, ORMAS no es intrínsecamente una categoría normativa diferente de RaceSense: es una alternativa de arquitectura, coste y alcance funcional.

**Posicionamiento propuesto:** ensayos en modo sombra, inspirados en Category 0, y evolución hacia un sistema de asistencia alineado con Category 1. Consultar a World Sailing (technical@sailing.org), federación nacional, SCIRA y organizador antes de su uso oficial. No utilizar el sello ni afirmar reconocimiento sin autorización.

### 3.2. Reglas de Regatas a Vela 2025–2028

| Regla / concepto | Implicación para ORMAS |
|---|---|
| Definición de Salir (*Start*) | Es relevante el casco, no solo el marcador o la proa; el instante y el lado de la línea importan. |
| 29.1 — Llamada individual | Facilitar la identificación de los barcos relevantes. La señal reglamentaria corresponde al comité. |
| 29.2 — Llamada general | La imposibilidad de identificar las embarcaciones adelantadas o afectadas por la regla 30 es una de las circunstancias previstas, no la única. |
| 30.1 — Bandera I | La identificación puede ayudar, pero comprobar la corrección del recorrido requiere información adicional. |
| 30.2 — Bandera Z | Requiere valorar la presencia del casco en el triángulo durante el último minuto. |
| 30.3 — Bandera U (UFD) | Identificación de posibles infractores durante el último minuto, con las particularidades de la regla. |
| 30.4 — Bandera negra (BFD) | Identificación durante el último minuto y gestión posterior de números de vela cuando corresponda. |

Fuentes: [R5, R6]. UFD y BFD no equivalen a estar pasado justo en el instante de salida. La geometría del triángulo y las consecuencias de una llamada general, aplazamiento o abandono se rigen por cada regla. ORMAS no asignará automáticamente códigos de puntuación.

En el caso de la bandera negra, el registro indexado por barco puede facilitar la revisión y preparación de la lista, pero el comité conserva la responsabilidad de aplicar las reglas y realizar las señales correspondientes.

### 3.3. Reglas de clase y condiciones de uso

Consultar la edición vigente de las reglas Snipe [R7], los requisitos de números de proa, publicidad y materiales adhesivos, el anuncio e instrucciones de regata. Los marcadores no deben cubrir números obligatorios ni alterar el casco o aportar ventaja táctica. La ausencia de electrónica simplifica el debate, pero no exime de comprobar la autorización de los adhesivos y su instalación.

## 4. Propuesta de valor y principios

1. **Augment, not replace:** asistir al comité, no sustituir su criterio.
2. **Zero onboard electronics:** dos identificadores pasivos por barco, sin alimentación, firmware ni radio.
3. **Evidence first:** cada identidad sugerida debe poder verificarse sobre la imagen original.
4. **Better than today:** medir el incremento frente al procedimiento tradicional, no exigir cobertura imposible.
5. **Affordable by design:** concentrar el coste en infraestructura reutilizable del club.
6. **Fail visibly:** distinguir falta de evidencia, marcador no leído, identidad dudosa y confirmación; nunca interpretar la ausencia de identificación como salida correcta.
7. **Operational simplicity:** funcionar localmente, sin comunicaciones con competidores ni cambios en el procedimiento reglamentario.

### 4.1. Qué se pretende resolver

| Función | MVP | Evolución |
|---|---|---|
| Detectar que un casco está adelantado | Oficial | Sugerencia visual del sistema, con calibración validada. |
| Identificar la embarcación | Decodificación óptica + revisión | Seguimiento y fusión de ambas cámaras. |
| Recuperar evidencias | Vídeo indexado por identidad y tiempo | Recuperación automática de candidatos. |
| Determinar infracción y señal | Oficial | Permanece en el oficial. |

No se pretende inicialmente: navegación táctica, seguimiento de toda la manga, coordenadas geográficas de la flota, medición centimétrica certificada, comunicación de OCS a los participantes, detección automática de todas las infracciones ni sustitución del equipo humano.

### 4.2. Ejemplo de impacto

Escenario hipotético: 70 barcos, ocho adelantados, cinco identificados con el método tradicional. Si ORMAS permite identificar los tres restantes correctamente y a tiempo, una llamada general motivada exclusivamente por falta de identificación podría resultar evitable. La tasa de identificación pasaría del 62,5 % al 100 % en esa salida. No implica que ocurra en todas las salidas.

Si en un campeonato se evitan cinco repeticiones de diez minutos, se recuperan 50 minutos de ventana deportiva. Son cifras ilustrativas, no resultados del proyecto. El tiempo real por repetición y por revisión BFD se medirá en el piloto.

## 5. Alternativas evaluadas y evolución del concepto

| Tecnología | Atractivo | Limitación principal / decisión |
|---|---|---|
| GNSS RTK/DGNSS individual | Posición de alta precisión, independiente de longitud de línea | Electrónica, energía y coste por barco; referencia comparativa, no arquitectura elegida. |
| Galileo HAS | Correcciones satelitales sin base local propia | Precisión y convergencia relativas no demostradas para OCS; no elimina electrónica. |
| RFID pasivo/activo | Identificación económica y experiencia en cronometraje | Alcance y ausencia de un arco físico seguro en el agua. Despriorizar. |
| UWB / Bluetooth Channel Sounding | Medición de distancias entre nodos cercanos | Alcance, geometría, oclusión RF y escalabilidad; no equivale a posicionar a 800 m. |
| Red cooperativa Bluetooth | Aprovecha proximidad entre barcos | Medidas distribuidas, rigidez geométrica, sincronización y mantenimiento; complejidad excesiva para el objetivo. |
| Radar / barreras ópticas | Infraestructura centralizada | Resolución angular, alineación y asociación de blancos; no elimina ambigüedades. |
| Drones | Observación desde otros ángulos | Autonomía, regulación, operación y cobertura; posible auxiliar experimental, fuera del MVP. |
| Cámaras + identificación pasiva | Coste incremental bajo, evidencia visual y ausencia de electrónica en flota | Lectura a larga distancia y oclusión; línea prioritaria de I+D. |

RaceSense utiliza posicionamiento GNSS de los barcos y referencias de línea; Vakaros comunica mejoras de precisión mediante DGNSS en ensayos internos [R8, R9]. No se compara una precisión GNSS declarada con una precisión óptica todavía inexistente. La diferenciación de ORMAS reside en reducir equipamiento individual y centrarse en la identificación y la revisión.

## 6. Identificador óptico especializado (Optical Tag)

### 6.1. Diseño candidato

- Dos adhesivos con la misma identidad lógica, uno por banda, en la zona de proa; opcionalmente codificar la banda para ayudar al seguimiento.
- Formatos experimentales: 30 × 30 cm y 60 × 20 cm; comprobar dimensiones reales utilizables sobre el casco, curvatura y compatibilidad con numeración de proa.
- Alto contraste y bloques de gran tamaño, con redundancia y orientación inequívoca; valorar impresión monocroma, color y materiales mates.
- Identificador de evento de 1 a 100, asociado al número de vela, número de proa y registro de inscripción. Espacio de 128–256 identidades para permitir reservas.
- Material marino removible, resistente a humedad, UV y limpieza; sin desprendimiento ni residuos relevantes.
- Sin batería, sin electrónica y sin datos personales impresos innecesariamente.

100 identidades requieren al menos 7 bits de información útil, pero un código operativo necesita estructura de detección, orientación y protección frente a errores. El diseño debe maximizar la separación entre códigos válidos y rechazar decodificaciones ambiguas. No basta con imprimir siete barras binarias.

### 6.2. Tecnologías a comparar

| Alternativa | Aportación | Incertidumbre |
|---|---|---|
| NaviLens | Identificación visual rápida, en movimiento y desde distintos ángulos; experiencia industrial de señalética. | SDK/licencias, píxeles mínimos, rendimiento marítimo, tamaño de marcador y acceso a motor de detección. |
| AprilTag 3 | Biblioteca abierta, identificación y esquinas del marcador; útil como baseline reproducible. | Resolución mínima y degradación con perspectiva, curvatura y oclusión. |
| ArUco | Integración directa con OpenCV, generación de diccionarios y detección. | Rendimiento real con marcadores pequeños en imagen y falsos positivos. |
| Código náutico específico | Baja densidad informativa; optimización conjunta de geometría, impresión y algoritmo. | Necesidad de diseñar, validar y mantener un nuevo diccionario y detector. |
| OCR de números existentes | Sin adhesivos adicionales; baseline de comparación. | Confusiones entre dígitos, orientación, ocultación y tamaño. |

NaviLens anuncia lectura superior a 30 m proporcional al tamaño del código [R10]. Una referencia independiente de 2019 recoge una prueba con tarjeta de cinco pulgadas leída desde aproximadamente 12 m y capacidad de detección múltiple [R11]. Estas cifras no demuestran lectura a 400 m en mar. La Universidad de Alicante y Neosistec han colaborado en el desarrollo de esta tecnología [R12, R13]. AprilTag y ArUco disponen de implementaciones accesibles [R14–R16].

No se asume que un código propio supere a NaviLens ni que su licencia permita uso industrial gratuito. Solicitar colaboración, condiciones de SDK, acceso offline y métricas de calidad antes de comprometerse con una implementación.

## 7. Viabilidad óptica y limitaciones físicas

Para una cámara con resolución horizontal N = 3.840 píxeles, campo de visión horizontal F y distancia d, el ancho de escena ideal es `2 × d × tan(F/2)`. Un marcador frontal de anchura w ocupa aproximadamente `N × w / ancho_de_escena` píxeles.

| Distancia | 30 cm, F=10° | 30 cm, F=5° | 30 cm, F=2° |
|---:|---:|---:|---:|
| 100 m | 66 px | 132 px | 330 px |
| 200 m | 33 px | 66 px | 165 px |
| 300 m | 22 px | 44 px | 110 px |
| 400 m | 16 px | 33 px | 82 px |
| 500 m | 13 px | 26 px | 66 px |
| 800 m | 8 px | 16 px | 41 px |

A 400 m, el campo horizontal de 2° cubre unos 14 m y el de 10° unos 70 m. Un marcador rectangular de 60 × 20 cm puede mejorar la resolución horizontal, pero la dimensión vertical menor puede limitar la lectura de un código bidimensional. El ángulo oblicuo reduce la anchura proyectada aproximadamente con el coseno del ángulo en un modelo plano ideal; a 60° se pierde alrededor de la mitad.

**Un número de píxeles calculado no constituye una distancia de lectura demostrada.** Influyen resolución efectiva, sensor, lente, enfoque, compresión, velocidad de obturación, contraste, reflejos, bruma, turbulencia, curvatura y vibración. Una focal estrecha aumenta la dificultad de mantener la línea y su entorno en el encuadre. Las cámaras panorámica y teleobjetivo pueden complementarse, si la prueba demuestra que una sola óptica por extremo no basta.

### 7.1. Oclusiones: limitación heredada, no nueva

Las cámaras situadas en los extremos reproducen perspectivas similares a las de los oficiales. Un casco puede estar oculto por otro casco, velas, tripulación u oleaje. La IA no puede confirmar una infracción cuya evidencia nunca fue capturada.

Se propone mitigar mediante observación desde ambos extremos, identificación durante la aproximación, seguimiento entre fotogramas, reidentificación al reaparecer el marcador y conservación de candidatos sin identificación. Una asociación inferida durante una oclusión debe distinguirse de una lectura directa. Si la identidad es dudosa, el sistema debe abstenerse de asignarla.

La métrica clave es cuántos infractores adicionales puede identificar el sistema respecto al comité, no cuántos barcos de toda la flota logra rastrear continuamente. El porcentaje de infractores visibles en al menos una vista constituye una cota experimental de lo que puede recuperar el método óptico directo.

## 8. Arquitectura de referencia

```mermaid
flowchart TD
  B[Flota: dos adhesivos por barco] -->|Observación óptica| C[Cámara comité]
  B -->|Observación óptica| V[Cámara visor]
  C --> EC[Captura y grabación local]
  V --> EV[Captura y grabación local]
  EC --> S[Motor de identificación y evidencias]
  EV -->|Enlace local: eventos y recortes| S
  R[Registro de inscripciones e IDs] --> S
  T[Marca temporal de señales oficiales] --> S
  S --> UI[Aplicación del comité]
  UI --> O[Oficial: revisión y decisión]
```

### 8.1. Infraestructura en el agua

| Elemento | Función |
|---|---|
| Estación comité | Cámara 4K, teleobjetivo real, soporte estable, grabación local, alimentación y procesamiento central. |
| Estación visor | Cámara equivalente, grabación local, reloj sincronizado y, para uso inmediato, enlace con el comité. |
| Referencias visuales | Punto oficial de cada extremo y, si procede, marcador fijo de calibración con desplazamiento conocido. |
| Servidor local | Portátil/mini PC, SSD y GPU si el rendimiento lo requiere. |
| Tablet o pantalla | Interfaz de revisión, búsqueda y confirmación. |
| Red privada opcional | Conexión entre las dos estaciones, no entre los barcos de la flota. |

Se presupone disponibilidad de barco de comité y plataforma o barco visor apropiado. Si el extremo es una baliza sin embarcación, instalar una cámara exige resolver montaje, alimentación, estabilización y recuperación segura; no es una infraestructura gratuita. El sistema no debe interferir con el personal ni con el punto oficial de observación.

### 8.2. Captura y sincronización

- Vídeo original local en ambas estaciones, idealmente 4K a 30–60 fps según óptica y equipo; obturación suficientemente rápida y exposición ajustable.
- Marcar el instante real de las señales visuales oficiales, utilizando registro del comité, vídeo de referencia o un mecanismo validado. No asumir que una señal acústica recibida a distancia es simultánea ni que el reloj programado reproduce siempre la señal real.
- Reloj común GNSS/PPS o sincronización local medida; objetivo exploratorio de error entre cámaras inferior a un fotograma (33 ms a 30 fps), no exigencia de precisión centimétrica para el MVP.
- Grabación circular desde, por ejemplo, tres minutos antes de la salida hasta un minuto después, conservando el último minuto completo para UFD/BFD y ampliando si se repiten secuencias.
- Si falla el enlace, cada estación conserva el original. La evidencia del visor puede integrarse después; el modo degradado debe quedar explícito.

Una cámara mirando a lo largo de la línea solo permite utilizar una separación proyectiva fiable si su centro óptico está alineado con el plano vertical oficial o se compensa su desplazamiento. Calibrar óptica, posición y orientación; una simple línea dibujada en pantalla no es una prueba geométrica suficiente. Para el MVP de identificación, la interpretación de la infracción queda en manos del oficial.

### 8.3. Comunicaciones y colaboración Cisco

Para la primera PoC no se necesita red: se graban dos vídeos y se combinan después. Para asistencia en tiempo real se propone un enlace privado punto a punto, con antenas adecuadas, línea de visión, alimentación y pruebas de propagación marítima. Puede utilizarse Wi-Fi outdoor o radio equivalente conforme a normativa local. Cisco podría aportar diseño RF, análisis de cobertura, seguridad, medición de disponibilidad y equipos de préstamo.

No es necesario transmitir vídeo 4K íntegro de forma continua: se pueden enviar ID, tiempo, confianza, recorte de evidencia y estado de estación, preservando el original en el visor. La red deberá garantizar prioridad a eventos, recuperar datos tras desconexión y presentar las pérdidas. El procesamiento local en el visor se añade solo cuando el MVP requiera baja latencia. Internet y nube no son dependencias operativas.

Ejemplo de almacenamiento: dos cámaras a 25 Mbit/s cada una generan unos 375 MB por minuto en conjunto, o 1,5 GB por cuatro minutos. Un vídeo de jornada completa de ocho horas ocuparía aproximadamente 180 GB. Es una hipótesis de bitrate; dimensionar almacenamiento y copia según pruebas reales.

## 9. Software y operación del comité

### 9.1. Componentes

| Componente | Responsabilidad / candidato tecnológico |
|---|---|
| Registro de flota | Importación CSV, asignación de códigos y control de duplicados. |
| Captura e ingestión | FFmpeg/OpenCV; almacenamiento del vídeo original y metadatos de cámara. |
| Optical Recognition Engine | NaviLens si hay SDK, AprilTag, ArUco, OCR y código propio si procede. |
| Tracking Engine | Seguimiento temporal, reidentificación, gestión de identidades inciertas; evaluar ByteTrack u otros algoritmos después del detector básico. |
| Event Recorder | Asociación de eventos, señales, secuencias y marcas temporales. |
| Evidence Service | Fotogramas, clips, recortes y trazabilidad hasta original; exportación. |
| Backend | Python/FastAPI, SQLite local inicialmente. |
| Frontend | React/TypeScript, interfaz tablet-first o portátil del comité. |

La IA de aprendizaje profundo no es imprescindible para empezar: un detector de marcadores determinista puede resolver el primer objetivo. La IA puede incorporarse para detectar cascos, seguimiento o recuperación de identidades, con evaluación de errores independiente.

### 9.2. Flujo de usuario

1. Importar inscritos y asignar pares de adhesivos; verificar código y número de vela antes de salir al agua.
2. Colocar cámaras y comprobar encuadre, grabación, reloj y, si existe, enlace.
3. Abrir la secuencia de salida, guardar señales y empezar la captura de evidencias.
4. El oficial observa la línea y puede marcar una zona, un instante o un barco sospechoso. El sistema propone identidades visibles y recortes asociados.
5. El comité consulta o confirma los IDs; realiza la señal reglamentaria con la información que tenga disponible, sin retrasarla esperando al software.
6. Buscar barcos o revisar el último minuto de la secuencia cuando corresponda, especialmente con bandera U o negra.
7. Cerrar el intento, guardar evidencias y preparar la siguiente salida.

Estados de identidad propuestos: **lectura directa**, **identidad inferida por seguimiento**, **dudosa**, **no identificada** y **confirmada por oficial**. El estado de identificación es distinto del estado deportivo OCS/BFD/UFD. No mostrar un barco como correcto por el mero hecho de no aparecer en una lista.

### 9.3. Evidencias y protección de datos

Conservar identificador de evento, secuencia, cámara, instante, ID y fuente de identidad, confianza, recorte y enlace al original. Registrar confirmaciones, cambios y versión del algoritmo. Mantener el original sin sobreescritura; considerar hashes y exportación verificable. Definir accesos, plazo de conservación, información a participantes y tratamiento de imágenes con la organización y su responsable de protección de datos. No publicar automáticamente vídeos ni listas de sospechosos.

## 10. Estado del arte: artículos, pruebas de concepto y propiedad industrial

| Referencia | Qué aporta | Qué no demuestra |
|---|---|---|
| SnipeTonight, Fantoni (2024) [R3] | Experiencia con cámaras enfrentadas en 2005 y 2024; limitación por barcos ocultos. | Rendimiento cuantitativo de identificación automática. |
| SnipeToday, Fantoni (2026) [R4] | Demanda de alternativas abiertas y asequibles a los sistemas electrónicos. | Aprobación de SCIRA de un estándar o de ORMAS. |
| NaviLens [R10–R13] | Marcadores pasivos de lectura remota y colaboración tecnológica cercana. | Decodificación a 300–500 m desde plataforma marítima. |
| Brown University, *Boats from broadcast video* (2026) [R17, R18] | PoC académica de visión artificial sobre vídeo de regata, con estimación de pose de cámara y geometría de barcos. | Identidad persistente de 100 barcos ni detección OCS validada. |
| *Artificial-intelligence robot umpires in sailing race* (2022) [R19] | Investigación de visión, drones y procesamiento edge para apoyo a oficiales. | Solución equivalente a ORMAS o lectura de identificadores a larga distancia. |
| US20250172398A1 (2025) [R20] | Solicitud de patente sobre gestión de regatas, plano de salida y detección/identificación mediante sensores. | Viabilidad operativa y libertad de explotación. |
| US20260024342A1 (2026) [R21] | Solicitud de patente sobre gestión de regatas basada en cámaras/drones y análisis de vídeo. | Producto comercial validado ni cobertura sobre nuestra implementación concreta. |

La PoC de Brown declara 172 fotogramas de prueba resueltos, error mediano de reproyección de 3,88 píxeles y 416 fotogramas de entrenamiento etiquetados. Se entrenó sobre una retransmisión concreta y no resuelve directamente la identidad temporal. Los errores en píxeles no equivalen a precisión centimétrica en el agua [R17]. Su valor es demostrar técnicas reutilizables para la evolución geométrica, no validar nuestro producto.

No se ha identificado en las referencias revisadas un sistema públicamente documentado que combine los dos adhesivos de proa, óptica de largo alcance, identificación automática y validación de asistencia a salidas con 50–100 barcos. La búsqueda no es exhaustiva y no permite afirmar novedad patentable ni ausencia de proyectos privados. Revisar familias de patentes, reivindicaciones, jurisdicción, licencias y libertad de operación antes de comercializar.

## 11. Plan de prueba de concepto (PoC)

### 11.1. Hipótesis a contrastar

- **H1 — Identificación:** un marcador pasivo especialmente diseñado ofrece una mayor tasa de identificación correcta que los números de proa o vela leídos sobre las mismas imágenes, especialmente a larga distancia.
- **H2 — Visibilidad:** existe un porcentaje suficiente de infractores visibles en al menos una cámara para que la mejora de H1 tenga utilidad deportiva.
- **H3 — Operación:** la automatización permite recuperar identidades y evidencias antes que la revisión manual, sin añadir una carga excesiva al comité.
- **H4 — Economía:** el coste incremental por barco es bajo y la infraestructura se reutiliza sin despliegue complejo.

### 11.2. Fases y puertas de decisión

| Fase | Experimento | Entregable / criterio de continuación |
|---|---|---|
| P0 — Visibilidad | Revisar filmaciones existentes de salidas de 50 o más barcos desde ambos extremos, si están disponibles. | Estimar proas/cascos visibles, oclusiones y posibilidades reales de identificación adicional. Si no existen grabaciones adecuadas, obtenerlas antes de sacar conclusiones. |
| P1 — Óptica en tierra | Impresión de varios marcadores; cámaras y focales distintas; pruebas a 50, 100, 200, 300, 400 y 500 m. | Curvas de tasa de lectura y error por tamaño en píxeles, distancia y ángulo; selección de dos candidatos. |
| P2 — Un Snipe en el agua | Adhesivos en ambas bandas; diferentes amuras, escora, velocidad, contraluz, mar y movimiento de plataforma. | Demostrar lectura inequívoca en condiciones representativas; identificar el alcance operativo real y la facilidad de instalación. |
| P3 — Pequeña flota | 5–10 barcos; ambos extremos; cruces simultáneos, oclusiones y seguimiento. | Comparar OCR, marcadores y lectura humana; reproducir búsquedas y revisión indexada. |
| P4 — Piloto en modo sombra | 50–100 barcos; salidas reales con método convencional y sistema paralelo. | Medir mejora frente al comité, identificación incorrecta, latencia, cobertura y carga operativa; no alterar resultados oficiales. |
| P5 — Asistencia operativa | Validación de enlace y UI en tiempo real; autorización correspondiente y formación. | Evaluar utilidad en llamadas individuales/generales y gestión BFD/UFD, con decisión humana. |

No comprar infraestructura definitiva antes de completar P1–P2. Si el alcance real resulta insuficiente, evaluar tamaño de marcador, óptica y cobertura antes de aumentar la complejidad algorítmica. Si las oclusiones hacen inviable una mejora relevante, detener o limitar el proyecto a revisión audiovisual indexada.

### 11.3. Matriz experimental para marcadores

| Variable | Valores de partida |
|---|---|
| Formato | NaviLens (si accesible), AprilTag, ArUco, código simplificado, números de proa tradicionales. |
| Dimensiones | 20 × 20, 30 × 30 y 60 × 20 cm; otras según espacio y material. |
| Distancia | 50–500 m; 800 m como ensayo adicional, no criterio obligatorio de lectura individual. |
| Ángulo de observación | 0°, 30°, 45°, 60° y otros representativos de proa. |
| Cámara | Móvil como baseline, 4K con zoom óptico, óptica de focal estrecha si disponible. |
| Movimiento | Estático, navegación, virada, escora, movimiento de cámara. |
| Ambiente | Diferentes iluminaciones, contraluz, reflejos, humedad, viento y oleaje. |
| Métricas | Lectura correcta, no lectura, lectura errónea, tiempo hasta primera lectura, píxeles efectivos y disponibilidad. |

Registrar modelos de cámaras y ópticas, parámetros de exposición, distancias verificadas, ángulos, dimensiones, condiciones y software utilizado. Conservar vídeos para repetir experimentos sin volver al agua. No seleccionar únicamente fotogramas favorables. Etiquetar resultados por distancia y escenario, y separar salidas de entrenamiento y evaluación si se incorporan modelos de IA.

### 11.4. Baseline y diseño del piloto

Evaluar cada salida con tres vías: A) método ordinario del comité; B) revisión humana del mismo vídeo, incluyendo números tradicionales; C) revisión asistida por ORMAS. Esto permite separar la aportación de las cámaras de la del marcador y del software. Cuando sea posible, realizar evaluaciones independientes y ciegas respecto a los otros resultados.

Establecer una referencia independiente mediante consenso de oficiales y vídeo adicional, o instrumentación de referencia en un subconjunto de barcos. Clasificar como indeterminados los casos sin verdad de referencia suficiente. No tratar los resultados del comité como verdad infalible ni los del algoritmo como evidencia de sí mismos. Medir tanto sobre los infractores confirmados como sobre la flota evaluable, y publicar la proporción de casos no evaluables.

Registrar las causas de cada llamada general. En modo sombra, estimar cuáles podrían haberse evitado si las identificaciones adicionales hubieran estado disponibles antes de la decisión; no atribuir reducciones causales a ORMAS hasta un piloto autorizado de uso efectivo. Las reglas y la decisión del comité prevalecen siempre.

## 12. Indicadores de éxito y criterios preliminares

| KPI | Definición / propuesta |
|---|---|
| Recall de identificación | Infractores confirmados correctamente identificados / total de infractores confirmados evaluables. |
| Precisión de identificación | Identificaciones correctas / identificaciones emitidas; publicar también el número de falsas atribuciones. |
| Mejora de identificación | Diferencia en puntos porcentuales respecto al procedimiento tradicional sobre los mismos casos. Objetivo de investigación: +20 pp. |
| Cobertura visual | Proporción de infractores confirmados visibles desde al menos una cámara, por distancia y condición. |
| Tiempo hasta identificación | Desde la señal o solicitud de revisión hasta disponer de una identidad verificable. Mediana y percentil 95. |
| Disponibilidad inmediata | Proporción de identidades útiles disponibles antes de la decisión del comité; objetivo exploratorio de 1–2 s para sugerencias en modo operativo, sujeto al protocolo del oficial. |
| Recuperación tras oclusión | Identidades correctamente recuperadas / oclusiones temporales evaluables. |
| Llamadas generales | Número y causa; separar las potencialmente evitables en sombra de las observadas en operación autorizada. |
| Tiempo de gestión BFD/UFD | Tiempo de revisión y preparación de lista frente al método habitual. |
| Fiabilidad operativa | Grabaciones completas, pérdida de sincronía, fallos de cámara/red y disponibilidad de evidencias. |
| Preparación | Tiempo de montaje y verificación, con objetivo de aproximarse a 10 minutos en una instalación madura y previamente equipada. |
| Coste incremental | Coste real de dos adhesivos, repuestos y distribución por barco. |

La mejora de recall no debe comprarse a costa de atribuir infracciones a barcos incorrectos. Como criterio preliminar, exigir que no se observe incremento de falsas atribuciones en la muestra piloto frente al método convencional; reportar tamaños de muestra e intervalos de incertidumbre. Cero errores observados no demuestra riesgo cero: por ejemplo, con 300 identificaciones independientes y ningún error, una aproximación del límite superior unilateral del 95 % es del 1 % (regla de tres). En la práctica, los errores pueden correlacionarse por salida o condición.

## 13. Costes e infraestructura necesaria

**Naturaleza de las cifras:** estimaciones de planificación en euros, no ofertas comerciales ni precios verificados de proveedores. Los importes se expresan sin IVA, mano de obra de I+D, licencias específicas, embarcaciones ni personal de regata. Se supone acceso a equipos convencionales del club cuando se indica. No se garantiza el objetivo de coste hasta seleccionar óptica y validar materiales.

### 13.1. PoC inicial: demostrar lectura, no construir un sistema completo

| Elemento | Cantidad | Estimación (€) |
|---|---:|---:|
| Impresión de marcadores y materiales de prueba | Lote | 30–80 |
| Cámara 4K y teleobjetivo (préstamo o alquiler puntual) | 1 | 0–350 |
| Soporte, protección y accesorios | 1 | 50–150 |
| Memorias, cables, almacenamiento auxiliar | Lote | 30–80 |
| Referencias de distancia y consumibles | Lote | 20–60 |
| **Total incremental** | | **130–720** |

Se presupone portátil existente y, para pruebas en agua, acceso a un Snipe y plataforma de observación. Si no hay equipo en préstamo o alquiler económico, el coste sube. El estudio preliminar de filmaciones existentes puede realizarse con coste material prácticamente nulo, pero requiere horas de revisión y permiso de acceso.

### 13.2. Piloto de dos cámaras: grabación local y revisión posterior

| Elemento | Cantidad | Estimación unitaria (€) | Subtotal (€) |
|---|---:|---:|---:|
| Cámara 4K y óptica zoom/teleobjetivo | 2 | 400–900 | 800–1.800 |
| Soporte y protección marítima | 2 | 100–250 | 200–500 |
| Alimentación autónoma y cableado | 2 | 60–150 | 120–300 |
| Captura/registro temporal y almacenamiento local | 2 | 75–175 | 150–350 |
| Equipo de procesamiento y visualización | 1 | 0–700 | 0–700 |
| Calibración y accesorios | Lote | — | 50–150 |
| **Infraestructura reutilizable** | | | **1.320–3.800** |
| Adhesivos de prueba para 60 barcos | 60 pares | 3–8 | 180–480 |
| **Total material piloto (60 barcos)** | | | **1.500–4.280** |

El rango de cámara/óptica es una hipótesis de compra de gama accesible o segunda mano; podría ser insuficiente para las focales, estabilización y calidad necesarias. Se recomienda probar o alquilar antes de elegir. Se supone que el equipo de cómputo puede reutilizarse; no se presupone que una GPU esté incluida en el coste mínimo.

### 13.3. Sistema candidato para asistencia en tiempo real

| Infraestructura adicional sobre el piloto | Estimación (€) |
|---|---:|
| Enlace punto a punto entre comité y visor | 250–700 |
| Procesamiento local adicional en visor | 250–600 |
| Mejora de sincronización, montaje y repuestos | 150–400 |
| **Incremento de infraestructura** | **650–1.700** |
| **Infraestructura reutilizable total** | **1.970–5.500** |

Cisco podría reducir el coste inicial mediante préstamo de equipos, ingeniería de red y pruebas. No es una aportación confirmada. Una óptica profesional, estabilización activa, segunda cámara por extremo o plataforma especial pueden elevar sustancialmente la inversión. El objetivo previo de infraestructura de 1.000 € se considera aspiracional y no está respaldado por estas estimaciones si hay que comprar todo el equipo.

### 13.4. Coste incremental por barco

| Concepto | Objetivo en serie (€ por barco) |
|---|---:|
| Dos adhesivos impresos | 2–3 |
| Acabado resistente al agua y material de fijación | 0,50–1,00 |
| Identificación, embalaje y distribución básica | 0,50–1,00 |
| **Total objetivo** | **3–5** |

El coste puede ser superior en muestras y lotes cortos. No se incluye una hipotética licencia de NaviLens u otra tecnología. Se deberá medir el coste por evento si los adhesivos no son reutilizables, así como repuestos por desprendimiento o deterioro. El objetivo inferior a 5 € requiere cotizaciones de impresión y pruebas de durabilidad.

### 13.5. Escenarios de escala

Con una infraestructura ilustrativa de 3.000 € y adhesivos de 5 € por barco:

| Flota | Adhesivos | Inversión material inicial | Equivalente por barco (primera utilización) |
|---:|---:|---:|---:|
| 30 | 150 € | 3.150 € | 105 € |
| 50 | 250 € | 3.250 € | 65 € |
| 60 | 300 € | 3.300 € | 55 € |
| 100 | 500 € | 3.500 € | 35 € |

Para 60 barcos y diez eventos, suponiendo infraestructura reutilizada, adhesivos nuevos cada vez y sin mantenimiento ni personal, el coste material medio sería `3.000 / 10 + 60 × 5 = 600 € por evento`, equivalente a 10 € por barco-evento. No es un precio de venta ni un cálculo completo de coste de propiedad.

Comparación ilustrativa: el artículo de Fantoni de marzo de 2026 cita un alquiler RaceSense de 35 USD por día en el Don Q de 2026 [R4]. Es una tarifa de un evento concreto, no un precio universal. ORMAS no ofrece las mismas funcionalidades ni un nivel de precisión validado; no debe interpretarse una comparación de costes como equivalencia funcional.

### 13.6. Costes no incluidos y modelo de explotación

Desarrollo y etiquetado de datos; asesoramiento óptico; licencias/SDK; seguridad y mantenimiento; pruebas en agua y seguros; comunicaciones; reposición; calibración; formación; soporte a eventos; impuestos; protección de datos y reconocimiento si corresponde. Separar CAPEX (infraestructura) de OPEX (adhesivos, mantenimiento, horas y transporte). Como esquema inicial, un club, federación territorial o agrupación de clubes podría adquirir y compartir el kit, amortizándolo durante varias temporadas. No se presupone un número de eventos garantizado.

## 14. Roadmap funcional orientativo

| Incremento | Alcance | Condición de entrada |
|---|---|---|
| v0.1 | Evaluación de visibilidad y decodificación óptica a distancia. | Materiales y vídeos disponibles. |
| v0.2 | Detector reproducible sobre vídeos y comparación OCR/marcadores. | H1 y H2 con indicios favorables. |
| v0.3 | Registro de inscritos, vídeo indexado y evidencias consultables. | Lecturas fiables sobre vídeos. |
| v0.4 | Identificación en tiempo real y seguimiento de identidades. | Latencia y errores aceptables. |
| v0.5 | Integración y sincronización de ambos extremos, red privada y modo degradado. | Prueba de utilidad con pequeñas flotas. |
| v0.6 | Piloto con flota numerosa en modo sombra; evaluación operativa. | Preparación, seguridad y protocolo de pruebas. |
| v0.7 | Candidatos OCS y apoyo a revisión UFD/BFD, sin automatizar decisiones. | Geometría y trazabilidad validadas; scope acordado. |
| v1.0 | Asistencia operativa autorizada y paquete de despliegue reproducible. | Validación comparativa, aceptación del comité y autorizaciones. |

No se fija todavía calendario ni esfuerzo de desarrollo; dependerá de resultados de PoC y disponibilidad de colaboradores. Cada incremento debe tener pruebas de regresión, datasets de referencia y criterios de aceptación explícitos.

## 15. Colaboración y reparto de capacidades

| Actor potencial | Contribución |
|---|---|
| Equipo promotor / ITI | Diseño de producto, arquitectura, visión artificial, software, métricas, simulación y validación. |
| Personal Cisco | Diseño del enlace entre extremos, edge computing, seguridad, medición RF y robustez operativa. |
| NaviLens / Neosistec | Evaluación de su tecnología, diseño de código y acceso a SDK/licencias. |
| Universidad de Alicante — MVRLab | Investigación de identificación visual, robustez geométrica y diseño de marcadores. |
| Clubes y oficiales de regata | Requisitos, filmaciones, escenarios, pilotos y evaluación del valor operativo. |
| SCIRA / federaciones | Reglas de clase, compatibilidad del equipamiento, difusión y posible estandarización. |
| World Sailing | Orientación sobre ARMS y proceso de reconocimiento, cuando proceda. |

Son colaboradores potenciales, no acuerdos existentes. Añadir un perfil de óptica y captura de vídeo de largo alcance antes de comprometer hardware definitivo.

### 15.1. Preguntas para una primera reunión con NaviLens y MVRLab

1. ¿Cuál es la resolución mínima efectiva por marcador y por celda para decodificar con una tasa de error conocida?
2. ¿Se puede ajustar el código a 100–256 identidades y a un formato rectangular adaptado a proa?
3. ¿Qué ocurre con perspectiva, curvatura, movimiento, desenfoque y oclusión parcial? ¿Qué confianza devuelve el detector?
4. ¿Existe SDK local para vídeo 4K en Linux/Python/C++, con salida de ID, coordenadas y calidad, sin Internet?
5. ¿Es razonable investigar 300–500 m con ópticas adecuadas? ¿Qué equipo recomendarían para la PoC?
6. ¿Qué licencias, condiciones de colaboración o restricciones comerciales se aplicarían?

### 15.2. Preguntas para una primera reunión con Cisco

1. ¿Qué arquitectura punto a punto permite conectar dos estaciones móviles separadas hasta 800 m en entorno marítimo?
2. ¿Cómo gestionar disponibilidad, latencia, prioridad de mensajes, seguridad y recuperación de pérdida de enlace?
3. ¿Podemos evitar transportar vídeo completo mediante procesamiento local y envío de recortes y eventos?
4. ¿Qué equipos pueden prestarse para un piloto sin condicionar el diseño del producto final?

## 16. Riesgos y decisiones pendientes

| Riesgo | Mitigación y decisión |
|---|---|
| Alcance insuficiente | PoC óptica antes de compra; cambiar diseño/focal o detener investigación si no resulta viable. |
| Oclusión persistente | Medir baseline, combinar dos vistas, abstención y revisión humana; no prometer recuperación de información ausente. |
| Falsa identidad | Diccionario robusto, confirmación temporal, calidad de lectura, validación cruzada y revisión por oficial. |
| Desalineación y movimiento de cámara | Soportes, referencias, calibración dinámica; aplazar detección automática de OCS. |
| Latencia incompatible con llamadas | Procesamiento local, pruebas con oficiales; el procedimiento no debe esperar por el sistema. |
| Coste de óptica superior al previsto | Alquiler, préstamo y evaluación económica tras medir resolución real. |
| Falta de plataforma en visor | Validar con clubes; incluir coste operativo o aceptar modo de una sola vista con cobertura explícita. |
| Fallo de enlace o energía | Grabación local, alertas, baterías de respaldo y continuidad del procedimiento tradicional. |
| Licencias, reglas y privacidad | Revisar antes de uso oficial o comercial; consultar titulares, federación y organizador. |
| Escasa mejora sobre números existentes | Comparar OCR y lectura humana sobre las mismas imágenes; abandonar marcadores especiales si no aportan valor. |

**Decisión propuesta para arrancar:** P0 (análisis de vídeos) y P1 (pruebas ópticas controladas) en paralelo si hay material disponible. No desarrollar aún una red cooperativa, electrónica embarcada, algoritmos de posicionamiento ni un sistema completo de detección OCS.

## 17. Referencias y recursos consultados

Consulta de fuentes web: 16 de diciembre de 2026. Las referencias regulatorias deben verificarse de nuevo antes de cada piloto oficial. Se distingue documentación oficial, declaraciones de fabricantes, experiencias de regata, PoC académicas y solicitudes de patente.

### Normativa y contexto deportivo

- **[R1] World Sailing.** [Augmented Race Management Systems (ARMS)](https://www.sailing.org/inside-world-sailing/activities-services/technical-offshore/augmented-race-management-systems/). Categorías 0, 1 y 2, aplicaciones y panorama de reconocimiento para 2026.
- **[R2] World Sailing.** [Policy D12 — Framework for Augmented Race Management Systems](https://www.sailing.org/document/policy-d12-framework-for-augmented-race-management-systems/). Ficha oficial de acceso a la política. Se ha utilizado la descripción oficial del marco en R1; este dossier no constituye una auditoría cláusula por cláusula de D12.
- **[R3] Fantoni, P. (2 diciembre 2024).** [“Clear Start”, but the Reality is Often Different](https://snipetonight.org/2024/12/02/clear-start-but-the-reality-is-often-different/comment-page-1/). SnipeTonight. Experiencia de cámaras enfrentadas en Snipe Worlds 2005 y Junior Worlds 2024.
- **[R4] Fantoni, P. (20 marzo 2026).** [Is it Time for an “Open Standard” OCS Detection System?](https://snipe.org/articles-advices-and-education/exchange-views/is-it-time-for-an-open-standard-ocs-detection-system/). SnipeToday. Artículo de opinión con correcciones posteriores del fabricante.
- **[R5] World Sailing.** [Racing Rules of Sailing 2025–2028](https://www.sailing.org/inside-world-sailing/rules-regulations/racingrules/). Acceso oficial a reglamento y documentación relacionada.
- **[R6] Racing Rules of Sailing.** [Conduct of a Race — Part 3](https://www.racingrulesofsailing.org/rules?part_id=111). Consulta HTML complementaria de reglas 29 y 30; prevalece la edición oficial aplicable.
- **[R7] SCIRA.** [Snipe Class Rules](https://snipe.org/class-rules/). Reglas de clase y documentos relacionados.

### Sistemas electrónicos de referencia

- **[R8] Vakaros.** [RaceSense](https://www.vakaros.com/pages/racesense). Descripción comercial del sistema de gestión basado en GNSS.
- **[R9] Vakaros (6 mayo 2025).** [RaceSense Accuracy Improves with Real-time Differential GNSS](https://www.vakaros.com/en-eu/blogs/news/racesense-accuracy-improves-with-rtdgnss). Resultados internos de precisión CEP50, no garantías de error máximo.

### Identificación óptica y tecnologías abiertas

- **[R10] NaviLens.** [Tecnología](https://www.navilens.com/tecnologia). Capacidades declaradas y condiciones de lectura relacionadas con el tamaño del código.
- **[R11] MIT Technology Review (6 junio 2019).** [These colorful stickers are helping blind people find their way around](https://www.technologyreview.com/2019/06/06/135057/these-colorful-stickers-are-helping-blind-people-find-their-way-around/amp/). Antecedente periodístico sobre NaviLens y detección simultánea.
- **[R12] Universidad de Alicante.** [Laboratorio de Investigación en Visión Móvil (MVRLab)](https://cvnet.cpd.ua.es/curriculum-breve/grp/es/laboratorio-de-investigacion-en-vision-movil-%28mvrlab%29/634). Grupo investigador y proyectos.
- **[R13] Universidad de Alicante (febrero 2024).** [La televisión japonesa utiliza los códigos QR accesibles de NaviLens desarrollados junto a la Universidad de Alicante](https://web.ua.es/es/actualidad-universitaria/2024/febrero2024/26-29/la-television-japonesa-utiliza-los-codigos-qr-accesibles-de-navilens-desarrollados-junto-a-la-universidad-de-alicante.html). Colaboración MVRLab–Neosistec.
- **[R14] University of Michigan APRIL Laboratory.** [AprilTag](https://april.eecs.umich.edu/software/apriltag). Fundamentos, aplicaciones y publicaciones del sistema de fiduciales.
- **[R15] AprilRobotics.** [AprilTag 3 — repositorio de código](https://github.com/AprilRobotics/apriltag). Detector y familias de marcadores.
- **[R16] OpenCV.** [Detection of ArUco Markers](https://legacy-docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html). Detección, diccionarios y calibración.

### Pruebas de concepto e investigación académica

- **[R17] Brighton, Q. y equipo (primavera 2026).** [Boats from broadcast video — Data-Driven Sailing](https://datadrivensailing.com/vision/). Proyecto de la asignatura de visión artificial de Brown University; metodología, resultados y limitaciones.
- **[R18] Equipo de la PoC anterior.** [Repositorio del proyecto](https://github.com/quinnbrighton/vision-final-project-quinn-ali-nish). Código de referencia; verificar condiciones de licencia antes de reutilizar.
- **[R19] (11 noviembre 2022).** [Artificial-intelligence robot umpires in sailing race](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2022.979657/full). Frontiers in Psychology. Drones, detección y apoyo a oficiales; no es una validación de OCS óptico.

### Propiedad industrial

- **[R20] US20250172398A1 (29 mayo 2025).** [Sailboat Race Management System](https://patents.google.com/patent/US20250172398A1/en). Publicación de solicitud de patente estadounidense, con antecedentes de prioridad anteriores; revisar reivindicaciones y estado.
- **[R21] US20260024342A1 (22 enero 2026).** [Sailboat Race Management System with Camera](https://patents.google.com/patent/US20260024342A1/en). Publicación de solicitud de patente estadounidense sobre captura de vídeo y gestión de regatas; revisar familia y alcance.
- **[R22] US20240408499A1 (2024).** [Augmentation Technology for Sailboat Race Management](https://patents.google.com/patent/US20240408499A1/en). Antecedente adicional de asistencia a la gestión de regatas mediante datos de posición y referencias visuales en pantalla.

---

## 18. Conclusión

ORMAS no se define como un RaceSense de menor precio. Es una propuesta de asistencia visual al oficial de regatas, con infraestructura compartida y marcadores pasivos de bajo coste. Su novedad potencial es la adaptación conjunta de identificador, óptica, reconocimiento y flujo de evidencias a las necesidades de una salida de vela ligera.

La cuestión de investigación no es si podemos ver todos los barcos en todas las condiciones. Es si podemos identificar inequívocamente una proporción significativamente mayor de infractores, más rápidamente y sin perjudicar la fiabilidad del comité.

El siguiente paso es experimental y asequible: **medir visibilidad real en filmaciones de grandes flotas y probar identificadores pasivos de proa a larga distancia.** Solo si esos resultados son favorables se justifica construir el sistema integrado y avanzar hacia la asistencia en tiempo real.

> El valor del sistema se medirá en mejores decisiones, menos tiempo perdido y menor coste por regata, no en la complejidad de la tecnología empleada.
