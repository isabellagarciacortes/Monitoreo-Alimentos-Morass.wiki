# Diagrama caja negra
![alt](https://github.com/isabellagarciacortes/Monitoreo-Alimentos-Morass/blob/main/Diagrama%20Tecnologico.jpeg)
# Diagrama tecnologico
![alt](https://github.com/isabellagarciacortes/Monitoreo-Alimentos-Morass/blob/main/Diagrama%20Caja%20Negra.jpeg)
# Diagrama de flujo
![alt](https://github.com/isabellagarciacortes/Monitoreo-Alimentos-Morass/blob/main/diagrama_flujo_mora.png)
## 🛠️ Medidas de mitigación
 
1. **Gestionar el líquido drenado:** El agua limpia o el condensado pueden separarse o reutilizarse. Los jugos con carga orgánica van a un recipiente de recolección para compostaje. El depósito debe ser accesible, fácil de limpiar y con mantenimiento periódico.
2. **Aislar la electrónica:** Se separa en una carcasa o compartimento propio, con cables bien sellados y una toma de aire limpio. Así el calor del ESP32, la etapa de potencia y el MQ-3 no falsean la lectura del SHT40. El costo es un gabinete algo más grande.
3. **Ahorrar energía desde el firmware:** Se usan *deep sleep* y muestreo adaptativo. Las lecturas son espaciadas y la frecuencia aumenta, junto con las alertas, solo ante cambios bruscos o umbrales superados. Hay que elegir bien el intervalo para no perder eventos rápidos.
4. **Calibrar con mora real:** El MQ-3 se probó con alcohol en algodón y whisky, y el SHT40 en ambiente, nevera y reposo. Falta validar ambos con lotes reales en distintos grados de madurez y temperatura, para fijar umbrales adaptativos y evitar falsas alarmas.
5. **Diseño modular y reparable:** Se usan conectores desmontables y piezas reemplazables (bomba, manguera, sensores), y se evitan uniones irreversibles. Alarga la vida útil y facilita el reciclaje, con un costo inicial algo mayor.
6. **Aprovechamiento secundario:** Si el sistema detecta que un lote avanza hacia una etapa crítica pero aún es inocuo, se redirige a pulpas, jugos o procesamiento local, o se dona. Es la medida de mayor beneficio social (ODS 2) y depende de la coordinación logística con el mercado.
 
## 🎯 Prioridades
 
1. Aislamiento térmico de la electrónica.
2. Destino claro del líquido drenado.
3. Validación experimental con mora real.
 