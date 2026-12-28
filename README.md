<p align="center">
  <img src="docs/images/hero.jpg" alt="webeyes lets Claude Code watch videos: timestamped transcript lines beside frames of the Sintel trailer" width="100%">
</p>

<h1 align="center">webeyes: let Claude Code watch videos</h1>

<p align="center">
  A Claude Code plugin that turns a <strong>YouTube, TikTok, Instagram or X link</strong> into a timestamped transcript plus frames,
  so Claude knows what is said <strong>and</strong> what is shown.
</p>

<p align="center">
  <a href="https://github.com/SrPirson/webeyes/commits/main"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FSrPirson%2Fwebeyes%2Fmain%2F.claude-plugin%2Fplugin.json&query=%24.version&label=version&color=d97757&style=flat-square" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/Claude%20Code-plugin%20%2B%20MCP%20server-d97757?style=flat-square" alt="Claude Code plugin and MCP server">
  <img src="https://img.shields.io/badge/API%20key-not%20needed-3fb950?style=flat-square" alt="No API key needed">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-3fb950?style=flat-square" alt="MIT license"></a>
</p>

<p align="center"><b>English</b> · <a href="README-es.md">Español</a></p>

<p align="center">
  <a href="#install"><strong>Install</strong></a> ·
  <a href="#what-you-can-ask">What you can ask</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#options">Options</a> ·
  <a href="#troubleshooting">Troubleshooting</a> ·
  <a href="#privacy">Privacy</a>
</p>

<p align="center">
  <img src="docs/images/demo.gif" alt="Claude Code runs /webeyes:watch on a YouTube link, receives the transcript and ten frames, answers with timestamps and then zooms into one shot" width="100%">
</p>

<p align="center"><sub>The transcript and frames are webeyes' real output for the <a href="https://www.youtube.com/watch?v=HOfdboHvshg">Sintel trailer</a>. Waiting time cut.</sub></p>

## Can Claude Code watch videos?

Not on its own: give it a YouTube link and it can't play it. With webeyes you paste the link and ask. Claude gets the words with their timestamps and stills from across the clip, so it can also answer about things nobody says out loud: the on-screen text, the cuts, the code in a tutorial.

## Install

You need [uv](https://docs.astral.sh/uv/). Everything else (ffmpeg, yt-dlp, Whisper, the JavaScript runtime YouTube asks for) installs itself.

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

```powershell
# Windows
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Then, in a terminal:

```bash
claude plugin marketplace add SrPirson/webeyes && claude plugin install webeyes@webeyes
```

Restart Claude Code (or run `/reload-plugins`) and check that `webeyes` is connected in `/mcp`.

<details>
<summary><strong>Install from inside Claude Code, update or uninstall</strong></summary>

Inside Claude Code, one line at a time:

```
/plugin marketplace add SrPirson/webeyes
```

```
/plugin install webeyes@webeyes
```

Update:

```bash
claude plugin marketplace update webeyes && claude plugin update webeyes@webeyes
```

Uninstall:

```bash
claude plugin uninstall webeyes@webeyes
```

</details>

## What you can ask

Ask in plain words, or use `/webeyes:watch <url> [what to look for]`.

| For | Try |
| --- | --- |
| Talks and podcasts | `Summarize this talk and list the key moments: <url>` |
| Tutorials | `Follow this tutorial and write the code it shows: <url>` |
| Reels and TikToks | `/webeyes:watch <url> how it is edited: hook, cuts and on-screen text` |
| One moment | `What does it show between seconds 10 and 15? <url>` |
| Fact-checking | `Does the video really say that? Quote it with the timestamp: <url>` |

## How it works

<p align="center">
  <img src="docs/images/how-it-works.png" alt="A link goes to yt-dlp, which feeds subtitles or Whisper and ffmpeg on your machine; Claude receives the transcript and the frames" width="100%">
</p>

- **Any site**: YouTube, TikTok, Instagram reels, X, Twitch, Vimeo, Reddit and [1000+ more](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md).
- **Transcript**: the platform's subtitles in Spanish or English when there are any. Otherwise [faster-whisper](https://github.com/SYSTRAN/faster-whisper) transcribes on your machine, in any language.
- **Frames**: 10 by default, up to 40 per call, spread evenly over the video or over the section you ask for.
- **Zoom**: the video stays cached for 7 days, so looking closer at a moment downloads nothing.
- **Metadata**: title, author, duration, views, likes, date and description.

<details>
<summary><strong>The <code>watch_video</code> tool</strong></summary>

webeyes is a small MCP server with one tool. Claude picks the values; you can ask for others in words.

| Parameter | Default | Meaning |
| --- | --- | --- |
| `url` | — | Video link |
| `frames` | `10` | Number of stills, 1 to 40 |
| `start` / `end` | whole video | Section to sample, in seconds |
| `transcribe` | `true` | Run Whisper when there are no subtitles |
| `width` | `768` | Frame width in pixels |

</details>

## Options

Asked when you enable the plugin. Change them later in `/plugin` → webeyes → configure.

| Option | Values | Default |
| --- | --- | --- |
| `cookies_browser` | empty, `chrome`, `firefox`, `edge`, `brave`, `chromium`, `safari` | empty |
| `whisper_model` | `tiny`, `base`, `small`, `medium` | `small` |

- **`cookies_browser`** uses that browser's logged-in session, for posts that ask you to sign in (Instagram, TikTok, some YouTube videos).
- **`whisper_model`**: bigger is more accurate and slower. Use `base` if transcribing is slow on your CPU.

## Troubleshooting

**"Sign in to confirm you're not a bot"**, or an Instagram or TikTok post won't download.
Set `cookies_browser` to a browser where you are logged in.

**"Requested format is not available"**, or a site that worked yesterday fails today.
Platforms change often and yt-dlp catches up fast. Restart Claude Code: webeyes looks for the latest yt-dlp every time it starts.

**The first video takes a while.**
The first run installs the dependencies (~100 MB), and the first video without subtitles also downloads the Whisper model. Later ones skip both.

**It fills up the context.**
Every frame uses context. For long videos, ask Claude to read the transcript first and then look only at the parts that matter.

## Privacy

Downloading, transcribing and cutting frames all happen on your machine. There is no API key, account or telemetry. The transcript and frames reach Claude as part of your conversation, and cookies, if you turn them on, go only to the site the video comes from. The cache is in `~/.cache/webeyes` (or `$WEBEYES_CACHE`).

Downloading may go against some platforms' terms of service. Use webeyes for content you are allowed to view and analyze.

## More

Found a bug or a site that fails? [Open an issue](https://github.com/SrPirson/webeyes/issues). If webeyes is useful to you, a ⭐ helps other people find it.

By the same author: [Cabina](https://github.com/SrPirson/cabina), a live usage dashboard for Claude Code.

[MIT](LICENSE) © [SrPirson](https://github.com/SrPirson). Frames in the images: [Sintel](https://durian.blender.org), © Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
