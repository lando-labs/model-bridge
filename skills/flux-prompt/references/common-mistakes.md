# FLUX Common Mistakes

Avoid these pitfalls when crafting FLUX prompts.

---

## Mistake 1: Using Prompt Weights

**Wrong**:
```
(beautiful woman:1.5), detailed face, (photorealistic:1.3)
```

**Why it fails**: FLUX doesn't support weight syntax like `(keyword:1.2)`. It's trained differently than SD 1.5/SDXL.

**Correct**:
```
Beautiful woman with detailed facial features, photorealistic portrait
```

Use natural language emphasis instead of weights.

---

## Mistake 2: Using Negative Prompts

**Wrong**:
```
Positive: Beautiful landscape
Negative: ugly, blurry, low quality
```

**Why it fails**: FLUX doesn't support negative prompts. The architecture doesn't have a negative conditioning pathway.

**Correct**: Describe what you WANT clearly and specifically. FLUX's dual encoders understand positive descriptions well.

---

## Mistake 3: Hiding Main Subject

**Wrong**:
```
Shot on Canon EOS R5, 85mm lens, golden hour lighting, shallow depth of field,
professional photography, oh and a portrait of a woman
```

**Why it fails**: FLUX weights earlier tokens more heavily (T5 encoder behavior). By the time it reads "woman," much of its attention budget is spent on technical details.

**Correct**:
```
Portrait of a woman, shot on Canon EOS R5, 85mm lens, golden hour lighting,
shallow depth of field, professional photography
```

Front-load the subject.

---

## Mistake 4: Not Using Quotation Marks for Text

**Wrong**:
```
A sign that says OPEN
```

**Why it fails**: Without quotation marks, FLUX treats "OPEN" as a descriptor (like "open space") rather than literal text to render.

**Correct**:
```
A sign reading "OPEN" in bold red letters
```

Quotation marks signal literal text rendering.

---

## Mistake 5: White Background in Dev Model

**Wrong** (in FLUX Dev):
```
Product photo on white background
```

**Why it fails**: Known quirk - "white background" in dev model often produces fuzzy/degraded edges.

**Correct**:
```
Product photo on clean neutral backdrop
```

Or use Schnell model if white background is essential.

---

## Mistake 6: Too Many Style Anchors

**Wrong**:
```
Renaissance painting meets modern photography in the style of Annie Leibovitz
with Rembrandt lighting and cinematic composition like a Wes Anderson film
```

**Why it fails**: Multiple conflicting styles dilute each other. FLUX averages them into muddy output.

**Correct**:
```
Portrait with Rembrandt lighting, cinematic composition
```

Pick 1-2 compatible style elements maximum.

---

## Mistake 7: Keyword Lists (SD 1.5 Style)

**Wrong**:
```
woman, portrait, beautiful, detailed, 8K, masterpiece, best quality, sharp
```

**Why it fails**: This works in SD 1.5 but wastes FLUX's natural language understanding.

**Correct**:
```
Detailed portrait of a beautiful woman, sharp focus, 8K quality
```

FLUX prefers natural sentences over keyword spam.

---

## Mistake 8: Vague Color Descriptions

**Wrong**:
```
Nice warm colors
```

**Why it fails**: "Nice" and "warm" are subjective. FLUX has no guidance.

**Correct**:
```
Color palette #FF6B35 orange and #F4A259 amber, warm tones
```

Use HEX codes for precision, or specific color names.

---

## Mistake 9: Assuming Photorealism = "Photorealistic"

**Wrong**:
```
A cat, photorealistic
```

**Why it fails**: Saying "photorealistic" isn't as effective as describing HOW it should be realistic.

**Correct**:
```
A cat with visible fur texture and whisker details, shot on Canon EOS R5
with 85mm f/1.4 lens, natural lighting, shallow depth of field
```

Camera, lens, and lighting cues trigger photorealism better than the word itself.

---

## Mistake 10: No Lighting Description

**Wrong**:
```
Portrait of a man
```

**Why it fails**: Without lighting guidance, FLUX defaults to flat/generic lighting.

**Correct**:
```
Portrait of a man, golden hour sunlight from the left casting gentle shadows,
warm natural light
```

Always describe lighting direction, quality, and mood.

---

## Mistake 11: Conflicting Instructions

**Wrong**:
```
Minimalist design with intricate ornate details
```

**Why it fails**: "Minimalist" and "intricate ornate" contradict each other.

**Correct**: Choose one direction:
```
Minimalist design with clean lines and negative space
```

Or:
```
Ornate design with intricate decorative details
```

---

## Mistake 12: Ignoring Aspect Ratio Implications

**Wrong**:
```
Wide panoramic landscape [generates in 1:1]
```

**Why it fails**: Prompt suggests widescreen but generation is square.

**Correct**: Match prompt to intended aspect ratio:
```
Wide panoramic mountain landscape [generate in 16:9]
```

Or adapt composition:
```
Square composition of mountain peak with sky [generate in 1:1]
```

---

## Quick Checklist

Before generating with FLUX, verify:

- [ ] Main subject is front-loaded
- [ ] No weight syntax `(word:1.2)`
- [ ] No negative prompt
- [ ] Text uses quotation marks `"TEXT"`
- [ ] 1-2 style anchors maximum
- [ ] Natural language, not keyword lists
- [ ] Lighting described
- [ ] Colors specific (HEX or named)
- [ ] Camera/lens for photorealism
- [ ] No contradictions

---

*Learn from mistakes. FLUX rewards clarity.*
