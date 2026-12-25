<div align="center">

# 🎛️ Botonera

**Una botonera de sonidos para Android: cargá tus audios, editalos y tocalos con un botón.**

[![Compilar APK](https://github.com/FedePuszko/botonera-sonidos/actions/workflows/build-apk.yml/badge.svg)](https://github.com/FedePuszko/botonera-sonidos/actions/workflows/build-apk.yml)
![Plataforma](https://img.shields.io/badge/plataforma-Android-3DDC84?logo=android&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-7-119EFF?logo=capacitor&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Web%20Audio%20API-F7DF1E?logo=javascript&logoColor=black)

</div>

<p align="center">
  <img src="docs/screenshots/principal.png" width="230" alt="Pantalla principal con diez botones">
  &nbsp;
  <img src="docs/screenshots/editor-1.png" width="230" alt="Editor: nombre, color, archivo o grabación y recorte">
  &nbsp;
  <img src="docs/screenshots/editor-2.png" width="230" alt="Editor: ecualizador, volumen y guardado">
</p>

## Descripción

Botonera es una aplicación de *soundboard* para el celular. Tiene hasta **diez botones**, y cada uno guarda un audio propio de **hasta 15 segundos**. Lo cargás desde tus archivos o lo grabás con el micrófono, lo recortás, lo ecualizás y lo tocás con un toque.

Los sonidos se guardan como archivos dentro de la app, no en el almacenamiento del navegador. Por eso siguen ahí aunque cierres la app, reinicies el teléfono o borres datos de navegación.

## Funcionalidades

**Sonidos**
- Diez botones personalizables, con nombre y color a elección.
- Carga de audio desde el dispositivo (MP3, WAV, M4A, OGG y otros formatos que soporte Android).
- Grabación con el micrófono, con corte automático a los 15 segundos y medidor de nivel.

**Edición**
- Recorte del fragmento a conservar, con vista de la forma de onda.
- Ecualizador de cinco bandas (60 Hz, 230 Hz, 910 Hz, 3,6 kHz y 14 kHz) con presets: *Plano*, *Graves+*, *Agudos+*, *Voz* y *Radio*.
- Volumen por sonido, con ajuste automático para evitar la saturación.
- Vista previa en vivo con los efectos aplicados, antes de guardar.

**Reproducción**
- Tocar un botón lo reproduce, y volver a tocarlo lo corta.
- Botón **Parar** para silenciar todo, modo **Uno a la vez** y volumen general.

**Datos**
- Guardado de cualquier sonido como archivo WAV en `Documentos/Botonera`.
- Respaldo completo de la botonera en un único archivo `.botonera`, que se puede exportar e importar.

## Instalación

No hace falta instalar herramientas de desarrollo: GitHub Actions compila el APK automáticamente.

1. Entrá a la pestaña **Actions** del repositorio.
2. Abrí la última ejecución de **Compilar APK** (tiene que estar en verde).
3. Descargá el artefacto **botonera-apk**, un `.zip` que contiene `app-debug.apk`.
4. Copiá el APK al teléfono y abrilo. Android te va a pedir permiso para instalar apps de orígenes desconocidos.

La compilación se ejecuta con cada `push` a `main`, o a mano desde **Run workflow**. Para actualizar, instalá el APK nuevo encima del anterior: los sonidos se conservan.

**Requisitos del dispositivo:** Android 6.0 o superior.

## Permisos

| Permiso | Para qué se usa |
| --- | --- |
| Micrófono | Solo al tocar **Grabar**. |
| Almacenamiento (Android 12 o anterior) | Guardar sonidos en `Documentos/Botonera`. En versiones más nuevas no se necesita. |

La app no usa internet ni envía datos a ningún servidor: todo el audio se procesa y se guarda en el propio dispositivo.

## Cómo funciona

| Componente | Detalle |
| --- | --- |
| Interfaz y lógica | Una sola página en HTML, CSS y JavaScript, sin dependencias (`www/index.html`). |
| Audio | Web Audio API: reproducción, filtros *biquad* para el ecualizador y renderizado final con `OfflineAudioContext`. |
| Grabación | `MediaRecorder` con cancelación de eco, supresión de ruido y control automático de ganancia desactivados, para conservar la señal original. |
| Almacenamiento | Capacitor Filesystem: un archivo WAV por sonido y un `config.json` con nombres y colores. En el navegador usa IndexedDB como alternativa. |
| Empaquetado | [Capacitor](https://capacitorjs.com/) 7, con los plugins Filesystem y Share. |
| Compilación | GitHub Actions (Node 22, JDK 21) y Gradle. |

**Procesamiento de cada sonido.** Al guardar, el recorte, el ecualizador y el volumen se aplican una sola vez y el resultado se normaliza para no pasar de 0 dBFS. Lo que se guarda es un WAV ya procesado, así que la reproducción es inmediata y no consume CPU extra.

**Formato de respaldo `.botonera`.** Es un contenedor binario simple: la marca `BTN1`, el largo del encabezado, un encabezado JSON con la configuración y los WAV concatenados.

## Estructura del proyecto

```
botonera-sonidos/
├── www/index.html              # Toda la aplicación
├── assets/                     # Íconos de origen
├── capacitor.config.json       # Identificador y configuración de Capacitor
├── package.json
└── .github/workflows/
    └── build-apk.yml           # Compilación automática del APK
```

La carpeta `android/` no se versiona: el flujo de trabajo la genera en cada compilación con `npx cap add android`.

## Desarrollo local

Requisitos: Node 22 o superior, JDK 21 y Android Studio con el SDK de Android.

```bash
npm install
npx cap add android
npx capacitor-assets generate --android
npx cap sync android
npx cap open android
```

Después hay que agregar los permisos de micrófono y almacenamiento al `AndroidManifest.xml` generado. El paso *Permisos de Android* de [`build-apk.yml`](.github/workflows/build-apk.yml) muestra exactamente qué se agrega.

Como la interfaz es una página estática, también se puede probar en un navegador de escritorio:

```bash
npx serve www
```

En el navegador no está disponible el almacenamiento nativo (se usa IndexedDB) ni el guardado en `Documentos`.

## Limitaciones conocidas

- El APK publicado por el flujo de trabajo es de tipo *debug*. Para distribuirlo en Google Play hay que generar un *bundle* firmado en modo *release*.
- Al desinstalar la app se borran los sonidos. Conviene exportar antes un respaldo con el botón 💾.
- Cada sonido admite hasta 15 segundos y la botonera tiene diez posiciones.

## Autor

Desarrollado por **Fede Puszko**.

- GitHub: [@FedePuszko](https://github.com/FedePuszko)
- LinkedIn: [federico-puszko](https://www.linkedin.com/in/federico-puszko)
