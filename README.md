# Model Bridge Plugin

**Expert-in-the-middle prompting for AI media generation models**

Claude helps you translate everyday ideas into model-specific technical prompts that leverage each AI model's unique strengths and syntax.

---

## What This Plugin Does

You speak in natural language about what you want to create. Claude translates it into optimized prompts for:

- **FLUX.1** - Premium image generation with excellent text rendering
- **SDXL** - Fast iteration with extensive LoRA ecosystem
- **LTX Video** - Text-to-video with cinematic camera control
- **Imagen 4** - Multi-narrative editorial illustrations
- **Gemini** - Multimodal AI for vision and evaluation

**Educational Focus**: This plugin teaches you prompt patterns, not just generates them. You'll learn how different models work and develop intuition over time.

---

## Installation

### Prerequisites

- Claude Code CLI
- (Optional) Local models: Apple Silicon Mac, Python 3.10+, MLX framework
- (Optional) Cloud models: Google Cloud account with Vertex AI enabled

### Install Plugin

```bash
claude install model-bridge
```

Or for local development:

```bash
git clone https://github.com/lando-labs/claude-plugins
claude --plugin-dir ./claude-plugins/model-bridge
```

---

## Quick Start

### Generate a FLUX Prompt

```
You: I want to create a coffee shop image with the text "DAWN BREW" on it

Claude: FLUX.1 is perfect for this - it excels at text rendering.
        Here's an optimized FLUX prompt:

        Minimalist coffee packaging design on a marble surface, the text
        "DAWN BREW" in elegant copper foil sans-serif typography at center,
        steam rising from a cup in soft focus background, warm morning light
        from the left, color palette #8B4513 brown and #D4AF37 gold accents,
        commercial product photography

        Why this works:
        - Quotation marks around text ensure FLUX renders it correctly
        - Front-loaded subject (coffee packaging)
        - HEX codes for color precision
        - Camera specs implied through "commercial product photography"
```

### Generate an SDXL Prompt

```
You: Create a fantasy landscape, fast iteration

Claude: SDXL is ideal for rapid iteration (~8s generation).
        Here's an SDXL prompt pair:

        Positive:
        Vast mountain valley at dawn, ancient stone ruins covered in moss,
        mist rolling through pine forests, snow-capped peaks catching golden
        light, epic scale, cinematic composition, volumetric god rays, fantasy
        concept art style, 8K ultra detailed

        Negative:
        low quality, blurry, jpeg artifacts, text, watermark, modern buildings

        This uses SDXL's dual-prompt system to include what you want and
        exclude what you don't.
```

### Generate a Video Prompt

```
You: Create a nature video of a fox

Claude: For LTX Video, we need to choreograph motion. Here's a 12-second
        shot note prompt:

        A red fox emerges from tall golden grass at dawn. The camera tracks
        alongside at a low angle as the fox moves through the field. Soft
        morning mist catches the warm backlight creating a halo effect around
        the fur. The fox pauses, ears perked, then continues walking. Handheld
        documentary style with subtle natural shake, shallow depth of field on
        85mm lens, warm color grading.

        This structures motion over time with explicit camera movement.
```

---

## Skills Overview

| Skill | Model | Use When |
|-------|-------|----------|
| **flux-prompt** | FLUX.1 | Text in images, photorealism, natural language |
| **sdxl-prompt** | SDXL | Speed, LoRAs, negative prompts, iteration |
| **ltx-video-prompt** | LTX Video | Short clips, camera movement, motion |
| **imagen-prompt** | Imagen 4 | Editorial compositions, multi-story synthesis |
| **vertex-setup** | Vertex AI | Setting up Google Cloud for Imagen/Gemini |

---

## Model Comparison

| Feature | FLUX.1 | SDXL | LTX Video | Imagen 4 |
|---------|--------|------|-----------|----------|
| **Speed** | 20-80s | ~8s | ~17s | Varies |
| **Quality** | Excellent | Good | Good | Excellent |
| **Text rendering** | Excellent | Weak | N/A | Good |
| **Negative prompts** | No | Yes | No | No |
| **Ecosystem** | Limited | Massive | New | Cloud-only |
| **Infrastructure** | Local/Cloud | Local/Cloud | Local | Cloud (GCP) |

**Choose based on**:
- **FLUX** when quality and text rendering matter most
- **SDXL** when speed and iteration matter most
- **LTX Video** when you need motion and camera control
- **Imagen** when you need multi-narrative editorial compositions

---

## Usage Examples

### Example 1: Portrait Photography

```
You: Photorealistic portrait of a woman

Claude activates flux-prompt skill:

Young woman with auburn hair and freckles, warm genuine smile, golden hour
sunlight streaming through a window, soft bokeh background of a cozy cafe
interior, shot on Canon EOS R5 with 85mm f/1.4 lens, natural skin tones,
editorial portrait style

Key patterns:
- Front-loaded subject (FLUX weights earlier content heavily)
- Camera/lens specs trigger photorealism
- Natural language (FLUX strength)
- Single style anchor (editorial portrait)
```

### Example 2: Product Reveal Video

```
You: Short video of a smartphone reveal

Claude activates ltx-video-prompt skill:

A sleek smartphone rests on a matte black surface. The camera performs a slow
dolly-in, starting from a wide shot and gradually moving to a close-up of the
screen. Soft studio lighting creates subtle reflections on the glass surface.
Minimal camera shake, smooth continuous motion.

Duration: 6 seconds (simple action)
Camera movement: Dolly-in (creates focus and drama)
```

### Example 3: Multi-Story Editorial

```
You: Synthesize news about oil sanctions, political decisions, and gas prices

Claude activates imagen-prompt skill:

Panoramic editorial illustration, 16:9 wide format, painterly magazine cover style.

BOTTOM LEFT: President at podium with flags, signing documents labeled
"RUSSIA SANCTIONS", advisors standing behind.

CENTER: Busy shipping port with red oil tankers, cranes, shipping containers
covered with grey tarps marked "EMBARGO", smoke rising from stacks.

BOTTOM RIGHT: Working-class father and daughter at gas pump looking shocked
at price display showing $5.89/gallon - the human cost.

TOP RIGHT: LED ticker displaying "CRUDE OIL $118/BARREL +12%".

Dramatic golden hour lighting, rich warm colors, smoke-filled sky, editorial
quality illustration.

This uses spatial zones to tell multiple stories in one composition.
```

---

## Setup Guides

### Local Models (Apple Silicon)

**FLUX.1 / SDXL / LTX Video**

1. Install Python 3.10+
2. Install MLX framework
3. Download model weights
4. Create generation scripts

**The plugin provides prompts** - you execute in your environment.

See individual skill documentation for execution patterns.

### Cloud Models (Vertex AI)

**Imagen 4 / Gemini**

Use the `vertex-setup` skill for step-by-step guidance:

```
You: Help me set up Vertex AI

Claude activates vertex-setup skill and walks you through:
1. GCP project setup
2. Enabling Vertex AI API
3. Authentication (ADC or service account)
4. Installing google-genai SDK
5. Testing connection
6. Cost management
```

---

## Learning Resources

Each skill includes reference documentation:

- **Prompt Patterns** - Model-specific structures
- **Quality Modifiers** - Proven enhancement terms
- **Common Mistakes** - What to avoid
- **Setup Guides** - Environment configuration

Access via:
```bash
claude --plugin-dir ./model-bridge
# Then ask Claude to explain patterns for specific models
```

---

## Philosophy

**Translation, Not Automation**

This plugin doesn't hide complexity or automate generation. It teaches you how to communicate effectively with different AI models.

**Understanding Over Magic**

You'll learn:
- Why FLUX front-loads content (dual encoders weight early tokens)
- Why SDXL needs negative prompts (training methodology)
- Why video prompts need camera movement (temporal coherence)
- Why Imagen needs spatial zones (multi-narrative composition)

**Model-Agnostic Thinking**

Rather than "one prompt fits all," you'll understand trade-offs:
- Speed vs quality
- Text rendering vs ecosystem
- Local vs cloud infrastructure
- Iteration cost vs final output cost

---

## Development

This plugin was built by synthesizing real-world learnings from:
- FLUX.1 local generation experiments
- SDXL rapid iteration workflows
- LTX Video cinematography testing
- Imagen 4 editorial composition research

**No hardcoded paths or credentials** - all guidance is portable and environment-agnostic.

---

## Contributing

Found a better prompt pattern? Discovered a model quirk?

1. Fork the repository
2. Add your learnings to skill reference docs
3. Submit a pull request

We're building collective knowledge about AI media generation.

---

## License

MIT License - See LICENSE file

---

## Support

- GitHub Issues: https://github.com/lando-labs/claude-plugins/issues
- Documentation: https://lando.fyi/plugins/model-bridge
- Community: Join the Lando Labs Discord

---

**Model Bridge**: Speak human. Generate AI. Understand the difference.
