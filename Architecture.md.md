<html><head></head><body><h1>Architecture</h1>
<h2>System Overview</h2>
<pre><code>┌─────────────────────────────────────────────────────────────┐
│                    Divergence-Z v3.0                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    │
│  │   STEP 1    │───▶│   STEP 2    │───▶│   STEP 3    │    │
│  │ Hamiltonian │    │ Interference│    │ Translation │    │
│  │  Extractor  │    │  Analyzer   │    │  Generator  │    │
│  └─────────────┘    └─────────────┘    └─────────────┘    │
│        │                  │                  │             │
│        ▼                  ▼                  ▼             │
│   ┌─────────┐        ┌─────────┐        ┌─────────┐       │
│   │ OpenAI  │        │ OpenAI  │        │ Claude  │       │
│   │GPT-4.1  │        │GPT-4.1  │        │ Opus 4.5│       │
│   └─────────┘        └─────────┘        └─────────┘       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h2>Pipeline Steps</h2>
<h3>STEP 1: Hamiltonian Extractor</h3>
<p><strong>Input</strong>: Persona YAML + Scene + Context + Target Line<br>
<strong>Output</strong>: <code>layer_a</code>, <code>layer_b</code>, <code>activated_conflicts</code>, <code>bias</code>, <code>arc</code>, <code>triggers</code></p>
<p><strong>Purpose</strong>: Extract the "inverse problem" — what internal state produced this line?</p>
<pre><code class="language-json">{
  "layer_a": {
    "z": 0.78,
    "z_mode": "leak",
    "z_leak": ["stutter", "ellipsis", "negation_first"],
    "emotion_label": "ツンデレ否定",
    "listener_type": "other_specific"
  },
  "layer_b": {
    "probable_cause": "好意を悟られたくない",
    "subtext": "（本当は嬉しい）"
  }
}
</code></pre>
<h3>STEP 2: Interference Analyzer</h3>
<p><strong>Input</strong>: STEP 1 output + Target Line<br>
<strong>Output</strong>: <code>waves</code>, <code>interference</code>, <code>surface_markers</code></p>
<p><strong>Purpose</strong>: Analyze the interference pattern between true intent and suppression.</p>
<pre><code class="language-json">{
  "waves": {
    "wave_a": { "label": "True intent (dere)", "strength": 0.82 },
    "wave_b": { "label": "Suppression (tsun)", "strength": 0.74 }
  },
  "interference": {
    "type": "mixed",
    "notes": "Concealment pattern with emotional leakage"
  },
  "surface_markers": {
    "hesitation_level": "high",
    "negation_first": true,
    "negation_type": "concealment",
    "z_mode": "leak",
    "z_leak": ["stutter", "ellipsis", "negation_first"]
  }
}
</code></pre>
<h3>STEP 3: Translation Generator</h3>
<p><strong>Input</strong>: STEP 1 + STEP 2 + Persona + Target Language<br>
<strong>Output</strong>: <code>translation</code>, <code>z_signature</code>, <code>arc</code>, <code>alternatives</code></p>
<p><strong>Purpose</strong>: Generate translation that preserves the interference pattern.</p>
<pre><code class="language-json">{
  "translation": "N-not that I'm interested or anything...!",
  "z_signature": {
    "z": 0.78,
    "z_mode": "leak",
    "z_leak_applied": ["stutter", "ellipsis", "negation_first"]
  },
  "alternatives": [
    "I-it's not like I'm interested...!",
    "Not that I care or anything...!"
  ]
}
</code></pre>
<hr>
<h2>Model Assignment</h2>

Component | Model | Reason
-- | -- | --
STEP 1 | OpenAI GPT-4.1 | JSON schema stability
STEP 2 | OpenAI GPT-4.1 | JSON schema stability
STEP 3 | Claude Opus 4.5 | Literary quality
Persona Generator | Claude Opus 4.5 | Creative generation
IAP Evaluator | OpenAI | Structured scoring
ZAP Evaluator | OpenAI | Structured scoring


<h3>Switching STEP 3 Model</h3>
<pre><code class="language-bash"># Use Claude Opus (default)
python z_axis_translate.py --config config.yaml

# Use GPT-5.2
USE_CLAUDE_FOR_STEP3=false python z_axis_translate.py --config config.yaml
</code></pre>
<hr>
<h2>Data Flow</h2>
<pre><code>┌──────────────────┐
│   Persona YAML   │ (v3.0 schema)
│  - conflict_axes │
│  - bias          │
│  - emotion_states│
│  - triggers      │
│  - age_rules     │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  Request Config  │
│  - scene         │
│  - relationship  │
│  - context_block │
│  - target_line   │
│  - target_lang   │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│     STEP 1       │──────▶ layer_a, layer_b, conflicts, arc
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│     STEP 2       │──────▶ waves, interference, surface_markers
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│     STEP 3       │──────▶ translation, z_signature, alternatives
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│   Evaluation     │
│  - IAP score     │
│  - ZAP score     │
│  - z_axis_fidelity│
└──────────────────┘
</code></pre>
<hr>
<h2>File Structure</h2>
<pre><code>divergence_z/
├── persona_generator.py    # Generate persona YAML
├── z_axis_translate.py     # Single-line translation
├── z_axis_dialogue.py      # Multi-turn dialogue
├── iap_evaluator.py        # Intent-Action Preservation
├── zap_evaluator.py        # Z-Axis Preservation
├── personas/               # Persona YAML files
│   ├── 牧瀬紅莉栖_v3.yaml
│   ├── ナツキ_スバル_v3.yaml
│   └── ...
└── requests/               # Translation request configs
    ├── kurisu_test.yaml
    ├── rem_test.yaml
    └── ...
</code></pre>
<hr>
<h2>Evaluation Metrics</h2>
<h3>IAP (Intent-Action Preservation)</h3>
<p>Measures whether the <strong>action</strong> of the line is preserved:</p>
<ul>
<li>Did a confession stay a confession?</li>
<li>Did a threat stay a threat?</li>
<li>Did a denial stay a denial?</li>
</ul>
<h3>ZAP (Z-Axis Preservation)</h3>
<p>Measures whether the <strong>emotional dynamics</strong> are preserved:</p>
<ul>
<li>Is the z level appropriate?</li>
<li>Are the z_leak markers applied correctly?</li>
<li>Does the z_mode match?</li>
</ul>
<h3>z_axis_fidelity (v3.0)</h3>
<p>New in v3.0 — detailed z-axis scoring:</p>
<pre><code class="language-json">{
  "z_axis_fidelity": {
    "z_mode_appropriate": true,
    "z_mode_detected": "leak",
    "z_leak_markers_found": ["stutter", "ellipsis"],
    "z_leak_appropriate": true,
    "arc_phase_appropriate": true,
    "score": 0.85
  }
}
</code></pre>
<hr>
<p><em>See also: <a href="https://claude.ai/chat/Persona-Schema-v3.md">Persona Schema v3.0</a> for YAML specification</em></p></body></html># Architecture

## System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    Divergence-Z v3.0                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    │
│  │   STEP 1    │───▶│   STEP 2    │───▶│   STEP 3    │    │
│  │ Hamiltonian │    │ Interference│    │ Translation │    │
│  │  Extractor  │    │  Analyzer   │    │  Generator  │    │
│  └─────────────┘    └─────────────┘    └─────────────┘    │
│        │                  │                  │             │
│        ▼                  ▼                  ▼             │
│   ┌─────────┐        ┌─────────┐        ┌─────────┐       │
│   │ OpenAI  │        │ OpenAI  │        │ Claude  │       │
│   │GPT-4.1  │        │GPT-4.1  │        │ Opus 4.5│       │
│   └─────────┘        └─────────┘        └─────────┘       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Pipeline Steps

### STEP 1: Hamiltonian Extractor

**Input**: Persona YAML + Scene + Context + Target Line  
**Output**: `layer_a`, `layer_b`, `activated_conflicts`, `bias`, `arc`, `triggers`

**Purpose**: Extract the "inverse problem" — what internal state produced this line?

```json
{
  "layer_a": {
    "z": 0.78,
    "z_mode": "leak",
    "z_leak": ["stutter", "ellipsis", "negation_first"],
    "emotion_label": "ツンデレ否定",
    "listener_type": "other_specific"
  },
  "layer_b": {
    "probable_cause": "好意を悟られたくない",
    "subtext": "（本当は嬉しい）"
  }
}
```

### STEP 2: Interference Analyzer

**Input**: STEP 1 output + Target Line  
**Output**: `waves`, `interference`, `surface_markers`

**Purpose**: Analyze the interference pattern between true intent and suppression.

```json
{
  "waves": {
    "wave_a": { "label": "True intent (dere)", "strength": 0.82 },
    "wave_b": { "label": "Suppression (tsun)", "strength": 0.74 }
  },
  "interference": {
    "type": "mixed",
    "notes": "Concealment pattern with emotional leakage"
  },
  "surface_markers": {
    "hesitation_level": "high",
    "negation_first": true,
    "negation_type": "concealment",
    "z_mode": "leak",
    "z_leak": ["stutter", "ellipsis", "negation_first"]
  }
}
```

### STEP 3: Translation Generator

**Input**: STEP 1 + STEP 2 + Persona + Target Language  
**Output**: `translation`, `z_signature`, `arc`, `alternatives`

**Purpose**: Generate translation that preserves the interference pattern.

```json
{
  "translation": "N-not that I'm interested or anything...!",
  "z_signature": {
    "z": 0.78,
    "z_mode": "leak",
    "z_leak_applied": ["stutter", "ellipsis", "negation_first"]
  },
  "alternatives": [
    "I-it's not like I'm interested...!",
    "Not that I care or anything...!"
  ]
}
```

---

## Model Assignment

| Component | Model | Reason |
|-----------|-------|--------|
| STEP 1 | OpenAI GPT-4.1 | JSON schema stability |
| STEP 2 | OpenAI GPT-4.1 | JSON schema stability |
| STEP 3 | Claude Opus 4.5 | Literary quality |
| Persona Generator | Claude Opus 4.5 | Creative generation |
| IAP Evaluator | OpenAI | Structured scoring |
| ZAP Evaluator | OpenAI | Structured scoring |

### Switching STEP 3 Model

```bash
# Use Claude Opus (default)
python z_axis_translate.py --config config.yaml

# Use GPT-5.2
USE_CLAUDE_FOR_STEP3=false python z_axis_translate.py --config config.yaml
```

---

## Data Flow

```
┌──────────────────┐
│   Persona YAML   │ (v3.0 schema)
│  - conflict_axes │
│  - bias          │
│  - emotion_states│
│  - triggers      │
│  - age_rules     │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  Request Config  │
│  - scene         │
│  - relationship  │
│  - context_block │
│  - target_line   │
│  - target_lang   │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│     STEP 1       │──────▶ layer_a, layer_b, conflicts, arc
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│     STEP 2       │──────▶ waves, interference, surface_markers
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│     STEP 3       │──────▶ translation, z_signature, alternatives
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│   Evaluation     │
│  - IAP score     │
│  - ZAP score     │
│  - z_axis_fidelity│
└──────────────────┘
```

---

## File Structure

```
divergence_z/
├── persona_generator.py    # Generate persona YAML
├── z_axis_translate.py     # Single-line translation
├── z_axis_dialogue.py      # Multi-turn dialogue
├── iap_evaluator.py        # Intent-Action Preservation
├── zap_evaluator.py        # Z-Axis Preservation
├── personas/               # Persona YAML files
│   ├── 牧瀬紅莉栖_v3.yaml
│   ├── ナツキ_スバル_v3.yaml
│   └── ...
└── requests/               # Translation request configs
    ├── kurisu_test.yaml
    ├── rem_test.yaml
    └── ...
```

---

## Evaluation Metrics

### IAP (Intent-Action Preservation)

Measures whether the **action** of the line is preserved:
- Did a confession stay a confession?
- Did a threat stay a threat?
- Did a denial stay a denial?

### ZAP (Z-Axis Preservation)

Measures whether the **emotional dynamics** are preserved:
- Is the z level appropriate?
- Are the z_leak markers applied correctly?
- Does the z_mode match?

### z_axis_fidelity (v3.0)

New in v3.0 — detailed z-axis scoring:

```json
{
  "z_axis_fidelity": {
    "z_mode_appropriate": true,
    "z_mode_detected": "leak",
    "z_leak_markers_found": ["stutter", "ellipsis"],
    "z_leak_appropriate": true,
    "arc_phase_appropriate": true,
    "score": 0.85
  }
}
```

---

*See also: [[Persona Schema v3.0](https://claude.ai/chat/Persona-Schema-v3.md)](Persona-Schema-v3.md) for YAML specification*