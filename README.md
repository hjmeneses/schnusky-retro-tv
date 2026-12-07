# Schnusky Retro TV for OBS

*Retro TV effects for OBS: time tunnel, the other dimension, teleporter, spinning-emblem transition and a talking-car voice box.*

Shaders para **OBS Studio** inspirados en los efectos de las series de televisión de los 60: túneles del tiempo, cambios de escena con emblemas giratorios, pasillos de puertas…

*[English below](#english)*

<sub>Las animaciones de este README son simulaciones aproximadas de los shaders con una figura de ejemplo; en OBS el grano y algunos detalles varían. / The animations are approximate simulations of the shaders.</sub>

## Requisitos

- OBS Studio
- Plugin [obs-shaderfilter](https://github.com/exeldro/obs-shaderfilter)

## Shaders

| Archivo | Qué hace |
|---|---|
| `tunel.shader` | Túnel del tiempo: anillos que se hunden sin fin hacia un punto de fuga y la fuente cae girando y encogiéndose hacia el fondo, o llega desde él. Con grano y parpadeo de película. |
| `dimension.shader` | La fuente pierde el color y flota en un vacío en blanco y negro con estrellas y una espiral hipnótica; se aleja dando tumbos en 3D y se rompe como un vidrio. Al revés sirve como entrada. |
| `teletransportador.shader` | La fuente se llena de destellos que titilan, se ilumina con el color del rayo y se disuelve en franjas verticales hasta que solo quedan las chispas con su silueta. Al revés sirve como entrada. |
| `emblema.shader` | **Transición** tipo stinger: la escena se acerca y gira cada vez más rápido con desenfoque circular, cambia a la escena nueva en pleno giro y frena; una silueta (murciélago, estrella o tu PNG) se acerca a la cámara sin girar. |
| `k2i-voicebox.shader` | Caja de voz de auto parlante de los 80: tres columnas de LEDs que suben y bajan con la voz, con resplandor, scanlines, curvatura CRT e indicadores NORMAL / AUTO / PURSUIT. |

## Instalación

1. Descarga los archivos `.shader` (o clona el repo).
2. En OBS, clic derecho sobre la fuente o escena → **Filtros** → **+** → **User-defined shader**.
3. Activa **Load shader text from file** y elige el archivo `.shader`.
4. Ajusta los parámetros.

## Túnel del tiempo (`tunel.shader`)

![La figura cae girando por el túnel del tiempo](images/tunel.gif)

Aplícalo a la fuente que debe caer al túnel. Se ve mejor si la fuente tiene **transparencia** (cámara con quitado de fondo, chroma key o un PNG): el túnel aparece detrás de la figura. Sin transparencia cae el rectángulo completo, como un recorte.

| Progreso | Caer al túnel | Salir del túnel |
|---|---|---|
| 0–10 % | El túnel aparece detrás de la fuente | Solo el túnel |
| 10–88 % | La fuente gira y se encoge hacia el centro | La fuente llega girando desde el fondo |
| 88–100 % | Solo el túnel | El túnel se desvanece y queda la fuente tal cual |

| Parámetro | Efecto |
|---|---|
| Reproducir en bucle | Repite la secuencia sola. Apágalo para controlar el Progreso a mano o con el script |
| Duración | Segundos que dura la secuencia completa |
| Salir del túnel | Invierte la secuencia: sirve como entrada en vez de salida |
| Centro del túnel X/Y | Dónde queda el punto de fuga |
| Bamboleo del túnel | Qué tanto se mueve el punto de fuga en una órbita lenta |
| Densidad de anillos / Espiral | Cuántos anillos se ven y si forman brazos de espiral (0 = anillos concéntricos) |
| Velocidad del túnel | Qué tan rápido avanzan los anillos hacia el fondo (negativo = hacia afuera) |
| Contraste de los anillos / Pulsación de luz | Bordes suaves o duros, y ondas de brillo que viajan por el túnel |
| Color del túnel | Blanco = blanco y negro; cualquier otro color lo tiñe |
| Vueltas / Vaivén del viajero | Cuántas vueltas da la fuente al caer y cuánto se balancea |
| Grano / Parpadeo | Aspecto de película de los 60 |

## Dimensión (`dimension.shader`)

![La figura pierde el color, se aleja dando tumbos y se rompe en el vacío](images/dimension.gif)

Aplícalo a la fuente que debe irse a la otra dimensión. Igual que el túnel, se ve mejor con **transparencia**; sin ella se va el rectángulo completo, como una ventana flotando.

| Progreso | Normal | Aparecer desde la dimensión |
|---|---|---|
| 0–15 % | Aparece el vacío detrás y la fuente pierde el color | Solo el vacío |
| 10–75 % | Se aleja hacia el punto de fuga, girando y ladeándose en 3D | Los pedazos se juntan… |
| 50–85 % | Se rompe en pedazos que se separan, giran y se apagan | …y llega flotando desde el fondo |
| 85–100 % | Solo el vacío | El vacío se desvanece y la fuente recupera el color |

| Parámetro | Efecto |
|---|---|
| Aparecer desde la dimensión | Invierte la secuencia: sirve como entrada |
| Punto de fuga X/Y / Qué tan lejos se va | Hacia dónde y qué tan lejos flota |
| Giro / Ladeo en 3D | Vueltas sobre sí misma y cuánto se inclina en perspectiva |
| Romperse como vidrio / Tamaño de los pedazos | Si se rompe al final o solo se desvanece |
| Blanco y negro / Tono | Qué tanto pierde el color y el tono del blanco y negro |
| Espiral del fondo / Brazos / Velocidad | La espiral hipnótica del vacío (0 = solo estrellas) |
| Densidad de estrellas / Grano / Parpadeo | Aspecto de película de los 60 |

Funciona con `retro-control.lua` igual que el túnel.

## Teletransportador (`teletransportador.shader`)

![La figura se llena de destellos, se ilumina y se disuelve en chispas](images/teletransportador.gif)

Aplícalo a la fuente que se va a teletransportar. Necesita **transparencia** (cámara con quitado de fondo, chroma key o PNG), porque las chispas siguen la silueta.

| Progreso | Desmaterializar | Materializar |
|---|---|---|
| 0–15 % | Aparecen los destellos sobre la figura | Nada |
| 10–40 % | La figura se ilumina con el color del rayo y brilla alrededor | Las chispas llegan con la forma de la figura… |
| 30–70 % | Se disuelve en franjas verticales y las chispas se intensifican | …y la figura se forma franja por franja |
| 70–100 % | Las chispas se apagan | El brillo se apaga y queda la fuente tal cual |

| Parámetro | Efecto |
|---|---|
| Materializar | Invierte la secuencia: sirve como entrada |
| Color del rayo / de las chispas | Dorado por defecto; azul o blanco para otros estilos |
| Cantidad / Tamaño de las chispas | Cuántos destellos hay y qué tan grandes son |
| Las chispas suben / Velocidad del titileo | Hacia dónde se mueven (negativo = bajan) y qué tan rápido titilan |
| Brillo alrededor / Ancho del brillo | El resplandor de la figura mientras se carga de energía |
| Ancho de las franjas / Ondulación | Cómo se disuelve y cuánto tiembla la figura |

También funciona con `retro-control.lua`.

## Disparar el efecto con un hotkey (script)

Por sí solo, el shader solo puede correr en bucle porque no sabe cuándo "empieza" el efecto. `retro-control.lua` apaga el bucle y mueve el Progreso de 0 a 100 en la duración del filtro.

1. **Herramientas → Scripts → +** y elige `retro-control.lua`.
2. En **Filtro** elige tu filtro de túnel (si no aparece, **Actualizar lista**).
3. Presiona **Reproducir**, o asigna un atajo en **Configuración → Atajos de teclado → Reproducir efecto (obs-retro-tv)**.

## Emblema giratorio (`emblema.shader`)

![Transición: la escena gira desenfocada, cambia a la nueva y la silueta del murciélago se acerca](images/emblema.gif)

Este es una **transición**, no un filtro: se dispara sola al cambiar de escena, como un stinger, pero gira la imagen real de tus dos escenas.

1. En el panel **Transiciones de escena** → **+** → **User-defined shader**.
2. Activa **Load shader text from file** y elige `emblema.shader`.
3. Pon una duración de 1–2 s.

| Tiempo | Escena | Silueta |
|---|---|---|
| 0–10 % | La escena actual se acerca hasta que su alto cubre la diagonal de la pantalla: puede girar sin que se vean bordes negros | Aparece a su tamaño inicial |
| 10–50 % | Gira cada vez más rápido; el desenfoque circular crece con la velocidad | Se acerca; a la mitad ocupa todo el alto |
| 47–53 % | En el giro más rápido cambia a la escena nueva, que ya viene girando y desenfocada | |
| 50–90 % | La escena nueva frena y se va enfocando | Regresa a su tamaño inicial |
| 90–100 % | Ya quieta y nítida, vuelve a su tamaño normal | Se desvanece |

La silueta nunca gira.

| Parámetro | Efecto |
|---|---|
| Silueta | Murciélago, estrella o imagen (PNG) |
| Imagen de la silueta | Solo se usa con *Silueta = Imagen*. Usa un PNG **cuadrado con transparencia**; su alto es el tamaño de la silueta |
| Color de la silueta | Color del murciélago o la estrella (negro por defecto). Su transparencia también afecta al PNG |
| Tamaño inicial y final / a media transición | Alto de la silueta en % de la pantalla al empezar y terminar, y en el punto más cercano (100 = todo el alto) |
| Vueltas de la escena | Cuántas vueltas da la escena (negativo = al revés). Siempre son vueltas completas, así la escena nueva llega derecha |
| Desenfoque circular máximo | Qué tanto se barre la imagen en el giro más rápido (0 = sin desenfoque) |
| Duración del acercamiento | Qué parte del tiempo dura el acercamiento inicial y el regreso al tamaño normal |
| Puntas / Picos de la estrella | Forma de la estrella |

Para regresar a los valores estándar, carga `retro-control.lua` (**Herramientas → Scripts**) y presiona **Restablecer valores estándar del emblema**. No uses el botón *Predeterminados* de las propiedades de la transición: también borra el archivo del shader.

No incluye ningún logotipo: si usas uno, asegúrate de tener derecho a usarlo.

### Sonido

Los shaders no tienen audio. `sounds/emblema-metales.wav` es una cortinilla de metales de 2 s (glissando de trombón y escalas cromáticas de trompeta) hecha para esta transición, y `sounds/emblema-1500.wav` dura 1.5 s. Para que suene sola al cambiar de escena, agrégala a un soundboard o reproductor que pueda dispararse con una transición, como el plugin [Soundboard](https://github.com/cg2121/obs-soundboard). Para otra duración, genérala con `python tools/make_sting.py sounds/emblema-1200.wav --seconds 1.2` (necesita numpy).

## Caja de voz (`k2i-voicebox.shader`)

Aplícalo como filtro a cualquier fuente, por ejemplo una **Fuente de color** del tamaño que quieras. Con *Opacidad del panel oscuro* en 100 % tapa la fuente con el panel negro; más abajo, la fuente se ve detrás de los LEDs.

Por defecto simula una voz sola (*Simular voz*). Para que siga tu micrófono, apaga *Simular voz* y mueve *Nivel de audio* con el filtro **Audio Move** del plugin [Move](https://github.com/exeldro/obs-move-transition): elige tu micrófono como fuente de audio y este filtro y su parámetro *Nivel de audio* como destino.

| Parámetro | Efecto |
|---|---|
| Simular voz / Velocidad de simulación | Una voz de demostración con sílabas y pausas, y qué tan rápido habla |
| Nivel de audio | Altura de los LEDs (0–1) cuando no se simula la voz |
| Mostrar indicadores / Modo activo | Los botones NORMAL, AUTO y PURSUIT, y cuál está encendido (0 = ninguno) |
| Color de LEDs | Rojo por defecto; ámbar para la otra versión |
| Escala | Tamaño de la caja dentro de la fuente |
| Brillo / Bloom | Qué tanto resplandor sale de los LEDs encendidos |
| Intensidad de Scanlines / Curvatura CRT | Aspecto de pantalla de tubo |
| Opacidad del panel oscuro | Qué tanto tapa el panel a la fuente (0 = solo los LEDs encima de la fuente) |

No está afiliado ni respaldado por ninguna serie, estudio o franquicia.

## macOS y Linux

En macOS y Linux, OBS dibuja con OpenGL en lugar de Direct3D, y obs-shaderfilter traduce cada shader a GLSL al cargarlo. Algunas cosas que Direct3D acepta fallan en esa traducción, por ejemplo conversiones al estilo de C como `(float)x` o `pow` de un vector con un exponente que no es vector.

Por eso cada shader de este repo se revisó sin abrir OBS por los dos caminos: con el mismo analizador de efectos de libobs y la misma traducción a GLSL que hace OBS, compilando el resultado con glslang (el compilador de referencia de OpenGL), y con el compilador de Direct3D de Microsoft. Todos compilan en los dos. Además se cargaron en OBS 33 real, sin abrir su ventana: un programa pequeño usa la misma libobs que OBS, carga obs-shaderfilter y crea el filtro con cada shader. Se probó en OpenGL y en Direct3D en Windows (tarjeta NVIDIA) y en OpenGL con Mesa en Ubuntu 26.04 (WSL). Todos cargan sin errores en los tres. Como control, versiones con los errores de arriba (`(float)x`, `pow` de vector) fallan en los tres, así que la revisión sin OBS da el mismo resultado que OBS.

Falta probarlos en una Mac; si algo se ve distinto ahí, abre un issue.

---

## English

Shaders for **OBS Studio** inspired by the effects of 1960s TV series: time tunnels, scene changes with spinning emblems, corridors of doors…

<sub>The animations in this README are approximate simulations of the shaders with a sample figure; in OBS the grain and some details vary.</sub>

### Requirements

- OBS Studio
- [obs-shaderfilter](https://github.com/exeldro/obs-shaderfilter) plugin

### Shaders

English versions, with English labels and comments, are in the [`en/`](en) folder; the Spanish originals are in the root, with the same code.

| File (English / Spanish) | What it does |
|---|---|
| `en/time-tunnel.shader` / `tunel.shader` | Time tunnel: rings sinking endlessly toward a vanishing point while the source falls into the distance, spinning and shrinking, or arrives from it. With film grain and flicker. |
| `en/dimension.shader` / `dimension.shader` | The source loses its colour and floats in a black-and-white void with stars and a hypnotic spiral; it tumbles away in 3D and shatters like glass. Reversed, it works as an entrance. |
| `en/teleporter.shader` / `teletransportador.shader` | The source fills with twinkling sparkles, lights up in the beam colour and dissolves in vertical stripes until only the sparks with its silhouette remain. Reversed, it works as an entrance. |
| `en/emblem.shader` / `emblema.shader` | Stinger-style **transition**: the scene zooms in and spins faster and faster with circular blur, switches to the new scene mid-spin and slows down; a silhouette (bat, star or your PNG) comes toward the camera without spinning. |
| `en/k2i-voicebox.shader` / `k2i-voicebox.shader` | 80s talking-car voice box: three LED columns that rise and fall with the voice, with glow, scanlines, CRT curvature and NORMAL / AUTO / PURSUIT indicators. |

### Installation

1. Download the `.shader` files (or clone the repo).
2. In OBS, right-click the source or scene → **Filters** → **+** → **User-defined shader**.
3. Turn on **Load shader text from file** and pick the `.shader` file.
4. Adjust the parameters.

### Time tunnel (`en/time-tunnel.shader`)

![The figure falls spinning down the time tunnel](images/tunel.gif)

Apply it to the source that should fall into the tunnel. It looks best when the source has **transparency** (camera with background removal, chroma key or a PNG): the tunnel appears behind the figure. Without transparency the whole rectangle falls, like a cut-out.

| Progress | Fall into the tunnel | Exit the tunnel |
|---|---|---|
| 0–10 % | The tunnel appears behind the source | Only the tunnel |
| 10–88 % | The source spins and shrinks toward the centre | The source arrives spinning from the bottom |
| 88–100 % | Only the tunnel | The tunnel fades out and the source is left as it was |

| Parameter | Effect |
|---|---|
| Loop playback | Repeats the sequence on its own. Turn it off to drive the Progress by hand or with the script |
| Sequence duration | Seconds the whole sequence lasts |
| Exit the tunnel | Reverses the sequence: works as an entrance instead of an exit |
| Tunnel center X/Y | Where the vanishing point sits |
| Tunnel sway | How much the vanishing point moves in a slow orbit |
| Ring density / Spiral | How many rings show and whether they form spiral arms (0 = concentric rings) |
| Tunnel speed | How fast the rings move toward the bottom (negative = outward) |
| Ring contrast / Light pulse | Soft or hard edges, and waves of brightness travelling down the tunnel |
| Tunnel color | White = black and white; any other colour tints it |
| Traveler turns / Traveler drift | How many turns the source makes as it falls and how much it sways |
| Film grain / Flicker | 1960s film look |

### Dimension (`en/dimension.shader`)

![The figure loses its colour, tumbles away and shatters in the void](images/dimension.gif)

Apply it to the source that should go to the other dimension. Like the tunnel, it looks best with **transparency**; without it the whole rectangle goes, like a floating window.

| Progress | Normal | Appear from the dimension |
|---|---|---|
| 0–15 % | The void appears behind and the source loses its colour | Only the void |
| 10–75 % | It drifts toward the vanishing point, spinning and tilting in 3D | The shards come together… |
| 50–85 % | It breaks into shards that separate, spin and fade | …and it arrives floating from the distance |
| 85–100 % | Only the void | The void fades out and the source gets its colour back |

| Parameter | Effect |
|---|---|
| Appear from the dimension | Reverses the sequence: works as an entrance |
| Vanishing point X/Y / How far it goes | Where to and how far it floats |
| Spin / 3D tilt | Turns around itself and how much it leans in perspective |
| Shatter like glass at the end / Shard size | Whether it breaks at the end or just fades |
| Black and white / Tint | How much colour it loses and the tint of the black and white |
| Background spiral / Spiral arms / Spiral speed | The hypnotic spiral of the void (0 = stars only) |
| Star density / Film grain / Flicker | 1960s film look |

It works with `retro-control.lua` just like the tunnel.

### Teleporter (`en/teleporter.shader`)

![The figure fills with sparkles, lights up and dissolves into sparks](images/teletransportador.gif)

Apply it to the source that is going to teleport. It needs **transparency** (camera with background removal, chroma key or PNG), because the sparks follow the silhouette.

| Progress | Dematerialize | Materialize |
|---|---|---|
| 0–15 % | Sparkles appear over the figure | Nothing |
| 10–40 % | The figure lights up in the beam colour and glows around | The sparks arrive in the shape of the figure… |
| 30–70 % | It dissolves in vertical stripes and the sparks grow stronger | …and the figure forms stripe by stripe |
| 70–100 % | The sparks fade | The glow fades and the source is left as it was |

| Parameter | Effect |
|---|---|
| Materialize | Reverses the sequence: works as an entrance |
| Beam color / Spark color | Gold by default; blue or white for other styles |
| Amount of sparks / Spark size | How many sparkles there are and how big |
| Sparks rise / Twinkle speed | Which way they move (negative = down) and how fast they twinkle |
| Glow around the figure / Glow width | The glow of the figure while it charges with energy |
| Dissolve stripe width / Figure shimmer | How it dissolves and how much the figure trembles |

It also works with `retro-control.lua`.

### Playing the effect with a hotkey (script)

On its own, the shader can only loop, because it does not know when the effect "starts". `en/retro-control.lua` turns the loop off and moves the Progress from 0 to 100 over the filter's duration.

1. **Tools → Scripts → +** and pick `en/retro-control.lua`.
2. In **Filter** pick your tunnel filter (if it is not there, **Refresh list**).
3. Press **Play**, or bind a hotkey in **Settings → Hotkeys → Play effect (obs-retro-tv)**.

### Spinning emblem (`en/emblem.shader`)

![Transition: the scene spins blurred, switches to the new one and the bat silhouette comes closer](images/emblema.gif)

This one is a **transition**, not a filter: it fires by itself when you change scenes, like a stinger, but it spins the real image of your two scenes.

1. In the **Scene Transitions** panel → **+** → **User-defined shader**.
2. Turn on **Load shader text from file** and pick `en/emblem.shader`.
3. Set a duration of 1–2 s.

| Time | Scene | Silhouette |
|---|---|---|
| 0–10 % | The current scene zooms in until its height covers the screen diagonal: it can spin without black edges showing | Appears at its starting size |
| 10–50 % | It spins faster and faster; the circular blur grows with the speed | Comes closer; halfway it fills the whole height |
| 47–53 % | At the fastest spin it switches to the new scene, which already arrives spinning and blurred | |
| 50–90 % | The new scene slows down and comes into focus | Goes back to its starting size |
| 90–100 % | Still and sharp, it goes back to its normal size | Fades out |

The silhouette never spins.

| Parameter | Effect |
|---|---|
| Silhouette | Bat, star or image (PNG) |
| Silhouette image | Only used with *Silhouette = Image*. Use a **square PNG with transparency**; its height is the size of the silhouette |
| Silhouette color | Colour of the bat or the star (black by default). Its transparency also affects the PNG |
| Silhouette start and end size / Size at mid-transition | Height of the silhouette in % of the screen at the start and end, and at its closest point (100 = full height) |
| Scene turns | How many turns the scene makes (negative = reverse). They are always whole turns, so the new scene arrives upright |
| Maximum circular blur | How much the image smears at the fastest spin (0 = no blur) |
| Zoom duration | What part of the time the initial zoom and the return to normal size take |
| Star points / Star spikes | Shape of the star |

To go back to the standard values, load `en/retro-control.lua` (**Tools → Scripts**) and press **Restore emblem standard values (transition)**. Do not use the *Defaults* button in the transition's properties: it also clears the shader file.

No logo is included: if you use one, make sure you have the right to use it.

#### Sound

The shaders have no audio. `sounds/emblema-metales.wav` is a 2 s brass sting (trombone glissando and trumpet chromatic runs) made for this transition, and `sounds/emblema-1500.wav` lasts 1.5 s. To have it play by itself when you change scenes, add it to a soundboard or player that can be triggered by a transition, such as the [Soundboard](https://github.com/cg2121/obs-soundboard) plugin. For another length, generate it with `python tools/make_sting.py sounds/emblema-1200.wav --seconds 1.2` (needs numpy).

### Voice box (`en/k2i-voicebox.shader`)

Apply it as a filter to any source, for example a **Color Source** of whatever size you want. With *Dark panel opacity* at 100 % the black panel covers the source; lower, the source shows behind the LEDs.

By default it simulates a voice on its own (*Simulate voice*). To have it follow your microphone, turn off *Simulate voice* and drive *Audio level* with the **Audio Move** filter from the [Move](https://github.com/exeldro/obs-move-transition) plugin: pick your microphone as the audio source and this filter and its *Audio level* parameter as the target.

| Parameter | Effect |
|---|---|
| Simulate voice / Simulation speed | A demo voice with syllables and pauses, and how fast it talks |
| Audio level | Height of the LEDs (0–1) when the voice is not simulated |
| Show indicators / Active mode | The NORMAL, AUTO and PURSUIT buttons, and which one is lit (0 = none) |
| LED color | Red by default; amber for the other version |
| Scale | Size of the box inside the source |
| Glow / bloom | How much glow comes out of the lit LEDs |
| Scanline strength / CRT curvature | Tube-screen look |
| Dark panel opacity | How much the panel covers the source (0 = only the LEDs over the source) |

Not affiliated with or endorsed by any series, studio or franchise.

### macOS and Linux

On macOS and Linux, OBS draws with OpenGL instead of Direct3D, and obs-shaderfilter translates each shader to GLSL when it loads it. Some things Direct3D accepts fail in that translation, such as C-style casts like `(float)x` or `pow` of a vector with a non-vector exponent.

So every shader in this repo was checked without opening OBS, both ways: with the same libobs effect parser and the same GLSL translation OBS performs, compiling the result with glslang (the OpenGL reference compiler), and with Microsoft's Direct3D compiler. They all compile on both. They were also loaded in real OBS 33 without opening its window: a small program uses the same libobs as OBS, loads obs-shaderfilter and creates the filter with each shader. This ran on OpenGL and Direct3D on Windows (NVIDIA card) and on OpenGL with Mesa on Ubuntu 26.04 (WSL). All of them load without errors on all three. As a control, versions with the mistakes above (`(float)x`, vector `pow`) fail on all three, so the check without OBS gives the same result as OBS.

They still need a try on a Mac; if something looks different there, please open an issue.

## License

MIT
