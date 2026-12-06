# Nota 2026-12-06
La clave de ElevenLabs de la tarea programada sigue dando 401 y el proxy de la sesión no deja descargar de elevenlabsusercontent.com.
- Voz (Pablo, eleven_multilingual_v2, 492 caracteres, 27,1 s) generada con el conector ElevenLabs; timing.json sale de los tiempos por palabra que devuelve el propio conector (91/91 palabras).
- Siguiendo la norma de CLAUDE.md, en el repo solo van el código (escenas nuevas underball, flatjump, approach y la función vNet de `engine/story.html`), script.json, timing.json y esta nota. El render completo con voz (`audio.py` + `render.js`) se hace en el sandbox de Higgsfield con este repo clonado; ese final.mp4 es el que se programa en Metricool.
Para tener el final.mp4 en el repo: arreglar la clave y ejecutar `tts.py` → `audio.py` → `render.js` con el script.json tal cual.
