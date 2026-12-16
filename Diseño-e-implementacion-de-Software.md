### DIAGRAMAS DE FLUJO 
# Diagrama de Flujo App
![alt](https://github.com/isabellagarciacortes/Monitoreo-Alimentos-Morass/blob/main/diagrama_flujo_app.png)

# Diagrama de Flujo Sensores 

Humedad
![alt](https://github.com/isabellagarciacortes/Monitoreo-Alimentos-Morass/blob/main/diagrama_sensor_humedad.png)

Temperatura 
![alt](https://github.com/isabellagarciacortes/Monitoreo-Alimentos-Morass/blob/main/diagrama_sensor_temperatura.png)

Alcohol 
![alt](https://github.com/isabellagarciacortes/Monitoreo-Alimentos-Morass/blob/main/diagrama_sensor_alcohol.png)

## Codigos ESP32
# Sensores Temperatura, Humedad y Alcohol
# 💻 Código del firmware
 
[⬅️ Volver al inicio](Home)
 
Firmware del monitor integrado para el envase de mora (ODS 2: Hambre cero). Lee el sensor de etanol y el de temperatura y humedad, activa alertas sonoras y envía los datos a la app por Bluetooth.
 
## 🔧 Resumen
 
| Elemento | Detalle |
|---|---|
| **Microcontrolador** | ESP32 DevKit V1 |
| **Sensor de etanol** | MQ-3 (entrada analógica) |
| **Sensor de temperatura y humedad** | SHT4x (I²C) |
| **Comunicación** | Bluetooth Classic (SPP), dispositivo `Monitor_Mora_ESP32` |
| **App** | MIT App Inventor |
| **Formato de datos** | Línea CSV terminada en salto de línea |
 
## 🔌 Conexiones
 
| Componente | Pin del componente | Conexión |
|---|---|---|
| MQ-3 | VCC | 5 V |
| MQ-3 | GND | GND común |
| MQ-3 | AOUT | 10 kΩ → GPIO34 → 20 kΩ → GND (divisor de voltaje) |
| SHT4x | SDA | GPIO21 |
| SHT4x | SCL | GPIO22 |
| SHT4x | VCC / GND | 3,3 V / GND |
| Buzzer de etanol | — | GPIO25 y GND |
| Buzzer de temperatura y humedad | — | GPIO26 y GND |
| LED integrado | — | GPIO2 |
 
> El divisor de voltaje baja la salida de 5 V del MQ-3 a un nivel seguro para el ADC del ESP32. Por eso el código usa `FACTOR_DIVISOR = 1.5`.
 
## ⚙️ Modos y umbrales
 
**MQ-3 (etanol)**
 
| Parámetro | Modo demo | Modo real |
|---|---|---|
| Intervalo de lectura | 1 s | 10 s |
| Precalentamiento | 60 s | 900 s |
| Confirmaciones para cambiar de estado | 3 | 6 |
| Umbral de atención | 60 | 60 |
| Umbral de alarma | 300 | 300 |
 
**SHT4x (temperatura y humedad)**
 
| Parámetro | Modo prototipo | Modo real |
|---|---|---|
| Temperatura | −100 a 28 °C | 0 a 1 °C |
| Humedad relativa | 30 a 70 % | 90 a 95 % |
| Cambio brusco de temperatura | 1 °C | 1 °C |
| Cambio brusco de humedad | 8 % | 8 % |
 
El modo prototipo usa rangos amplios para poder probar en el laboratorio. El modo real usa los rangos de conservación de la mora.
 
## 📄 Código
 
```cpp
#include <Adafruit_SHT4x.h>
 
/*
  Monitor integrado para el envase de mora (ODS Hambre Cero)
  ESP32 DevKit V1 + MQ-3 (etanol) + SHT4x (temperatura y humedad)
  Comunicacion con MIT App Inventor mediante Bluetooth Classic (SPP).
 
  Conexion:
    MQ-3 VCC  -> 5 V
    MQ-3 GND  -> GND comun
    MQ-3 AOUT -> 10k -> GPIO34 -> 20k -> GND (divisor de voltaje)
    SHT4x SDA -> GPIO21, SCL -> GPIO22, VCC -> 3.3 V, GND -> GND
    Buzzer ETANOL          -> GPIO25 y GND
    Buzzer TEMP/HUMEDAD    -> GPIO26 y GND
    LED integrado          -> GPIO2
 
  Bluetooth:
    Nombre: Monitor_Mora_ESP32
    Perfil: Bluetooth Classic SPP
    Los datos se envian como una linea CSV terminada en salto de linea.
*/
 
#include <Wire.h>
#include <math.h>
#include "Adafruit_SHT4x.h"
#include "BluetoothSerial.h"
 
BluetoothSerial SerialBT;
 
// ===================== PINES =====================
const int PIN_MQ3        = 34;
const int PIN_BUZZER_MQ  = 25;
const int PIN_BUZZER_TH  = 26;
const int PIN_LED_TH     = 2;
const int PIN_SDA        = 21;
const int PIN_SCL        = 22;
 
// ===================== MQ-3: MODO =====================
#define MODO_DEMO true
 
#if MODO_DEMO
  const unsigned long INTERVALO_MS         = 1000;
  const int           VENTANA              = 5;
  const int           CONFIRMACIONES       = 3;
  const unsigned long PRECALENTAMIENTO_S   = 60;
  const unsigned long PERIODO_ATENCION_MS  = 5000;
#else
  const unsigned long INTERVALO_MS         = 10000;
  const int           VENTANA              = 6;
  const int           CONFIRMACIONES       = 6;
  const unsigned long PRECALENTAMIENTO_S   = 900;
  const unsigned long PERIODO_ATENCION_MS  = 60000;
#endif
 
// ===================== MQ-3: SENSOR Y UMBRALES =====================
const float FACTOR_DIVISOR = 1.5;
const int   MUESTRAS_ADC   = 32;
 
const float UMBRAL_ATENCION = 60.0;
const float UMBRAL_ALARMA   = 300.0;
const float HISTERESIS      = 0.8;
 
// ===================== SHT4x: MODO Y UMBRALES =====================
const bool MODO_PROTOTIPO = true;
 
const float T_MIN  = MODO_PROTOTIPO ? -100.0 : 0.0;
const float T_MAX  = MODO_PROTOTIPO ?   28.0 : 1.0;
const float HR_MIN = MODO_PROTOTIPO ?   30.0 : 90.0;
const float HR_MAX = MODO_PROTOTIPO ?   70.0 : 95.0;
 
const float DT_BRUSCO  = 1.0;
const float DHR_BRUSCO = 8.0;
 
const float HIST_T  = 0.5;
const float HIST_HR = 2.0;
 
const uint32_t PERIODO_NORMAL_S = 10;
const uint32_t PERIODO_ALERTA_S = 5;
const int AVISO_CADA_N_CICLOS = 5;
 
const unsigned long BEEP_ON_MS      = 200;
const unsigned long BEEP_PERIODO_MS = 350;
 
// ===================== VARIABLES MQ-3 =====================
float ventana[VENTANA];
int idxVentana = 0;
int llenos = 0;
 
int estado = 0;
int contSube = 0;
int contBaja = 0;
bool precalentando = true;
 
String etiqueta = "ambiente";
unsigned long t0;
unsigned long ultimaLectura = 0;
 
float rawAct = 0;
float vSensorAct = 0;
float mediaAct = 0;
 
// ===================== VARIABLES SHT4x =====================
Adafruit_SHT4x sht4 = Adafruit_SHT4x();
bool shtOK = false;
 
bool primeraTH = true;
unsigned long ultimaTH = 0;
bool hayPrevio = false;
float prevT = 0;
float prevH = 0;
float Tact = NAN;
float Hact = NAN;
bool enAlertaTH = false;
uint32_t cicloAlerta = 0;
String motivo = "";
 
int pitidosPendientes = 0;
unsigned long pitidosInicio = 0;
 
// ===================== FUNCIONES MQ-3 =====================
// PEGAR AQUÍ EL RESTO DEL CÓDIGO (funciones, setup() y loop())

# Codigo Nivel de agua 
[text](https://github.com/isabellagarciacortes/Monitoreo-Alimentos-Morass/blob/main/sensor_de_agua.ino)


