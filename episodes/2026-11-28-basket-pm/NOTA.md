# Nota 2026-11-28
La clave de ElevenLabs de la tarea programada sigue dando 401 y el proxy de la sesión no deja descargar de elevenlabsusercontent.com.
- Voz (Pablo, eleven_multilingual_v2, 493 caracteres, 28,3 s) generada con el conector ElevenLabs; timing.json sale de una transcripción faster-whisper alineada palabra a palabra con el guion (85/86 palabras).
- `video_sin_audio.mp4` = render normal de `engine/story.html` (render.js) sin audio.
- La mezcla final (`engine/audio.py` tal cual con la voz real + mismo mux/loudnorm de render.js) se hace en el sandbox de Higgsfield; ese final.mp4 es el que se programa en Metricool (no está en el repo).
Para tener el final.mp4 en el repo: arreglar la clave y ejecutar `tts.py` → `audio.py` → `render.js` con el script.json tal cual.
- final.mp4 (md5 81d02301e4f15f31e1dbd47b22c955bb, 30,0 s) programado en Metricool para el 28-11 a las 19:00 (post 445634438, Instagram Reel + TikTok).
