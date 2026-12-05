# Nota 2026-12-05
La clave de ElevenLabs de la tarea programada sigue dando 401 y el proxy de la sesión no deja descargar de elevenlabsusercontent.com.
- Voz (Pablo, eleven_multilingual_v2, 496 caracteres, 28,2 s) generada con el conector ElevenLabs; timing.json sale de los tiempos por palabra que devuelve el propio conector (99/99 palabras).
- Siguiendo la norma de CLAUDE.md, en el repo solo van el código (escenas nuevas glued, overhead, twosteps de `engine/story.html`), script.json, timing.json y esta nota. El render completo con voz (`audio.py` + `render.js`) se hace en el sandbox de Higgsfield con este repo clonado (allí hace falta `NODE_PATH=/usr/local/lib/node_modules` para encontrar playwright); ese final.mp4 es el que se programa en Metricool.
Para tener el final.mp4 en el repo: arreglar la clave y ejecutar `tts.py` → `audio.py` → `render.js` con el script.json tal cual.
- final.mp4 (md5 157f3af465cef578ce18c0c2dafb5dfb, 30,3 s, pista AAC con voz, media -18,7 dB) programado en Metricool para el 05-12 a las 19:00 (post 455602820, Instagram Reel + TikTok).
