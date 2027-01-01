<p align="center">
  <img src="assets/banner.png" alt="manwiseOS: an operating system you talk to" width="100%">
</p>

# manwiseOS

**An operating system you talk to.** No desktop, no windows, no mouse: you speak, and an AI
assistant that owns the machine does the work and answers out loud.

> "Hey Manwise, what time is it?"
> "It's ten past six."

## What it is

manwiseOS is a minimal Linux system for normal PCs, built around a voice AI assistant.

- **Voice first.** A wake word ("Hey Manwise"), speech-to-text with whisper.cpp, and spoken
  answers with Piper. Typing and push-to-talk work too.
- **The assistant runs the computer.** It reads system information, files and folders, runs
  commands and installs software with `apt` when a task needs it.
- **Safe by design.** Every risky action is shown and read aloud first and needs a clear "yes".
  Every action goes into an audit log. API keys and SSH keys can never be read by the AI.
- **Local or cloud AI.** A local model with llama.cpp (offline and private), or Claude,
  OpenAI or Gemini with your own API key.
- **It remembers.** A long-term memory keeps facts and preferences between conversations, in a
  plain file you can read and edit.
- **Small.** The image is about 525 MB; anything else is installed later, when it is needed.

## Repositories

| Repository | What it holds |
|---|---|
| [manwiseos](https://github.com/man-wise/manwiseos) | Builds the bootable ISO (Debian live-build in a podman container) |
| [manwiseos-assistant](https://github.com/man-wise/manwiseos-assistant) | The voice AI assistant, written in Rust |

## Status

Early development. The ISO builds and boots, starts the assistant, listens and speaks,
and downloads the local model on first start. It has been tested in virtual machines;

## Try it

Build the ISO yourself (needs [podman](https://podman.io)):

```bash
git clone https://github.com/man-wise/manwiseos
git clone https://github.com/man-wise/manwiseos-assistant
cd manwiseos && ./build.sh
```

See the [manwiseos README](https://github.com/man-wise/manwiseos#readme) for writing it to a
USB stick and keeping the local model.

## Contributing

Contributions are welcome, also with AI coding tools: every repository has an `AGENTS.md`
with the rules your AI agent must follow. Please read the repository's `CONTRIBUTING.md`,
and report security problems privately (see `SECURITY.md`).

Licensed under [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0).
