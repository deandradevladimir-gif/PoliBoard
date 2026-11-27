<div align="center">

<img src="tablero_facultad/assets/app_icon.png" alt="PoliBoard" width="110" />

# PoliBoard

**Marcador deportivo electrónico con LEDs, controlado desde el celular por Bluetooth**

![ESP32](https://img.shields.io/badge/ESP32-E7352C?logo=espressif&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?logo=platformio&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Bluetooth](https://img.shields.io/badge/BLE-0082FC?logo=bluetooth&logoColor=white)
![License](https://img.shields.io/badge/licencia-GPL--3.0-blue)

[![Descargar APK](https://img.shields.io/badge/descargar-APK_Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/deandradevladimir-gif/PoliBoard/releases/latest)

</div>

---

## Sobre el proyecto

PoliBoard es un **marcador para partidos** desarrollado en la **Facultad Politécnica de la Universidad Nacional del Este (UNE)**: un **ESP32** dibuja los números en tiras de LEDs direccionables y una **app Flutter** lo controla por **Bluetooth Low Energy**. Muestra el cronómetro, el puntaje de local y visitante, las faltas de cada equipo y el período.

El proyecto cubre las dos partes: el firmware en C++ que maneja el hardware en tiempo real y la app móvil que lo controla.

## Capturas de la app

<table>
  <tr>
    <td align="center" width="33%"><img src="docs/screenshots/bienvenida.webp" alt="Pantalla de bienvenida" width="240" /><br/><sub><b>Bienvenida</b></sub></td>
    <td align="center" width="33%"><img src="docs/screenshots/cronometro.webp" alt="Cronómetro" width="240" /><br/><sub><b>Cronómetro</b>: ajuste rápido o manual del tiempo</sub></td>
    <td align="center" width="33%"><img src="docs/screenshots/marcador.webp" alt="Marcador" width="240" /><br/><sub><b>Marcador</b>: puntaje, faltas y período</sub></td>
  </tr>
</table>

## Funcionalidades

| Área | Qué permite |
|---|---|
| **Puntaje** | Sumar y restar puntos de local y visitante (hasta 3 dígitos por equipo). |
| **Faltas y período** | Contador de faltas por equipo y avance de período. |
| **Cronómetro** | Iniciar, pausar, sumar o restar tiempo (±1, +5, +10 min), fijar los minutos exactos y reiniciar. |
| **Conexión** | La app busca el tablero por BLE, se conecta y muestra el estado de la conexión. |
| **Reinicio** | Pone el marcador a cero sin desconectar. |

## Hardware

```mermaid
flowchart LR
    APP["📱 App Flutter<br/>flutter_blue_plus"] -- "BLE · comandos de texto" --> ESP["ESP32<br/>DOIT DevKit v1"]
    ESP -- "GPIO 5" --> C["Cronómetro<br/>4 dígitos"]
    ESP -- "GPIO 13" --> PL["Puntaje local<br/>3 dígitos"]
    ESP -- "GPIO 14" --> PV["Puntaje visitante<br/>3 dígitos"]
    ESP -- "GPIO 18 · 19" --> F["Faltas L / V<br/>1 dígito c/u"]
    ESP -- "GPIO 21" --> P["Período<br/>1 dígito"]
```

- Cada número es un **dígito de 7 segmentos armado con tiras de LEDs** direccionables: 5 LEDs por segmento, 35 por dígito, controlados con [FastLED](https://fastled.io/).
- Seis tiras independientes, una por indicador, en los pines indicados arriba.
- El brillo se ajusta con una constante del firmware (`BRIGHTNESS`, actualmente 150 de 255).

## Protocolo BLE

La app escribe comandos de texto en una característica BLE del ESP32 (servicio `4fafc201-1fb5-459e-8fcc-c5c9c331914b`):

| Comando | Acción |
|---|---|
| `L+` / `L-` | Punto para / quitar punto a local |
| `V+` / `V-` | Punto para / quitar punto a visitante |
| `FL+` / `FL-`, `FV+` / `FV-` | Faltas de local / visitante |
| `P+` | Siguiente período |
| `PLAY` / `PAUSA` | Iniciar / pausar el cronómetro |
| `T+`, `T-`, `T+5`, `T+10` | Ajustar el tiempo |
| `T:<min>` | Fijar los minutos (por ejemplo `T:20`) |
| `T_RESET` | Reiniciar el cronómetro |
| `R` | Reiniciar todo el marcador |

Un protocolo de texto tan simple permite probar el tablero desde cualquier app genérica de BLE, sin la app propia.

## Estructura

```
PoliBoard/
├── Tablero_ESP32/          # Firmware (PlatformIO, framework Arduino)
│   ├── platformio.ini
│   └── src/main.cpp        # Dibujo de dígitos, cronómetro y servidor BLE
└── tablero_facultad/       # App de control (Flutter)
    └── lib/main.dart       # Búsqueda, conexión y controles del marcador
```

## Cómo compilarlo

**Firmware** ([PlatformIO](https://platformio.org/)):

```bash
cd Tablero_ESP32
pio run -t upload        # compila y sube al ESP32 conectado por USB
pio device monitor       # monitor serie a 115200 baudios
```

**App** ([Flutter](https://docs.flutter.dev/get-started/install)):

```bash
cd tablero_facultad
flutter pub get
flutter run              # con un celular Android conectado
```

El APK firmado también se compila en GitHub Actions al publicar una etiqueta `vX.Y.Z` y queda disponible en [Releases](https://github.com/deandradevladimir-gif/PoliBoard/releases/latest).

## Autor

**Vladimir De Andrade** · [GitHub](https://github.com/deandradevladimir-gif)

## Licencia

Distribuido bajo la licencia [GNU GPL v3.0 o posterior](LICENSE).
