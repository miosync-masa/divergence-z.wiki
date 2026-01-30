<html><head></head><body><h1>Release Notes</h1>
<h2>v3.0 (2025-01-30) — "Z-Axis Directional"</h2>
<h3>🎯 Major Features</h3>
<h4>Z-Axis Directional System</h4>
<p>The core innovation of v3.0: emotions now have <strong>direction</strong>, not just intensity.</p>
<pre><code class="language-yaml"># Before (v2.0)
z_axis_intensity: "high"

# After (v3.0)
z: 0.78
z_mode: "leak"
z_leak: ["stutter", "ellipsis", "negation_first"]
z_confidence: 0.82
</code></pre>
<p><strong>z_mode Types:</strong></p>

Mode | Description | Example
-- | -- | --
stable | No emotional distortion | Normal conversation
leak | Suppressed emotion seeping through | Tsundere denial
plea | Direct emotional appeal | Confession, begging
rage | Anger breaking through control | Protective fury
collapse | Complete emotional breakdown | Grief, despair
shame | Self-directed negative emotion | Guilt, regret
numb | Emotional shutdown | Trauma response


<hr>
<h2>v2.0 (2025-01-XX)</h2>
<h3>Features</h3>
<ul>
<li>Persona YAML v2.0 schema</li>
<li><code>emotion_states</code> with <code>surface_markers_hint</code></li>
<li><code>example_lines</code> for few-shot learning</li>
<li><code>triggers</code> with <code>z_delta</code> reaction system</li>
</ul>
<h3>Schema Additions</h3>
<pre><code class="language-yaml">emotion_states:
  - state: "tsundere_denial"
    z_intensity: "high"
    surface_markers_hint:
      hesitation: 2
      stutter_count: 1
      negation_first: true
</code></pre>
<hr>
<h2>v1.0 (2025-01-XX)</h2>
<h3>Initial Release</h3>
<ul>
<li>Basic <code>conflict_axes</code> / <code>bias</code> structure</li>
<li>3-step translation pipeline (Hamiltonian → Interference → Translation)</li>
<li>IAP (Intent-Action Preservation) metric</li>
<li>ZAP (Z-Axis Preservation) metric</li>
</ul>
<hr>
<p><em>For detailed technical specifications, see <a href="https://claude.ai/chat/Persona-Schema-v3">Persona Schema v3.0</a></em></p></body></html># Release Notes

## v3.0 (2025-01-30) — "Z-Axis Directional"

### 🎯 Major Features

#### Z-Axis Directional System
The core innovation of v3.0: emotions now have **direction**, not just intensity.

```yaml
# Before (v2.0)
z_axis_intensity: "high"

# After (v3.0)
z: 0.78
z_mode: "leak"
z_leak: ["stutter", "ellipsis", "negation_first"]
z_confidence: 0.82
```

**z_mode Types:**
| Mode | Description | Example |
|------|-------------|---------|
| `stable` | No emotional distortion | Normal conversation |
| `leak` | Suppressed emotion seeping through | Tsundere denial |
| `plea` | Direct emotional appeal | Confession, begging |
| `rage` | Anger breaking through control | Protective fury |
| `collapse` | Complete emotional breakdown | Grief, despair |
| `shame` | Self-directed negative emotion | Guilt, regret |
| `numb` | Emotional shutdown | Trauma response |

#### Age Expression Rules
Same emotion, different expression based on age:

```yaml
age_expression_rules:
  category: "teen_young"
  high_z_patterns:
    vocabulary: "simpler, more direct"
    markers: ["stutter increase", "sentence fragments"]
  low_z_patterns:
    vocabulary: "casual"
    structure: "short, punchy"
```

| Age | High-Z Collapse Example |
|-----|------------------------|
| Child | 「やだやだやだ！」→ "No no no!" |
| Teen | 「...っ！な、何よ...」→ "...! W-what..." |
| Adult | 「......いつも」→ "...Always." |

#### Arc Tracking
Characters don't exist in isolation — they move through narrative arcs:

```yaml
arc:
  arc_id: "tsundere_acceptance"
  arc_phase: "rise"          # trigger → rise → peak → fall → resolution
  arc_target: "relationship"  # speaker / relationship / world
```

### 🔧 Technical Changes

- **Hybrid Pipeline**: OpenAI for STEP1/2 (analysis), Claude for STEP3 (translation)
- **Environment Variable**: `USE_CLAUDE_FOR_STEP3=true/false`
- **ZAP Evaluator v3.0**: New `z_axis_fidelity` scoring
- **Persona Generator**: Environment variable model selection

### 🎭 New Personas (v3.0 Schema)
- ナツキ・スバル (Re:Zero)
- レム (Re:Zero)
- モンキー・D・ルフィ (ONE PIECE)
- セブルス・スネイプ (Harry Potter)

### 📊 Key Discovery: Model Characteristics

| Model | Strength | Best For |
|-------|----------|----------|
| GPT-5.2 | Explicit z_leak markers | Research, demos, papers |
| Claude Opus 4.5 | Natural, literary flow | Production translation |

**z_mode affects model difference:**
| z_mode | Model Difference |
|--------|------------------|
| `leak` | Large — stutter/overwrite handling varies |
| `plea` | Small — both converge on direct expression |

---

## v2.0 (2025-01-XX)

### Features
- Persona YAML v2.0 schema
- `emotion_states` with `surface_markers_hint`
- `example_lines` for few-shot learning
- `triggers` with `z_delta` reaction system

### Schema Additions
```yaml
emotion_states:
  - state: "tsundere_denial"
    z_intensity: "high"
    surface_markers_hint:
      hesitation: 2
      stutter_count: 1
      negation_first: true
```

---

## v1.0 (2025-01-XX)

### Initial Release
- Basic `conflict_axes` / `bias` structure
- 3-step translation pipeline (Hamiltonian → Interference → Translation)
- IAP (Intent-Action Preservation) metric
- ZAP (Z-Axis Preservation) metric

---

*For detailed technical specifications, see [[Persona Schema v3.0](https://claude.ai/chat/Persona-Schema-v3)](Persona-Schema-v3)*