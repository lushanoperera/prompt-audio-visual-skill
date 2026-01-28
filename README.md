# Prompt Audio-Visual Skill

Transform ChatGPT into an expert prompt engineer for AI-generated audio and visual content.

## Supported Platforms

| Category | Platforms |
|----------|-----------|
| **Image** | Midjourney, DALL-E, Stable Diffusion, Flux, Ideogram |
| **Video** | Sora, Runway Gen-4.5, Kling, Veo 3.1, Pika |
| **Music** | Suno, Udio, MusicGen |
| **Voice** | ElevenLabs, Bark, Azure TTS |
| **Motion** | Nanobanana, LumaLabs, Flow |

---

## Quick Start

### Option 1: Use the Public GPT (Recommended)

The easiest way to use this skill:

1. Open the GPT: **[Prompt Audio-Visual Engineer](https://chatgpt.com/g/g-697a39c4cb5c819194a17cb189df1967-prompt-audio-visual-engineer)**
2. Start prompting!

Works for all ChatGPT users (free and paid).

---

### Option 2: Create Your Own GPT

Build a personal version with your customizations:

1. Requires **ChatGPT Plus or Pro** subscription
2. Follow the guide: [CUSTOM-GPT-SETUP.md](./CUSTOM-GPT-SETUP.md)

**Files to use:**
- `gpt-instructions.md` → Paste into GPT Instructions field
- `references/platform-guides.md` → Upload as Knowledge file
- `references/anti-patterns.md` → Upload as Knowledge file
- `assets/example-prompts.json` → Upload as Knowledge file

---

### Option 3: ChatGPT Projects (Free Users)

Use Projects to provide the full skill as context:

1. Open ChatGPT → **Projects** (sidebar)
2. Create a new project: "Prompt Engineering"
3. Upload `prompt-audio-visual.md` to the project
4. Add this to project instructions:
   ```
   Reference the uploaded prompt-audio-visual.md file for all prompt
   engineering tasks. Follow its workflow and output formats.
   ```
5. Start a conversation within the project

> **Note**: Projects may have limited availability in some regions or plans.

---

## Usage

### Commands

| Command | Description |
|---------|-------------|
| `/prompt` | Start interactive prompt creation |
| `/prompt image` | Jump to image generation mode |
| `/prompt video` | Jump to video generation mode |
| `/prompt audio` | Jump to audio/music generation mode |
| `/prompt improve` | Analyze and improve an existing prompt |
| `/prompt help` | Show available commands |

### Create Mode

Describe what you want to generate:

```
I need a cinematic video prompt for a spaceship landing on Mars
```

```
Create a Midjourney prompt for a cyberpunk portrait
```

```
Write a Suno prompt for an upbeat indie pop song about summer
```

The skill will:
1. Ask clarifying questions about your goal
2. Identify the best platform for your needs
3. Guide you through domain-specific options
4. Generate an optimized prompt with variations

### Improve Mode

Paste an existing prompt:

```
Improve this prompt: "A beautiful sunset over mountains"
```

The skill will:
1. Analyze structure and identify issues
2. Check for anti-patterns
3. Suggest specific improvements
4. Provide an enhanced version

---

## Examples

### Image Generation

**Input:**
```
I want a product photo of a coffee mug for my online store
```

**Output:**
```
Midjourney:
A ceramic coffee mug with matte black finish, centered on white marble surface,
soft key light from upper left at 45 degrees creating subtle shadow,
clean minimalist studio background, product photography, 8k detail
--ar 4:3 --v 6 --style raw --s 200

DALL-E:
A professional product photograph of a matte black ceramic coffee mug on
white marble. Soft studio lighting from the upper left creates gentle shadows.
Clean white background. Commercial photography style, sharp focus, high detail.
Horizontal 4:3 composition.
```

### Video Generation

**Input:**
```
A dramatic reveal of a luxury watch
```

**Output:**
```
Runway Gen-4.5:
Slow dolly in toward a luxury wristwatch on black velvet,
golden hour sidelight catches polished metal creating specular highlights,
shallow depth of field draws focus to the watch face,
dust particles drift through the light beam,
camera orbits 15 degrees revealing crown and case profile,
cinematic grading with deep blacks and warm gold accents
Duration: 5 seconds

Sora:
The camera pushes slowly toward a luxury watch on dark velvet.
Light enters from the side, causing the metal to gleam as it catches
different angles. The push continues, bringing the watch face into sharp focus
while the velvet background falls into soft blur. Dust motes float through
the beam of light, adding depth to the scene.
```

### Music Generation

**Input:**
```
An energetic electronic intro for my YouTube channel
```

**Output:**
```
Suno:
[Intro] [energetic, driving, synth-forward]
Genre: Future bass / Electronic, 128 BPM, Key of F minor
Structure: 15-second intro with impact hit at end

[0-4s] Low sub bass pulse, anticipation building
[4-10s] Synth arpeggio enters, drums build with rising filter
[10-14s] Full drop with layered synths, punchy drums
[14-15s] Impact hit with reverb tail for transition

Style tags: electronic, future bass, energetic, cinematic, intro, logo
Instrumental only
```

---

## File Structure

```
prompt-audio-visual-skill/
├── README.md                    # This file
├── prompt-audio-visual.md       # Full skill (16K chars - for Projects)
├── gpt-instructions.md          # Condensed GPT instructions (5K chars)
├── CUSTOM-GPT-SETUP.md          # DIY guide for creating your own GPT
├── references/
│   ├── anti-patterns.md         # Common mistakes and fixes
│   └── platform-guides.md       # Platform-specific syntax
├── assets/
│   └── example-prompts.json     # Curated example prompts
└── LICENSE
```

---

## Tips for Best Results

1. **Specify the platform** - Different tools have different strengths
2. **Describe the feeling** - "Warm and nostalgic" beats "nice looking"
3. **Think in layers** - For audio, describe sounds separately
4. **Use references** - "In the style of [artist/film]" anchors output
5. **Iterate** - Generate, test, then use `/prompt improve` to refine

---

## Troubleshooting

### GPT ignores commands
- Start with explicit phrasing: "Act as the Prompt Audio-Visual Engineer and help me..."
- Ensure you're in the correct GPT/project context

### Prompts are too long
- Ask for a "concise version"
- Specify "essential elements only"

### Wrong platform syntax
- Specify exact version: "Midjourney v6" not just "Midjourney"
- Request "native syntax only, no explanations"

### Custom GPT doesn't reference knowledge files
- Check files are uploaded in Configure tab
- Keep files under 2MB each
- Use Markdown or JSON format

---

## Contributing

Contributions welcome:

1. Fork this repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

### Areas for Contribution
- New platform support
- Additional example prompts
- Anti-pattern documentation
- Translations

---

## License

MIT License - See [LICENSE](./LICENSE) for details.

---

## Acknowledgments

Based on prompt engineering research and best practices from:
- Anthropic's Claude prompt engineering guidelines
- OpenAI's prompt engineering documentation
- Community patterns for Midjourney, Stable Diffusion, Suno, and other platforms

---

**Happy prompting!**
