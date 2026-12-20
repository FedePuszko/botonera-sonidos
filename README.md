# Botonera para Android

App de botonera de sonidos: 10 botones, cada uno con un audio propio de hasta 15 segundos
que se puede cortar en cualquier momento.

Los sonidos se guardan **como archivos dentro de la app** (carpeta privada de Android),
no en el navegador. Borrar datos de Chrome no los afecta. Solo se pierden si desinstalás la app
o borrás sus datos desde Ajustes, y para eso está el respaldo (botón 💾).

## Cómo obtener el APK (sin instalar nada en tu PC)

1. Creá un repositorio en GitHub (puede ser privado).
2. Subí **todo el contenido de esta carpeta** (incluida la carpeta oculta `.github`).
   Si la subís arrastrando archivos en la web de GitHub y `.github` no aparece,
   usá GitHub Desktop o `git push` desde la terminal.
3. Entrá a la pestaña **Actions** del repositorio. El flujo "Compilar APK" arranca solo
   (o lo lanzás con "Run workflow"). Tarda unos 5–8 minutos.
4. Cuando termine en verde, abrí esa ejecución y bajá el artefacto **botonera-apk**
   (es un .zip con `app-debug.apk`).
5. Pasá el APK al celular (Drive, cable, WhatsApp, etc.) y abrilo.
   Android va a pedir permiso para "instalar apps de orígenes desconocidos": aceptalo para
   el programa desde el que lo abrís.

## Uso

- Tocá un espacio con **+** para agregar un sonido: elegí un archivo de audio, ponele nombre y color.
- Si el audio dura más de 15 s, elegís desde dónde empieza el fragmento.
- Tocá un botón para reproducir; tocalo de nuevo para cortarlo. **■ Parar** corta todo.
- **✎ Editar** permite cambiar nombre, color o sonido, o borrar un botón.
- **💾 Respaldo**: exporta toda la botonera a un archivo `.botonera` (lo guardás en Drive,
  Archivos, etc.) e importa uno para restaurarla o pasarla a otro celular.

## Compilar en tu PC (opcional)

Requisitos: Node 22+, JDK 21 y Android Studio (SDK).

```
npm install
npx cap add android
npx capacitor-assets generate --android
npx cap sync android
npx cap open android      # compilar y ejecutar desde Android Studio
```

## Cambiar la app

Todo el código de la app está en `www/index.html`. Después de editarlo, hacé `git push`
y GitHub genera un APK nuevo. Para cambiar el nombre o el identificador
(`com.fede.botonera`), editá `capacitor.config.json`.

## Notas

- El APK es de tipo *debug*: se instala sin problema, pero no sirve para subir a Play Store
  (para eso hace falta firmarlo como *release*).
- Para actualizar la app, instalá el APK nuevo encima: los sonidos se conservan.
