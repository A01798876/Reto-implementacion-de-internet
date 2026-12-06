<div align="center">

# 🩺 RetoWearable

### Wearable IoT para el monitoreo de adultos mayores

Mide frecuencia cardíaca, oxígeno en sangre, temperatura de la piel, movimiento y ubicación, y los envía por Wi-Fi a una base de datos para que un cuidador los consulte en un dashboard con alertas.

![ESP32-C3](https://img.shields.io/badge/MCU-ESP32--C3-E7352C?logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Firmware-Arduino%20IDE%20(C%2B%2B)-00979D?logo=arduino&logoColor=white)
![PHP](https://img.shields.io/badge/Backend-PHP%20%2B%20Apache-777BB4?logo=php&logoColor=white)
![MariaDB](https://img.shields.io/badge/BD-MariaDB-003545?logo=mariadb&logoColor=white)
![Grafana](https://img.shields.io/badge/Dashboard-Grafana-F46800?logo=grafana&logoColor=white)
![Telegram](https://img.shields.io/badge/Alertas-Telegram-26A5E4?logo=telegram&logoColor=white)
![Estado](https://img.shields.io/badge/Estado-Prototipo%20terminado-brightgreen)

**Tecnológico de Monterrey · Implementación del Internet de las cosas · Equipo 9**

</div>

---

## 📑 Contenido

1. [Descripción](#-descripción)
2. [Características](#-características)
3. [Arquitectura](#-arquitectura)
4. [Hardware](#-hardware)
5. [Firmware y formato de datos](#-firmware-y-formato-de-datos)
6. [Base de datos](#-base-de-datos)
7. [Dashboard y alertas](#-dashboard-y-alertas)
8. [Monitoreo de descanso](#-monitoreo-de-descanso)
9. [Instalación y uso](#-instalación-y-uso)
10. [Estructura del repositorio](#-estructura-del-repositorio)
11. [Resultados](#-resultados)
12. [Limitaciones y trabajo a futuro](#-limitaciones-y-trabajo-a-futuro)
13. [Análisis financiero](#-análisis-financiero)
14. [Sustentabilidad (ODS)](#-sustentabilidad-ods)
15. [Evolución del proyecto](#-evolución-del-proyecto)
16. [Equipo](#-equipo)
17. [Aviso importante](#-aviso-importante)

---

## 📖 Descripción

Muchas familias necesitan saber cómo se encuentra un adulto mayor sin estar con él todo el tiempo. **RetoWearable** es un prototipo de pulsera inteligente que registra de forma continua sus signos básicos, guarda el historial en una base de datos y avisa al cuidador cuando una medición sale de lo esperado.

<!-- Reemplaza la ruta por una foto real del prototipo terminado -->
<p align="center">
  <img src="docs/img/prototipo-final.jpg" alt="Prototipo físico del wearable" width="500">
</p>

## ✨ Características

- 💓 **Frecuencia cardíaca** y 🫁 **saturación de oxígeno (SpO₂ estimada)** con el MAX30102.
- 🌡️ **Temperatura superficial de la piel** con el LM75BD.
- 🏃 **Movimiento y reposo** con el MPU6050.
- 📍 **Ubicación** con el GPS NEO-6M (solo funciona en exteriores).
- 📟 **Pantalla OLED** con mediciones y alertas locales, aunque falle la red.
- 📡 Envío por **Wi-Fi con HTTP POST** en formato **JSON**, protegido con la cabecera `X-API-Key`.
- 🗄️ Base de datos relacional **RetoWearable** en tercera forma normal, pensada para varios dispositivos y usuarios.
- 📊 **Dashboard en Grafana** para el cuidador.
- 🚨 **Alertas por Telegram** (con aviso de alerta y de resolución).
- 😴 **Detección experimental de sesiones de descanso** a partir del movimiento.
- 🔋 Alimentación portátil con batería LiPo y carcasa impresa en 3D.

## 🏗️ Arquitectura

El sistema se divide en cinco etapas: sensado, procesamiento, conectividad, almacenamiento y visualización.

```mermaid
flowchart LR
    subgraph W["Wearable"]
        S["Sensores<br/>MAX30102 · LM75BD<br/>MPU6050 · GPS NEO-6M"] --> E["ESP32-C3<br/>valida, calcula alertas<br/>y arma el JSON"]
        E --> O["Pantalla OLED"]
    end
    E -- "Wi-Fi · HTTP POST<br/>JSON + X-API-Key" --> P["Apache + PHP<br/>(XAMPP)"]
    P -- "PDO" --> D[("MariaDB<br/>RetoWearable")]
    D --> G["Grafana<br/>dashboard"]
    G -- "alertas" --> T["Telegram<br/>AlertasBot"]
    D --> M["monitor_sueno_final.php<br/>sesiones de descanso"]
    M --> D
```

| Bloque | Tecnología |
|---|---|
| Sensado | MAX30102, LM75BD, MPU6050, GPS NEO-6M |
| Procesamiento | ESP32-C3 programada en C++ con Arduino IDE |
| Conectividad | Wi-Fi, HTTP POST, JSON, `X-API-Key` |
| Almacenamiento | Apache y PHP (PDO) con MariaDB, en XAMPP |
| Visualización | Grafana y alertas por Telegram |

> **¿Por qué HTTP y no MQTT?** Al inicio se contempló MQTT, pero se eligió HTTP POST por su compatibilidad con la ESP32-C3 y con el servidor local en XAMPP. Esto simplificó la infraestructura y permite recibir una respuesta del servidor por cada envío (HTTP 201 cuando se guarda correctamente).

<!-- Opcional: diagrama general de la presentación -->
<p align="center">
  <img src="docs/img/arquitectura.png" alt="Arquitectura general" width="700">
</p>

## 🔌 Hardware

| Componente | Variable | Protocolo | Dirección / pin |
|---|---|---|---|
| ESP32-C3 | Microcontrolador | — | — |
| MAX30102 | Frecuencia cardíaca y SpO₂ | I2C | `0x57` |
| LM75BD | Temperatura de la piel | I2C | `0x48` |
| MPU6050 | Movimiento y reposo | I2C | `0x68` |
| Pantalla OLED 128×64 | Visualización local | I2C | `0x3C` |
| GPS NEO-6M | Latitud y longitud | UART | TX del GPS → RX de la ESP32-C3 |
| Batería LiPo 3.7 V + módulo de carga/elevador | Alimentación | — | Salida de 5 V |

- **Bus I2C compartido:** `SDA = GPIO4`, `SCL = GPIO5`.
- Los sensores I2C y la OLED trabajan a 3.3 V; la ESP32-C3 y el GPS se alimentan a 5 V. Todos comparten tierra (GND).
- Mediciones con multímetro: salida del elevador 5 V, ESP32-C3 5.04 V, GPS 4.99 V.
- El prototipo pasó de protoboard a **placa perforada con soldadura** y se montó en una **carcasa impresa en 3D** para la muñeca.

<!-- Agrega aquí las vistas de Fritzing -->
<p align="center">
  <img src="docs/img/fritzing-protoboard.png" alt="Vista protoboard" width="31%">
  <img src="docs/img/fritzing-esquematico.png" alt="Esquemático" width="31%">
  <img src="docs/img/fritzing-pcb.png" alt="Propuesta de PCB" width="31%">
</p>

## 💻 Firmware y formato de datos

La ESP32-C3 inicializa los sensores, comprueba que cada lectura sea válida, calcula las variables de movimiento, detecta condiciones de alerta y envía un JSON cada cierto intervalo. Cada medición trae un indicador de validez, y cuando no hay una lectura confiable se envía `null` para que un dato inexistente no se confunda con uno real.

Ejemplo resumido del mensaje:

```json
{
  "device_id": "wearable-esp32c3-01",
  "demo_mode": false,
  "tiempo_s": 120,
  "temp_c": 32.125,
  "temp_valida": true,
  "bpm": 75.2,
  "bpm_valido": true,
  "spo2_estimado": 97,
  "spo2_valido": true,
  "actividad_pct": 4.0,
  "indice_reposo_pct": 83.3,
  "gps_valido": true,
  "latitud": 19.595000,
  "longitud": -99.228000,
  "satelites": 7,
  "alerta_wearable": false
}
```

> Existe un **modo de demostración** que puede estimar mediciones faltantes con el promedio de las últimas cinco lecturas. Esos datos se mantienen separados de las mediciones reales (`demo_mode`).

## 🗄️ Base de datos

La base **RetoWearable** (MariaDB) está en 3NF y se diseñó como si fuera un producto a escala: varios dispositivos, cada uno con distintos sensores, asignados a un adulto mayor y supervisados por cuidadores. Todo lo registra un **sensor**: mediciones, alertas, ubicación y sesiones de sueño.

| Grupo | Tablas |
|---|---|
| Dispositivos | `ModeloDispositivo`, `Dispositivo`, `TipoSensor`, `ModeloSensor`, `Sensor` |
| Usuarios | `AdultoMayor`, `Cuidador`, `Supervision`, `Asignacion` |
| Mediciones | `MedicionFc`, `MedicionSpo2`, `MedicionTemperatura`, `MedicionMovimiento`, `Ubicacion` |
| Sueño | `SesionSueno` |
| Alertas | `AlertaFc`, `AlertaSpo2`, `AlertaTemperatura`, `AlertaWearable` |
| Configuración | `Umbral` |

Ejemplo de consultas:

```sql
-- Últimas sesiones de descanso
SELECT * FROM SesionSueno ORDER BY hora_inicio DESC;

-- Últimas mediciones de SpO2
SELECT id_sensor, fecha, hora, spo2
FROM MedicionSpo2
ORDER BY fecha DESC, hora DESC
LIMIT 10;
```

<p align="center">
  <img src="docs/img/diagrama-er.png" alt="Modelo entidad-relación" width="800">
</p>

## 📊 Dashboard y alertas

El dashboard de Grafana está pensado para el **cuidador**, para que no tenga que revisar tablas de la base de datos. Incluye:

- Saturación de oxígeno (referencia: 95 % o más es normal; por debajo de 92 % requiere atención).
- Pulso en latidos por minuto.
- Temperatura de la piel a lo largo del tiempo.
- Horas de sueño de la noche anterior y sueño promedio de las últimas 7 noches.
- Alertas de las últimas 24 horas y alertas por tipo.
- Promedios de pulso, oxígeno y temperatura de los últimos 7 días.
- Mapa con la última ubicación registrada.

**Alertas**

| Tipo | Condición |
|---|---|
| Frecuencia cardíaca | Medición válida fuera del intervalo configurado |
| Saturación de oxígeno | Medición válida por debajo del umbral |
| Temperatura | Medición válida fuera de los límites |
| Técnica | Ausencia persistente de mediciones válidas |

La detección se hace en el código de la ESP32-C3, así que la advertencia aparece en la **OLED** aunque falle la conexión. Las alertas guardadas en la base activan avisos por **Telegram** (`AlertasBot`), con mensajes de alerta y de resolución.

> Para las pruebas se bajó temporalmente el umbral mínimo de temperatura a 20 °C. Esos valores son de demostración y no son valores clínicos.

<p align="center">
  <img src="docs/img/dashboard.png" alt="Dashboard en Grafana" width="800">
</p>

## 😴 Monitoreo de descanso

Algoritmo experimental basado en el MPU6050:

```
Actividad (%) = muestras con movimiento / muestras totales × 100
```

Una ventana con menos de **5 %** de actividad se considera de baja actividad. Un programa PHP ejecutado en la terminal del servidor analiza los registros nuevos y guarda en `SesionSueno` el inicio, el fin y el número de posibles interrupciones.

| Parámetro | Modo normal | Modo prueba |
|---|---|---|
| Umbral de actividad | 5 % | 5 % |
| Inicio del descanso | 600 s | 60 s |
| Fin del descanso | 120 s | 30 s |
| Intervalo entre registros | 10 s | 10 s |

Es una aproximación basada en movimiento, **no** una herramienta clínica.

## 🚀 Instalación y uso

### Requisitos

- Arduino IDE con soporte para placas ESP32 y las librerías de los sensores usados (MAX30102, LM75BD, MPU6050, OLED y GPS).
- [XAMPP](https://www.apachefriends.org/) (Apache, PHP y MariaDB).
- Grafana con la base de datos MariaDB como fuente de datos.
- Un bot de Telegram para las alertas.
- La computadora que hace de servidor y el wearable deben estar en la **misma red local**.

### Pasos

1. **Clona el repositorio**
   ```bash
   git clone https://github.com/<tu-usuario>/Reto-implementacion-de-internet.git
   ```
2. **Base de datos:** inicia Apache y MariaDB en XAMPP, abre phpMyAdmin e importa el script SQL de la base `RetoWearable`.
3. **Backend:** copia la carpeta con los archivos PHP (por ejemplo `recibir_temperatura.php`) a `htdocs/wearable/` de XAMPP.
4. **Credenciales:** define la contraseña de MariaDB como variable de entorno y la clave de la API; no las subas al repositorio.
   ```bash
   export WEARABLE_DB_PASSWORD="tu_contraseña"
   ```
5. **Firmware:** abre el `.ino` en Arduino IDE y configura el nombre y contraseña del Wi-Fi, la IP de la computadora servidora y la clave `X-API-Key`. Selecciona la placa ESP32-C3 y carga el programa.
6. **Verifica:** en el monitor serial debes ver el JSON y la respuesta `HTTP 201`; después comprueba los registros en phpMyAdmin.
7. **Descanso (opcional):**
   ```bash
   /Applications/XAMPP/xamppfiles/bin/php monitor_sueno_final.php prueba
   ```
   El argumento `prueba` usa los tiempos reducidos del modo de prueba.
8. **Dashboard:** en Grafana crea los paneles con consultas SQL sobre las tablas de RetoWearable y configura las alertas hacia Telegram.

> ⚠️ **Seguridad:** nunca publiques contraseñas, claves de API, tokens del bot de Telegram ni la red Wi-Fi en el repositorio. Usa archivos de configuración de ejemplo (`config.example.h`) y agrega los reales al `.gitignore`.

## 📁 Estructura del repositorio

> Ajusta esta sección a la estructura real de tu repositorio.

```
Reto-implementacion-de-internet/
├── README.md
├── firmware/            # Código de la ESP32-C3 (Arduino IDE)
├── backend/             # Archivos PHP (recepción de datos y monitor de descanso)
├── database/            # Script SQL y diagramas ER / modelo relacional
├── dashboard/           # Exportación del dashboard de Grafana
├── hardware/            # Fritzing, esquemáticos y modelos 3D de la carcasa
├── docs/
│   ├── img/             # Imágenes usadas en este README
│   └── entregables/     # Etapas 1 a 4 y reporte final (PDF)
└── .gitignore
```

## ✅ Resultados

- Integración de cuatro módulos de sensores y una OLED con la ESP32-C3.
- Transmisión automática de mediciones por Wi-Fi, con respuesta HTTP 201 y almacenamiento comprobado en MariaDB.
- Base de datos con integridad referencial, preparada para varios dispositivos y usuarios.
- Alertas locales en la OLED y remotas en Telegram.
- Dashboard con indicadores, historial, promedios, alertas y mapa.
- Algoritmo experimental de descanso con registro de sesiones.
- Prototipo portátil con batería y carcasa impresa en 3D.

🎥 **Video de demostración:** [Ver en Google Drive](https://drive.google.com/drive/folders/1OEWUjHveLEJbOXB0Qqh_E2goC2qpLjB4)

## ⚠️ Limitaciones y trabajo a futuro

| Aspecto | Limitación o mejora propuesta |
|---|---|
| Frecuencia cardíaca y SpO₂ | Mejorar la estabilidad ante el movimiento y calibrar con más pruebas |
| Temperatura | Mejorar el contacto térmico entre sensor y piel |
| Ubicación | El GPS solo funciona en exteriores; optimizar la recepción satelital |
| Alimentación | Medir el consumo y determinar la autonomía real de la batería |
| Hardware | Fabricar una PCB personalizada (hoy solo hay una propuesta de diseño) |
| Diseño físico | Reducir tamaño y mejorar la comodidad |
| Comunicación | Incorporar HTTPS, reconexión y recuperación de datos |
| Notificaciones | Ampliar los mecanismos de notificación remota |
| Descanso | Validar el algoritmo en periodos largos de uso |
| Seguridad | Proteger mejor los datos personales y las mediciones |

## 💰 Análisis financiero

Estimaciones en MXN, no cotizaciones definitivas. Para el detalle completo consulta el reporte final.

| Concepto | Valor |
|---|---|
| Hardware del prototipo (con IVA e imprevistos) | $1,837.44 |
| Valor económico total del proyecto (con horas de trabajo) | $18,487.44 |
| Costo variable por unidad (escenario de producto) | $2,104.00 |
| Precio de venta hipotético (antes de IVA) | $3,000.00 |
| Margen de contribución | $896.00 (29.87 %) |
| Punto de equilibrio | 21 unidades |
| ROI con 30 unidades vendidas | 10.63 % |

| Escenario | Unidades | Utilidad o pérdida | ROI |
|---|---|---|---|
| Pesimista | 10 | −$9,274 | −23.61 % |
| Base | 30 | $8,646 | 10.63 % |
| Optimista | 50 | $26,566 | 21.52 % |

El precio es una propuesta sin estudio de mercado, por lo que estos resultados son una aproximación preliminar y no una garantía de rentabilidad.

## 🌱 Sustentabilidad (ODS)

- **ODS 3, Salud y bienestar:** permite seguir variables básicas de salud y detectar a tiempo mediciones fuera de rango.
- **ODS 9, Industria, innovación e infraestructura:** integra sensores, comunicación inalámbrica, bases de datos y visualización con hardware y software accesibles.
- **ODS 10, Reducción de las desigualdades:** un monitoreo de bajo costo puede llegar a familias sin acceso a equipos especializados.

## 🗓️ Evolución del proyecto

| Etapa | Avance |
|---|---|
| Etapa 1 | Planteamiento, variables, arquitectura por capas y diseño del prototipo |
| Etapa 2 | Pruebas de sensores por I2C, Wi-Fi y primeras peticiones HTTP |
| Base de datos | Modelo ER y relacional, corrección a una tabla por tipo de medición y 3NF |
| Etapa 3 | Integración del flujo completo, dashboard en Grafana y alertas |
| Etapa 4 | Prototipo físico soldado con batería y carcasa 3D, alertas, descanso y cierre |
| Reporte final | Documento con todo el proyecto y análisis financiero |

## 👥 Equipo

| Integrante | Matrícula |
|---|---|
| José Miguel Hernández Cruz | A01804683 |
| Ana Teresa Ordoñez Espinosa | A01798485 |
| Miguel Ángel Buendía | A01798876 |

**Profesor:** David Higuera · **Curso:** Implementación del Internet de las cosas · **Equipo 9**

## 📌 Aviso importante

RetoWearable es un **prototipo académico de monitoreo**. No sustituye instrumentos médicos certificados ni realiza diagnósticos clínicos. Los umbrales y algoritmos son de demostración y no son valores clínicos validados.

---

<div align="center">

Hecho con ☕ y muchas soldaduras · Tecnológico de Monterrey, 2026

</div>
