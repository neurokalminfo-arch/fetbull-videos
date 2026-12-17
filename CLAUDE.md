# Fábrica diaria de vídeos FetBull

## ⛔ NORMAS DEL USUARIO
- **2026-12-07: NO USES HIGGSFIELD** (ni su sandbox, ni `media_upload`, ni ninguna herramienta `mcp_higgsfield_ai`). El apaño de `episodes/2026-12-01-basket-pm/NOTA.md` queda prohibido.
- **2026-12-01: NO SUBIR VÍDEO SIN AUDIO.** Nunca subas un vídeo sin la voz: ni al repositorio (nada de `video_sin_audio.mp4`, `video_musica.mp4` ni similares) ni a Metricool. Antes de programar, comprueba con ffprobe que el `final.mp4` tiene pista de audio con la voz.
- Consecuencia: si la clave de ElevenLabs de la tarea da 401, no hay forma de tener la voz aquí (el conector ElevenLabs genera el audio, pero el proxy no deja descargar de elevenlabsusercontent.com). En ese caso sube solo el código (escenas nuevas + `script.json` + `timing.json` + `NOTA.md`), **no programes nada** y avisa con PushNotification de que hace falta una clave nueva de ElevenLabs.

## ⚠️ ESTILO ACTUAL: "HYPE 3D" (aprobado por el usuario el 2026-12-07)
Desde el 2026-12-07 TODOS los vídeos usan la plantilla **`engine/hype3d.html`** (`"template": "hype3d.html"` en script.json). Es 3D de verdad (Three.js, en `engine/vendor/`), renderizado fotograma a fotograma por `render.js`. Los estilos anteriores (`story.html`, `template.html`) quedan retirados; no los uses. Referencia aprobada: `episodes/2026-12-07-basket-pm` ("El rebote no lo gana quien más salta"). **1 vídeo al día, a las 19:00.**

**Guion (25–35 s, 420–500 caracteres de voz, 5–6 escenas)**, la misma estructura que funcionaba:
1. Gancho = pregunta o dato curioso que te hace imaginar algo ("¿Sabías que el rebote no lo gana quien más salta…?"). Nunca "Comentasteis…".
2. Mini historia con una situación real del jugador (partido after-work, tercer set, último cuarto…).
3. El consejo o ejercicio concreto, en pasos, con series/repeticiones si aplica (seguro y general).
4. Puente natural a FORGE (escena `forge3d`, esquemática, con "Representación ilustrativa").
5. Cierre: guardar / mandárselo al compañero + una pregunta real para comentar.

**script.json:** cada escena es `{"say": "...", "scene": "<nombre>", "hi": ["palabra", ...]}` (`hi` = palabras en lima en los subtítulos). Mantén `"template": "hype3d.html"`, `music` (`bpm` 90–110, `key`), caption, hashtags y tiktok_title.

**Escenas 3D:** viven en el objeto `SCENES` de `engine/hype3d.html`. Biblioteca: `rebound3d` (gancho), `cutin3d`, `boxout3d`, `forge3d` (producto), `cta3d` (cierre).
- Cada escena es `nombre(u, S) { ... }`: `u` = segundos desde que empieza la escena, `S.at('palabra')` = segundo en que la voz dice esa palabra, `S.dur` = duración. Coloca lo que uses y llama a `C(pos, target, fov, roll)` para la cámara (o `keys(u, [[u, pos, target, fov], ...])` para moverla). Lo que no toques queda oculto solo.
- Piezas: `court` (pista de baloncesto con canasta en `RIM`), `studio` (estudio negro), `hero` (protagonista, contorno lima), `rival` (rojo), `extra` (blanco azulado) con `.set(POSE/mix/walk, x, z, lift, yaw, look)` y `.hands()`; `ball`; `floorRing`; `lookLine`; `FORGE` (plantilla esquemática con `.flex()`); `mood('cold'|'warm'|'lime'|'white')` = color dominante de la escena; `slow(u, a, b)` = cámara lenta; `text3d('TEXTO', color, tamaño)` + `hud(m, dist, py, px, a)` para letras 3D gigantes (Anton, con tildes; `py` entre 560 y 1350); `S.fx.push(() => label(...))` para rótulos 2D.
- Cada vídeo nuevo **crea 2–3 escenas NUEVAS** para su tema (añádelas a `SCENES` con nombre nuevo y comentario con fecha) y reutiliza como mucho 3 de la biblioteca (normalmente `forge3d` y `cta3d`, adaptando textos si hace falta sin romper vídeos anteriores). Nunca la misma secuencia de escenas que un vídeo anterior.
- **Pádel (desde 2026-12-08):** `padel` = pista de pádel (eje largo en x de -10 a 10, ancho z de -5 a 5, red en x=0 de 0,88 m, cristales de fondo y junto al fondo, reja metálica lateral, líneas de saque en x=±6,95). Protagonista en x<0, rival al fondo en x>0 con `yaw = Math.PI`. `hero.racket.visible = true` / `rival.racket` (pala en la mano delantera), `hero.racketHead()` = centro de la pala, `racketGlow(hero, 0..1)`; `pball` = pelota amarilla; `VPOSE.ready|block|wind|swing` = poses de volea; `rejaHit` = panel rojo para una bola contra la reja. Escenas: `volleyhook3d`, `swing3d`, `blockstep3d`. `cta3d` acepta `"cta": {"court":"padel","label","k1","w1","q1","w2","q2"}` en la escena del script.json (sin `cta` es el cierre de baloncesto de siempre).
- **Pádel, split step (desde 2026-12-11):** `splithook3d` (gancho: cámara lenta en la pala del rival, la bola pasa junto al protagonista plantado; TARDE → PLANTADO), `latefeet3d` (piernas cansadas, plano a ras de suelo de los pies quietos, ¡YA PASÓ!), `splitstep3d` (saltito en bucle cuando golpea el rival, cae con pies separados y sale hacia la bola; ×10). El `cta` de pádel acepta además `"d"` (distancia del texto 3D) y `"s"` (tamaño): con `d: 3.0, s: 0.19` el jugador no tapa la pregunta.
- **Pádel, bola baja (desde 2026-12-13):** `LPOSE.bend` (agacharse doblando la espalda: cintura doblada, piernas rectas, pala caída) y `LPOSE.low` (bajar con las piernas: pies separados, rodillas dobladas, espalda recta, pala por debajo de la bola); `arcP(a, b, k, h)` = posición de pelota en parábola (usa h ≥ 1.0 si la bola cruza la red desde el fondo). Escenas: `lowhook3d` (gancho: persigue la bola baja, cámara lenta orbitando al que se agacha con la espalda, bola a la red con destello rojo; ¿BOLAS BAJAS? → ¡A LA RED! → ESPALDA), `backbend3d` (20:40, plano lateral, línea roja en la espalda doblada, PALA CAÍDA → ¡RED!), `kneebend3d` (bajar con las piernas en bucle con línea lima en la espalda recta; ×10). `lookLine` sirve también como línea de espalda (cambia `eyeLine.material.color`).
- **Pádel, remate (desde 2026-12-16):** `SPOSE.load|point|good|bad|end` = armar, armar señalando la bola con la mano libre (úsala de lado, yaw ≈ -68°), impacto por delante de la cabeza, impacto detrás cayéndose y final del golpe; `headAt(P, pose, x, z, lift, yaw, look)` = centro de la pala con esa pose (para saber dónde debe llegar la bola). `hero.root.rotation.z` inclina todo el cuerpo (caerse); `P.set` lo devuelve a 0. Escenas: `smashhook3d` (gancho: la cámara cae con el globo, cámara lenta en el remate, bola directa al cristal con destello rojo y repetición de perfil con barra roja en la cabeza; ¡AL CRISTAL! → DETRÁS), `lobback3d` (20:50, se queda de frente y remata cayéndose; GLOBO → ¡FUERA!), `sidesmash3d` (de lado, señala la bola con línea lima, pasos cortos atrás, impacto por delante a cámara lenta; ×10). El `cta` de pádel acepta `"c1"` (color de la primera línea; `#bfc4ba` evita que el blanco se queme). En planos cenitales de la pista baja `back.intensity` y no cruces la red (x=0) con la cámara: la cinta blanca se quema.
- **Baloncesto, caídas (desde 2026-12-10):** `POSE.land` (caída buena: dos pies, rodillas dobladas, cadera atrás) y `POSE.stiff` (caída rígida a una pierna); cualquier pose acepta `vg` (radianes) = rodillas hacia dentro. Escenas: `layup3d` (gancho de bandeja con cámara lenta), `landbad3d` (caída rígida, plano frontal), `landsoft3d` (saltos en bucle cayendo bien). `cta3d` de baloncesto acepta en la escena `"solo": true` (protagonista sin rival, en `POSE.land`), `"label"`, `"k1"`, `"q": [q1, q2]`, `"qw": [palabra1, palabra2]`, `"qx": [px1, px2]` y `"qs"` (tamaño); sin ellos sigue siendo ¿ARO O RIVAL?.
- **Baloncesto, defensa (desde 2026-12-12):** `POSE.def` (pies más abiertos que los hombros, cadera baja, brazos abiertos), `POSE.defLow` (más baja) y `POSE.cross` (pies cruzados); cualquier pose acepta `ab` (radianes) = separación de pies, negativo = piernas cruzadas (incluye `ab` en la primera pose de un `mix`). Escenas: `crosshook3d` (gancho: el rival bota hacia ti, amago, cámara lenta orbitando los pies que se cruzan; TE SUPERA → CRUZAS), `crossbad3d` (20:45, plano a ras de suelo de los pies cruzados, ¡SE HA IDO!), `slide3d` (desplazamiento lateral en bucle delante del rival sin juntar los pies; ×10).
- **Running (desde 2026-12-14):** `track` = pista de atletismo (recta larga en x de -60 a 60, calles de 1,22 m: el corredor va por la central, z = 0, hacia +x; marcas cada metro en las líneas, bordillo en z = -4,3, farolas cada 12 m en z = -6,5). Como el corredor avanza, llama a `followLights(hx)` para que los focos le sigan y mueve la cámara relativa a `hx`. `run(ph, RUN.over|RUN.good)` = pose de carrera (2π = zancada completa; pisa la pierna delantera en ph = π/2 y la trasera en 3π/2); `RUN.over` = zancada larga con talón por delante, `RUN.good` = paso corto con el pie casi bajo la cadera; `runContact(ph, om)` = `{age, front}` de la última pisada; `hero.feet()` = [tobillo trasero, delantero]; `stepGap(P, front, color, a)` = línea en L cadera → suelo → pie. Escenas: `stridehook3d` (gancho: persecución a ras de suelo + cámara lenta orbitando la pisada de talón; ¿RODILLAS CARGADAS? → ZANCADA), `heelbrake3d` (20:30, talones a ras de suelo con anillo rojo en cada pisada, cámara fija de frente con temblor; ¡FRENAS!), `cadence3d` (de zancada a pasos cortos y rápidos, anillo lima en cada pisada; 3 X 1 MIN). `cta3d` acepta `"cta": {"court":"track","label","k1","w1","q1","w2","q2","d","s"}` (protagonista con paso corto y rival rojo con zancada larga en la calle de al lado).
- **Baloncesto, bote (desde 2026-12-15):** `BPOSE.high` (bote a la altura del pecho, de pie) y `BPOSE.low` (bote protegido: rodillas dobladas, brazo libre de escudo); `dribble(P, pose, x, z, yaw, look, ph, back)` = jugador + balón botando en su mano (un bote cada π, arriba en ph = 0; `back: true` = mano trasera); `reach(P, pose, x, z, yaw, target, k)` = estira el brazo trasero hasta un punto (para robar el balón); `bar(a, b, color, op, r)` = línea 3D gruesa (se ve mucho mejor que `lookLine`). Escenas: `stealhook3d` (gancho: cámara lenta en la mano que roba el balón + repetición con barra roja de altura; ¿TE LO ROBAN? → ALTO), `highdribble3d` (21:10, plano de frente, el rival llega por detrás; ¡TE LO ROBA!), `protect3d` (bote bajo la cadera, cuerpo en medio, mirada al aro, cambio de mano; ×10). `cta3d` de baloncesto acepta `"dribble": true` (protagonista botando bajo).
- **Gimnasio (desde 2026-12-17):** `gym` = jaula de sentadillas detrás del atleta (que mira a +x), tarima y mancuernero al fondo (z = -4); actívalo con `gymOn('cold'|'warm'|'lime')` (pone el color, focos suaves y los conos detrás para que el fondo siga negro). `squat(P, k, SQ.good|SQ.bad|mix, x, z, yaw, conBarra)` = sentadilla con la punta del pie fija (k 0 de pie, 1 abajo); `barOn(barbell|barbell2, P, color)` = barra con discos sobre los trapecios; `tip(P, x, a)` = vuelca al jugador hacia delante sobre la punta del pie; `heelPos(P, i)` = talón; cualquier pose acepta `ao` (radianes) = codos hacia fuera. Escenas: `squathook3d` (gancho: la cámara cae con la barra a ras de suelo, talones que se despegan con barra roja; ¿TALONES ARRIBA? → APOYO con el pie entero pegando en el suelo), `tipsquat3d` (20:15, baja de golpe, plano de las puntas, vuelca con la barra; ¡TE VAS!), `rootsquat3d` (sin peso, anchura de pies, talón, cadera, cuenta 1·2·3; X10). `cta3d` acepta `"cta": {"court":"gym", ...}` con los mismos campos que pádel. `forge3d` acepta `"soft": true` en la escena: plantilla entera en cuadro y FORGE/talón sin quemar (**úsalo siempre desde ahora**).
- **Otros deportes:** existen baloncesto, pádel, running y gimnasio. La primera vez que toque tenis o vóley, construye su pista/escenario en el kit (función nueva junto a `court`, misma estética: suelo negro brillante, líneas tenues, focos) y documéntala aquí.
- **Reglas visuales hype:** estudio negro con suelo brillante y focos; jugadores de metal oscuro con contorno de color (protagonista lima, rival rojo); bloom; cámara baja e inclinada (`roll` 3–6°) y siempre en movimiento; un color dominante por escena con `mood`; destello blanco automático en cada corte. **El primer segundo tiene que parar el scroll**: cámara que persigue la acción, cámara lenta en el momento clave, letras 3D gigantes que entran de golpe. Nada importante en los 300 px de abajo ni en los 150 px de la derecha; los subtítulos son automáticos (arriba, y=330). Cuidado con los planos cenitales: el foco trasero se refleja en el suelo (baja `back.intensity`, como en `boxout3d`).
- Nunca dibujes FORGE como si fuera una foto real: siempre la plantilla esquemática de `forge3d` y "Representación ilustrativa".
- Revisa al menos 8 fotogramas de prueba repartidos por todo el vídeo (`--preview`) antes del render final. El render va a ~0,8 s por fotograma (unos 12 min para 30 s): lánzalo en segundo plano y comprueba el log.

Cada ejecución crea **1 vídeo corto** (1080x1920, 25–35 s) y lo deja programado en Metricool para Instagram (@fet.bull, Reel) y TikTok (@fetbull_insole).
Hay dos ejecuciones al día: slot `am` = **10:00** y slot `pm` = **19:00** (hora de Madrid).

## Pasos de cada ejecución
1. Lee los temas ya usados: `grep -h '"topic"' episodes/*/script.json`. No repitas tema ni gancho de los últimos 30 días.
2. Elige deporte y nivel con la rotación (abajo) y escribe `episodes/AAAA-MM-DD-<deporte>-<slot>/script.json`.
3. `python3 engine/tts.py <ep>` (necesita `ELEVENLABS_API_KEY`) → `python3 engine/audio.py <ep>` → `node engine/render.js <ep> --preview t1,...,t8` y **mira los fotogramas** (texto completo, nada cortado, nada quemado por el bloom). Corrige y repite. Después `node engine/render.js <ep>` (en segundo plano).
4. Borra los `prev_*.jpg`, luego `git add -A && git commit && git push origin main`. URL pública:
   `https://raw.githubusercontent.com/neurokalminfo-arch/fetbull-videos/main/episodes/<id>/final.mp4` (comprueba con curl que da 200).
5. Programa en Metricool (`createScheduledPost`, `draft: false`, `autoPublish: true`, zona `Europe/Madrid`):
   - blogId **7796032** (marca Fetbull) · providers `[instagram, tiktok]` · `instagramData: {type: REEL, showReelOnFeed: true}` · `tiktokData.title` = `tiktok_title` · texto = caption + hashtags.
   - Si Metricool da "internal error while storing the media", reintenta tras unos segundos.
   - NO toques las marcas Valkyra, neurokalm, Airnaze ni La Gran Pregunta.

## Rotación (para equilibrar)
- Deportes: ~40 % pádel, ~35 % baloncesto, ~25 % resto (tenis, vóley, running, gym). Nunca el mismo deporte dos vídeos seguidos.
- Nivel (`level`): `principiante` (la mayoría de la audiencia: ha jugado pocas veces), `avanzado` (compite, juega ligas) o `todos` (con la escena `levels` que da una versión para cada uno). Aprox. 50 % principiante, 20 % avanzado, 30 % todos.
- Mañana (am): preparación, calentamiento, técnica para el partido de hoy. Tarde (pm): el partido after-work, cansancio, recuperación, lo que pasó en pista.

## Cómo hablamos (de la investigación de audiencia)
- **Principiante**: juega con amigos 1–2 veces por semana. Quiere mejorar rápido sin jerga, no hacer el ridículo y no acabar con gemelos, rodillas o planta del pie cargados al día siguiente. Le sirven: colocación, split step, no correr a la pared, calentar 10 min, elegir zapatilla, cómo aterrizar. Explica cada término técnico la primera vez.
- **Avanzado**: compite. Quiere detalle y credibilidad: primer paso explosivo, cambios de dirección, aterrizajes tras remate o salto, fatiga en el tercer set o el último cuarto, recuperación entre partidos.
- Temas que conectan en cualquier nivel: errores típicos ("no es el brazo, son los pies"), mitos, lo que hacen los pros, cómo calentar, cargar menos piernas, zapatillas gastadas, saltar y caer bien (rodillas que no se van hacia dentro), tobillos en baloncesto.
- Estructura: **gancho** de 2 s que identifique ("¿Llegas tarde a la bola?") → error/situación → **consejo concreto** (1–3 pasos) → puente natural a FORGE → **CTA de comentario**.
- **PROHIBIDO** empezar con "Comentasteis X", "Me pedisteis…" o similar, y prohibido encadenar vídeos como "respuesta" a la CTA anterior, salvo que en Metricool haya comentarios REALES pidiendo ese tema (hasta el 2026-11-18 no hubo ninguno: decirlo era falso y además esos ganchos retenían peor). La primera frase siempre es el problema o la situación del jugador.
- CTA final: varíala (guardar para el próximo partido, mandárselo al compañero de pádel, comentar una pregunta concreta). No prometas un vídeo siguiente.
- Voz: segunda persona, directa, enérgica, como un entrenador que sabe y te habla claro. Español de España. Sin anglicismos innecesarios.

## FORGE: lo que SÍ se puede decir (sale de fetbull.com/products/forge)
- Plantilla con **placa de carbono** que flexiona y recupera la forma en el despegue (impulso).
- **Talón con amortiguación PORON®** para los aterrizajes.
- **Soporte de arco** para la estabilidad en giros y cambios de dirección.
- Pensada para sesiones largas y cómoda. Se adapta a la zapatilla en 2–3 usos. Tallas 35–46, se puede recortar.
- Deportes: baloncesto, vóley, pádel, tenis, running, gym.

## Lo que NO se dice
- Ni porcentajes (+22 %, +13 %), ni precio ni descuentos, ni "previene lesiones", "cura", "elimina el dolor", ni ningún claim médico.
- Ni promesas de rendimiento ("saltarás más"). Se describe lo que es y para qué está pensada.
- Ni datos de estudios que no sean ciertos y generales. Ante la duda, sin cifra.
- FORGE aparece en **una sola escena** (la penúltima). **En el estilo hype 3D es la escena `forge3d` (esquemática, "Representación ilustrativa") y lo que sigue en este punto solo vale para el formato antiguo:** con foto real (`zone.type: "product"`) si hay fotos en `assets/product/`; si no, **sin foto** con `zone.type: "chips"` y sus 2–3 rasgos reales (formato aprobado el 2026-11-11). Nunca dibujes ni generes el producto. Cierra con "FORGE, en nuestro perfil" para crear curiosidad. Si el tema es de técnica pura, el puente es "todo empieza en el apoyo" o algo similar.

## Fotos reales del producto
En `assets/product/` (solo fotos reales de FORGE, nunca generadas). Rota la foto en cada vídeo. Si una escena `product` apunta a una foto que no existe, `render.js` se detiene. Si la carpeta está vacía, haz el vídeo sin foto (escena `chips`, ver arriba) y publícalo con normalidad; menciónalo en el resumen, sin PushNotification.

## Formato de script.json ANTIGUO (template.html, retirado; para hype 3D mira la sección de arriba)
```json
{"slot":"am|pm","sport":"padel|basket|tenis|voley|running|gym","level":"principiante|avanzado|todos","topic":"...",
 "scenes":[{"say":"texto que dice la voz","kicker":"frase pequeña con *acento*","title":["LÍNEA 1","línea *acento*"],"small":false,"zone":{...}}],
 "caption":"texto del post con emojis y pregunta final","hashtags":["#padel","..."],"tiktok_title":"título corto",
 "music":{"bpm":124,"key":"A"}}
```
- 5–6 escenas, **420–500 caracteres de voz** en total (créditos de ElevenLabs).
- `*palabra*` = color lima. Títulos: 1–3 líneas, máx. ~12 caracteres por línea.
- `zone.type`:
  - `court`: pista dibujada del deporte con jugador animado. `path` [[x,y],...] 0..1 (y=0 arriba = rival; en pádel/tenis la red está en y=0.5); `ball` opcional [[x,y],[x,y]]; `marks` [{x,y,t,at}]. Baloncesto: medio campo con canasta arriba.
  - `steps` (items `{n,t,s,at}`, máx. 3), `chips` (`{t,at}`), `tip` (`text`, `at`), `vs` (items `{k:"no"|"si",t}`), `levels` (items `{k:"SI ESTÁS EMPEZANDO"|"SI YA COMPITES",t,at}`), `big` (`text`, `sub`), `product` (`img`, `tag`, `at`, items `{t,at}` con 2–3 rasgos reales), `cta` (items `{icon: comment|save|share|link, t, at}`).
- `at` = palabra exacta que dice la voz en esa escena; el elemento aparece justo ahí.
- `music.bpm` 118–132 y `key` (A, C, D, E, F, G): cámbialos de un vídeo a otro.

## Motor
- `engine/tts.py`: voz (Pablo, masculina) con tiempos por carácter → `voice.mp3` + `timing.json`.
- `engine/audio.py`: música original sintetizada por código + efectos (golpe inicial, whoosh entre escenas) + voz, con la música bajando cuando habla → `mix.wav`.
- `engine/render.js`: sirve el repo por HTTP local, dibuja la plantilla de `script.json` (hoy `engine/hype3d.html`, WebGL por software) fotograma a fotograma con Playwright y monta con ffmpeg (-14 LUFS) → `final.mp4`.
- `engine/vendor/`: Three.js r169 (licencia MIT en `THREE_LICENSE`). `engine/fonts/anton.typeface.json`: Anton convertida para el texto 3D.
- Nunca subas claves a este repositorio (es público).
