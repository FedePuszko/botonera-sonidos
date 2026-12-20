# 🎛️ Botonera

Botonera de sonidos (soundboard) para Android. Hasta **10 botones**, cada uno con un audio propio de **hasta 15 segundos** que se puede cortar en cualquier momento. Los sonidos se guardan en el propio celular, sin depender del navegador.

## Funcionalidades

- **10 botones personalizables**: nombre y color a elección.
- **Cargar audios** desde el celular (MP3, WAV, M4A, OGG…) o **grabarlos con el micrófono** (corte automático a los 15 s).
- **Recorte**: elegís qué fragmento conservar, con vista de la forma de onda.
- **Ecualizador de 5 bandas** (60 Hz, 230 Hz, 910 Hz, 3.6 kHz, 14 kHz) con presets: Plano, Graves+, Agudos+, Voz y Radio.
- **Volumen por sonido**, con control automático para evitar la distorsión.
- **Probar en vivo** el sonido con los efectos aplicados antes de guardarlo.
- **Reproducción**: tocar un botón lo reproduce, tocarlo de nuevo lo corta. Botón **■ Parar** para cortar todo, modo "Uno a la vez" y volumen general.
- **Guardar un sonido en el dispositivo** como archivo WAV (`Documentos/Botonera`).
- **Respaldo**: exporta e importa toda la botonera en un único archivo `.botonera`.
- **Almacenamiento persistente**: los sonidos se guardan como archivos dentro de la app. Borrar los datos del navegador no los afecta.

## Cómo obtener el APK

No hace falta instalar nada en la PC: GitHub compila la app automáticamente.

1. Entrá a la pestaña **Actions** de este repositorio.
2. Abrí la última ejecución de **Compilar APK** (tiene que estar en verde).
3. Bajá el artefacto **botonera-apk** (un .zip que contiene `app-debug.apk`).
4. Pasá el APK al celular y abrilo. Android va a pedir permiso para instalar de orígenes desconocidos.

La compilación se lanza sola con cada `git push` a la rama `main`, o a mano con **Run workflow**.

## Permisos de la app

- **Micrófono**: solo se usa cuando tocás **🎙 Grabar**.
- **Almacenamiento (Android 12 o anterior)**: para guardar sonidos en `Documentos/Botonera`. En versiones más nuevas no hace falta.

## Tecnología

- Aplicación web en HTML, CSS y JavaScript sin dependencias, en `www/index.html`.
- Web Audio API para la reproducción, el ecualizador (filtros biquad) y el renderizado de los efectos.
- [Capacitor](https://capacitorjs.com/) para empaquetarla como app Android, con los plugins Filesystem y Share.
- GitHub Actions para compilar el APK.

## Compilar en tu PC (opcional)

Requisitos: Node 22+, JDK 21 y Android Studio con el SDK de Android.

```
npm install
npx cap add android
npx capacitor-assets generate --android
npx cap sync android
npx cap open android
```

Después hay que agregar los permisos de micrófono y almacenamiento al `AndroidManifest.xml` generado, como hace el paso "Permisos de Android" de `.github/workflows/build-apk.yml`.

## Modificar la app

Todo el código está en `www/index.html`. Después de editarlo, un `git push` genera un APK nuevo. Para cambiar el nombre o el identificador (`com.fede.botonera`), editá `capacitor.config.json`.

## Notas

- El APK es de tipo *debug*: se instala sin problema, pero no sirve para publicar en Play Store (para eso hay que firmarlo como *release*).
- Para actualizar la app, instalá el APK nuevo encima: los sonidos se conservan.
- Si necesitás desinstalarla, exportá antes un respaldo desde el botón 💾: al desinstalar se borran los sonidos.
