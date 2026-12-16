# 🏁 Conclusiones, trabajo futuro y referencias

[⬅️ Volver al inicio](Home)

## ✅ Conclusiones

1. **El problema justifica el proyecto.** En Colombia se pierde o desperdicia cerca del 34 % de los alimentos, y las frutas y verduras aportan el 62 % de esas pérdidas. La mora de Castilla es un caso crítico: su vida útil es de 3 a 5 días y las pérdidas llegan al 60–70 % con manejo inadecuado. Esto confirma que era un buen sujeto de prueba.

2. **Se construyó un prototipo integrado de monitoreo.** Combina un ESP32 con un sensor de etanol (MQ-3) y uno de temperatura y humedad (SHT4x), con alertas sonoras y envío de datos por Bluetooth a una app de MIT App Inventor. El hardware incluye una PCB diseñada, fabricada y soldada, y una caja con minibomba y sensor de nivel para evacuar los líquidos.

3. **La alerta temprana convierte el monitoreo en una decisión útil.** La app evalúa dos umbrales (alcohol y temperatura). Si se superan ambos, sugiere donar la mora. Si se supera uno, sugiere consumirla pronto, y si ninguno, que está en buen estado. Así el sistema se conecta con el ODS 2, porque la fruta con riesgo se aprovecha en vez de perderse.

4. **El prototipo monitorea, pero no reemplaza la cadena de frío.** Se dejó fuera la refrigeración activa por costo. La ventilación y la amortiguación reducen daños, pero mantener la mora cerca de 0–7 °C sigue dependiendo de un vehículo o furgón refrigerado.

5. **Los umbrales aún son provisionales.** El MQ-3 se probó con alcohol en algodón y whisky, y el SHT4x en ambiente, nevera y reposo. Falta confirmar el comportamiento conjunto con lotes reales de mora en distintos grados de madurez antes de dar las alertas por confiables.

6. **El impacto ambiental neto es positivo, si se gestionan sus riesgos.** Evitar pérdidas reduce emisiones, huella hídrica y lixiviados. Para que el balance se mantenga hay que manejar bien los residuos electrónicos, los plásticos y el destino de los líquidos drenados.

7. **Falta cuantificar la mejora.** La comparación de daños frente a un recipiente convencional, que era el objetivo específico 5, es el resultado pendiente para completar la evaluación.

## 🔭 Recomendaciones para trabajos futuros

### Validación y calibración
- **Calibrar con mora real:** en varios estados de madurez (la NTC 4106 define una escala de seis) y a distintas temperaturas. Con esos datos, convertir la lectura del MQ-3 a una escala confiable y definir umbrales adaptativos.
- **Medir resultados con métricas claras:** pérdida de peso, porcentaje de fruta dañada y tiempo de conservación, comparando el prototipo con una canasta convencional.
- **Pruebas de transporte reales:** recorridos por carretera con un acelerómetro para registrar vibración e impactos, no solo simulaciones.

### Electrónica y energía
- **Medir el consumo real y la autonomía:** el calentador del MQ-3 consume bastante más que el resto del circuito. Conviene estudiar ciclos de encendido y el modo *deep sleep* para dimensionar la batería.
- **Aislar térmicamente la electrónica** del SHT4x y de la fruta, para evitar lecturas alteradas por el calor del ESP32 y del MQ-3.
- **Evaluar sensores adicionales:** CO₂ (como el SCD30) o calidad del aire (MQ-135) para reforzar la detección de fermentación.

### Conectividad y software
- **Ampliar el alcance de comunicación:** Bluetooth Classic funciona a pocos metros. Para el transporte conviene Wi-Fi, LoRa o red celular, o registrar los datos en una memoria y sincronizarlos al llegar.
- **Mejorar la app:** historial por viaje, notificaciones, varios envases a la vez y, si se requiere, un panel en la nube.
- **Agregar ubicación (GPS)** para saber dónde ocurrió cada alerta y reconstruir la ruta.

### Diseño físico y cadena de frío
- **Probar acumuladores de frío o aislamiento** dentro del envase, o combinar con transporte refrigerado.
- **Explorar empaques con atmósfera modificada:** en la literatura citada, la mora se conservó hasta 6 días frente a 3 con refrigeración convencional.
- **Definir el destino del líquido drenado:** un depósito accesible, fácil de limpiar y con ruta de compostaje.
- **Diseño modular y reparable:** conectores desmontables y materiales durables o reciclables, para reducir residuos electrónicos y plásticos.

### Impacto social
- **Piloto con productores y comercializadores** de Cundinamarca y Corabastos, para validar el uso real y los costos.
- **Alianzas con bancos de alimentos y procesadores locales** (pulpas, jugos) para que la alerta se traduzca en fruta aprovechada.
- **Extender el sistema a otras frutas perecederas,** ajustando umbrales y calibraciones.

## 📚 Referencias

### Sobre la mora y la poscosecha
- Acero, J., y Aparicio, J. (1989). Documento sobre la mora de Castilla, citado en el informe.
- Carvalho, C. P., y Betancur, M. (2015). Estudio sobre la mora de Castilla (maduración y calidad), citado en el informe.
- Sánchez-Betancourt, E., et al. (2025). Estudio sobre genotipos de mora de Castilla en Silvania, Cundinamarca, citado en el informe.
- Sora, A. D., et al. (2006). Estudio sobre el almacenamiento y empaque de la mora de Castilla, citado en el informe.
- Galvis, J. (1995), citado en Sora et al. (2006).
- Icontec (1997). Norma Técnica Colombiana NTC 4106: Mora de Castilla.

### Pérdida y desperdicio de alimentos
- Departamento Nacional de Planeación (DNP) y Ministerio de Ambiente y Desarrollo Sostenible. Estimaciones de pérdida y desperdicio de alimentos en Colombia.
- Secretaría Distrital de Desarrollo Económico de Bogotá. Información sobre el abastecimiento y los precios en Corabastos.
- Naciones Unidas. Objetivo de Desarrollo Sostenible 2: Hambre cero.

### Componentes y herramientas
- Espressif Systems. Hoja de datos del ESP32.
- Sensirion. Hoja de datos del sensor SHT40.
- Adafruit. Librería Adafruit_SHT4x para Arduino.
- Hanwei Electronics. Hoja de datos del sensor de alcohol MQ-3.
- MIT App Inventor. https://appinventor.mit.edu/
- KiCad EDA. https://www.kicad.org/