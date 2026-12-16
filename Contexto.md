<html>
<body>
<!--StartFragment--><h2 dir="ltr">Problemática</h2>

<p dir="ltr">En Colombia se pierde o desperdicia cerca del <strong>34 % de los alimentos producidos</strong>, unos 10 millones de toneladas al año (DNP y Ministerio de Ambiente). Las frutas y verduras son el grupo más afectado, con el <strong>62 % del total de las pérdidas</strong>. Gran parte de estos productos viaja a Corabastos, en Bogotá, por cadenas logísticas con fallas de refrigeración, transporte y manejo poscosecha.</p>

<p dir="ltr">El proyecto se enfoca en la <strong>mora de Castilla</strong> (<em>Rubus glaucus</em> Benth.), un cultivo importante para pequeños productores, con Cundinamarca entre los principales departamentos. Es muy perecedera: su vida útil es de <strong>3 a 5 días</strong> y con un manejo inadecuado las pérdidas llegan al <strong>60–70 %</strong> (Sora et al., 2006).</p>

<div dir="ltr">
Factor crítico | Qué ocurre | Consecuencia
-- | -- | --
Temperatura | Se rompe la cadena de frío, sobre todo en los transbordos | Deterioro acelerado y hongos
Humedad | El fruto pierde agua por transpiración | Pérdida de peso y deshidratación
Compresión e impactos | Las frutas se apilan y las vías o vehículos están en mal estado | Magulladuras y pérdida de jugos
Jugos acumulados | Se esparcen entre los frutos | Fermentación y contaminación

</div>

<p dir="ltr">Esto reduce los ingresos del productor, encarece la fruta y desaprovecha alimentos en un país donde persiste la inseguridad alimentaria.</p>

<h2 dir="ltr">Objetivos</h2>

<h3 dir="ltr">Objetivo general</h3>

<p dir="ltr">Diseñar y evaluar un prototipo de contenedor que ayude a reducir las pérdidas de mora de Castilla durante su transporte hacia Bogotá, mediante protección mecánica y monitoreo electrónico de sus condiciones.</p>

<h3 dir="ltr">Objetivos específicos</h3>

<ol dir="ltr">
<li>Caracterizar la mora y los factores que la deterioran durante el transporte.</li>
<li>Diseñar un contenedor de poca profundidad que reduzca la compresión, amortigüe los impactos y permita ventilar y drenar los jugos.</li>
<li>Integrar al ESP32 sensores de temperatura, humedad, gases de fermentación y presencia de líquidos.</li>
<li>Enviar datos y alertas al transportador mediante una plataforma IoT (Blynk), con software en MicroPython.</li>
<li>Evaluar el desempeño con pruebas de laboratorio y de transporte simulado, comparándolo con recipientes convencionales.</li>
</ol>

<h2 dir="ltr">Alcance</h2>

<h3 dir="ltr">Qué incluye</h3>

<ul dir="ltr">
<li><strong>Estructura:</strong> recipiente rectangular (propuesta inicial de 30 L) que prioriza el largo sobre la altura, con materiales de grado alimentario en los soportes.</li>
<li><strong>Protección mecánica:</strong> amortiguación en la base y canastillas tipo malla. La solución definitiva se elegirá según las pruebas.</li>
<li><strong>Monitoreo:</strong> lecturas periódicas (propuesta: cada 15 minutos) de las variables críticas.</li>
<li><strong>Alertas:</strong> aviso temprano para que el transportador actúe, por ejemplo donando a un banco de alimentos la fruta que aún sea apta pero difícil de vender.</li>
<li><strong>Energía:</strong> alimentación autónoma con baterías de litio recargables.</li>
<li><strong>Validación:</strong> pruebas con muestras de mora, compresión en reposo y simulación de impactos.</li>
</ul>

<h3 dir="ltr">Qué no incluye</h3>

<ul dir="ltr">
<li><strong>Refrigeración activa.</strong> Por costo, el prototipo contempla ventilación, que por sí sola no garantiza la temperatura de conservación. Para mantener la cadena de frío se requiere un vehículo o furgón refrigerado.</li>
<li>Producción en serie o implementación comercial.</li>
<li>Certificación de la inocuidad de la fruta. Las alertas son un apoyo para decidir.</li></ul><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h2 dir="ltr">🗺️ Roadmap y cronograma</h2>

<p dir="ltr">📊 <strong><a href="https://docs.google.com/spreadsheets/d/1cBMKVfLeRPhTLH2Rrl1lfuZZ0ELsk75-AIxuP_Qi6tc/edit?usp=sharing">Ver el cronograma en Google Sheets</a></strong></p>

<div dir="ltr"><div dir="ltr">01/11<br>08/11<br>15/11<br>22/11<br>29/11<br>Planeación e investigación<br>Diseño, compras y metodología<br>Circuito, código e integración<br>Pruebas de laboratorio<br>Transporte, choque y energía<br>Resultados e informe final<br>Investigación<br>Diseño<br>Construcción<br>Validación<br>Cierre<br>Roadmap del prototipo (2026)</div></div>

<div dir="ltr">
Semana | Fechas | Actividades principales | Entregable o hito
-- | -- | -- | --
1 | 26–30 oct | Variables del sistema, análisis de la mora, visita a Corabastos, componentes y costos | Planeación teórica
2 | 2–6 nov | Modelado de la caja, diseño de interfaz, compra de materiales | Metodología del prototipo
3 | 9–13 nov | Esquemático (KiCad/Fritzing), breadboard, programación, montaje | Primera integración
4 | 16–20 nov | Pruebas con mora, compresión en reposo, calibración de sensores y alertas | Sistema calibrado
5 | 23–27 nov | Simulación de transporte e impactos, deep sleep | Validación mecánica y energética
6 | 30 nov–4 dic | Análisis de resultados, ajustes finales, matriz de costos | Informe técnico y exposición

</div><!--EndFragment-->
</body>
## 🗺️ Roadmap y cronograma
 
📊 **[Ver el cronograma en Google Sheets](https://docs.google.com/spreadsheets/d/1cBMKVfLeRPhTLH2Rrl1lfuZZ0ELsk75-AIxuP_Qi6tc/edit?usp=sharing)**
 
```mermaid
gantt
    title Roadmap del prototipo (2026)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section Investigación
    Planeación e investigación       :2026-10-26, 2026-10-31
    section Diseño
    Diseño, compras y metodología    :2026-11-02, 2026-11-07
    section Construcción
    Circuito, código e integración   :2026-11-09, 2026-11-14
    section Validación
    Pruebas de laboratorio           :2026-11-16, 2026-11-21
    Transporte, choque y energía     :2026-11-23, 2026-11-28
    section Cierre
    Resultados e informe final       :2026-11-30, 2026-12-05
```
 
| Semana | Fechas | Actividades principales | Entregable o hito |
|---|---|---|---|
| 1 | 26–30 oct | Variables del sistema, análisis de la mora, visita a Corabastos, componentes y costos | Planeación teórica |
| 2 | 2–6 nov | Modelado de la caja, diseño de interfaz, compra de materiales | Metodología del prototipo |
| 3 | 9–13 nov | Esquemático (KiCad/Fritzing), breadboard, programación, montaje | Primera integración |
| 4 | 16–20 nov | Pruebas con mora, compresión en reposo, calibración de sensores y alertas | Sistema calibrado |
| 5 | 23–27 nov | Simulación de transporte e impactos, *deep sleep* | Validación mecánica y energética |
| 6 | 30 nov–4 dic | Análisis de resultados, ajustes finales, matriz de costos | Informe técnico y exposición |