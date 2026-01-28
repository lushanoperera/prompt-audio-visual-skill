# Anti-Patterns for Audio-Visual Prompt Engineering

Common mistakes to avoid when crafting prompts for AI generation tools. This reference helps identify and fix issues in prompts.

---

## Universal Anti-Patterns

### 1. Vague Instructions

**Bad:**
```
Make it good. Professional quality. Nice looking.
```

**Why it fails:** "Good," "professional," and "nice" are subjective and undefined. The model has no criteria to optimize for.

**Fix:** Replace with specific, measurable criteria.
```
Shot with dramatic side lighting at 45 degrees,
4K resolution, commercial product photography style,
sharp focus on subject with soft bokeh background
```

---

### 2. Missing Output Format

**Bad:**
```
A beautiful sunset over mountains
```

**Why it fails:** No guidance on aspect ratio, style, or intended use. Output is unpredictable.

**Fix:** Specify format explicitly.
```
A beautiful sunset over mountains, golden hour lighting,
dramatic clouds with orange and purple gradient,
landscape orientation 16:9, photorealistic style,
for YouTube thumbnail use
```

---

### 3. Conflicting Instructions

**Bad:**
```
Calm and energetic. Minimal but detailed. Fast and slow.
```

**Why it fails:** These are opposing concepts. The model must choose, making output unpredictable.

**Fix:** Resolve conflicts or define an arc.
```
Starts calm and minimal, builds to energetic and detailed,
returns to calm resolution
```

---

### 4. Over-Constrained

**Bad:**
```
Exactly 5 objects, precisely 3 colors,
exactly 2.5 seconds of silence, exactly 12 notes
```

**Why it fails:** Arbitrary numeric constraints conflict with good design and may be impossible to achieve.

**Fix:** Constrain outcomes, not implementation details.
```
Clean composition with few key elements,
limited color palette for cohesion,
brief pause before the main section,
simple memorable melody
```

---

### 5. Assuming Context

**Bad:**
```
Make it look like the previous one but different
```

**Why it fails:** AI doesn't remember previous generations unless explicitly provided.

**Fix:** Provide all relevant context.
```
Match this style reference: [describe or link]
Key elements to maintain: [list]
What should change: [specify]
```

---

## Image Generation Anti-Patterns

### 6. Contradictory Style Keywords

**Bad:**
```
oil painting, pixel art, 3D render, watercolor, photorealistic
```

**Why it fails:** Each style is fundamentally different. The model produces incoherent results.

**Fix:** Pick one primary style with supporting modifiers.
```
Digital oil painting with thick impasto brushstrokes,
warm color palette, dramatic chiaroscuro lighting
```

---

### 7. Missing Aspect Ratio

**Bad:**
```
A portrait of a woman
```

**Why it fails:** Default aspect ratios vary by model. Output may not fit intended use.

**Fix:** Always specify dimensions.
```
A portrait of a woman, vertical composition 2:3,
centered framing with headroom,
portrait photography style
--ar 2:3
```

---

### 8. Vague Composition

**Bad:**
```
Make it look nice. Good lighting. Professional.
```

**Why it fails:** No guidance on lighting direction, camera angle, or focal point.

**Fix:** Describe composition explicitly.
```
Shot from low angle, subject centered in frame,
soft key light from upper left at 45 degrees,
shallow depth of field with bokeh background,
85mm portrait lens simulation
```

---

### 9. Wrong Platform Syntax

**Bad:**
```
[Using Midjourney syntax in DALL-E]
A cat on a windowsill --ar 16:9 --v 6 --style raw
```

**Why it fails:** DALL-E ignores Midjourney parameters. They become confusing text.

**Fix:** Use platform-native format.
```
[DALL-E]
A cat sitting on a windowsill, natural sunlight,
photorealistic style, horizontal composition 16:9 aspect ratio

[Midjourney]
A cat sitting on a windowsill, natural sunlight,
photorealistic --ar 16:9 --v 6 --style raw
```

---

### 10. Missing Reference Weights

**Bad:**
```
A portrait of the same character --cref https://example.com/char.jpg
```

**Why it fails:** Uses default weight (100), which may be too rigid for new contexts.

**Fix:** Specify explicit weights.
```
A portrait of the same character in a coffee shop
--cref https://example.com/char.jpg --cw 80

Lower --cw (60-80) = more flexibility
Higher --cw (90-100) = strict matching
```

---

## Video Generation Anti-Patterns

### 11. Appearance-Only Prompts

**Bad:**
```
A beautiful woman dances in a meadow with nice lighting.
```

**Why it fails:** Describes what it looks like, not what's happening. Modern video AI responds to physics and actions.

**Fix:** Describe forces acting on subjects.
```
A dancer pushes off the grass, her momentum carrying her into a spin,
silk dress catches the updraft and billows outward,
camera tracks at waist height following the movement,
golden hour light shifts across her face as she turns
```

---

### 12. Missing Camera Direction

**Bad:**
```
A person walking through a forest.
```

**Why it fails:** No guidance on camera perspective, movement, or pacing.

**Fix:** Direct the camera like a cinematographer.
```
Slow dolly shot following a person from behind,
camera at shoulder height, steady movement matching walking pace,
dappled sunlight filtering through the canopy,
shallow depth of field keeping person in focus
Duration: 5 seconds
```

---

### 13. Ignoring Platform Philosophy

**Bad:**
```
[Same prompt for Runway, Kling, and Sora]
```

**Why it fails:** Each platform has a distinct paradigm. Generic prompts ignore their strengths.

**Fix:** Adapt to each platform's paradigm.
```
[Runway] Focus on physics and camera choreography:
"Dancer's momentum carries her through the spin,
fabric trails behind responding to centrifugal force"

[Kling] Focus on timeline and beat markers:
"0-2s: dancer enters, 2-4s: builds into spin,
4-6s: peak rotation synced to beat"

[Sora] Focus on causal chains:
"Dancer pushes off causing grass to bend,
her spin creates a vortex in the dandelion seeds"
```

---

### 14. Static Camera Description

**Bad:**
```
The camera moves toward the subject.
```

**Why it fails:** "Moves" is vague. No speed, style, or motivation.

**Fix:** Use specific camera vocabulary.
```
Slow dolly in at eye level,
pushing toward the subject's face over 4 seconds,
maintaining sharp focus as background softens
```

---

## Audio Generation Anti-Patterns

### 15. No Temporal Structure

**Bad:**
```
Make an upbeat pop song about summer.
```

**Why it fails:** No structure means a shapeless blob of audio with no progression.

**Fix:** Define temporal structure explicitly.
```
Genre: Indie pop, 120 BPM, key of C major
[Intro] (8 bars): Acoustic guitar arpeggio, light percussion
[Verse 1] (16 bars): Add bass and vocals, building energy
[Chorus] (8 bars): Full band, layered harmonies, uplifting
[Verse 2] (16 bars): Variation with added synth pad
[Chorus] (8 bars): Repeat with vocal ad-libs
[Outro] (8 bars): Strip back to guitar, fade out
```

---

### 16. Contradictory Mood Descriptors

**Bad:**
```
Calm energetic peaceful intense relaxing aggressive
```

**Why it fails:** These are opposing moods. The model averages them into something bland.

**Fix:** Define a mood arc if range is needed.
```
Opens calm and contemplative (piano, ambient pads),
builds tension through middle (add drums, increase tempo),
peaks with intensity (full arrangement, driving beat),
resolves to peaceful (return to piano, fade percussion)
```

---

### 17. SSML on ElevenLabs V3

**Bad:**
```
Hello <break time="1s"/> how are you?
<prosody rate="slow">This is important.</prosody>
```

**Why it fails:** ElevenLabs V3 doesn't support SSML. Tags may be spoken as text.

**Fix:** Use V3 natural markers.
```
Hello [long pause] how are you?
"This is important," she said slowly with emphasis.

V3 Control Methods:
- Pauses: [pause], [short pause], [long pause]
- Emphasis: CAPITALIZE key words
- Emotion: Dialogue tags ("said nervously")
- Pacing: Punctuation (commas, periods, ellipses)
```

---

### 18. Music Prompts Without Structure Tags

**Bad:**
```
Upbeat pop song about summer love
```

**Why it fails:** No verse/chorus distinction, no build, no satisfying resolution.

**Fix:** Include metatags, BPM, key, and structure.
```
Genre: Indie pop, 118 BPM, key of G major
Mood: Nostalgic summer romance

[Intro] [acoustic guitar arpeggio, soft drums fade in]
[Verse 1] [intimate, sparse]
Sun-bleached memories on the shore
[Pre-Chorus] [building energy]
[Chorus] [euphoric, full band]
This summer love won't fade away
[Bridge] [stripped back, piano only]
[Outro] [fade out on guitar]
```

---

### 19. Missing Audio Layers

**Bad:**
```
Footsteps in an alley
```

**Why it fails:** Single-layer sound lacks depth and realism.

**Fix:** Define layered audio explicitly.
```
Primary: Footsteps on wet pavement, deliberate pace
Texture: Slight echo suggesting narrow alley, water drips
Environment: Distant city traffic, occasional car on wet street
Emotional: Low tension drone fading in subtly
```

---

## Detection Checklist

When analyzing any prompt, check for:

| Check | Question |
|-------|----------|
| Specificity | Could two people read this and produce the same output? |
| Format | Is the expected output format defined? |
| Context | Is all necessary background provided? |
| Consistency | Do all instructions agree with each other? |
| Platform | Is the syntax correct for the target platform? |
| Structure | Is temporal/spatial organization defined? |
| Physics | For video, are forces and actions described? |
| Layers | For audio, are sound layers specified? |

---

## Quick Fixes Reference

| Problem | Quick Fix |
|---------|-----------|
| Vague quality words | Replace with specific technical terms |
| Missing aspect ratio | Add `--ar X:Y` or describe in words |
| Conflicting styles | Pick one, remove others |
| No structure (audio) | Add `[Intro] [Verse] [Chorus]` tags |
| Static video | Add camera movement vocabulary |
| Wrong platform syntax | Convert to platform-native format |
| Missing lighting | Add "key light from [direction]" |
| No duration | Specify "X seconds" or "X bars" |

---

This reference should be consulted when analyzing prompts for improvement opportunities.
