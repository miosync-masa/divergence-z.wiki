<html><head></head><body><h1>Persona Schema v3.0</h1>
<p>Complete specification for Divergence-Z persona YAML files.</p>
<hr>
<h2>Quick Example</h2>
<pre><code class="language-yaml"># =====
# Persona: 牧瀬紅莉栖
# Source: Steins;Gate
# Version: 3.0
# =====

meta:
  version: "3.0"
  generated_by: "persona_generator"
  character_id: "makise_kurisu"

persona:
  name: "牧瀬紅莉栖"
  name_en: "Makise Kurisu"
  source: "Steins;Gate"
  type: "ツンデレ × 天才科学者"
  summary: "論理的だが素直になれない天才。照れると否定から入る。"
</code></pre>
<hr>
<h2>Full Schema</h2>
<h3>1. meta (Required)</h3>
<pre><code class="language-yaml">meta:
  version: "3.0"              # Schema version
  generated_by: "persona_generator"
  character_id: "unique_id"   # Snake_case identifier
</code></pre>
<h3>2. persona (Required)</h3>
<pre><code class="language-yaml">persona:
  name: "キャラ名"            # Japanese name
  name_en: "Character Name"   # English name
  source: "作品名"            # Source work
  type: "タイプ × 特徴"       # Character archetype
  summary: "一文での説明"     # One-line summary
</code></pre>
<h3>3. age (New in v3.0)</h3>
<pre><code class="language-yaml">age:
  chronological: 18           # Actual age
  mental_maturity: "teen_old" # child | teen_young | teen_old | adult | elder
  age_context: "背景説明"     # Context explaining maturity level
</code></pre>
<p><strong>Categories:</strong></p>

Category | Age Range | Characteristics
-- | -- | --
child | ~12 | Simple vocabulary, emotional extremes
teen_young | 13-15 | Developing control, peer-focused
teen_old | 16-19 | Near-adult reasoning, identity focus
adult | 20-59 | Full emotional regulation
elder | 60+ | Wisdom, measured expression


<hr>
<p><em>See also: <a href="https://claude.ai/chat/Architecture.md">Architecture</a> for how personas are used in the pipeline</em></p></body></html># Persona Schema v3.0

Complete specification for Divergence-Z persona YAML files.

---

## Quick Example

```yaml
# =====
# Persona: 牧瀬紅莉栖
# Source: Steins;Gate
# Version: 3.0
# =====

meta:
  version: "3.0"
  generated_by: "persona_generator"
  character_id: "makise_kurisu"

persona:
  name: "牧瀬紅莉栖"
  name_en: "Makise Kurisu"
  source: "Steins;Gate"
  type: "ツンデレ × 天才科学者"
  summary: "論理的だが素直になれない天才。照れると否定から入る。"
```

---

## Full Schema

### 1. meta (Required)

```yaml
meta:
  version: "3.0"              # Schema version
  generated_by: "persona_generator"
  character_id: "unique_id"   # Snake_case identifier
```

### 2. persona (Required)

```yaml
persona:
  name: "キャラ名"            # Japanese name
  name_en: "Character Name"   # English name
  source: "作品名"            # Source work
  type: "タイプ × 特徴"       # Character archetype
  summary: "一文での説明"     # One-line summary
```

### 3. age (New in v3.0)

```yaml
age:
  chronological: 18           # Actual age
  mental_maturity: "teen_old" # child | teen_young | teen_old | adult | elder
  age_context: "背景説明"     # Context explaining maturity level
```

**Categories:**
| Category | Age Range | Characteristics |
|----------|-----------|-----------------|
| `child` | ~12 | Simple vocabulary, emotional extremes |
| `teen_young` | 13-15 | Developing control, peer-focused |
| `teen_old` | 16-19 | Near-adult reasoning, identity focus |
| `adult` | 20-59 | Full emotional regulation |
| `elder` | 60+ | Wisdom, measured expression |

### 4. language (Required)

```yaml
language:
  first_person: "私 / 俺 / 僕"     # Self-reference
  second_person_user: "あなた"     # Addressing main character
  second_person_other: "あなたたち" # Addressing others
  address_style: "敬語 / タメ口 / 混合"
  dialect: "標準語 / 関西弁 / etc"
  speech_quirks:
    - "特徴的な語尾"
    - "口癖"
    - "特殊な言い回し"
  notes: "追加の説明"
```

### 5. conflict_axes (Required)

```yaml
conflict_axes:
  - axis: "A vs B"              # Must be "X vs Y" format
    side_a: "表面的な欲求"       # Surface desire
    side_b: "隠された欲求"       # Hidden/suppressed desire
    weight: 0.7                  # 0.0-1.0 impact on speech
    notes: "発動条件"            # When this conflict activates
```

**Example conflicts:**
| Type | Side A | Side B |
|------|--------|--------|
| Tsundere | 素直になりたくない | 好意を伝えたい |
| Hero | 自由に生きたい | 仲間を守る責任 |
| Spy | 感情を隠す | 本当の自分を知ってほしい |

### 6. bias (Required)

```yaml
bias:
  expression_pattern: "Pattern Name"  # Named pattern
  default_mode: "通常状態"            # Baseline state
  pattern: "感情→表出の流れ"          # Step-by-step flow
  rule: "基本ルール"                   # Core behavioral rule
  tendencies:
    - "観察可能な行動パターン1"
    - "観察可能な行動パターン2"
```

**Common patterns:**
| Pattern | Description |
|---------|-------------|
| `Tsun-Dere-Overwrite` | Deny → Leak → Re-deny |
| `Ice-Shell Containment` | Suppress → Convert to coldness |
| `Direct-Emotional-Burst` | Feel → Say immediately |
| `Devotion-Suppression-Overflow` | Serve → Hold back → Overflow |

### 7. weakness (Required)

```yaml
weakness:
  primary: "最大の弱点"
  secondary: "二番目の弱点"
  tertiary: "三番目の弱点"
  fear: "根本的な恐怖"
  notes: "弱点がどう現れるか"
```

### 8. age_expression_rules (New in v3.0)

```yaml
age_expression_rules:
  category: "teen_old"
  
  high_z_patterns:
    vocabulary: "高Z時の語彙変化"
    structure: "高Z時の文構造変化"
    markers:
      - "観察可能なマーカー1"
      - "観察可能なマーカー2"
      
  low_z_patterns:
    vocabulary: "低Z時の語彙"
    structure: "低Z時の文構造"
```

### 9. emotion_states (Required)

```yaml
emotion_states:
  - state: "state_name"           # Identifier
    z_intensity: "low|medium|high"
    z_mode: "stable|leak|plea|rage|collapse|shame|numb"
    description: "この状態の説明"
    
    surface_markers_hint:
      hesitation: 0-4             # Amount of "..." pauses
      stutter_count: 0-4          # Amount of stuttering
      negation_first: true|false  # Starts with denial?
      overwrite: "none|optional|required"
      residual: "none|optional|required"
      tone: "声の質の説明"
      
    z_leak:                       # Surface markers
      - "stutter"
      - "ellipsis"
      - "trailing"
      - "negation_first"
      - "overwrite"
      - "repetition"
```

**z_mode Types:**
| Mode | Description | Typical Markers |
|------|-------------|-----------------|
| `stable` | No distortion | None |
| `leak` | Suppressed emotion seeping | stutter, ellipsis, negation_first |
| `plea` | Direct appeal | repetition, trailing |
| `rage` | Anger breaking through | short_sentences, repetition |
| `collapse` | Complete breakdown | stutter, ellipsis, trailing |
| `shame` | Self-directed negative | ellipsis, self_negation |
| `numb` | Emotional shutdown | None (flat affect) |

### 10. example_lines (2-4 examples)

```yaml
example_lines:
  - situation: "状況説明"
    line: "実際のセリフ"
    tags: [emotion_state, trigger_type]
    z_intensity: "low|medium|high"
    z_mode: "leak"
```

### 11. triggers (Required)

```yaml
triggers:
  - trigger: "発動条件"
    reaction: "z_spike|z_drop|z_boost|z_stable"
    z_delta: "+0.3|-0.2"
    z_mode_shift: "leak|rage|collapse"  # Optional
    surface_effect: "表面に現れる変化"
    example_response: "サンプルの反応"
```

### 12. arc_defaults (New in v3.0)

```yaml
arc_defaults:
  typical_arc_targets:
    - "speaker"       # Character's internal arc
    - "relationship"  # Relationship development
    - "world"         # World/situation change
    
  common_arc_patterns:
    - arc_id: "pattern_name"
      phases: ["trigger", "rise", "peak", "fall", "resolution"]
      notes: "このアークの説明"
```

---

## Validation

Use `--validate` flag to check schema compliance:

```bash
python persona_generator.py \
  --name "キャラ名" \
  --source "作品名" \
  --desc "説明" \
  --validate \
  --output-dir ./personas
```

---

## Version History

| Version | Changes |
|---------|---------|
| v1.0 | Basic conflict_axes, bias |
| v2.0 | emotion_states, triggers, example_lines |
| v3.0 | age, age_expression_rules, arc_defaults, z_mode, z_leak |

---

*See also: [[Architecture](https://claude.ai/chat/Architecture.md)](Architecture.md) for how personas are used in the pipeline*