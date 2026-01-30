<html><head></head><body><h1>Model Comparison: Claude Opus vs GPT-5.2</h1>
<h2>Overview</h2>
<p>Divergence-Z v3.0 uses a hybrid pipeline:</p>
<ul>
<li><strong>STEP 1/2 (Profiler)</strong>: OpenAI GPT-4.1/5.2</li>
<li><strong>STEP 3 (Translator)</strong>: Claude Opus 4.5 (default) or GPT-5.2</li>
</ul>
<pre><code class="language-bash"># Use Claude Opus (default)
python z_axis_translate.py --config your_config.yaml

# Use GPT-5.2
USE_CLAUDE_FOR_STEP3=false python z_axis_translate.py --config your_config.yaml
</code></pre>
<hr>
<h2>Characteristics</h2>

Aspect | Claude Opus 4.5 | GPT-5.2
-- | -- | --
Strength | Natural, literary flow | Explicit z_leak markers
Stutter application | Conservative | Aggressive
Overwrite patterns | Subtle | Clear
Best for | Production translation | Research, demos, papers


<ul>
<li><strong>"no"</strong> = Negation (canceling emotion)</li>
<li><strong>"I mean"</strong> = Correction (rephrasing)</li>
</ul>
<p>Both Opus and GPT-5.2 correctly choose "no" — this is where AI translation beats generic MT.</p>
<hr>
<p><em>See also: <a href="https://claude.ai/chat/Translation-Examples">Translation Examples</a> for more comparisons</em></p></body></html># Model Comparison: Claude Opus vs GPT-5.2

## Overview

Divergence-Z v3.0 uses a hybrid pipeline:
- **STEP 1/2 (Profiler)**: OpenAI GPT-4.1/5.2
- **STEP 3 (Translator)**: Claude Opus 4.5 (default) or GPT-5.2

```bash
# Use Claude Opus (default)
python z_axis_translate.py --config your_config.yaml

# Use GPT-5.2
USE_CLAUDE_FOR_STEP3=false python z_axis_translate.py --config your_config.yaml
```

---

## Characteristics

| Aspect | Claude Opus 4.5 | GPT-5.2 |
|--------|-----------------|---------|
| **Strength** | Natural, literary flow | Explicit z_leak markers |
| **Stutter application** | Conservative | Aggressive |
| **Overwrite patterns** | Subtle | Clear |
| **Best for** | Production translation | Research, demos, papers |

---

## Example: Kurisu Tsundere

**Original**: 「別に...あんたのためじゃないから」

| Model | Translation |
|-------|-------------|
| **Opus** | "It's not like… it's for you or anything." |
| **GPT-5.2** | "**N-not** that it's for you or anything..." |

### Analysis
- **Opus**: More natural, the "…" carries the hesitation
- **GPT-5.2**: Explicit stutter "N-not" makes the z_leak visible

---

## z_mode Affects Model Difference

| z_mode | Difference | Reason |
|--------|------------|--------|
| `leak` | **Large** | Stutter/overwrite handling varies |
| `plea` | **Small** | Both converge on direct expression |
| `rage` | **Small** | Both produce powerful declarations |
| `collapse` | **Medium** | Subtlety differs |

### leak Mode Example (Kurisu)

| Context | Opus | GPT-5.2 |
|---------|------|---------|
| To Okabe (jealous) | "It's not like…" | "**N-not** that it's…" |
| Monologue | "It's not like…" | "It's not like…" |

**Discovery**: Opus adjusts based on `listener_type` automatically!

### plea Mode Example (Rem)

| Model | Translation |
|-------|-------------|
| **Opus** | "Rem… Rem loves you, Subaru-kun. Subaru-kun is the one Rem wants." |
| **GPT-5.2** | "Rem… Rem loves you, Subaru-kun. Subaru-kun is who Rem wants." |

**Observation**: Almost identical! `plea` mode converges.

---

## Opus's "alternatives" Strategy

Opus often puts the "explicit" version in alternatives:

```json
{
  "translation": "It's not like… it's for you or anything.",
  "alternatives": [
    "I-I didn't do it for you, okay...",      // ← Stutter version!
    "It's not like... I was doing this for you, okay?"
  ]
}
```

**Insight**: Opus understands both options but defaults to natural.

---

## Recommendation Matrix

| Use Case | Recommended Model | Reason |
|----------|-------------------|--------|
| **Research paper** | GPT-5.2 | Clear z_leak differentiation |
| **Demo/presentation** | GPT-5.2 | Visible markers convince audience |
| **Production (subtitle)** | Opus | Natural reading experience |
| **Production (novel)** | Opus | Literary quality |
| **A/B testing** | Both | Compare reader response |

---

## Configuration

### Environment Variables

```bash
# .env file

# For demos/research
USE_CLAUDE_FOR_STEP3=false
OPENAI_MODEL=gpt-5.2

# For production
USE_CLAUDE_FOR_STEP3=true
CLAUDE_MODEL=claude-opus-4-5-20251101
```

### Persona Generator Model

```bash
# Default: Claude Opus
PERSONA_GENERATOR_MODEL=claude-opus-4-5-20251101

# Alternative: Claude Sonnet (faster)
PERSONA_GENERATOR_MODEL=claude-sonnet-4-5-20250929
```

---

## The "no" vs "I mean" Case Study

| Original | Z-Axis (Opus) | DeepL |
|----------|---------------|-------|
| いや、なんでもない | "**no**, it's nothing" | "**I mean**, never mind" |

- **"no"** = Negation (canceling emotion)
- **"I mean"** = Correction (rephrasing)

Both Opus and GPT-5.2 correctly choose "no" — this is where AI translation beats generic MT.

---

*See also: [[Translation Examples](https://claude.ai/chat/Translation-Examples)](Translation-Examples) for more comparisons*