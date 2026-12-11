# 🤖 ESP32 Rover — Controlador Bluetooth Classic & Firmware PlatformIO

[![Platform](https://img.shields.io/badge/Android-Kotlin%20%2B%20Jetpack%20Compose-3DDC84?logo=android&logoColor=white)](#)
[![MCU](https://img.shields.io/badge/ESP32-WROOM--32%20%7C%20PlatformIO-E7352C?logo=espressif&logoColor=white)](#)
[![Bluetooth](https://img.shields.io/badge/Protocol-Bluetooth%20Classic%20SPP-0082FC?logo=bluetooth&logoColor=white)](#)
[![PWM](https://img.shields.io/badge/PWM-LEDC%202ch%20%7C%2010--bit%20%40%202kHz-00F0FF)](#)

Sistema completo de robótica móvil compuesto por una **aplicación móvil Android futurista** (estética neón y chasis metálico cepillado) y un **firmware C++ en PlatformIO para ESP32-WROOM-32** comunicados por **Bluetooth Classic (SPP / RFCOMM)**.

---

## 🎯 ¿En qué consiste el proyecto?

**ESP32 Rover** conecta un teléfono Android con un carrito robótico de tracción diferencial (2 motores DC tipo TT + puente H) sin necesidad de router Wi-Fi ni servidores externos:

- 📱 **App Android (`app/`)**:
  - **Joystick Virtual Diferencial**: Calcula en tiempo real la mezcla *Arcade Drive* de los motores izquierdo y derecho (`L:<izq>,R:<der>\n`).
    - ⬆️ **Arriba**: Ambos motores avanzan.
    - ⬇️ **Abajo**: Ambos motores retroceden.
    - ⬅️ / ➡️ **Izquierda / Derecha**: Giro diferencial suave o pivote sobre su propio eje.
  - **Estética Futurista Neón + Metálica**: Tipografía técnica (*Orbitron*, *Rajdhani*, *JetBrains Mono*), biseles en titanio cepillado, retícula táctica y retroalimentación háptica con retorno elástico al soltar.
  - **Botón de Conexión Bluetooth (`CONECTAR BT`)**: Gestiona permisos de Android 11/12+, lista dispositivos emparejados (destacando módulos ESP32) y escanea dispositivos cercanos.
  - **Indicador de Batería en Tiempo Real**: Barra neón segmentada que muestra la telemetría enviada por el ESP32 (`BAT:xx,V:x.xx`) junto al nivel de batería del teléfono.
  - **Consola ESP32, Calibración & Modos de Potencia**: Selector `50% ECO`, `75% SPORT`, `100% TURBO`, botón de paro de emergencia (**PARO**), visor TX/RX en vivo y calibración por software para **invertir el giro de cada motor** e **intercambiar el motor izquierdo/derecho** sin tocar el cableado.

- 🧠 **Firmware ESP32 PlatformIO (`firmware_esp32/`)**:
  - **Driver LEDC por Hardware**: 2 canales PWM independientes (`0` y `1`) para `ENA`/`ENB` a **2000 Hz** y **10 bits de resolución (`0..1023`)**, junto a 4 pines digitales (`IN1..IN4`) para controlar el sentido de giro de motores TT en puente H L298N.
  - **Compensación de arranque (*stiction*)**: Mapeo suave desde `TT_MIN_START_DUTY` hasta `1023` para vencer la fricción de los engranajes plásticos a baja velocidad.
  - **Telemetría de batería por `ADC1`**: Lectura calibrada en milivoltios con filtro exponencial (EMA) evitando conflictos con `ADC2` cuando Bluetooth está activo.
  - **Failsafe / Watchdog**: Detiene los canales PWM y desactiva las salidas de dirección al instante ante desconexión Bluetooth o si transcurren más de `1000 ms` sin recibir tramas en movimiento.

---

## 🛠️ ¿Para qué sirve?

- 🚀 Controlar de forma inalámbrica y de baja latencia robots móviles diferenciales con **ESP32-WROOM-32**.
- 🎓 Aprender e impartir talleres de **robótica educativa**, **electrónica de potencia (puentes H y PWM)** y **desarrollo Android + sistemas embebidos**.
- 🧪 Probar y depurar tramas serie por Bluetooth Classic SPP usando la consola TX/RX integrada sin herramientas externas.

---

## 🔌 Esquema de conexiones (Hardware)

<p align="center">
  <img src="circuit/bt-rover-robot.png" alt="Esquema de conexiones ESP32-WROOM-32, puente H L298N, motores TT y divisor de batería" width="800" />
</p>

| Función | Pin ESP32-WROOM-32 | Tipo / Canal LEDC | Pin Puente H (L298N) |
| :--- | :---: | :---: | :--- |
| 🛞 Motor Derecho Dirección A | `D12` (`GPIO 12`) | Digital `OUTPUT` | `IN1` |
| 🛞 Motor Derecho Dirección B | `D13` (`GPIO 13`) | Digital `OUTPUT` | `IN2` |
| ⚡ Motor Derecho Velocidad | `D26` (`GPIO 26`) | PWM Canal `0` (`LEDC`) | `ENA` *(retirar jumper)* |
| 🛞 Motor Izquierdo Dirección A | `D14` (`GPIO 14`) | Digital `OUTPUT` | `IN3` |
| 🛞 Motor Izquierdo Dirección B | `D27` (`GPIO 27`) | Digital `OUTPUT` | `IN4` |
| ⚡ Motor Izquierdo Velocidad | `D25` (`GPIO 25`) | PWM Canal `1` (`LEDC`) | `ENB` *(retirar jumper)* |
| 🔋 Sensor Batería (Divisor `100kΩ / 47kΩ`) | `D34` (`GPIO 34`) | `ADC1_CH6` | Punto medio del divisor resistivo |
| 💡 LED Estado Bluetooth | `D2` (`GPIO 2`) | Digital `OUTPUT` | LED integrado en la placa DevKit |

> \* **Nota para L298N:** Retira los *jumpers* de `ENA` y `ENB` para conectar allí `D26` y `D25` respectivamente. Recuerda **unir las tierras (GND)** de la batería de motores, el puente H y el ESP32. Si al programar el ESP32 por USB con `D12` conectado aparece un error de flasheo, desconecta `IN1` (`D12`) momentáneamente mientras cargas el código.

---

## 🛠️ Secuencia de armado del robot (Chasis en caja PVC)

Este montaje utiliza una **caja eléctrica de paso en PVC con tapa atornillable** como chasis compacto y protector para toda la electrónica.

**Materiales mecánicos adicionales:** 1 caja de paso cuadrada de PVC, 4 cinchos/precintos plásticos (*zip ties*), 2 motorreductores TT con sus ruedas y 1 portapilas `2×18650` con interruptor deslizante integrado.

### 1. Perforar los laterales y fijar los motorreductores TT
- Abre el troquel circular trasero de la caja (servirá más adelante para acceder al interruptor de batería y al puerto USB del ESP32).
- Haz pequeños orificios en las dos caras laterales para pasar dos cinchos plásticos por motor y un orificio adicional junto a cada motor para introducir su par de cables hacia el interior.
- Sujeta ambos **motorreductores TT** por fuera de las paredes laterales (simétricos y alineados al mismo nivel) apretando bien los cinchos.

<p align="center">
  <img src="docs/montaje/paso_1_motores_cinchos.jpg" alt="Paso 1: Perforaciones en caja PVC y motor TT sujeto con cinchos plásticos" width="680" />
</p>

### 2. Colocar el portapilas 2×18650 y ordenar los cables internos
- Ubica el **portapilas doble `18650`** en el fondo de la caja.
- Introduce y deja holgados los cables trenzados de cada motor (por ejemplo, par **azul/blanco** para un lado y **verde/blanco** para el otro) junto con los cables **rojo (`+`)** y **negro (`-`)** del portapilas.
- *Recomendación:* Deja el interruptor en `OFF` o retira una celda `18650` mientras realizas las conexiones eléctricas.

<p align="center">
  <img src="docs/montaje/paso_2_bateria_cables.jpg" alt="Paso 2: Vista superior interna con portapilas 18650 y cables de motores" width="680" />
</p>

### 3. Alinear el interruptor deslizante con la ventana trasera
- Asegúrate de que el interruptor `ON/OFF` del portapilas quede mirando hacia la perforación circular trasera de la caja para poder encender y apagar el robot sin retirar la tapa.

<p align="center">
  <img src="docs/montaje/paso_3_interruptor_trasero.jpg" alt="Paso 3: Interruptor deslizante del portapilas accesible desde la abertura trasera" width="680" />
</p>

### 4. Preparar las puntas y cablear L298N, divisor y ESP32
- Pela y estaña las puntas de los cables de los motores y de la batería para evitar falsos contactos o hilos sueltos dentro de las borneras.
- Realiza el cableado completo siguiendo el **Esquema de conexiones** anterior:
  - Motores a `OUT1/OUT2` y `OUT3/OUT4` del **L298N**.
  - Alimentación de batería (`12V` y `GND`) al L298N y al **divisor resistivo `100 kΩ / 47 kΩ`** conectado a `D34`.
  - Señales `D12, D13, D26, D14, D27, D25` y alimentación `5V/VIN + GND` hacia la mini protoboard con el **ESP32-WROOM-32**.

<p align="center">
  <img src="docs/montaje/paso_4_puntas_cableado.jpg" alt="Paso 4: Puntas de cables preparadas y estañadas listas para conectar al circuito" width="680" />
</p>

### 5. Acomodar el ESP32 con acceso USB por la ventana trasera
- Coloca la mini protoboard y el **ESP32-WROOM-32** por encima del portapilas orientando el **conector USB hacia la parte trasera**.
- Si es necesario, amplía con una muesca la parte superior de la abertura trasera para que el conector USB del ESP32 quede totalmente libre justo sobre el interruptor de batería. Así podrás cargar firmware y depurar por USB sin destapar el robot.

<p align="center">
  <img src="docs/montaje/paso_5_acceso_usb_esp32.jpg" alt="Paso 5: Acceso trasero al puerto USB del ESP32, protoboard e interruptor" width="680" />
</p>

### 6. Insertar las ruedas en los ejes TT
- Presiona las dos ruedas sobre los ejes blancos de los motorreductores hasta el tope, comprobando que giren libremente sin rozar con las paredes de la caja ni con los cinchos.

<p align="center">
  <img src="docs/montaje/paso_6_ruedas_tt.jpg" alt="Paso 6: Rueda montada sobre el eje del motorreductor TT" width="680" />
</p>

### 7. Cerrar la tapa superior y realizar la prueba final
- Cierra la tapa superior de la caja PVC fijándola con tornillos (dos en esquinas diagonales bastan para abrirla rápido cuando lo necesites).
- *Tip de conducción:* La base lisa de PVC puede deslizar sobre pisos pulidos o puedes agregarle una pequeña rueda loca (*caster*) o patín deslizante al frente. Si al probar con la app alguna rueda gira al revés o los lados quedan invertidos, corrígelo al instante desde el panel de calibración de **ESP32 Rover** sin reabrir el chasis.

<p align="center">
  <img src="docs/montaje/paso_7_robot_terminado.jpg" alt="Paso 7: Vista frontal y vista trasera del robot terminado con tapa atornillada" width="760" />
</p>

---

## 🚀 Cómo se usa (Paso a paso)

### Paso 1: Cargar el firmware en el ESP32

Puedes subir el código (`firmware_esp32/src/main.cpp`) usando **Arduino IDE** o **PlatformIO**:

#### Opción A: Con Arduino IDE (paso a paso)
1. **Preparar el sketch `.ino`:**
   - Crea una carpeta en tu computadora llamada **`ESP32_Rover`**.
   - Copia el archivo `firmware_esp32/src/main.cpp` dentro de esa carpeta y **renómbralo a `ESP32_Rover.ino`** *(Arduino IDE exige que el archivo `.ino` esté dentro de una carpeta con el mismo nombre)*.
   - Abre `ESP32_Rover.ino` haciendo doble clic o desde **Archivo → Abrir**.
   - *(No necesitas instalar librerías externas: `BluetoothSerial.h` y `Preferences.h` ya vienen incluidas en el paquete de ESP32).*
2. **Instalar el soporte para placas ESP32 (solo la primera vez):**
   - Abre **Archivo → Preferencias** *(en macOS: **Arduino IDE → Settings**)*.
   - En el campo **URLs adicionales de gestor de placas**, pega la siguiente URL y haz clic en **Aceptar**:
     ```text
     https://espressif.github.io/arduino-esp32/package_esp32_index.json
     ```
   - Abre **Herramientas → Placa → Gestor de tarjetas** (ícono de placa en la barra lateral izquierda), busca **`esp32` by Espressif Systems** e instálala *(el firmware es compatible tanto con la versión 2.x como con la 3.x)*.
3. **Seleccionar placa y puerto USB:**
   - Conecta tu **ESP32-WROOM-32** a la computadora con un cable USB de datos.
   - En **Herramientas → Placa**, elige **`ESP32 Dev Module`**.
   - En **Herramientas → Puerto**, selecciona el puerto serie correspondiente (`COMx` en Windows, `/dev/ttyUSB0` o `/dev/cu.usbserial-*` en Linux/macOS).
   - *(Opcional)* En **Herramientas → Upload Speed**, puedes usar `921600` (o bajarlo a `115200` si falla la subida).
4. **Compilar y subir el código:**
   - Pulsa el botón **Subir** (ícono de flecha `→` en la parte superior izquierda).
   - Si en la consola inferior aparece `Connecting........_____.....`, mantén presionado el botón **`BOOT`** de la placa ESP32 durante 1–2 segundos hasta que comience a escribir (`Writing at 0x00010000...`) y luego suéltalo.
   - Si el ESP32 ya está conectado al circuito y falla la carga, desconecta temporalmente el cable del pin **`D12` (`GPIO 12`)** mientras subes el programa y vuelve a conectarlo al terminar.
5. **Comprobar en el Monitor Serie:**
   - Abre **Herramientas → Monitor Serie** (ícono de lupa arriba a la derecha) y ajusta la velocidad a **`115200 baud`**.
   - Presiona el botón **`EN` / `RST`** del ESP32 y verifica que aparezcan los mensajes:
     `[BT] Listo. Empareja y conecta a "ESP32_ROVER"` y `[LEDC] 2 canales (ENA/ENB) @ 2000 Hz, 10 bits (duty max = 1023)`.

#### Opción B: Con PlatformIO
1. Abre la carpeta `firmware_esp32/` en **VS Code con PlatformIO** (o usa la CLI `pio`).
2. Conecta tu placa **ESP32-WROOM-32** por USB y ejecuta:
   ```bash
   cd firmware_esp32
   pio run --target upload
   pio device monitor
   ```
3. Verifica en el monitor serial que aparezca:
   `[BT] Listo. Empareja y conecta a "ESP32_ROVER"` y `[LEDC] 2 canales (ENA/ENB) @ 2000 Hz, 10 bits (duty max = 1023)`.

### Paso 2: Instalar (o compilar) la App Android
La aplicación ya se encuentra compilada y lista para instalar:
1. **Desde GitHub Releases (recomendado, descarga directa):**
   Descarga el último APK generado automáticamente desde [GitHub Releases (`app-debug.apk`)](https://github.com/W4k4ndA/BT-rover-robot/releases/latest/download/app-debug.apk) o escanea este código QR directamente desde tu teléfono Android:

   <p align="center">
     <a href="https://github.com/W4k4ndA/BT-rover-robot/releases/latest/download/app-debug.apk">
       <img src="qr-descarga-apk.png" alt="QR de descarga directa del APK en GitHub Releases" width="220" />
     </a>
   </p>

2. **Desde el repositorio (APK precompilado):** También puedes descargar e instalar el archivo [`apk/esp32-rover.apk`](apk/esp32-rover.apk).
3. **Compilación manual (opcional, desde el código fuente en `app/`):**
   Si deseas compilarla tú mismo, abre el proyecto raíz en Android Studio / AI Studio o ejecuta:
   ```bash
   gradle :app:assembleDebug
   ```
   y luego instala el APK generado en tu dispositivo Android.

### Paso 3: Emparejar y conducir
1. En el teléfono, pulsa **CONECTAR BT** en la esquina superior derecha.
2. Concede los permisos de Bluetooth y activa el adaptador si se solicita.
3. Pulsa **ESCANEAR** (o selecciona `ESP32_ROVER` en dispositivos vinculados).
4. Cuando el LED cambie a **verde neón**, desliza el **joystick virtual** para conducir y observa en tiempo real el consumo PWM de cada motor y el nivel de batería del robot.

---

## 📡 Protocolo de comunicación SPP

- **App ➡️ ESP32 (Comandos de motor ~22 Hz + Keepalive 250 ms):**
  - Por defecto: `L:<izq>,R:<der>\n` (ej. `L:210,R:255`, `L:-180,R:180`, `L:0,R:0`).
  - Formatos alternativos configurables en la pestaña **ESP32**: `M:<izq>,<der>`, `<izq>,<der>`, `L<izq> R<der>`.
  - Configuración Bluetooth persistente (NVS): `NAME:<nuevo_nombre>\n` (guarda el nombre y reinicia el ESP32) y `NAME_RESET\n` (restaura `ESP32_ROVER`).
- **ESP32 ➡️ App (Telemetría cada 1000 ms):**
  - `BAT:<porcentaje>,V:<voltaje>\n` (ej. `BAT:84,V:7.92`).
  - Confirmación de renombrado: `NAME_OK:<nombre>\n` o `NAME_ERR:<detalle>\n`.

---

## 🧪 Ejercicios y prácticas recomendadas

Una vez armado el robot y en funcionamiento, puedes realizar estas prácticas progresivas:

1. ⚖️ **Calibración de zona muerta y arranque (*Stiction*):**
   - Modifica `TT_MIN_START_DUTY` en `firmware_esp32/src/main.cpp` (entre `0` y `350`) y observa cómo cambia la suavidad del arranque lento usando el modo **50% ECO** de la app.
2. 🔄 **Corrección de deriva mecánica (Trimming):**
   - Si un motor TT gira ligeramente más rápido que el otro al ir recto (`L:255,R:255`), agrega un factor de compensación (por ejemplo `0.95f`) en `applyMotorCommands()` para que el carrito siga una línea recta perfecta.
3. 🚧 **Sensor ultrasónico anticolisión (HC-SR04):**
   - Añade un HC-SR04 al ESP32 y bloquea el avance (`leftSpeed > 0 && rightSpeed > 0`) si detecta un obstáculo a menos de `20 cm`, enviando una alerta por SerialBT hacia el visor RX de la app.
4. ⚡ **Perfilado de descarga de batería bajo carga:**
   - Registra la caída de voltaje reportada en `V:x.xx` cuando el carrito pasa de reposo a **100% TURBO** y ajusta el parámetro `alpha` del filtro exponencial EMA (`filteredBatteryVolts`) para equilibrar rapidez y estabilidad de lectura.
5. 🏁 **Circuito de slalom y control proporcional:**
   - Coloca 5 conos en el suelo y cronometra el recorrido comparando el modo **50% ECO**, **75% SPORT** y **100% TURBO**, midiendo cómo influye el límite de potencia en la precisión de las curvas cerradas.
6. 🔦 **Luces de freno y reversa automáticas:**
   - Conecta LEDs traseros a dos pines extra del ESP32 que se enciendan automáticamente cuando `currentLeftCmd < 0 && currentRightCmd < 0` (reversa) o cuando ambos pasen de movimiento a `0` (freno).
7. 🧭 **Control de rumbo en lazo cerrado con IMU (MPU6050):**
   - Integra un giroscopio MPU6050 por I2C y un controlador PID sencillo en el ESP32 para mantener el ángulo recto aunque el suelo tenga desniveles cuando la app envíe `joyX = 0`.
