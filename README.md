# /watch en español

Dale un video a Claude. Pegas un enlace de YouTube o la ruta de un archivo, haces una pregunta, y Claude responde con minutos y segundos.

> **Crédito.** Este repositorio es un fork de [bradautomates/claude-video](https://github.com/bradautomates/claude-video), creado por **Bradley Bonanno** y publicado con licencia MIT. Casi todo el trabajo es suyo. Este fork agrega dos cosas: esta guía en español y un respaldo automático para cuando Gemini falla. La documentación completa del original está en [README.en.md](README.en.md).

## Qué cambia en este fork

| | Original | Este fork |
|---|---|---|
| Si Gemini falla | Se detiene y te pregunta qué hacer | Sigue solo con el motor local y te avisa por qué falló |
| Guía | Inglés | Español (esta página) |

Todo lo demás es igual al original en su versión 0.3.2.

## Qué necesitas

- **Claude Code.** Funciona en la pestaña **Code** de Claude Desktop, en VS Code o en la terminal. No funciona en el chat normal de Claude ni en Cowork.
- **Una clave gratis de Gemini** (recomendado). Se saca en [Google AI Studio](https://aistudio.google.com/apikey). Con ella, el modelo de video de Google ve el video completo, con imagen y sonido.
- **Python 3.10 o más nuevo, FFmpeg y yt-dlp** para el motor local, que es el que se usa sin clave, con videos privados o cuando Gemini falla. Abajo está cómo instalarlos.

## Instalar

Elige una sola forma.

### Claude Desktop (pestaña Code)

1. Abre **Claude Desktop** y entra en **Customize** en la barra lateral.
2. Elige **Plugins**, abre **Add** y luego **Add marketplace**.

![Página Customize de Claude Desktop con Plugins seleccionado](docs/images/install/claude-customize-plugins.png)

3. Elige **Add from a repository**.

![Diálogo Add marketplace con la opción Add from a repository](docs/images/install/claude-add-repository.png)

4. En **URL** pega esta dirección y haz clic en **Sync**:

```text
https://github.com/lsaturno/claude-video
```

5. Busca **Watch** en el marketplace que acabas de agregar e instálalo. Agregar el marketplace no instala el plugin.
6. Abre una sesión de **Code** y sigue con [tu primer video](#tu-primer-video).

Los nombres de los botones pueden variar según la versión de la app.

### Claude Code en la terminal

Abre Claude Code con `claude` y escribe estos dos comandos dentro de la sesión, uno a la vez:

```text
/plugin marketplace add lsaturno/claude-video
/plugin install watch@claude-video
```

Si `/watch` no aparece, abre una sesión nueva.

### Claude Code en VS Code

1. Abre el panel de **Claude Code** y escribe `/plugins`.
2. En **Marketplaces** agrega `lsaturno/claude-video`.
3. Vuelve a **Plugins**, busca **watch** y elige **Install for you**.

### Si ya tienes el original instalado

El marketplace de este fork se llama igual que el original (`claude-video`). Quita primero el original y después agrega este, para no tener dos con el mismo nombre.

## Tu primer video

1. Saca tu clave gratis en [Google AI Studio](https://aistudio.google.com/apikey).
2. En una sesión de Code escribe:

```text
/watch https://youtu.be/ID_DEL_VIDEO hazme un resumen de las enseñanzas
```

3. La primera vez, Claude te pregunta cómo quieres ver los videos. Elige `gemini` y pega la clave cuando te la pida, o pídele que abra el archivo de configuración para pegarla tú.

Vas a recibir un resumen con marcas de tiempo. Claude responde en el idioma en que le escribas.

**Sin clave o con un video privado:** elige `local`. Watch saca cuadros y la transcripción en tu equipo, y el video no sale de él. Puedes forzarlo en cualquier momento con `--engine local`.

## Cuando Gemini falla

Gemini falla a veces: mucha demanda (error 503), límite de uso, o un video que Google rechaza. En el original, Watch se detiene ahí. En este fork sigue solo:

1. Baja el video con yt-dlp.
2. Saca cuadros con FFmpeg.
3. Usa los subtítulos del video. Si no tiene, transcribe en tu equipo con WhisperX.
4. Claude lee los cuadros y la transcripción y te responde, avisando que Gemini falló y por qué.

**Instala el respaldo desde el principio.** Al configurar Gemini, Claude te pregunta si quieres instalar WhisperX como respaldo. Di que sí: es una descarga única de cerca de 1.5 GB, no pide clave y el audio no sale de tu equipo. Si dijiste que no, pídeselo después:

```text
Instala WhisperX como respaldo del skill watch.
```

Sin WhisperX, el respaldo solo puede usar los subtítulos del video. Si ya elegiste otro método de transcripción (Groq, OpenAI o ninguno), el respaldo respeta esa elección y nunca sube audio a un servicio que no elegiste.

Tres cosas más que conviene saber:

- **Necesita FFmpeg y yt-dlp.** Si solo configuraste Gemini y no los tienes, el respaldo no puede correr y Claude te dice qué falta.
- **Tarda más.** Bajar y transcribir un video largo puede tomar varios minutos.
- **No deshace lo que ya se envió.** Si el video ya llegó a Google antes del fallo, el respaldo no lo cambia. Con material privado usa `--engine local` desde el principio.

Para apagar el respaldo y volver al comportamiento del original:

- Una sola vez: agrega `--no-fallback` al comando.
- Siempre: escribe `WATCH_GEMINI_FALLBACK=off` en `~/.config/watch/.env`.

## Instalar las herramientas del motor local

Lo más fácil es pedírselo a Claude:

```text
Usa el setup.py del skill watch para revisar las dependencias de esta sesión.
Dime qué falta y ayúdame a instalarlo.
```

Si prefieres hacerlo a mano:

| Sistema | Comandos |
|---|---|
| Windows | Instala [Python 3.10+](https://www.python.org/downloads/windows/) y luego `winget install --id Gyan.FFmpeg --exact`, `winget install --id yt-dlp.yt-dlp --exact` y `winget install --id DenoLand.Deno --exact` |
| macOS | Instala [Homebrew](https://brew.sh) y luego `brew install python ffmpeg yt-dlp` |
| Ubuntu o Debian | `sudo apt install python3 ffmpeg pipx`, luego `pipx install "yt-dlp[default,curl-cffi]"` y `pipx ensurepath`. Para YouTube instala también [Deno](https://docs.deno.com/runtime/getting_started/installation/) |

Cierra y vuelve a abrir la terminal y Claude después de instalar.

## Transcripción para videos sin subtítulos

Los subtítulos del video siempre van primero. Si no hay, Watch usa lo que elegiste en la configuración:

| Opción | Qué hace |
|---|---|
| `whisperx` | Transcribe en tu equipo, sin clave. Descarga cerca de 1.5 GB la primera vez y pide 3 GB libres y 8 GB de RAM |
| `groq` | Transcribe en la nube; necesita una clave de [Groq](https://console.groq.com/keys) |
| `openai` | Transcribe en la nube; necesita una clave de [OpenAI](https://platform.openai.com/api-keys) |
| `none` | Solo subtítulos |

Para audio en español con WhisperX, agrega `WATCH_WHISPERX_LANGUAGE=es` en `~/.config/watch/.env`. El modelo pequeño se confunde con otros idiomas si no se lo dices.

## Opciones útiles

```text
/watch video.mp4 --start 2:15 --end 2:45
/watch video.mp4 --detail transcript
/watch https://youtu.be/ID --engine local
```

- `--start` y `--end` enfocan un tramo. Con videos de más de 10 minutos da mejores resultados.
- `--detail` elige cuántos cuadros se sacan: `transcript` (ninguno), `efficient`, `balanced` o `token-burner`.
- `--engine local` hace todo en tu equipo, sin Google.

La lista completa está en [README.en.md](README.en.md).

## Privacidad

- Con Gemini, los enlaces de YouTube se envían a Google. Los archivos locales se suben a Google y se borran después de la respuesta.
- Con la clave gratis de Gemini, Google puede usar lo que envías para mejorar sus productos. No la uses con material privado o de clientes.
- Las claves se guardan en `~/.config/watch/.env`, en tu equipo. No las subas a ningún repositorio.

## Problemas comunes

| Síntoma | Qué hacer |
|---|---|
| `/watch` no aparece | Revisa que instalaste el plugin Watch y no solo el marketplace. Abre una sesión nueva |
| Error 403 al bajar un video | Actualiza yt-dlp (`winget upgrade --id yt-dlp.yt-dlp --exact` en Windows, `brew upgrade yt-dlp` en macOS) y prueba de nuevo |
| Falta un programa | Pídele a Claude que revise las dependencias, como se explica arriba |
| La transcripción sale sin sentido | Indica el idioma con `WATCH_WHISPERX_LANGUAGE=es` |

Más casos en la sección de problemas de [README.en.md](README.en.md).

## Licencia y créditos

Licencia MIT. Copyright (c) 2026 Bradley Bonanno. Ver [LICENSE](LICENSE).

Proyecto original: [bradautomates/claude-video](https://github.com/bradautomates/claude-video). Fork en español mantenido por [Luis Saturno](https://github.com/lsaturno).
