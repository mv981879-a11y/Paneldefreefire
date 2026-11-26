# BR Hub — Android / Capacitor

App Android offline basada en el dashboard BR Hub. La interfaz, el manifiesto y el icono SVG viven en `web/`; Capacitor copia esos recursos a `www/` y los sincroniza con el proyecto Android.

## Requisitos

- Node.js 22 o superior y npm.
- Java 21.
- Android SDK Platform 36 y Build Tools 36.0.0.

## Compilar localmente

```bash
npm ci
npm run android:debug
```

El APK debug queda en `android/app/build/outputs/apk/debug/app-debug.apk`. No es un APK firmado para publicación en Google Play.

## GitHub Actions

El workflow `.github/workflows/android-debug.yml` se ejecuta al hacer push o pull request a `main`/`master`, y también puede iniciarse desde **Actions → Android debug APK → Run workflow**. Al terminar, abre la ejecución y descarga el artifact **`br-hub-debug-apk`** (disponible durante 14 días).

Para usarlo, sube este proyecto a un repositorio GitHub y habilita GitHub Actions. No requiere secretos de firma ni credenciales.

## Icono y manifiestos

- `web/manifest.webmanifest`: manifiesto web para modo standalone y orientación vertical.
- `web/icons/br-hub.svg`: fuente vectorial local, sin imágenes externas; genera las variantes PNG legacy por densidad y el icono de la WebView.
- `android/app/src/main/res/mipmap-anydpi-v26/`: iconos adaptativos Android con foreground vectorial.
- `capacitor.config.json`: identificador `com.brhub.mobile` y nombre de app.
- `android/app/src/main/AndroidManifest.xml`: manifiesto nativo de Android, creado por Capacitor.

Los ajustes de BR Hub usan `localStorage` de la WebView y permanecen en el dispositivo; la app no carga recursos remotos.
