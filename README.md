# NekoMi-Updates

Repositorio público para el manifiesto y las APK que usa el actualizador de NekoMi. El código fuente puede permanecer privado.

## Primera configuración

1. Crea en GitHub un repositorio **público** llamado exactamente `NekoMi-Updates`.
2. Sube `README.md`, `.gitignore` y `update.json` a la raíz de la rama `main`.
3. Compila desde el proyecto de NekoMi la versión puente 0.5.7 (`versionCode` 12), firmándola con la misma clave que la app instalada.
4. Crea en este repositorio una GitHub Release con etiqueta `v0.5.7` y adjunta el APK con el nombre exacto `NekoMi-0.5.7.apk`.
5. Comprueba que el manifiesto y el enlace al APK abran sin iniciar sesión. Actualiza el SHA-256 de `update.json` con el valor del APK publicado.
6. Instala la APK 0.5.7 manualmente una sola vez en cada dispositivo que use la 0.5.6. Las versiones anteriores no conocen este repositorio.

Después, para publicar 0.5.8, incrementa `versionCode` a 13, crea la Release `v0.5.8`, adjunta `NekoMi-0.5.8.apk` y cambia el manifiesto a 0.5.8. Sube `update.json` a `main` después de que la APK ya esté disponible.

El actualizador pregunta antes de abrir el instalador de Android; no instala APK silenciosamente. No guardes aquí claves privadas, tokens de GitHub ni la clave de firma.

## URL que consulta NekoMi

`https://raw.githubusercontent.com/Stewaruwu/NekoMi-Updates/main/update.json`

La app incluye esta dirección desde la versión puente 0.5.7.
