# Model Bridge Plugin

**Expert-in-the-middle prompting for AI media generation models**

This plugin helps users craft high-quality prompts for various AI image and video generation models. Rather than just generating prompts, it teaches users the specific patterns, constraints, and best practices for each model type.

---

## Philosophy

**Claude as Prompt Translator**: Users speak in everyday language about what they want to create. Claude translates this into model-specific technical prompts that follow each model's unique syntax, strengths, and limitations.

**Educational Focus**: The goal isn't to hide complexity, but to teach users how different models work so they can develop their own intuition over time.

**Model-Agnostic Thinking**: Help users choose the right model for their goal, understanding trade-offs between quality, speed, capabilities, and infrastructure requirements.

---

## Supported Models

### Local Models (Apple Silicon via MLX)

**FLUX.1** - Premium image generation
- Strengths: Text rendering, natural language understanding, photorealism
- Speed: 20-80s depending on variant
- Skill: `model-bridge:flux-prompt`

**SDXL** - Fast iteration with extensive ecosystem
- Strengths: Speed (~8s), LoRA support, negative prompts, prompt weights
- Speed: ~8s
- Skill: `model-bridge:sdxl-prompt`

**LTX Video** - Text-to-video generation
- Strengths: Short clips (3-20s), camera control, motion choreography
- Speed: ~17s for 24 frames
- Skill: `model-bridge:ltx-video-prompt`

### Cloud Models (Google Vertex AI)

**Imagen 4** - Premium editorial illustration
- Strengths: Multi-narrative compositions, spatial control, editorial style
- Requirements: GCP project, Vertex AI enabled
- Skill: `model-bridge:imagen-prompt`

**Gemini** - Multimodal AI with vision
- Strengths: Vision analysis, prompt evaluation, iterative refinement
- Requirements: GCP project, Vertex AI enabled
- Skill: `model-bridge:vertex-setup`

---

## Model Selection Guide

| Use Case | Best Model | Why |
|----------|------------|-----|
| Text in images | FLUX.1 | Superior text rendering |
| Rapid iteration | SDXL | 8s generation, LoRA ecosystem |
| Product reveals | LTX Video | Smooth camera movements |
| Editorial compositions | Imagen 4 | Multi-narrative spatial control |
| Photorealistic portraits | FLUX.1 Dev | Dual encoders, natural language |
| Fantasy/artistic | SDXL | Strong style transfer, weights |
| Nature/cinematic video | LTX Video | Camera terminology, motion |
| Multi-story synthesis | Imagen 4 Ultra | Spatial zones, human impact |

---

## Skills Overview

### flux-prompt
Generate optimized prompts for FLUX.1 models with dual text encoders (T5 + CLIP). Teaches front-loading, natural language patterns, and FLUX-specific quality modifiers.

**Triggers**: "create a FLUX prompt", "generate with FLUX", "I want text in my image"

### sdxl-prompt
Generate optimized prompts for SDXL with negative prompts and weights. Teaches keyword structuring, quality boosters, and rapid iteration patterns.

**Triggers**: "create an SDXL prompt", "generate quickly with Stable Diffusion", "use negative prompts"

### ltx-video-prompt
Generate video prompts with camera movement and motion choreography. Teaches shot notes, cinematography terms, and duration matching.

**Triggers**: "create a video", "generate video clip", "animate this concept"

### imagen-prompt
Generate structured prompts for Imagen 4 using spatial zones. Teaches editorial composition, concrete language, and multi-narrative synthesis.

**Triggers**: "create an Imagen prompt", "editorial illustration", "synthesis image"

### vertex-setup
Guide users through setting up Google Vertex AI access for cloud models. Provides setup steps, API configuration, and authentication patterns.

**Triggers**: "set up Vertex AI", "configure Imagen", "Google Cloud setup"

---

## Usage Patterns

### 1. Model Selection
```
User: I want to create an image with text on it
Claude: FLUX.1 is the best choice - it excels at rendering text in images.
        Let me help you craft an optimized FLUX prompt...
```

### 2. Prompt Translation
```
User: A cozy coffee shop
Claude: Here's a FLUX-optimized prompt:

        Cozy neighborhood coffee shop interior with warm amber lighting,
        exposed brick walls, customers reading at wooden tables, steam
        rising from ceramic mugs, large windows showing rain outside,
        shot on Canon EOS R5 with 35mm f/2 lens, soft natural bokeh,
        documentary photography style

        Key patterns used:
        - Front-loaded main subject (coffee shop interior)
        - Natural language descriptions (FLUX strength)
        - Camera/lens specs for realism
        - Lighting description (warm amber)
```

### 3. Model Comparison
```
User: Should I use FLUX or SDXL?
Claude: Trade-offs to consider:

        FLUX: Better quality, text rendering, 20-80s generation
        SDXL: Faster (8s), LoRA ecosystem, negative prompts

        Choose FLUX if quality and text matter more than speed.
        Choose SDXL if you're iterating rapidly or need LoRAs.
```

### 4. Educational Guidance
```
User: Why did you structure the prompt that way?
Claude: FLUX uses dual encoders (T5 + CLIP) that weight earlier content
        more heavily. By front-loading "coffee shop interior" and then
        adding details, we ensure the model prioritizes the main subject.

        The camera specs (Canon EOS R5, 35mm f/2) trigger FLUX's
        photorealism patterns without needing to say "photorealistic".
```

---

## Connection Patterns

### Local Models (MLX)

**Prerequisites**:
- Apple Silicon Mac
- Python 3.10+
- MLX framework installed
- Model weights downloaded

**Execution Pattern**:
```bash
# FLUX
./scripts/flux-generate.sh "PROMPT" [--model dev|schnell] [--steps N]

# SDXL
./scripts/sdxl-generate.sh "PROMPT" [--n_images N]

# LTX Video
./scripts/video-generate.sh "PROMPT" [output-name] [frames]
```

**Skills provide the prompt, users run the command.**

### Cloud Models (Vertex AI)

**Prerequisites**:
- GCP project with billing enabled
- Vertex AI API enabled
- Application Default Credentials configured
- google-genai SDK installed

**API Pattern**:
```python
from google import genai
from google.genai.types import GenerateImagesConfig

client = genai.Client(
    vertexai=True,
    project='your-project-id',
    location='us-central1'
)

response = client.models.generate_images(
    model='imagen-4.0-ultra-generate-001',
    prompt="YOUR PROMPT",
    config=GenerateImagesConfig(
        number_of_images=4,
        aspect_ratio='16:9',
        safety_filter_level='BLOCK_LOW_AND_ABOVE',
        person_generation='ALLOW_ADULT',
    ),
)
```

**The vertex-setup skill guides users through this configuration.**

---

## Boundaries

**This Plugin DOES**:
- Teach model-specific prompt patterns
- Explain trade-offs between models
- Generate optimized prompts following best practices
- Provide setup guidance for local and cloud environments
- Help users understand why prompts are structured a certain way

**This Plugin DOES NOT**:
- Execute generation commands (users run scripts/API calls)
- Manage model installations or downloads
- Handle API keys or credentials
- Store or manage generated images
- Provide pre-built generation scripts (assumes user environment)

---

## Reference Documentation

Each skill includes reference materials in `skills/*/references/`:

- `prompt-patterns.md` - Model-specific prompt structures
- `quality-modifiers.md` - Proven quality boosters
- `common-mistakes.md` - What to avoid
- `setup-guide.md` - Environment setup steps

---

## Development Context

This plugin synthesizes learnings from:
- `/Users/lando/lando-labs/nvidia-experiments/.claude/skills/` - FLUX, SDXL, LTX patterns
- `/Users/lando/lando-labs/steepen-workspace/poc/imagen/` - Imagen 4 spatial composition
- Real-world testing across multiple model types and use cases

**No hardcoded paths or credentials** - skills provide portable knowledge that works across different user environments.

---

## Future Extensions

Potential additions (not in v1.0):
- Midjourney prompt patterns
- Runway Gen-3 video prompts
- ComfyUI workflow generation
- Prompt evaluation skill (using Gemini vision)
- Style transfer guidance
- LoRA selection assistance

---

*Translation, not automation. Understanding, not magic.*
