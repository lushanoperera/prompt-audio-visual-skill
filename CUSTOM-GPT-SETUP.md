# Create Your Own Prompt Audio-Visual GPT

Step-by-step guide to create a personal Custom GPT with the Prompt Audio-Visual Skill.

## Prerequisites

- **ChatGPT Plus or Pro subscription** (required to create Custom GPTs)
- A web browser (Custom GPTs are created at chatgpt.com, not the desktop app)

> **Note**: Anyone can *use* a shared GPT (even free users), but *creating* one requires a paid subscription.

---

## Step 1: Open the GPT Builder

1. Go to [chatgpt.com/gpts](https://chatgpt.com/gpts)
2. Click **"Create"** in the top right corner
3. Choose the **"Configure"** tab (not "Create" tab) for precise control

---

## Step 2: Basic Information

Fill in the GPT details:

| Field | Value |
|-------|-------|
| **Name** | Prompt Audio-Visual Engineer |
| **Description** | Expert prompt engineer for AI image, video, and audio generation tools (Midjourney, Sora, Runway, ElevenLabs, Suno, and more) |
| **Profile Picture** | Upload an icon or let DALL-E generate one |

---

## Step 3: Add Instructions

1. Open `gpt-instructions.md` from this repository
2. Copy the entire contents
3. Paste into the **"Instructions"** field in the Configure tab

The instructions are under 8,000 characters and fit within the GPT limit.

---

## Step 4: Upload Knowledge Files

Click **"Upload files"** under Knowledge and add these files from the `references/` folder:

| File | Purpose |
|------|---------|
| `references/platform-guides.md` | Detailed platform syntax and best practices |
| `references/anti-patterns.md` | Common mistakes and how to fix them |
| `assets/example-prompts.json` | Curated example prompts by category |

The GPT will reference these files when users need specific platform syntax or examples.

---

## Step 5: Add Conversation Starters

Under **"Conversation starters"**, add these prompts:

```
Create a Midjourney prompt for a product photo
```

```
Write a cinematic Sora prompt for a reveal shot
```

```
Help me improve this video prompt
```

```
Generate a Suno prompt for an upbeat intro jingle
```

These appear as quick-start buttons for users.

---

## Step 6: Configure Capabilities

Enable these capabilities:

| Capability | Enable? | Reason |
|------------|---------|--------|
| **Web Browsing** | Yes | Look up current platform documentation |
| **DALL-E Image Generation** | Yes | Test image prompts directly |
| **Code Interpreter** | No | Not needed for prompt engineering |

---

## Step 7: Test Your GPT

Before publishing, test with various requests:

### Image Test
```
I need a Midjourney prompt for a cozy coffee shop interior
```

### Video Test
```
Create a Runway prompt for a dramatic product reveal of a smartphone
```

### Music Test
```
Write a Suno prompt for a 15-second podcast intro, electronic style
```

### Improve Test
```
Improve this prompt: "A beautiful sunset over mountains"
```

Verify the GPT:
- Asks clarifying questions when needed
- Provides platform-specific syntax
- Offers variations and alternatives
- Explains key choices

---

## Step 8: Publish Your GPT

1. Click **"Create"** (or "Update" if editing)
2. Choose visibility:
   - **Only me**: Private use only
   - **Anyone with the link**: Share via URL
   - **Everyone**: List in GPT Store (requires verification)

3. Copy the shareable link

---

## Updating Your GPT

To update after changes:

1. Go to [chatgpt.com/gpts](https://chatgpt.com/gpts)
2. Click **"My GPTs"**
3. Select your GPT and click **"Edit"**
4. Make changes in the Configure tab
5. Click **"Update"**

---

## Troubleshooting

### GPT ignores uploaded knowledge files
- Ensure files are in Markdown or JSON format
- Keep individual files under 2MB
- Reference the knowledge in your instructions: "Reference the platform guides knowledge file for specific syntax"

### Instructions are too long
- The `gpt-instructions.md` file is designed to fit under 8,000 characters
- If you've added content, move detailed reference material to knowledge files

### GPT doesn't follow the workflow
- Add explicit instruction: "Always ask clarifying questions before generating prompts"
- Test with "Act as the Prompt Audio-Visual Engineer and help me create a video prompt"

### Users can't access the GPT
- Verify sharing settings are "Anyone with the link" or "Everyone"
- Share the direct GPT link, not the conversation link

---

## Optional Enhancements

### Add Actions (API Integrations)
If you have API access to generation platforms, you can add Actions to:
- Generate images directly via DALL-E
- Check Midjourney job status
- Preview ElevenLabs voices

### Create Multiple Specialized GPTs
Consider creating focused variants:
- **Midjourney Master** - Image-only, deep MJ expertise
- **Video Prompt Pro** - Video platforms focus
- **Audio Prompt Engineer** - Music and voice synthesis

### Add Custom Instructions
Personalize for your workflow:
```
Always output Midjourney prompts first since that's my primary tool.
Include negative prompt suggestions for Stable Diffusion.
Format music prompts for Suno unless I specify Udio.
```

---

## Resources

- [OpenAI - Creating a GPT](https://help.openai.com/en/articles/8554397-creating-a-gpt)
- [OpenAI - GPT Builder Guide](https://help.openai.com/en/articles/8770868-gpt-builder)
- [OpenAI - Key Guidelines for GPT Instructions](https://help.openai.com/en/articles/9358033-key-guidelines-for-writing-instructions-for-custom-gpts)

---

## Support

If you encounter issues or have suggestions:
- Open an issue on the [GitHub repository](https://github.com/your-username/prompt-audio-visual-skill)
- Submit a pull request with improvements

---

*Happy prompt engineering!*
