# Prompt Audio-Visual Skill for ChatGPT Desktop

A custom GPT instruction set that transforms ChatGPT into an expert prompt engineer for AI audio and visual generation tools.

## Supported Tools

### Image Generation
- **Midjourney** - Discord-based, stylized imagery
- **DALL-E / ChatGPT** - Natural language, OpenAI integration
- **Stable Diffusion / ComfyUI** - Local/open-source, LoRA support
- **Flux / Ideogram / Firefly / Leonardo** - Various specialized platforms

### Video Generation
- **Sora** - OpenAI's physics-aware video model
- **Runway Gen-4.5** - Kinetic, camera-choreography focused
- **Kling** - Timeline and beat-marker oriented
- **Veo 3.1** - Reference-driven continuity
- **Pika** - Quick stylized clips

### Audio Generation
- **ElevenLabs** - Voice synthesis and speech
- **Suno / Udio** - AI music generation
- **Bark** - Open-source TTS with emotion
- **MusicGen / AudioGen** - Meta's audio models

### Motion/Animation
- **Nanobanana** - Motion graphics and animated loops
- **Flow** - Motion design automation
- **LumaLabs** - 3D to video

---

## Installation

### Step 1: Access ChatGPT Custom Instructions

1. Open ChatGPT Desktop application
2. Click your profile icon (bottom-left)
3. Select **Customize ChatGPT** or **Settings** > **Personalization** > **Custom Instructions**

### Step 2: Copy the System Prompt

Copy the entire contents of the `prompt-audio-visual.md` file into the **"How would you like ChatGPT to respond?"** section.

> **Note:** If you already have custom instructions, you can either replace them or append this skill's instructions at the end.

### Step 3: Verify Installation

Start a new chat and type:
```
/prompt help
```

ChatGPT should respond with the available modes and commands.

---

## Usage

### Quick Start

Simply describe what you want to create:

```
I need a cinematic video prompt for a spaceship landing on Mars
```

```
Create a Midjourney prompt for a cyberpunk portrait
```

```
Write a Suno prompt for an upbeat indie pop song about summer
```

### Commands

| Command | Description |
|---------|-------------|
| `/prompt` | Start interactive prompt creation |
| `/prompt image` | Jump to image generation mode |
| `/prompt video` | Jump to video generation mode |
| `/prompt audio` | Jump to audio/music generation mode |
| `/prompt improve` | Analyze and improve an existing prompt |
| `/prompt help` | Show available commands |

### Modes

#### Create Mode
Tell the skill what you want to generate. It will:
1. Ask clarifying questions about your goal
2. Identify the best platform for your needs
3. Guide you through domain-specific options
4. Generate an optimized prompt with variations

#### Improve Mode
Paste an existing prompt and the skill will:
1. Analyze its structure and identify issues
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
Midjourney Prompt:
A ceramic coffee mug with matte black finish, centered on white marble surface,
soft key light from upper left at 45 degrees creating subtle shadow,
clean minimalist studio background with gentle gradient,
product photography, commercial quality, 8k detail
--ar 4:3 --v 6 --style raw --s 200

DALL-E Version:
A professional product photograph of a matte black ceramic coffee mug placed
on a white marble surface. Soft studio lighting from the upper left creates
gentle shadows. Clean white studio background. Commercial product photography
style, sharp focus, high detail.
```

### Video Generation

**Input:**
```
A dramatic reveal of a luxury watch
```

**Output:**
```
Runway Gen-4.5 Prompt:
Slow dolly in toward a luxury wristwatch resting on black velvet,
golden hour sidelight catches the polished metal creating sharp specular highlights,
shallow depth of field draws focus to the watch face,
dust particles drift lazily through the light beam,
camera orbits 15 degrees revealing the crown and case profile,
cinematic color grading with deep blacks and warm gold accents
Duration: 5 seconds

Sora Version:
The camera pushes slowly toward a luxury watch on dark velvet.
Light enters from the side, causing the metal to gleam as it catches
different angles. The push continues, bringing the watch face into sharp focus
while the velvet background falls into soft blur. Dust motes float through
the beam of light, adding depth to the scene.
```

### Audio Generation

**Input:**
```
An energetic electronic intro for my YouTube channel
```

**Output:**
```
Suno Prompt:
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
├── prompt-audio-visual.md       # Main skill instructions (copy to ChatGPT)
├── references/
│   ├── anti-patterns.md         # Common mistakes to avoid
│   └── platform-guides.md       # Platform-specific syntax and tips
└── assets/
    └── example-prompts.json     # Curated example prompts by category
```

---

## Customization

### Adding New Platforms

Edit `prompt-audio-visual.md` and add your platform to the appropriate section:

1. Add it to the platform detection list
2. Create a syntax guide entry
3. Add example prompts to `example-prompts.json`

### Adjusting Default Behavior

The skill's behavior can be modified by editing the instruction sections in `prompt-audio-visual.md`:

- **Context Gathering**: Modify the questions asked
- **Pattern Selection**: Change which patterns apply when
- **Output Format**: Adjust how prompts are presented

---

## Tips for Best Results

1. **Be Specific About Platform**: Different tools have different strengths. Mention your target platform early.

2. **Describe the Feeling**: "Warm and nostalgic" works better than "nice looking" for visual prompts.

3. **Think in Layers**: For audio, describe primary sounds, textures, and ambience separately.

4. **Use Reference Points**: "In the style of [artist/film/song]" helps anchor the output.

5. **Iterate**: Generate a prompt, test it, then use `/prompt improve` to refine based on results.

---

## Troubleshooting

### ChatGPT Ignores Commands

- Make sure the full skill text is in your custom instructions
- Start a new conversation after updating instructions
- Try being more explicit: "Act as the Prompt Audio-Visual Skill and help me..."

### Prompts Are Too Long

- Ask for a "concise version" or specify token limits
- Use "essential elements only" as a constraint

### Wrong Platform Syntax

- Specify the exact platform version (e.g., "Midjourney v6" not just "Midjourney")
- Ask for "native syntax only, no explanations"

---

## Contributing

Contributions are welcome. To contribute:

1. Fork this repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

### Areas for Contribution

- New platform support (emerging AI tools)
- Additional example prompts
- Anti-pattern documentation
- Translations

---

## License

MIT License - See LICENSE file for details.

---

## Acknowledgments

Based on prompt engineering research and patterns from:
- Anthropic's Claude prompt engineering guidelines
- OpenAI's prompt engineering documentation
- Community-developed best practices for Midjourney, Stable Diffusion, and other platforms

---

**Created for the AI creative community. Happy generating!**
