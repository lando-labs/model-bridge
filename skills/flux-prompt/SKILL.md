# FLUX Image Generation Skill

Generate optimized prompts for FLUX.1 models (schnell/dev) and execute image generation.

## When to Use

Use this skill when the user wants to:
- Generate high-quality images with FLUX
- Render text/typography in images (FLUX excels at this)
- Create photorealistic or artistic images
- Optimize their FLUX prompts

## Prompt Structure

FLUX uses dual text encoders (T5 + CLIP) with strong natural language understanding. **Front-load important elements** - FLUX weighs earlier content more heavily.

```
[SUBJECT] + [ACTION/POSE] + [STYLE] + [LIGHTING] + [COLOR/ATMOSPHERE] + [TECHNICAL DETAILS]
```

## Key Rules

### DO:
- Use natural language descriptions (FLUX understands context well)
- Use quotation marks for text in images: `the text "HELLO" in bold letters`
- Specify HEX codes for precise colors: `color #FF6B35`
- Include camera/lens specs for realism: `shot on Canon EOS R5, 85mm f/1.4`
- Use 1-2 style anchors maximum (more dilutes adherence)
- Describe lighting interactions: `golden hour light casting long shadows`

### DON'T:
- Use prompt weights (`++`, `--`, `:1.2`) - NOT SUPPORTED
- Use negative prompts - NOT SUPPORTED
- Write "white background" in Dev model (causes fuzzy output)
- Hide main subject at end of prompt
- Stack multiple conflicting styles

## Text Rendering (FLUX Strength)

FLUX excels at rendering text in images:
```
the text "HELLO WORLD" in elegant copper foil sans-serif typography
a neon sign reading "OPEN 24/7" glowing pink against a dark alley
vintage travel poster with "TOKYO" in large Art Deco geometric font
```

## Quality Modifiers

**Photography:**
- `shot on [camera]` - iPhone 16, Canon EOS R5, Hasselblad
- `[focal length]mm lens` - 24mm wide angle, 85mm portrait, 200mm telephoto
- `f/[aperture]` - f/1.4 shallow DoF, f/8 sharp focus
- `[lighting]` - golden hour, Rembrandt lighting, rim light, soft box

**Styles:**
- `photorealistic`, `cinematic`, `documentary style`
- `editorial`, `fashion photography`, `film grain`
- `hyperrealistic`, `studio photography`

**Composition:**
- `close-up`, `medium shot`, `wide shot`, `bird's-eye view`
- `rule of thirds`, `centered composition`
- `bokeh background`, `shallow depth of field`

## Generation Commands

### Quick (Schnell ~20s)
```bash
./scripts/flux-generate.sh "YOUR PROMPT HERE"
```

### High Quality (Dev ~80s)
```bash
./scripts/flux-generate.sh "YOUR PROMPT HERE" --model dev --steps 28
```

## Workflow

When user requests a FLUX image:

1. **Understand the request** - What's the main subject? Style? Purpose?

2. **Construct optimized prompt** following this pattern:
   - Lead with the main subject and its key details
   - Add action/pose if applicable
   - Specify style (1-2 anchors max)
   - Describe lighting
   - Add technical details for realism

3. **Generate the image** using the appropriate script

4. **Offer refinements** - Seed variations, style adjustments, composition changes

## Example Prompts

### Portrait Photography
```
Young woman with auburn hair and freckles, warm genuine smile, golden hour
sunlight streaming through a window, soft bokeh background of a cozy cafe
interior, shot on Canon EOS R5 with 85mm f/1.4 lens, natural skin tones,
editorial portrait style
```

### Product with Text
```
Minimalist coffee packaging design on a marble surface, the text "DAWN BREW"
in elegant copper foil sans-serif typography at center, steam rising from a
cup in soft focus background, warm morning light from the left, color palette
#8B4513 brown and #D4AF37 gold accents, commercial product photography
```

### Fantasy Scene
```
Massive bioluminescent mushroom forest at twilight, towering fungi with caps
glowing vibrant pink and blue, soft mist between thick stalks, winding stone
path leading to a cozy cottage with warm amber light from windows, tiny glowing
particles drifting like embers, digital fantasy painting, rich saturated colors
```

### Technical/Precise
```
Professional headshot of a confident businesswoman in her 40s, navy blazer,
neutral gray backdrop, Rembrandt lighting with soft fill, hair color #4A3728,
shot at f/5.6 for sharp features with slightly soft background, corporate
portrait, high quality
```
