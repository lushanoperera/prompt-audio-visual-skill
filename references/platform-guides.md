# Platform-Specific Guides

Detailed syntax, capabilities, and best practices for each supported AI generation platform.

---

## Image Generation Platforms

### Midjourney

**Current Version:** V6 (V7 in development)

**Parameter Reference:**

| Parameter | Purpose | Values |
|-----------|---------|--------|
| `--ar` | Aspect ratio | `1:1`, `16:9`, `9:16`, `4:3`, `3:4`, etc. |
| `--v` | Model version | `5.2`, `6` |
| `--style` | Stylization preset | `raw` (literal), default (stylized) |
| `--s` | Stylization amount | `0-1000` (default 100) |
| `--q` | Quality/detail | `0.25`, `0.5`, `1`, `2` |
| `--c` | Chaos/variation | `0-100` |
| `--no` | Negative prompt | `--no text, watermark` |
| `--tile` | Seamless pattern | flag only |
| `--seed` | Reproducibility | integer |

**Reference Parameters:**

| Parameter | Purpose | Values |
|-----------|---------|--------|
| `--cref` | Character reference | URL |
| `--sref` | Style reference | URL |
| `--oref` | Omni reference (V7+) | URL |
| `--cw` | Character weight | `0-100` (default 100) |
| `--sw` | Style weight | `0-1000` (default 100) |

**Weight Syntax:**
```
subject::2        # Double weight
background::0.5   # Half weight
red dress::1.5, blue eyes::1.2   # Multiple weights
```

**Best Practices:**
- Place most important elements first
- Use `--style raw` for photorealism
- Lower `--s` values for more literal interpretation
- Combine `--cref` and `--sref` for character + style consistency

**Example:**
```
A weathered sea captain with gray beard and piercing blue eyes,
standing at helm of wooden sailing ship during golden hour,
dramatic portrait photography with rich cinematic color grading,
warm key light from setting sun camera-left
--ar 3:4 --v 6 --style raw --s 150
```

---

### DALL-E / ChatGPT

**Current Version:** DALL-E 3

**Key Characteristics:**
- Natural language only (no special syntax)
- Excellent text rendering
- Strong instruction following
- Built into ChatGPT

**No Special Parameters** - describe everything in natural language:
```
Horizontal composition, 16:9 aspect ratio
Photorealistic style, not illustration
Exclude any text or watermarks
```

**Best Practices:**
- Be explicit about style ("photorealistic photograph" vs "digital illustration")
- Describe aspect ratio in words
- Mention what to exclude naturally
- Reference photography terms for realism

**Example:**
```
A professional product photograph of a matte black ceramic coffee mug
placed on a white marble surface. Soft studio lighting from the upper left
creates gentle shadows. Clean white studio background. Commercial product
photography style, sharp focus, high detail. Horizontal composition,
approximately 4:3 aspect ratio.
```

---

### Stable Diffusion / ComfyUI

**Popular Models:** SDXL, SD 1.5, Flux

**Weight Syntax:**
```
(keyword:1.3)     # Increase attention by 30%
(keyword:0.7)     # Decrease attention by 30%
((keyword))       # Shorthand for 1.1 weight
[keyword]         # Decrease attention (alternate)
```

**LoRA Integration:**
```
<lora:style_name:0.8>
<lora:character_name:0.6>
```

**ControlNet Types:**
| Type | Purpose | Typical Scale |
|------|---------|---------------|
| Depth | Structural consistency | 0.5-1.0 |
| Canny | Edge preservation | 0.5-1.0 |
| Pose | Character pose | 0.7-1.0 |
| Scribble | Loose guidance | 0.3-0.7 |

**Negative Prompts (Essential):**
```
blurry, low quality, jpeg artifacts, pixelated, noisy,
watermark, signature, text, logo, bad anatomy,
extra fingers, mutated hands, deformed, extra limbs
```

**Example:**
```
Positive:
(portrait of a young woman:1.2), elegant dress,
(soft studio lighting:1.1), shallow depth of field,
professional photography, 8k, highly detailed
<lora:realistic_skin:0.6>

Negative:
blurry, low quality, watermark, text, bad anatomy,
extra fingers, deformed face, cartoon, anime
```

---

### Flux

**Key Characteristics:**
- Different architecture from SD
- Less weight-sensitive
- Minimal negative prompts needed
- Good text rendering

**Best Practices:**
- Focus on positive descriptions
- Less need for quality tags
- Natural language works well
- Simpler prompts often better

---

## Video Generation Platforms

### Sora (OpenAI)

**Philosophy:** Physics simulator - cause and effect

**Prompt Style:**
Focus on causal chains and world logic:
```
[Cause] leads to [Effect]
Action A causes reaction B
Physics-based descriptions
```

**Best Practices:**
- Describe what happens, not what it looks like
- Include cause-and-effect relationships
- Mention material properties
- Specify duration

**Example:**
```
A glass of water sits on a table edge. A cat's paw bumps it,
causing the glass to tip. Water spills out, splashing onto
the wooden floor and spreading in a puddle. The glass rolls
briefly before settling. The cat watches the water spread.
Duration: 8 seconds.
```

---

### Runway Gen-4.5

**Philosophy:** Kinetic sculptor - physics + camera

**Prompt Style:**
Focus on motion vectors, forces, camera choreography:
```
Camera movement + Physics description + Atmospheric details
```

**Camera Vocabulary:**
- Dolly in/out
- Orbit
- Crane up/down
- Tracking shot
- Push in

**Motion Brush:**
Text prompt must match motion brush direction.

**Best Practices:**
- Lead with camera movement
- Describe forces acting on objects
- Include atmospheric details
- Specify material properties

**Example:**
```
Slow dolly in toward a dancer mid-spin,
her silk dress trails behind responding to centrifugal force,
warm golden light shifts across her face as she rotates,
shallow depth of field with bokeh on string lights behind,
dust particles float lazily through the light beam
Duration: 5 seconds
```

---

### Kling

**Philosophy:** Audio-visual choreographer

**Prompt Style:**
Timeline scripts with beat markers:
```
0-2s: [Action/Shot 1]
2-4s: [Action/Shot 2]
4-6s: [Action/Shot 3] synced to [beat/audio event]
```

**Best Practices:**
- Define explicit timeline
- Reference audio sync points
- Describe transitions between segments
- Include beat/rhythm markers for music videos

**Example:**
```
0-2s: Wide establishing shot of city skyline at sunset
2-4s: Camera pushes in, buildings pass by
4-6s: Match cut to close-up of protagonist's eye, reflecting city lights
6-8s: Pull back to reveal full face, synced to beat drop
```

---

### Veo 3.1 (Google)

**Philosophy:** Reference-driven continuity

**Prompt Style:**
Character binding and multi-shot consistency:
```
Character reference + Scene description + Continuity notes
```

**Features:**
- Up to 3 character references per shot
- Strong multi-shot consistency
- Reference locking for series

**Best Practices:**
- Establish character bible first
- Use consistent textual descriptions
- Reference previous shots explicitly
- Include continuity notes

**Example:**
```
Character: Sarah (reference image attached) - 30s, red jacket, short dark hair
Scene: Sarah walks through a rainy city street, looking determined
Continuity: Same red jacket from previous shot, hair still wet
Camera: Medium shot tracking from the side, rain visible in frame
```

---

## Audio Generation Platforms

### Suno

**Style Tag Format:**
```
Genre, subgenre, mood, era, instrumentation
```

**Structure Tags:**
```
[Intro] [Verse] [Pre-Chorus] [Chorus] [Bridge] [Outro]
[Instrumental] [Break] [Hook] [Solo] [Drop]
[Fade out] [Big finish]
```

**Extended Tags (Emotion + Instrumentation):**
```
[Verse 1] [moody, brooding, minimal synth]
[Chorus] [euphoric, full band, anthemic]
```

**Best Practices:**
- Always specify genre, BPM, key
- Use structure tags for song form
- Include mood descriptors
- Separate lyrics and instrumental sections

**Example:**
```
Genre: Indie pop, 120 BPM, G major
Mood: Nostalgic, hopeful

[Intro] [gentle acoustic guitar, soft drums fade in]

[Verse 1] [intimate, sparse]
Walking down familiar streets
Memories beneath my feet

[Chorus] [full band, uplifting]
We were golden in the summer light
Everything felt so right

[Outro] [fade out, return to acoustic guitar]

Style tags: indie pop, nostalgic, summer, acoustic, warm
```

---

### Udio

**Key Characteristics:**
- Higher fidelity than Suno
- More detailed control
- Similar structure tag system

**Best Practices:**
- More detailed production notes accepted
- Specify mixing/mastering preferences
- Include reference tracks by description

---

### ElevenLabs

**V3 (Current) - No SSML:**

| Control | Method |
|---------|--------|
| Pauses | `[pause]`, `[short pause]`, `[long pause]` |
| Emphasis | CAPITALIZE words |
| Emotion | Dialogue tags: "said excitedly" |
| Pacing | Punctuation: commas, periods, ellipses |

**Example Script:**
```
[Normal pace, warm tone]
"Welcome to the show."

[Slower, building anticipation]
"Today, we have something TRULY special."

[long pause]

[Excited, faster]
"Let's get started!"
```

**Voice Settings:**
- Stability: 0-1 (lower = more expressive)
- Similarity: 0-1 (higher = closer to reference)
- Style: Model-dependent

**Legacy Models (SSML Supported):**
```
<speak>
  Hello <break time="500ms"/> world.
  <prosody rate="slow" pitch="+10%">This is important.</prosody>
  <emphasis level="strong">Really important.</emphasis>
</speak>
```

---

### Bark (Open Source)

**Key Characteristics:**
- Expressive and emotional
- Supports non-speech sounds
- Free and open source

**Non-Speech Sounds:**
```
[laughs], [sighs], [gasps], [clears throat]
[music], [singing], [crowd noise]
```

**Example:**
```
[clears throat] Hello everyone. [pause]
I'm so excited to be here today! [laughs]
Let's dive right in, shall we?
```

---

## Motion/Animation Platforms

### Nanobanana

**Focus:** Motion graphics, animated loops, title sequences

**Best Practices:**
- Describe motion patterns
- Specify loop points
- Include color palettes
- Reference motion design styles

### LumaLabs

**Focus:** 3D to video, camera orbits

**Best Practices:**
- Upload 3D model or images
- Describe camera path
- Specify orbit direction and speed

### Flow

**Focus:** Motion design automation

**Best Practices:**
- Define keyframes
- Specify easing functions
- Include timing information

---

## Cross-Platform Consistency

### Character Consistency Across Platforms

1. Create a character reference sheet (Midjourney)
2. Export key frames
3. Use as reference for video (Runway first-frame)
4. Maintain consistent text description across all prompts

### Style Consistency

Define a style bible:
```
Color palette: [hex codes]
Lighting: [consistent approach]
Camera: [preferred angles/lenses]
Mood: [emotional baseline]
```

Include style bible elements in every prompt.

### Multi-Platform Workflow

1. **Concept** (Midjourney/DALL-E) - Static image for reference
2. **Animation** (Runway/Sora) - Bring image to life
3. **Audio** (Suno/ElevenLabs) - Add music/voice
4. **Composite** - Final edit in traditional tools

---

## Quick Reference Cards

### Image Prompt Template
```
[Subject with key features]
[Setting/Environment]
[Style: medium, aesthetic]
[Lighting: direction, quality]
[Camera: angle, lens, DoF]
[Platform parameters]
```

### Video Prompt Template
```
[Camera movement and direction]
[Subject action with physics]
[Lighting and atmosphere]
[Duration and pacing]
[Technical specs]
```

### Music Prompt Template
```
Genre: [style], [BPM], [key]
Mood: [emotion]

[Structure Tags] [mood notes]
[Lyrics or instrumental description]

Style tags: [comma-separated]
```

### Voice Prompt Template
```
Voice: [age], [gender], [accent]
Tone: [emotional quality]
Pace: [speed]

[Annotated script with markers]
```
