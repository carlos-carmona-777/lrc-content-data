# lrc-content-data

Datos públicos del **contenido editorial** de la app *Las Respuestas
Católicas* (iOS y Android): artículos, bloques, glosario, documentos e
imágenes producidos en el editor web (`misa-editorV2-swift`, proyecto
`las-respuestas-catolicas`). La app consulta el `content-manifest.json` de
este repo y descarga el bundle e imágenes que hayan cambiado, sin necesidad
de una nueva versión en App Store / Play Store.

Es el gemelo de `lame-content-data` (La Misa Explicada): mismo formato,
mismo código de app, distinto producto. Ver `PRODUCTOS_LME_LRC.md` (repo
`LaMisaExplicada`) para la arquitectura "un código, dos apps", y
`CONTENIDO_OTA_DISENO.md` (repo `SWIFT`) para el diseño del canal OTA.

Diferencia con el repo de LME: Las Respuestas Católicas no tiene módulo
litúrgico, así que aquí **no** hay `dataFiles` (homilías, santoral, parches
de lecturas/Horas) ni `liturgy-hotfix.json`.

Este repo es **público por necesidad**: la app lo descarga sin credenciales
(un token incrustado en el binario sería extraíble y no rotable sin release
de tienda). Expone exactamente los mismos bytes que cualquiera obtiene
instalando la app gratis.

## Archivos

| Archivo | Qué es |
|---|---|
| `content-manifest.json` | Índice: `contentVersion`, `minSchema`, `baseUrl` y `file`/`bytes`/`sha256` del bundle y de cada imagen vigente. La app lo lee primero. |
| `content_bundle.json` | El contenido editorial completo (mismo artefacto que empaca la app: `LasRespuestasCatolicas/Resources/` en iOS, `app/src/lrc/assets/` en Android). |
| `content-control.json` | Canal de control remoto (purga, versión urgente, intervalo de chequeo, kill-switch de banderas). Se lee de `raw.githubusercontent.com` (rama `main`), no del Release. |
| `*.jpg` / `*.png` / `*.webp` | Imágenes editoriales referenciadas por el bundle. |

## Cómo se publica

Nunca a mano. Desde el repo `SWIFT`, carpeta `migracion/`:

```bash
node publish-content.mjs --repo lrc-content-data --no-liturgy --hosting=../lrc-content-data \
  --bundle=../LaMisaExplicada/LasRespuestasCatolicas/Resources/content_bundle.json \
  --images=../LaMisaExplicada/LasRespuestasCatolicas/Resources/Images \
  --media=../LaMisaExplicada/LasRespuestasCatolicas/Resources/Media \
  --android-assets=../../ANDROID/LaMisaExplicadaAndroid/android/app/src/lrc/assets
```

Eso copia manifest, bundle e imágenes nuevas a esta carpeta; luego commit +
push a `main` (**con OK explícito**: es un canal que llega a usuarios
reales). El workflow `publish.yml` arma un Release nuevo que `latest` toma.
