# Blockshot

**The image and video board.** One line about a story becomes a cast, the sets, a shot list and one
picture per shot — drawn on your own PC by your own ComfyUI, written by a local text model. Your story,
your pictures and your videos never leave your machine. No credits, no cloud. (Blockshot asks Stable Yogi
for a news card once a day, and you can switch that off; downloads and the Pro check happen only when you
ask for them.)

With **Pro** on, every shot becomes a short video, the eyes check every picture and take and redraw the
misses, and one button runs the whole thing overnight and cuts the video. Pro switches on with the
Blockshot key from your Stable Yogi account page — one setup file for everyone.

> **Early test (0.7.0).** It is early and it changes often. Please break it and tell me:
> your Stable Yogi account page (Settings → API, the Blockshot card) · the Discord · or open an issue here.

## Download

Get your file from the **Releases** page on the right:

| File | What it is |
|---|---|
| `Blockshot-Setup-0.7.0.exe` | installs per user into `%LOCALAPPDATA%\Blockshot`, no admin, touches nothing else |
| `Blockshot-0.7.0-portable.zip` | unzip anywhere, double-click `Blockshot.cmd` |
| `Blockshot-0.7.0-linux-x64.tar.gz` | Linux, 64-bit (tested on Ubuntu 24.04): `tar -xzf` it, run `./Blockshot/blockshot.sh`, install ffmpeg. No tray icon and no built-in Writer on Linux yet |

Each file has a `.sha256` next to it. The setup is not code-signed, so Windows shows its SmartScreen
box once: **More info → Run anyway.**

What changed in each version: [CHANGELOG.md](CHANGELOG.md).

**New in 0.5.0:** one MiniMax H3 take can now run for 40 seconds and keep the same face, with a Fast and a
Detail upscale for it, and a helper that tells you when a shot's words and its seconds do not match. All
three, step by step: <https://forgebun.com/go/bs_film>

## The first video, and the example inside

"Marry Me, Maybe" (75 s) was written, drawn, rolled and cut inside Blockshot from one line of idea and twelve
lines of script. The same board ships inside the app: click **Open the example board** and look at every part,
video included. How it was made, step by step: the lessons on the portal (the **Lessons** button in the app).

Every picture and video the app makes is written without the maker's data: no prompt, no model names, no seeds
inside a file you share.

## What you need on the PC

- Windows 10 or 11, or 64-bit Linux. For the pictures: an NVIDIA card with 12 GB or more, on this computer or on another PC that runs ComfyUI.
- **ComfyUI** (the Painter) — any install: portable, desktop, Stability Matrix. Blockshot finds it.
- **A writing model** (the Writer, an LLM) — **or nothing at all**: press *Set it up for me* on the Writer
  card and Blockshot downloads and runs its own (llama.cpp + Qwen3 4B, about 2.5 GB, removable). Already have
  **LM Studio** or **Ollama**? The app finds them and uses those, with a button for each. LM Studio: download
  from its search page and switch its server on. Ollama: `ollama pull qwen3:8b`, and that is all.
- **The model pack** for the starter workflow: the Muse by Stable Yogi checkpoint plus its text encoder
  and VAE. All of it downloads straight from Stable Yogi — no account, no key, nothing to sign up for.
  **Already have Krea 2 models?** Skip the pack: *Settings → Workflows → Model files* lists everything
  ComfyUI can see and you pick what you want, whatever the files are called.

> **The two model kinds are not interchangeable.** Your ComfyUI `.safetensors` draw; they cannot write.
> The Writer's model is a separate download inside LM Studio or Ollama, even when your ComfyUI folder is full.
> Point LM Studio at a ComfyUI folder and it answers `No LM Runtime found for model format
> 'torchSafetensors'`. Five-minute walk-through: <https://forgebun.com/go/bs_writer>

## What Free does

- Idea → Write → Draw → a storyboard: outline, cast sheets, set references, one frame per shot.
- Unlimited boards, unlimited pictures, forever. Your own models: import any ComfyUI workflow with the
  Blockshot tags and it becomes a step.
- Script in, board out: paste a script and the Writer follows it word for word.
- The word and time helper: each talking shot says if its words fit its seconds, and one click fixes it.
- Four of each: four seeds per frame, keep the one you like.
- Sheet and Export: the storyboard on one printable page, a shot list CSV, a folder that travels.
- Reuse people: the same faces in the next episode.

## What Pro adds

- **Takes:** one video per shot from its kept frame.
- **Long Take:** one shot up to 40 seconds, with its voice and sound.
- **Speed:** MiniMax H3 takes roll with PDMD at 4 steps from the start, about 4 times faster. Slow (20 steps)
  and any turbo LoRA you have are one click away.
- **Upscale:** Fast (NVIDIA RTX, about 3 minutes for a 40 s take) or Detail (SeedVR2, slower, draws real
  detail). Long takes are done in short overlapping pieces, so nothing jumps.
- **The eyes:** a vision model scores every picture and take and redraws the misses.
- **Cut:** the takes joined into one video, with a song under it if you want one, and every cut
  landing on the beat of that song.
- **Overnight:** one button, wake up to a video.
- **Hand it to an AI assistant:** an MCP server so Claude Code, Claude Desktop or a local model runs the board for
  you (`claude mcp add blockshot -- "%LOCALAPPDATA%\Blockshot\python\python.exe" -m blockshot.agent.mcp`).
- The Video pack links.

Pro is a Stable Yogi membership: paste your Blockshot key (account page → Settings → API → Blockshot) under Settings → Licence. One key, one PC at a time —
move it when you need.

Make a free account, copy your key and paste it in.

## First run

1. Start ComfyUI. The text model is either yours (LM Studio, Ollama) or the app's own.
2. Run Blockshot. The wizard finds both, gets the model pack, checks the starter workflow and draws one
   test picture.
3. New board → type an idea → Write → Draw. Open the viewer on any picture, Redo or Keep.

The engine is a plain local API, documented live at `http://127.0.0.1:7150/v1/docs`.

## Learn it

- Seven short lessons, in the order you use the app: https://forgebun.com/go/bs_learn
- What is new in 0.5.0, and how the first video was made: https://forgebun.com/go/bs_film

## Feedback

Tell me what broke, what confused you, and what you want next. Early-test feedback shapes what comes next.
