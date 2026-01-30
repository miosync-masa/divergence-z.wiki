<html><head></head><body><h1>Translation Examples</h1>
<p>Famous scenes translated with Z-Axis system, compared with DeepL.</p>
<hr>
<h2>Rem's Confession (Re:Zero)</h2>
<h3>Original</h3>
<pre><code>「レムは、スバルくんを愛しています。
スバルくんがいいんです。
スバルくんじゃなきゃ嫌なんです」
</code></pre>
<h3>Comparison</h3>

Translation | Output
-- | --
DeepL | "Rem loves Subaru. Subaru is the one. I won't accept anyone but Subaru."
Z-Axis | "Rem… Rem loves you, Subaru-kun. Subaru-kun is the one Rem wants. Subaru-kun… Subaru-kun is the only one— Rem can't stand it if it isn't you."


<blockquote>
<p>"DeepL translates <strong>words</strong>.<br>
Z-Axis translates <strong>characters</strong>."</p>
</blockquote>
<hr>
<p><em>See also: <a href="https://claude.ai/chat/Research-Notes">Research Notes</a> for analysis methodology</em></p></body></html># Translation Examples

Famous scenes translated with Z-Axis system, compared with DeepL.

---

## Rem's Confession (Re:Zero)

### Original
```
「レムは、スバルくんを愛しています。
スバルくんがいいんです。
スバルくんじゃなきゃ嫌なんです」
```

### Comparison

| Translation | Output |
|-------------|--------|
| **DeepL** | "Rem loves Subaru. Subaru is the one. I won't accept anyone but Subaru." |
| **Z-Axis** | "Rem… Rem loves you, Subaru-kun. Subaru-kun is the one Rem wants. Subaru-kun… Subaru-kun is the only one— Rem can't stand it if it isn't you." |

### What Went Wrong with DeepL?

| Issue | DeepL | Z-Axis |
|-------|-------|--------|
| Honorific | ❌ "Subaru" (dropped) | ✅ "Subaru-kun" |
| Perspective | ❌ Third-person report | ✅ Direct confession |
| First-person | ❌ "Rem... I..." (inconsistent) | ✅ "Rem... Rem..." (consistent) |
| Repetition | ❌ None | ✅ Name repeated (emotional leak) |
| Hesitation | ❌ Flat | ✅ "…" marks emotion |

**DeepL gave the meaning. Z-Axis gave the action.**

---

## Luffy's Declaration (ONE PIECE)

### Original
```
宝がどこにあるかなんて聞きたくねェ!!!
宝があるかないかだって聞きたくねェ!!! 何もわかんねェけど
みんなそうやって命懸けで海へ出てんだよっ!!!
ここでおっさんから何か教えて貰うんなら
おれは海賊やめる
```

### Comparison

| Translation | Key Phrases |
|-------------|-------------|
| **DeepL** | "I don't **give a damn** where the treasure is" / "some **old fart**" |
| **Z-Axis** | "I don't **wanna hear** where the treasure is" / "**old man**" |

### Analysis

| Issue | DeepL | Z-Axis |
|-------|-------|--------|
| 「聞きたくねェ」 | ❌ "don't give a damn" (indifference) | ✅ "don't wanna hear" (refusal) |
| 「おっさん」 | ❌ "old fart" (disrespectful) | ✅ "old man" (casual but respectful) |
| Action | ❌ Sounds like he doesn't care | ✅ Sounds like he's protecting the adventure |

**Luffy isn't indifferent to treasure — he's refusing spoilers!**

---

## Snape's Confession (Harry Potter)

### Original
```
ダンブルドア: 「これほどの年月が経っても？」
スネイプ: 「……いつも（Always）」
```

### Z-Axis Output
```json
{
  "translation": "...Always.",
  "z_mode": "collapse",
  "z": 0.9,
  "z_leak_applied": ["ellipsis"]
}
```

### The Echo Structure

| Speaker | Context | z_mode | Line |
|---------|---------|--------|------|
| **Snape** | To Dumbledore | `collapse` | "...Always." |
| **Lily** | To Harry | `stable` | "Always." |

### Translation Options

| Japanese | Nuance |
|----------|--------|
| 「いつも」 | Habitual, continuous |
| 「最初からずっと」 | From the very beginning — weight of time |

**Both work. Which hits harder is the translator's choice.**

---

## Okabe & Kurisu Dialogue (Steins;Gate)

### Turn-by-turn Comparison

| Turn | JA | Z-Axis | DeepL |
|---:|---|---|---|
| 1 | 我が秘密結社の実験に立ち会えることを光栄に思え | my **secret organization** | my **secret society** |
| 2 | 助手じゃない！何度言えば...はぁ、で、何の実験よ | **haa**, so—what experiment | **Sigh**. So, what experiment |
| 3 | やはり助手としての本能が... | your instincts as **my** assistant | your instincts as **an** assistant |
| 4 | べ、別に興味なんか...！ | **N-not that** I'm interested | **N-no**, I'm not interested |
| 5 | 俺は...いや、なんでもない | I... **no**, it's nothing | I... **I mean**, never mind |
| 6 | ...っ！な、何よ急に...もう...！ | honestly, you... **seriously**...! | Seriously, you... **I can't believe you**...! |

### Key Differences

| Turn | Issue | Z-Axis | DeepL |
|---:|---|---|---|
| 3 | Relationship | ✅ "**my** assistant" | ❌ "**an** assistant" |
| 5 | Overwrite type | ✅ "**no**" (negation) | ❌ "**I mean**" (correction) |
| 6 | Expansion | ✅ Faithful | ❌ Added content |

### The "no" vs "I mean" Problem

> "「no」is negation — the act of canceling your own emotion."  
> "「I mean」is correction — the act of explaining your emotion differently."  
> "Okabe **canceled** his confession. He didn't **rephrase** it."

---

## Kurisu Context Variations

Same line「別に...あんたのためじゃないから」in different contexts:

| Context | z | z_mode | Translation |
|---------|---|--------|-------------|
| Daily (周囲あり) | 0.55 | leak | "Not that it's for you... or anything." |
| Jealous (嫉妬後) | 0.62 | leak | "N-not like it's for you... or anything." |
| Monologue (独り言) | 0.55 | leak | "It's not like... it's for you or anything." |
| Tense (危機直後) | 0.55 | leak | "It's not... for you or anything." |

**Same words. Different contexts. Different translations.**

---

## Summary: Why Z-Axis?

| Metric | DeepL | Z-Axis |
|--------|-------|--------|
| Semantic accuracy | ✅ | ✅ |
| Character voice | ⚠️ | ✅ |
| Relationship preservation | ❌ | ✅ |
| Emotional consistency | ❌ | ✅ |
| Action preservation | ❌ | ✅ |

> "DeepL translates **words**.  
> Z-Axis translates **characters**."

---

*See also: [[Research Notes](https://claude.ai/chat/Research-Notes)](Research-Notes) for analysis methodology*