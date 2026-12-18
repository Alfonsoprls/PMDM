# E3 · Reproductor de vídeo

Alfonso Bercedo Núñez · DAM2 · PMDM · UD3 · Sesión 3 (11/12/2026)

Proyecto de partida: P3_Video (Media3 1.5.1). Paquete `es.prometeo.pmdm.ud3.e3`. Logcat: `tag:E3`.

## Niveles completados

| Nivel | Qué hace | Hecho |
|---|---|---|
| Nivel 1 (5) | `PlayerView` que reproduce `video_prueba.mp4` de `res/raw` al abrir la app (URI `android.resource://<paquete>/<id>`) | ✅ |
| Nivel 2 (3) | Lista con el vídeo local y el de red (`setMediaItems`), botones Anterior/Siguiente (`seekToPreviousMediaItem()` / `seekToNextMediaItem()`) y un texto con el título y el estado en español: «Cargando…», «Listo», «Terminado» | ✅ |
| Reto (2) | Subtítulos `subtitulos.vtt` en el vídeo local (`SubtitleConfiguration`, `TEXT_VTT`, idioma `es`, activos por defecto); mensaje de error comprensible según `error.errorCode` con botón Reintentar (`prepare()`); al girar se sigue en el mismo vídeo y en el mismo punto | ✅ |

## Captura

![Captura de E3](captura.png)

## Secuencia de estados vista en Logcat

Al abrir la app, el vídeo local se reproduce entero y pasa solo al de red, que también termina:

```
PENDIENTE: pegar aquí mi Logcat (tag:E3) desde que se abre la app hasta Terminado
```

El reproductor empieza en **IDLE** y `prepare()` lo pasa a **BUFFERING**, porque está cargando datos. Cuando tiene suficiente pasa a **READY** y, como `playWhenReady` es verdadero, empieza a sonar. Al acabar el último vídeo pasa a **ENDED**.

Con modo avión y el vídeo de red:

```
PENDIENTE: pegar aquí mi Logcat (tag:E3) en modo avión y después de Reintentar
```

Tras un error, el reproductor vuelve a **IDLE**. El botón Reintentar llama otra vez a `prepare()`.

## Cómo funciona

- **Ciclo de vida:** el `ExoPlayer` se crea en `onStart()` y se libera en `onStop()`. Antes de liberarlo se guardan el índice, la posición y `playWhenReady`.
- **Girar la pantalla:** la actividad se destruye y se vuelve a crear. Por eso esos tres datos también se guardan en `onSaveInstanceState` y se recuperan en `onCreate`. Así `setMediaItems(lista, indice, posicion)` empieza donde se había quedado.
- **Subtítulos:** el `.vtt` está en `res/raw`. Para que ExoPlayer lo pueda leer, `app/build.gradle.kts` lleva `androidResources { noCompress.add("vtt") }`.
- **Errores:** `onPlayerError` traduce el código: sin red, tiempo agotado, no encontrado, formato no compatible o genérico. Muestra el botón Reintentar.
- **Permiso:** `INTERNET` en el manifiesto, para el vídeo en red.

## Uso de IA

El código y este README se han hecho en gran parte con un asistente de IA (Claude), con permiso de la profesora.
