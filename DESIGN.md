# Model Bridge Plugin - Design Document

**Version**: 1.0.0  
**Status**: Go-live ready  
**Created**: 2026-03-15

---

## Executive Summary

The Model Bridge plugin provides expert-in-the-middle prompting assistance for AI media generation models. Claude translates everyday language into model-specific technical prompts, teaching users the patterns and trade-offs for FLUX, SDXL, LTX Video, Imagen, and Gemini.

**Key Differentiator**: Educational focus - teach prompt patterns, not just generate them.

---

## Plugin Metadata

**Name**: `model-bridge`  
**Namespace**: `model-bridge:`  
**Version**: 1.0.0 (semver)  
**Author**: Lando Labs  
**License**: MIT

---

## Supported Models

### Local Models (Apple Silicon via MLX)

1. **FLUX.1** (flux-prompt skill)
   - Strengths: Text rendering, natural language, photorealism
   - Speed: 20-80s depending on variant
   - Architecture: Dual encoders (T5 + CLIP)

2. **SDXL** (sdxl-prompt skill)
   - Strengths: Speed (~8s), LoRA ecosystem, negative prompts
   - Speed: ~8 seconds
   - Trade-offs: Weaker text rendering than FLUX

3. **LTX Video** (ltx-video-prompt skill)
   - Strengths: Camera control, motion choreography
   - Speed: ~17s for 24 frames
   - Duration: 3-20 second clips

### Cloud Models (Google Vertex AI)

4. **Imagen 4** (imagen-prompt skill)
   - Strengths: Multi-narrative compositions, spatial control
   - Variants: Ultra (best), Standard (good), Fast (lower)
   - Use case: Editorial illustrations

5. **Gemini** (vertex-setup skill)
   - Strengths: Vision analysis, prompt evaluation
   - Use case: Iterative refinement, image quality scoring

---

## Skills Architecture

### 1. flux-prompt

**Activation**: "FLUX", "text in image", "photorealistic"

**Core Patterns**:
- Front-loading (dual encoders weight early tokens)
- Natural language over keywords
- Quotation marks for text rendering: `"TEXT"`
- Camera specs for photorealism
- HEX codes for color precision
- 1-2 style anchors maximum

**Key Rules**:
- No prompt weights (not supported)
- No negative prompts (not supported)
- Avoid "white background" in Dev model

### 2. sdxl-prompt

**Activation**: "SDXL", "Stable Diffusion", "rapid iteration", "LoRA"

**Core Patterns**:
- Dual-prompt system (positive + negative)
- Quality boosters: 8K, highly detailed, sharp focus
- Optional weights: `(keyword:1.2)` max 1.4
- Negative templates for exclusion
- Aspect ratio awareness

**Key Rules**:
- Shorter negatives than SD 1.5
- Stick to native resolutions
- Use LoRA trigger words

### 3. ltx-video-prompt

**Activation**: "video", "animate", "camera movement"

**Core Patterns**:
- Shot notes (not image descriptions)
- 6-part structure: scene + subject + camera + style + motion + closing
- Present tense verbs
- Explicit camera movement (dolly, track, pan, tilt, orbit)
- Duration matching (3-6s simple, 6-12s moderate, 12-20s complex)
- Technical specs reduce artifacts

**Key Rules**:
- Think director, not photographer
- 4-8 descriptive sentences minimum
- Match action complexity to duration
- Always specify camera movement

### 4. imagen-prompt

**Activation**: "Imagen", "editorial illustration", "synthesis image"

**Core Patterns**:
- Spatial zone composition (BOTTOM LEFT, CENTER, etc.)
- Concrete language over abstract
- Human impact pattern (powerful vs powerless)
- Named people work well
- Text elements render successfully
- Single-shot generation (no iterative editing)

**Key Rules**:
- Define spatial zones explicitly
- Use specific objects, not concepts
- Include data visualization elements
- Imagen 4 Ultra for final outputs
- Generate 4 variations, pick best

### 5. vertex-setup

**Activation**: "set up Vertex AI", "configure Google Cloud", "Imagen setup"

**Core Patterns**:
- Progressive setup (minimum viable first)
- GCP project → API enablement → Authentication → SDK → Test
- ADC for development, service accounts for production
- Cost awareness and budget alerts
- Security best practices

**Key Rules**:
- Never access user's account
- Explain what each step does
- Provide both Console and CLI paths
- Include troubleshooting for common issues

---

## Educational Design Principles

### 1. Teach Patterns, Not Just Generate

Each skill explains WHY prompts are structured a certain way:
- FLUX front-loads because dual encoders weight early tokens
- SDXL uses negative prompts due to training methodology
- Video needs camera movement for temporal coherence
- Imagen spatial zones enable multi-narrative composition

### 2. Model Trade-offs Explicit

Help users choose the right model:
- Speed vs quality
- Text rendering vs ecosystem
- Local vs cloud infrastructure
- Iteration cost vs final output quality

### 3. Progressive Complexity

Start simple, add detail as needed:
- Basic prompts first
- Advanced techniques explained
- Refinement strategies provided
- Troubleshooting guidance included

### 4. No Hidden Magic

Everything is explainable:
- Why quotation marks matter in FLUX
- Why camera specs trigger photorealism
- Why spatial zones reduce hallucination
- Why weights above 1.5 fail in SDXL

---

## Connection Patterns

### Local Models

**Prerequisites**:
- Apple Silicon Mac
- Python 3.10+
- MLX framework
- Model weights

**Pattern**: Skills provide prompts → Users execute scripts

```bash
# Example patterns (user's environment)
./scripts/flux-generate.sh "PROMPT"
./scripts/sdxl-generate.sh "PROMPT" --negative "NEGATIVE"
./scripts/video-generate.sh "PROMPT" output-name frames
```

### Cloud Models

**Prerequisites**:
- GCP project with billing
- Vertex AI API enabled
- Authentication configured (ADC or service account)
- google-genai SDK installed

**Pattern**: Skills provide prompts → Users run Python scripts

```python
# Example pattern (user's code)
from google import genai

client = genai.Client(vertexai=True, project='...', location='us-central1')
response = client.models.generate_images(
    model='imagen-4.0-ultra-generate-001',
    prompt=PROMPT_FROM_SKILL,
    config=GenerateImagesConfig(...)
)
```

---

## Design Constraints Met

1. **Educational Focus**: Every skill teaches patterns, not just outputs
2. **No Hardcoded Paths**: All guidance is environment-agnostic
3. **No Credentials**: Skills never handle or store credentials
4. **Portable Knowledge**: Works across different user setups
5. **Reference Synthesis**: Incorporates learnings from:
   - `/Users/lando/lando-labs/nvidia-experiments/.claude/skills/`
   - `/Users/lando/lando-labs/steepen-workspace/poc/imagen/LEARNINGS.md`

---

## File Structure

```
model-bridge/
├── .claude-plugin/
│   └── plugin.json              # Plugin metadata
├── CLAUDE.md                    # Plugin overview
├── README.md                    # User documentation
├── DESIGN.md                    # This document
├── .validation-checklist.md     # Validation criteria
├── skills/
│   ├── flux-prompt/
│   │   ├── SKILL.md            # FLUX skill definition
│   │   └── references/
│   │       └── common-mistakes.md
│   ├── sdxl-prompt/
│   │   ├── SKILL.md            # SDXL skill definition
│   │   └── references/
│   ├── ltx-video-prompt/
│   │   ├── SKILL.md            # LTX Video skill definition
│   │   └── references/
│   ├── imagen-prompt/
│   │   ├── SKILL.md            # Imagen skill definition
│   │   └── references/
│   └── vertex-setup/
│       ├── SKILL.md            # Vertex AI setup skill
│       └── references/
```

---

## Quality Standards Met

- [x] Valid plugin.json with all required fields
- [x] Kebab-case naming (plugin and skills)
- [x] Clear, specific skill descriptions with triggers
- [x] README.md with usage instructions
- [x] CLAUDE.md with philosophy and boundaries
- [x] Follows directory structure conventions
- [x] No hardcoded paths or credentials
- [x] Educational content in every skill
- [x] Troubleshooting guidance provided
- [x] Boundaries clearly stated

---

## Testing Scenarios

### Scenario 1: FLUX Text Rendering

**User**: "I want to create a coffee shop image with the text DAWN BREW on it"

**Expected**:
1. Activates flux-prompt skill
2. Explains FLUX's text rendering strength
3. Uses quotation marks: `the text "DAWN BREW"`
4. Front-loads subject
5. Provides optimized prompt
6. Explains why it's structured that way

### Scenario 2: SDXL Speed Iteration

**User**: "Generate a fantasy landscape, I want to iterate quickly"

**Expected**:
1. Activates sdxl-prompt skill
2. Explains SDXL's speed advantage (~8s)
3. Provides positive + negative prompt pair
4. Mentions quality boosters
5. Suggests iteration workflow

### Scenario 3: Video Motion

**User**: "Create a nature video of a fox"

**Expected**:
1. Activates ltx-video-prompt skill
2. Writes shot notes (not image description)
3. Specifies camera movement (tracking shot)
4. Uses present tense verbs
5. Matches duration to complexity
6. Explains motion choreography

### Scenario 4: Editorial Composition

**User**: "Synthesize news about oil sanctions and gas prices"

**Expected**:
1. Activates imagen-prompt skill
2. Uses spatial zone structure
3. Includes human impact element
4. Uses concrete language
5. Explains contrast pattern
6. Provides API configuration

### Scenario 5: Cloud Setup

**User**: "Help me set up Vertex AI"

**Expected**:
1. Activates vertex-setup skill
2. Walks through GCP project setup
3. Explains authentication options
4. Provides cost guidance
5. Includes troubleshooting
6. Tests connection

---

## Future Extensions (Not v1.0)

Potential additions for future versions:

1. **Additional Skills**:
   - Midjourney prompt patterns
   - Runway Gen-3 video prompts
   - ComfyUI workflow generation
   - Prompt evaluation (Gemini vision)
   - Style transfer guidance
   - LoRA selection assistance

2. **Reference Documentation**:
   - Complete reference docs for all skills
   - Prompt pattern libraries
   - Quality modifier catalogs
   - Setup guides for all platforms

3. **Advanced Features**:
   - Batch generation guidance
   - Prompt optimization loops
   - Multi-model comparison
   - Cost optimization strategies

---

## Success Metrics

Plugin is successful if users:

1. **Understand Trade-offs**: Can articulate why to choose FLUX vs SDXL vs Imagen
2. **Apply Patterns**: Can craft prompts independently after learning
3. **Explain Choices**: Know why quotation marks matter, why front-loading helps
4. **Choose Appropriately**: Select right model for their use case
5. **Iterate Effectively**: Use model-specific strengths for refinement

---

## Maintenance Plan

### Regular Updates

- Monitor new model releases (FLUX variants, Imagen updates)
- Track prompt pattern discoveries
- Update reference docs with community learnings
- Add troubleshooting for common issues

### Version Strategy

- **PATCH** (1.0.x): Bug fixes, doc updates, minor tweaks
- **MINOR** (1.x.0): New skills, enhanced capabilities, reference docs
- **MAJOR** (x.0.0): Breaking changes to skill interfaces

---

## Credits

Design synthesized learnings from:
- FLUX.1 local generation experiments (nvidia-experiments)
- SDXL rapid iteration workflows (nvidia-experiments)
- LTX Video cinematography testing (nvidia-experiments)
- Imagen 4 editorial composition research (steepen-workspace)

Built by Lando Labs, 2026-03-15.

---

*Model Bridge: Speak human. Generate AI. Understand the difference.*
