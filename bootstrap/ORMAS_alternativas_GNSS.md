# Alternativas GNSS para la asistencia al comité de regatas

**Documento complementario al dossier ORMAS · v0.1 · 16 de diciembre de 2026**

## 1. Objetivo y conclusión ejecutiva

Evaluar si merece la pena desarrollar un sistema de posicionamiento por satélite para identificar barcos fuera de línea (OCS), destinado exclusivamente al comité de regatas de vela ligera, con especial interés en Snipe y flotas de 50–100 barcos.

El propósito no es sustituir al oficial de regatas, sino mejorar la identificación de infractores, reducir llamadas generales evitables y facilitar la revisión de evidencias. El marco de referencia es **ARMS Category 1** de World Sailing; una prueba sin efectos sobre resultados se aproximaría al uso experimental de Category 0. No se presupone reconocimiento formal de ninguna solución propia. [1]

**Conclusión preliminar:** el posicionamiento GNSS de precisión es viable y ya existe una oferta comercial específica. Vakaros RaceSense no es el único competidor: TracTrac, integrado con Velocitek RTK Puck, constituye una alternativa directa. Una solución propia solo tendría sentido si aportara una reducción sustancial del coste total y de la complejidad operativa, o una interoperabilidad claramente diferenciada. La identificación óptica pasiva de ORMAS conserva una propuesta de valor más distinta, aunque su viabilidad debe demostrarse.

## 2. Soluciones comerciales existentes

| Solución | Tecnología y funciones | Ventajas | Desventajas / incógnitas |
|---|---|---|---|
| **Vakaros RaceSense (Atlas 2 / Edge)** | GNSS multibanda y correcciones diferenciales en tiempo real; identificación OCS, control de salidas y seguimiento. | Producto integrado, experiencia en grandes flotas, geometría del casco y aplicación para el comité. | Coste del instrumento, montaje y configuración de cada barco; licencias y conectividad según modalidad. Funciones adicionales innecesarias para nuestro objetivo. |
| **Vakaros RaceSense RTK (Atlas HALO RTK)** | GNSS RTK con precisión centimétrica declarada del receptor. | Mayor precisión potencial y ecosistema RaceSense. | Infraestructura y correcciones RTK; coste por determinar mediante oferta; la precisión del receptor no equivale a la de la decisión OCS. |
| **TracTrac Race Manager + Velocitek RTK Puck** | Receptores RTK específicos, software de gestión, distancia a línea, candidatos OCS y seguimiento. | Alternativa directa a RaceSense, formato autónomo sin pantalla integrada en la variante inalámbrica, integración comercial y alquiler disponible. | Coste de alquiler, distribución de equipos, dependencia del servicio; verificar requisitos de red, compensación del casco y capacidad operativa en 100 barcos. |
| **Sailteck SK02 GPS Compass** | Compás GPS, registro y compartición de tracks, funciones de gestión para el comité. | Otro proveedor incluido en el marco ARMS; configuración de interfaz restringida. | Pendiente de verificar alcance de funciones OCS, despliegue, precisión operativa y precio de una flota completa. |
| **Tracking GNSS convencional (incluido TracTrac en configuraciones no RTK)** | Posiciones temporizadas, visualización y reproducción de recorridos. | Útil para seguimiento, identificación aproximada y análisis posterior. | Precisión y frecuencia variables; no basta por sí solo para resolver OCS ajustados. |

### 2.1. Vakaros: referencia consolidada

RaceSense emplea GNSS diferencial en tiempo real, no necesariamente RTK. En mayo de 2025, el fabricante comunicó una reducción del error circular probable CEP50 de 25 cm a aproximadamente 15 cm en pruebas internas con correcciones diferenciales. CEP50 describe el 50 % de las observaciones, no un límite máximo ni un P95. El fabricante también declara experiencia en eventos de más de 100 barcos. [2–4]

El Atlas 2 figura a **1.149 €** en la tienda europea. La compra de 60 unidades supondría 68.940 €, sin infraestructura, soportes ni servicio. Es una referencia de adquisición a precio minorista, **no** el coste de contratar una regata RaceSense: pueden existir alquileres, dispositivos aportados por regatistas y acuerdos de flota. La tarifa publicada del pase mensual es 49 €, cuya aplicabilidad concreta debe confirmarse. [5–6]

### 2.2. TracTrac: sí existe una alternativa OCS

TracTrac UK describe expresamente funciones de control de salida, cálculo de distancia a la línea y listado de barcos OCS. El 7 de abril de 2026, Velocitek anunció la integración de su RTK Puck con TracTrac Race Manager; por tanto, no es correcto reducir TracTrac a un sistema de tracking para espectadores. [7–8]

Velocitek declara 1,8 cm de precisión GPS con RTK y publica un alquiler de 50 USD por unidad y día para 2026, con tres unidades de gestión y una por participante. Para 60 barcos: 63 × 50 = **3.150 USD/día** solo bajo esa tarifa publicada; no se ha confirmado si incluye TracTrac, transporte, asistencia o impuestos. Existen antecedentes de uso en la liga alemana de vela y otros eventos, documentados por el propio proveedor. [9–10]

### 2.3. Marco ARMS

En la tabla de reconocimiento para salidas y llegadas de World Sailing consultada en diciembre de 2026 figuran Atlas 2/Edge, Atlas HALO RTK, Velocitek RTK Puck y Sailteck SK02 en categorías 0 y 1. Los tres últimos modelos figuran además en evaluación para Category 2. La página presenta categorías y aplicaciones de eventos en desarrollo; el marco se dirige a clases olímpicas y no constituye una autorización automática para todos los eventos Snipe. [1,11]

## 3. Alternativas de desarrollo propio

| Alternativa | Infraestructura | Ventajas | Desventajas | Valoración |
|---|---|---|---|---|
| **A. GNSS convencional / multibanda autónomo** | Receptor, radio y batería por barco; referencias en ambos extremos y servidor local. | Económico, sencillo, cobertura satelital independiente de longitud de línea. | Error métrico o submétrico variable; insuficiente para OCS marginales. | Solo como asistencia aproximada y con abstención explícita. |
| **B. DGNSS de bajo coste** | Receptores compatibles, fuente de correcciones, red y referencias de línea. | Puede mejorar la precisión relativa sin exigir RTK fijo. | Depende del receptor y del tipo de corrección; rendimiento dinámico por validar. | Candidato si existe ventaja real de coste frente a RaceSense. |
| **C. RTK con base propia** | Receptores multifrecuencia, base fija en tierra, enlace de correcciones, referencias móviles de línea, radio y servidor. | Precisión centimétrica posible en solución fija; sin Internet si la red es local. | Coste, pérdida de solución fija, instalación y calibración; mantenimiento de 50–100 dispositivos. | Referencia técnica para ensayos, no prioridad comercial. |
| **D. RTK con servicio NTRIP** | Receptores RTK, conexión a red de correcciones y comunicaciones de flota. | Evita instalar una base propia cuando existe cobertura adecuada. | Internet, cobertura marítima, disponibilidad del servicio y posibles cuotas. | Simplifica infraestructura, no elimina electrónica a bordo. |
| **E. Galileo HAS / PPP** | Receptores y motor PPP compatibles con correcciones HAS por satélite o Internet; radio para enviar resultados. | Correcciones gratuitas; potencial de eliminar la base local. | Convergencia y recuperación tras pérdida de señal; coste y consumo del receptor; precisión relativa dinámica pendiente de demostrar. | Exploratoria; no asumir que es más económica que RTK. |
| **F. GNSS con cálculo diferencial centralizado** | Receptores que exportan observaciones, red y motor de cálculo en comité. | Control del algoritmo y posible simplificación del firmware. | Mayor tráfico, sincronización y complejidad del procesamiento; no elimina necesidad de buenos receptores. | Baja prioridad salvo evidencia de ahorro. |

Galileo HAS tiene como objetivo de servicio completo una precisión horizontal de 20 cm al 95 %, con convergencia dependiente del nivel de servicio (hasta 300 s como objetivo SL1). Las prestaciones iniciales y las condiciones nominales deben distinguirse de las prestaciones de un receptor concreto. No equivale a una garantía de precisión relativa en una salida. [12–13]

## 4. Infraestructura y presupuesto orientativo

Una solución propia debe medir la posición de ambos extremos de la línea en movimiento, sincronizar el instante real de salida con las observaciones GNSS y estimar la geometría del casco (posición de antena, orientación y, cuando proceda, escora). El COG no sustituye al rumbo del casco a baja velocidad. Una pérdida de señal o una posición ambigua debe producir un resultado **indeterminado**, no una salida correcta automática.

Para reducir tráfico, la variante *OCS Snapshot* conservaría localmente observaciones alrededor de la señal de salida y transmitiría prioritariamente ese intervalo. Esto simplifica la telemetría, pero no la distribución de correcciones RTK cuando sean necesarias ni el control de toda la ventana UFD/BFD.

| Partida | Hipótesis de presupuesto propio |
|---|---:|
| Nodo GNSS RTK prototipo completo (antena, radio, IMU, batería, caja, montaje) | 200–400 €/barco |
| Nodo optimizado para serie (objetivo, sin cotización) | 100–180 €/barco |
| Infraestructura compartida (base, dos referencias de línea, red local y servidor/tablet) | 1.500–3.500 € |
| 60 nodos optimizados + infraestructura | 7.500–14.300 € |
| 100 nodos optimizados + infraestructura | 11.500–21.500 € |
| PoC: 5 nodos prototipo + infraestructura | 2.500–5.500 € |

Estos importes son estimaciones de ingeniería, no ofertas comerciales; excluyen desarrollo, certificación, IVA, repuestos, mantenimiento y operación. Se supone una infraestructura de base propia y que las referencias de línea están incluidas en la partida compartida. Como contraste, ArduSimple publica una placa ZED-F9P por 176 €, sin el resto de elementos necesarios para el transpondedor. [14]

El objetivo de 50 €/barco planteado en la exploración inicial **no está respaldado** por un presupuesto realista de producto RTK completo. Para comparar ofertas conviene solicitar costes por campeonato (60 y 100 barcos, tres días), incluyendo alquiler, licencias, referencias, montaje, soporte, conectividad y logística, y compararlos con el coste total de propiedad de una flota reutilizable.

## 5. ¿Tiene sentido desarrollar una alternativa propia?

Existe una oportunidad de mercado señalada en SnipeToday en 2026: un estándar abierto para OCS y un dispositivo simplificado de coste inferior a 200 €. Es una propuesta de opinión, no un programa oficial de SCIRA ni evidencia de que ese coste se haya alcanzado. [15]

Sin embargo, la aparición de Velocitek + TracTrac y otros actores reduce la diferenciación de un nuevo producto basado exclusivamente en GNSS. El desarrollo de software es solo una parte del esfuerzo: hay que industrializar electrónica, alimentación, estanqueidad, radio, calibración, logística y validación de flotas. El GNSS evita la oclusión visual entre cascos, pero no es inmune a errores de señal, correcciones o comunicaciones.

**Recomendación de decisión:**

- Consultar a Vakaros, TracTrac/Velocitek y Sailteck por sus modalidades de asistencia exclusiva al comité, precios de flota, funcionamiento sin Internet y disponibilidad de interfaces de datos.
- No iniciar un desarrollo GNSS integral sin demostrar una ventaja sustancial en coste total, simplicidad o interoperabilidad frente a esas ofertas.
- Mantener GNSS RTK comercial como posible referencia independiente durante la validación del enfoque óptico ORMAS, siempre considerando también su incertidumbre.
- Priorizar ORMAS como línea de I+D diferenciada: dos adhesivos de proa por barco, cámaras en los extremos y reconocimiento óptico como ayuda al oficial. Su ventaja potencial es eliminar la electrónica de toda la flota; su riesgo principal sigue siendo la lectura a larga distancia y la oclusión.

## 6. Referencias

Consultadas el 16/12/2026. Las prestaciones publicadas por fabricantes no constituyen una validación independiente.

1. World Sailing — [Augmented Race Management Systems (ARMS), marco de reconocimiento y enlace a política D12](https://www.sailing.org/inside-world-sailing/activities-services/technical-offshore/augmented-race-management-systems/).
2. Vakaros — [RaceSense](https://www.vakaros.com/en-eu/pages/racesense).
3. Vakaros — [RaceSense Resources: arquitectura, precisión y flotas](https://www.vakaros.com/en-eu/pages/racesense-resources).
4. Vakaros — [RaceSense Accuracy Improves with Real-time Differential GNSS](https://www.vakaros.com/en-eu/blogs/news/racesense-accuracy-improves-with-rtdgnss), 6/05/2025.
5. Vakaros — [Atlas 2: características y precio europeo](https://www.vakaros.com/en-eu/products/atlas2).
6. Vakaros — [RaceSense Passes](https://www.vakaros.com/en-eu/pages/passes).
7. TracTrac UK — [Race Management Tools: Start Line Control & OCS Identification](https://www.tractracuk.co.uk/tractrac-race-management-tools).
8. Velocitek — [Our Partnership with TracTrac](https://www.velocitek.com/blogs/news/our-partnership-with-tractrac), 7/04/2026.
9. Velocitek — [RTK Puck: especificaciones y alquiler](https://www.velocitek.com/pages/rtk-puck).
10. Velocitek — [RTK and TracTrac Power the German Sailing League Finale](https://www.velocitek.com/blogs/news/velocitek-rtk-and-tractrac-power-the-german-sailing-league-finale).
11. Sailteck — [GPS Compass SK02](https://www.sailteck.com/en/content/21-gps-compass).
12. EUSPA — [Galileo High Accuracy Service](https://www.euspa.europa.eu/galileo-has).
13. European GNSS Service Centre — [Galileo FAQ: objetivos HAS y convergencia](https://www.gsc-europa.eu/galileo/faq).
14. ArduSimple — [GNSS RTK Receivers: comparativa y precios](https://www.ardusimple.com/rtk-receivers/).
15. SnipeToday — [Is it Time for an "Open Standard" OCS Detection System?](https://snipe.org/articles-advices-and-education/exchange-views/is-it-time-for-an-open-standard-ocs-detection-system/), 2026.
16. Royal Yachting Association — [GPS evidence in hearings: limitaciones del tracking para OCS marginales](https://www.rya.org.uk/network/running-racing/guidance-and-good-practice/racing-responsibilities/gps-evidence-in-hearings/).

