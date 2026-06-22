# AGENTS.md — prompt-audio-visual-skill

A documentation-only repository: a prompt-engineering "skill" that turns ChatGPT into an expert
prompt engineer for AI-generated audio and visual content (image, video, music, voice, motion). The
deliverables are Markdown instruction sets plus JSON examples — there is no application code, build
step, or server. The skill ships three ways: a public Custom GPT, a DIY Custom GPT, or a ChatGPT
Project.

## Distribution targets

| Target              | URL / location                                                                                      | Notes                          |
| ------------------- | --------------------------------------------------------------------------------------------------- | ------------------------------ |
| Public Custom GPT   | https://chatgpt.com/g/g-697a39c4cb5c819194a17cb189df1967-prompt-audio-visual-engineer                | Usable by free + paid users    |
| Source repo         | https://github.com/lushanoperera/prompt-audio-visual-skill                                            | This repo                      |
| DIY Custom GPT      | chatgpt.com/gpts → Configure (Plus/Pro to create)                                                    | See `CUSTOM-GPT-SETUP.md`      |
| ChatGPT Project     | Upload `prompt-audio-visual.md` into a Project                                                        | Free-user path                 |

## Repo layout

```
prompt-audio-visual.md        # Full skill (~16K chars) — the complete instruction set, for ChatGPT Projects
gpt-instructions.md           # Condensed instructions (~5K chars, <8K limit) — paste into a Custom GPT's Instructions field
CUSTOM-GPT-SETUP.md           # Step-by-step DIY guide for building a personal Custom GPT
README.md                     # User-facing overview, quick start, usage, examples
references/
  platform-guides.md          # Per-platform syntax + best practices (upload as GPT Knowledge file)
  anti-patterns.md            # Common prompt mistakes and fixes (upload as GPT Knowledge file)
assets/
  example-prompts.json        # Curated example prompts by category (upload as GPT Knowledge file)
LICENSE                       # MIT — Copyright (c) 2025 Lushan Perera
```

## Local development

There is no build, server, or test runner — content is authored and edited directly in Markdown/JSON.
The only "build" is keeping the three entry points in sync (see Conventions). Useful local checks:

```bash
# verify the condensed instructions stay under the Custom GPT 8,000-char limit
wc -m gpt-instructions.md

# validate the example-prompts JSON
python3 -m json.tool assets/example-prompts.json > /dev/null && echo OK
```

## Deployment

"Deployment" means manually copying content into ChatGPT, not pushing to a host — there are no deploy
scripts, no CI, and no credentials.

- **Public GPT:** edit the GPT at chatgpt.com/gpts → My GPTs → Edit; paste updated
  `gpt-instructions.md` into Instructions and re-upload the `references/` + `assets/` Knowledge files.
- **DIY GPT:** follow `CUSTOM-GPT-SETUP.md` (Configure tab → Instructions + Knowledge files +
  conversation starters; enable Web Browsing and DALL-E, leave Code Interpreter off).
- **ChatGPT Project (free users):** upload `prompt-audio-visual.md` into a Project and reference it in
  the Project instructions.

### Credentials

None. This repo contains no secrets file (`.env`, `.secrets/*`, deploy creds) and requires no API keys
or tokens to publish — distribution is a manual copy/paste into ChatGPT. Do not introduce one without
gitignoring it.

## Content architecture

Three entry points carry overlapping content at different sizes; keep them consistent when editing:

- `prompt-audio-visual.md` — the canonical, full skill (Core Identity, mode detection, the four-phase
  workflow, platform knowledge, anti-patterns, quality checklist).
- `gpt-instructions.md` — a condensed projection of the same workflow that must stay under the
  Custom GPT 8,000-character Instructions limit; it defers detail to the Knowledge files.
- `references/platform-guides.md`, `references/anti-patterns.md`, `assets/example-prompts.json` — the
  Knowledge files a Custom GPT loads on demand for deep syntax and examples.

## Skill workflow (what the prompt itself does)

The instruction set drives four phases: **Gather Intent** (media type, platform, style/mood,
technical specs) → **Domain Knowledge** (image/video/music/voice specifics) → **Generate Prompt**
(per-media anatomy templates) → **Output Format** (main prompt, platform variants, breakdown table,
variations, test suggestions). It detects Create / Improve / Help modes and exposes `/prompt`,
`/prompt image|video|audio`, `/prompt improve`, and `/prompt help` commands.

Supported platforms: Image (Midjourney, DALL-E, Stable Diffusion, Flux, Ideogram), Video (Sora,
Runway, Kling, Veo, Pika), Music (Suno, Udio, MusicGen), Voice (ElevenLabs, Bark, Azure TTS), Motion
(Nanobanana, LumaLabs, Flow).

## Conventions

- **Keep the three entry points in sync.** A workflow or platform change in `prompt-audio-visual.md`
  should be reflected in `gpt-instructions.md` (condensed) and the relevant `references/` file.
- **Respect the size budgets.** `gpt-instructions.md` must stay under 8,000 characters; Custom GPT
  Knowledge files should stay well under 2MB and be Markdown or JSON.
- **Platform versions drift fast.** Tool versions (e.g. Midjourney V6/V7, Runway, Veo) are stated in
  `references/platform-guides.md` — verify current versions before claiming "latest" when editing.
- MIT licensed; contributions via fork → feature branch → PR (see README "Contributing").

## Gotchas

- `CUSTOM-GPT-SETUP.md` contains a placeholder GitHub URL (`github.com/your-username/...`) in its
  Support section — the real repo is `github.com/lushanoperera/prompt-audio-visual-skill`. Fix if you
  touch that file.
- No automated tests or CI exist — validate JSON and the instruction char count by hand before
  publishing.
