# Nota 2026-12-08 (pádel pm)
La clave de ElevenLabs de la tarea programada da 401 ("Invalid API key") en todos los intentos (18:12–18:20). Sin voz no se sube vídeo ni se programa nada (norma del 2026-12-01).
- En el repo va solo el código: pista de pádel 3D nueva en `engine/hype3d.html` (`padel`, pala, pelota, poses de volea, `rejaHit`), escenas nuevas `volleyhook3d`, `swing3d`, `blockstep3d`, `cta3d` adaptable a pádel, y este `script.json` (495 caracteres de voz).
- No hay `timing.json` real: los fotogramas de prueba se revisaron con tiempos estimados (no subidos).
Para terminarlo con una clave válida: `python3 engine/tts.py episodes/2026-12-08-padel-pm` → `python3 engine/audio.py ...` → `node engine/render.js ... --preview ...` (revisar) → `node engine/render.js ...`, y programar en Metricool.
