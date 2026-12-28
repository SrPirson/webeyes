<p align="center">
  <img src="docs/images/hero-es.jpg" alt="Con webeyes, Claude Code ve vídeos: líneas de transcripción con su minuto junto a fotogramas del tráiler de Sintel" width="100%">
</p>

<h1 align="center">webeyes: Claude Code ya puede ver vídeos</h1>

<p align="center">
  Un plugin de Claude Code que convierte un <strong>enlace de YouTube, TikTok, Instagram o X</strong> en transcripción con marcas de tiempo y fotogramas,
  para que Claude sepa lo que se dice <strong>y</strong> lo que se ve.
</p>

<p align="center">
  <a href="https://github.com/SrPirson/webeyes/commits/main"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FSrPirson%2Fwebeyes%2Fmain%2F.claude-plugin%2Fplugin.json&query=%24.version&label=versi%C3%B3n&color=d97757&style=flat-square" alt="Última versión"></a>
  <img src="https://img.shields.io/badge/Claude%20Code-plugin%20%2B%20servidor%20MCP-d97757?style=flat-square" alt="Plugin de Claude Code y servidor MCP">
  <img src="https://img.shields.io/badge/clave%20de%20API-no%20hace%20falta-3fb950?style=flat-square" alt="No hace falta clave de API">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-3fb950?style=flat-square" alt="Licencia MIT"></a>
</p>

<p align="center"><a href="README.md">English</a> · <b>Español</b></p>

<p align="center">
  <a href="#instalación"><strong>Instalación</strong></a> ·
  <a href="#qué-puedes-pedir">Qué puedes pedir</a> ·
  <a href="#cómo-funciona">Cómo funciona</a> ·
  <a href="#opciones">Opciones</a> ·
  <a href="#si-algo-falla">Si algo falla</a> ·
  <a href="#privacidad">Privacidad</a>
</p>

<p align="center">
  <img src="docs/images/demo-es.gif" alt="Claude Code ejecuta /webeyes:watch con un enlace de YouTube, recibe la transcripción y diez fotogramas, responde con los minutos y después se acerca a un plano" width="100%">
</p>

<p align="center"><sub>La transcripción y los fotogramas son la salida real de webeyes con el <a href="https://www.youtube.com/watch?v=HOfdboHvshg">tráiler de Sintel</a>. La espera está recortada.</sub></p>

## ¿Puede Claude Code ver vídeos?

Por sí solo, no: si le pasas un enlace de YouTube, no puede reproducirlo. Con webeyes pegas el enlace y preguntas. Claude recibe lo que se dice, con su minuto, y fotogramas de todo el clip, así que también responde sobre lo que nadie dice en voz alta: el texto en pantalla, los cortes, el código de un tutorial.

## Instalación

Necesitas [uv](https://docs.astral.sh/uv/). Lo demás (ffmpeg, yt-dlp, Whisper y el entorno de JavaScript que pide YouTube) se instala solo.

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

```powershell
# Windows
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Después, en una terminal:

```bash
claude plugin marketplace add SrPirson/webeyes && claude plugin install webeyes@webeyes
```

Reinicia Claude Code (o escribe `/reload-plugins`) y comprueba en `/mcp` que `webeyes` está conectado.

<details>
<summary><strong>Instalar desde Claude Code, actualizar o desinstalar</strong></summary>

Dentro de Claude Code, una línea cada vez:

```
/plugin marketplace add SrPirson/webeyes
```

```
/plugin install webeyes@webeyes
```

Actualizar:

```bash
claude plugin marketplace update webeyes && claude plugin update webeyes@webeyes
```

Desinstalar:

```bash
claude plugin uninstall webeyes@webeyes
```

</details>

## Qué puedes pedir

Pídelo con tus palabras o usa `/webeyes:watch <url> [en qué fijarse]`.

| Para | Prueba |
| --- | --- |
| Charlas y pódcast | `Resume esta charla y dame los momentos clave: <url>` |
| Tutoriales | `Sigue este tutorial y escribe el código que enseña: <url>` |
| Reels y TikToks | `/webeyes:watch <url> cómo está editado: gancho, cortes y texto en pantalla` |
| Un momento concreto | `¿Qué se ve entre los segundos 10 y 15? <url>` |
| Comprobar algo | `¿De verdad dice eso? Cítalo con el minuto: <url>` |

## Cómo funciona

<p align="center">
  <img src="docs/images/how-it-works-es.png" alt="El enlace pasa por yt-dlp, que alimenta a los subtítulos o Whisper y a ffmpeg en tu equipo; Claude recibe la transcripción y los fotogramas" width="100%">
</p>

- **Cualquier web**: YouTube, TikTok, reels de Instagram, X, Twitch, Vimeo, Reddit y [más de 1000](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md).
- **Transcripción**: los subtítulos de la plataforma en español o inglés, si los hay. Si no, [faster-whisper](https://github.com/SYSTRAN/faster-whisper) transcribe en tu equipo, en cualquier idioma.
- **Fotogramas**: 10 por defecto y hasta 40 por llamada, repartidos por todo el vídeo o por el tramo que pidas.
- **Zoom**: el vídeo queda en caché 7 días, así que acercarse a un momento no descarga nada.
- **Metadatos**: título, autor, duración, vistas, likes, fecha y descripción.

<details>
<summary><strong>La herramienta <code>watch_video</code></strong></summary>

webeyes es un pequeño servidor MCP con una sola herramienta. Claude elige los valores; puedes pedirle otros con tus palabras.

| Parámetro | Por defecto | Qué es |
| --- | --- | --- |
| `url` | — | Enlace del vídeo |
| `frames` | `10` | Número de fotogramas, de 1 a 40 |
| `start` / `end` | todo el vídeo | Tramo que se mira, en segundos |
| `transcribe` | `true` | Usar Whisper si no hay subtítulos |
| `width` | `768` | Ancho de los fotogramas en píxeles |

</details>

## Opciones

Se preguntan al activar el plugin. Puedes cambiarlas después en `/plugin` → webeyes → configurar.

| Opción | Valores | Por defecto |
| --- | --- | --- |
| `cookies_browser` | vacío, `chrome`, `firefox`, `edge`, `brave`, `chromium`, `safari` | vacío |
| `whisper_model` | `tiny`, `base`, `small`, `medium` | `small` |

- **`cookies_browser`** usa la sesión iniciada de ese navegador, para publicaciones que piden entrar (Instagram, TikTok, algunos vídeos de YouTube).
- **`whisper_model`**: cuanto más grande, más preciso y más lento. Usa `base` si transcribir va lento en tu procesador.

## Si algo falla

**«Sign in to confirm you're not a bot»**, o no se descarga una publicación de Instagram o TikTok.
Pon en `cookies_browser` un navegador donde tengas la sesión iniciada.

**«Requested format is not available»**, o hoy falla una web que ayer funcionaba.
Las plataformas cambian a menudo y yt-dlp se pone al día rápido. Reinicia Claude Code: webeyes busca la última versión de yt-dlp cada vez que arranca.

**El primer vídeo tarda.**
La primera vez se instalan las dependencias (~100 MB), y el primer vídeo sin subtítulos descarga además el modelo de Whisper. Los siguientes se ahorran las dos cosas.

**Llena el contexto.**
Cada fotograma ocupa contexto. En vídeos largos, pídele a Claude que lea primero la transcripción y mire después solo las partes que importan.

## Privacidad

Descargar, transcribir y sacar fotogramas ocurre en tu equipo. No hay clave de API, cuenta ni telemetría. La transcripción y los fotogramas llegan a Claude como parte de tu conversación, y las cookies, si las activas, solo van a la web de la que sale el vídeo. La caché está en `~/.cache/webeyes` (o `$WEBEYES_CACHE`).

Descargar puede ir contra las condiciones de algunas plataformas. Usa webeyes con contenido que tengas permiso para ver y analizar.

## Más

¿Has encontrado un fallo o una web que no va? [Abre una incidencia](https://github.com/SrPirson/webeyes/issues). Si webeyes te sirve, una ⭐ ayuda a que otros lo encuentren.

Del mismo autor: [Cabina](https://github.com/SrPirson/cabina), el consumo de Claude Code siempre a la vista.

[MIT](LICENSE) © [SrPirson](https://github.com/SrPirson). Fotogramas de las imágenes: [Sintel](https://durian.blender.org), © Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
