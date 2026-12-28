# LUMIO · Luces ESP32 Web

Control de luces/relés, entradas y sensores con **ESP32** desde el celular, mediante una página web hecha con **Google Apps Script** (varias placas en una sola página).

![Módulo de 8 relés manejado por un ESP32-S2 Mini, con su pantalla LCD encendida](imagenes/placa-en-marcha.jpg)

## Así se ve LUMIO

LUMIO prende y apaga luces de verdad: tocás un botón en el celular, la orden viaja por internet y el **ESP32** acciona el **relé** que corta o da paso a la corriente de la lámpara.

**📱 Celular → ☁️ Internet → 📟 ESP32 → 🔌 Relé → 💡 Luz**

### En el celular

| Prender y apagar | Preguntar por voz |
|:---:|:---:|
| <img src="imagenes/celular-luces.png" width="300" alt="Página de LUMIO en el celular con tres luces y sus botones"> | <img src="imagenes/celular-voz.png" width="300" alt="Página de LUMIO respondiendo si la luz del living está prendida"> |
| Cada luz tiene su botón. La del patio se maneja sola por horario. | Le preguntás y te contesta por escrito y hablando. |

*Pantallas con datos de ejemplo.*

### Los relés y la pantalla

| Relés | Pantalla LCD |
|:---:|:---:|
| <img src="imagenes/reles-prendidos.jpg" width="420" alt="Módulo azul de 8 relés con dos luces rojas encendidas"> | <img src="imagenes/pantalla-lcd.jpg" width="420" alt="Pantalla LCD que dice WiFi OK, Nube OK, R1 y E1 OK"> |
| Módulo de 8 relés con un ESP32-S2 Mini. Las luces rojas marcan los dos relés que están prendidos. | Muestra si hay WiFi y conexión con la nube, qué placa es (**R1** = Reles1) y cómo está la entrada 1 (**E1:OK** = sin alarma). |

### Menos cables: relés por I2C

<img src="imagenes/modulo-reles-i2c.jpg" width="600" alt="Módulo rojo de 8 relés con una plaquita PCF8574 encima">

Con una plaquita **PCF8574**, los 8 relés se manejan con solo dos cables de datos, los mismos que usa la pantalla. También se pueden conectar los relés directo a los pines del ESP32.

### Las placas

<img src="imagenes/placas-esp32.jpg" width="600" alt="Tres placas ESP32 numeradas: una suelta, una en base con borneras y una en base con pines">

Sirven los ESP32 comunes de 30 y 38 pines y el ESP32-S2 Mini, sueltos o montados en una base con borneras o pines. Se pueden usar varias placas a la vez y todas aparecen en la misma página.

<details>
<summary>📷 Ver todo el equipo junto</summary>

<img src="imagenes/todo-el-equipo.jpg" width="600" alt="Todo el equipo: módulos de relés, pantalla LCD y placas ESP32">

</details>

## Qué incluye
- `Subir_a_Apps_Script.pyw`: programa de escritorio (Python 3 + Tkinter, Windows) que hace todo:
  - instala Node.js, clasp y arduino-cli de forma portátil en `Dependencias_Ofline` (se descargan una sola vez);
  - crea el `.ino`, el `Codigo.gs` y la `Pagina.html` con tus datos (pines, WiFi, clave);
  - sube y publica el script en Google con clasp;
  - compila y graba el ESP32 por USB o por WiFi (OTA).
- **Luz crepuscular**: cada salida puede prenderse y apagarse sola por horario y/o sensor de luz (solapa «Crepuscular» de la página). La hora la lleva el propio ESP32 por internet (NTP) y toma la zona horaria del lugar donde está instalado.
- **Actualizar el ESP32 desde cualquier parte**: el botón **☁️ Publicar firmware** compila y sube el programa a tu Google Drive; desde la página se toca **⬆️ Actualizar placa** y el ESP32 se instala la versión nueva solo. La primera vez que una placa recibe este sketch hay que grabarla por cable o por WiFi en su misma red; después ya se actualiza por la nube. La primera vez hay que dar permiso a Drive (función `autorizarDrive` en el editor de Apps Script).
- **⚡ Tiempo real (rayito)**: la placa y la página se hablan por MQTT (servidores públicos EMQX y HiveMQ, con cambio automático si uno está bloqueado en tu red). Los botones responden al instante y la página muestra qué servidor se está usando. La casilla «Tiempo real» del programa está tildada por defecto y avisa si la dejás apagada al grabar. Si no está tildada, la placa solo funciona por Google (más lento).
- **🎤 Preguntas y órdenes por voz**: el botón del micrófono de la página contesta por escrito y hablando («¿cómo está todo?», «¿está prendida R1?») y acciona salidas. Se pueden pedir varias cosas juntas («apagá R1 y prendé R3 y decime la presión»); escucha una vez por toque. No usa inteligencia artificial. Google no permite el micrófono dentro de la página, por eso escucha en otra ventana (en el celular, con la misma vista de la página) que se cierra sola; el reconocimiento lo hace el navegador (Chrome) y necesita internet.
- Sensores (LDR, presión, PIR, DS18B20, DHT22/11, analógico genérico) y reglas automáticas.
- Librerías extra y código propio para módulos nuevos.
- `Tutorial_Luces_ESP32.docx`: tutorial paso a paso.
- `Construir_exe.bat`: arma el `.exe` con PyInstaller.

## Cómo usarlo
1. Instalá Python 3 con Tkinter (Windows).
2. Ejecutá `Subir_a_Apps_Script.pyw`.
3. Seguí los pasos ① a ⑤ de la ventana (o **⚡ HACER TODO**).

## Instalador (.exe)
El `.exe` no está en el código: se publica en [Releases](https://github.com/gustavomayoraz/luces-esp32-web/releases).

⬇️ **[Descargar Subir_a_Apps_Script.exe](https://github.com/gustavomayoraz/luces-esp32-web/releases/latest/download/Subir_a_Apps_Script.exe)**

## Privacidad
No subas `config_subir_script.json` ni la carpeta `Control_Reles`: tienen tu clave de la página y la contraseña del WiFi. El `.gitignore` ya los excluye.
