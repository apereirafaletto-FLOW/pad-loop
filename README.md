# Pad Loop

Web app de una sola página para preparar **loops de pads** (texturas sostenidas) con **crossfade ajustable** antes de grabarlos por cable al **Elektron Digitakt II**.

El objetivo sonoro es que el punto de unión entre el fin y el inicio del loop sea **inaudible** — la solución es el crossfade (solapamiento de ciclos), no el zero-crossing.

Todo en **un único archivo HTML** (`index.html`): HTML + CSS + JavaScript vanilla, **sin dependencias, sin servidor, sin CDN**. Optimizada para **Safari/Chrome en iPad y iPhone** (orientación vertical).

## Abrir la app

**[▶ Abrir Pad Loop](https://apereirafaletto-flow.github.io/pad-loop/)** — se ejecuta directamente en Safari/Chrome (publicada con GitHub Pages).

## Funcionalidad

- **Cargar audio** (WAV, MP3, AIFF, FLAC) y decodificar con la Web Audio API.
- **Grabar**: captura desde el micrófono/cable con `MediaRecorder` (funciona en https). Si el navegador no tiene permiso o captura, delega en la grabadora del sistema (Notas de Voz) e importa.
- **Waveform** en canvas (min/max por píxel) con la región del loop en acento y lo de fuera atenuado.
- **Loop points** S/E con handles arrastrables (táctil y mouse), área de toque generosa, sin cruzarse.
- **Crossfade** ajustable 0–3000 ms con curvas *equal-power*. Las zonas de fade se ven como degradados translúcidos y un **cruce** que hace visible el solapamiento real (cola que sale + cabeza que entra).
- **Loop continuo** para monitorear, con playhead.
- **One-shot**: una sola pasada del loop **conservando fade-in/fade-out** — lo que se graba al Digitakt.
- Chips en tiempo real (Inicio / Fin / Duración) y línea de estado (duración, sample rate, canales, errores).

## Uso en iPad/iPhone

1. Abre la URL de arriba en **Safari**. Opcional: *Compartir → Añadir a pantalla de inicio* para tenerla como ícono.
2. El **primer toque** en *Reproducir* o *Grabar* activa el audio (requisito de iOS).
3. Carga/graba la textura → ajusta **S/E** y el **crossfade** → monitorea en **Loop continuo** → cambia a **One-shot** y dispara para grabar por cable al **Digitakt II**.

## Notas técnicas

- `AudioContext` perezoso con fallback `webkitAudioContext`; `resume()` dentro del gesto de usuario (iOS arranca el contexto suspendido).
- Motor de loop con **look-ahead scheduler** (`setInterval`) y limpieza de nodos (`onended` + `disconnect`) para no acumular `BufferSource`/`Gain`.
- Crossfade real: cada ciclo entra con fade-in y sale con fade-out; el siguiente arranca `duración − crossfade` después, mezclando la cola de uno con la cabeza del siguiente. El crossfade se limita a la mitad de la duración del loop.
- El sample rate mostrado es la tasa de reproducción del `AudioContext` (la Web Audio API resamplea al decodificar) — que es la que sale por el cable.
- Sin `localStorage`/`sessionStorage`. `touch-action` configurado para que arrastrar los handles no haga scroll.
