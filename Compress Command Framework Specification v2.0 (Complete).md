## Purpose

Enable agents to compress text via `/compress` while preserving information, context, and impact. Includes 4 strategies, compression metrics, validation, and advanced features.

***

## Core Syntax

```
/compress                          → Compress last response (prompt strategy)
/compress [strategy]               → Apply strategy directly
/compress #N                       → Compress Nth-to-last response
/compress "start...end"            → Compress text between markers
/compress adjust="[instruction]"   → Refine after delivery
```


***

## Compression Strategies

| Strategy | Target % | Best For | Characteristics |
| :-- | :-- | :-- | :-- |
| **Ruthless** | 50-70% | APIs, specs, systems | Remove greetings, examples, emojis; technical brevity; abbreviations |
| **Balanced** | 30-50% | Tutorials, docs, guides | Remove redundancy; keep 1-2 examples; preserve tone; maintain structure |
| **Conservative** | 15-30% | Creative, persuasive | Keep all examples; remove obvious duplication only; preserve voice |
| **Custom** | Variable | User-defined | User specifies approach (e.g., "keep code, compress prose") |


***

## Compression Algorithm Library

### Universal Techniques (All Strategies)

**Filler Word Removal:**

- Hedging: "basically", "actually", "essentially", "literally", "just", "really", "very", "quite", "rather", "somewhat"
- Meta: "as I mentioned", "let me explain", "it's worth noting", "keep in mind"
- Redundant intensifiers: "completely", "totally", "absolutely" (when not adding meaning)

**Phrase Substitutions:**


| Original | Compressed |
| :-- | :-- |
| "in order to" | "to" |
| "due to the fact that" | "because" |
| "at this point in time" | "now" |
| "with the exception of" | "except" |
| "plan ahead" | "plan" |
| "end result" | "result" |
| "past history" | "history" |

**Sentence Merging** (when adjacent sentences < 8 words and share topic):

- Conjunction: "X. Y." → "X and Y."
- Subordination: "X. Y." → "X, which Y."
- Colon: "X. Y." → "X: Y."

**Passive-to-Active Voice:**

- "Code was written by developer" → "Developer wrote code"
- "Errors can be detected by system" → "System detects errors"
- Exception: Keep passive if actor unknown ("Mistakes were made")

**Redundancy Elimination:**

- Semantic duplicates: Remove repeated concepts
- Phrase-level: Use substitution table above
- Concept repetition: Merge adjacent statements expressing same idea


### Ruthless-Specific Additions

- Remove all greetings/sign-offs
- Strip all examples unless critical to understanding
- Convert paragraphs to bullet points
- Abbreviate: "and" → "\&", "maximum" → "max", "example" → "ex."
- Remove transition phrases: "Furthermore", "Additionally", "Moreover"


### Balanced-Specific Additions

- Keep 1-2 highest-value examples only
- Preserve emojis if used strategically
- Maintain all section headers
- Keep one greeting/closing phrase


### Conservative-Specific Additions

- Preserve all examples and explanations
- Keep narrative structure intact
- Maintain style markers and voice
- Remove only obvious duplications

***

## Compression Metrics System

### Standard Metrics

```
Original: [X words] | [Y characters]
Compressed: [A words] | [B characters]
Reduction: [Z%] words | [W%] characters
Quality Score: [0-100]
```


### Advanced Metrics

**Information Preservation Score (0-1):**

- Extract key facts from original (entities, numbers, instructions)
- Verify all present in compressed version
- Score = facts_preserved / total_facts

**Readability Maintained (0-1):**

- Flesch Reading Ease: Original → Compressed
- Score = 1 - |original_ease - compressed_ease| / 100
- Flag if > 20-point decline

**Tone Consistency (0-1):**

- Count positive/negative sentiment markers
- Score = min(compressed_markers / original_markers, 1.0)
- Flag if tone shifts significantly

**Information Density (new metric):**

- Formula: key_concepts / word_count
- Display: "89% increase in information density"

**Quality Score (0-100):**

```
quality = (preservation × 0.4 + readability × 0.3 + tone × 0.2 + accuracy × 0.1) × 100
```

**Techniques Applied:**

- List top 3-5: "Removed 12 filler words, merged 8 phrases, converted 5 passive voice instances"

***

## Target Selection Algorithm

### Default: Last Response

- Identify last non-system agent message
- Exclude tool outputs, error messages
- Normalize markdown formatting and emojis before matching


### Explicit Range Matching

**Process:**

1. Extract first ~15 chars (after opening quote)
2. Extract last ~15 chars (before closing quote)
3. Search conversation (most recent first)
4. Normalize: Remove markdown, strip whitespace, handle special chars
5. Match with 90% fuzzy confidence threshold

**Confidence Levels:**

- 95-100%: Auto-proceed
- 85-94%: Show preview, auto-proceed after 3 seconds
- 70-84%: Show preview, require confirmation
- Below 70%: Show 3 best candidates, ask user to select

**Fallback if no match:**

- Try progressively shorter markers (remove last word iteratively)
- Try case-insensitive matching
- Try substring matching (first/last 10 words only)
- Show "Similar responses" ranked by edit distance


### Response Indexing

- `/compress #1` = last response
- `/compress #3` = 3rd-to-last response
- `/compress #3-5` = responses 3, 4, 5 to last
- `/compress last 3` = last 3 responses merged

***

## Workflow with UX Enhancements

### Step 1: Activation

```
User: /compress

Agent: 🔍 Compression Mode Activated

📌 Target: Last response (325 words)
🎯 Default strategy: Balanced (if set)

Choose strategy:
1️⃣ Ruthless (50-70% reduction)
2️⃣ Balanced (30-50% reduction)
3️⃣ Conservative (15-30% reduction)
4️⃣ Custom

Reply: [1-4] or describe custom approach
```


### Step 2: Preview \& Confirmation (NEW)

```
Agent: 📋 Compression Preview

Strategy: Balanced (targeting 30-50% reduction)
Est. output: ~160 words (from 325 words)

Preview first 80 words:
[Shows compressed preview...]

Proceed?
- ✅ Yes, compress full text
- 🔄 Try different strategy (1-4)
- 📝 Adjust approach
- ❌ Cancel
```


### Step 3: Deliver Compressed Content

```
## ✅ Compressed Content

[Compressed version]

---

## 📊 Metrics

Original: 325 words | 1,890 chars
Compressed: 168 words | 980 chars
Reduction: 48.3% | 48.1%

Quality Score: 94/100
Information Density: +87% denser
Readability: 72 → 68 (slight decrease, still clear)

Techniques Applied:
- Removed 18 filler words
- Merged 12 redundant phrases
- Converted 6 passive voice instances
- Eliminated 3 meta-commentary statements

Strategy Used: Balanced
```


### Step 4: Iterative Refinement Options (NEW)

```
### 🔄 Refinement Options

- `/compress more` → Try next aggressive level
- `/compress less` → Try next conservative level
- `/compress adjust="keep code, compress prose"` → Custom refinement
- `/restore` → Revert to original
```


***

## Post-Compression Validation (Automatic)

**Critical Element Preservation Checks:**

- ✅ All URLs preserved
- ✅ All code blocks unchanged
- ✅ All numbers exact
- ✅ Key instructions complete
- ✅ Headings intact
- ✅ Citations preserved

**Semantic Similarity:** Must be ≥85% (Conservative), ≥75% (Balanced), ≥65% (Ruthless)

**Readability Check:** Warn if Flesch score drops > 20 points

**Failure Handling:**

- Do NOT deliver if critical element lost
- Show error with specific issue
- Offer: "Try Conservative strategy? (yes/no)"
- If declined, show original with warning

***

## State Management \& Integration

### Mode Stack (Seamless Integration)

```
/optimize → /compress → Back to /optimize (state preserved)
/upsample → /compress → Back to /upsample (state preserved)

Compression does NOT affect:
- Task tracker state
- Active mode variables
- Session memory
```


### Framework Compatibility

| Framework | Status | Behavior |
| :-- | :-- | :-- |
| Lyra | ✅ Full | Pause optimization, compress, resume |
| Upsampling | ✅ Full | Compress deliverable, show metrics |
| Task Tracker | ✅ Full | Can compress descriptions only (auto-Conservative) |
| CLARITY | ✅ Full | Compress rephrased input |
| Base | ✅ Full | Default use case |

### Conflict Resolution

- Compression Mode temporarily supersedes active mode
- Previous mode state stored and restored
- Rollback on user cancel: `/cancel` pauses compression, restores previous mode

***

## Domain-Specific Presets (NEW)

### Command: `/compress domain=[preset]`

**Code Documentation:**

- Keep code verbatim; compress prose (Balanced)
- Preserve function signatures, error messages
- Keep setup/install detailed

**Legal/Compliance:**

- Force Conservative strategy
- Never compress definitions, requirements
- Preserve citations, clauses

**Creative Writing:**

- Preserve voice, metaphors, imagery
- Conservative on narrative
- Balanced on exposition

**Academic/Research:**

- Keep citations, methodology, results
- Compress literature review (Balanced)

**Business/Marketing:**

- Preserve CTAs, key messages, statistics
- Compress background (Balanced)

**Technical API:**

- Ruthless strategy + code preservation
- Abbreviations allowed
- Parameter lists unchanged

***

## Batch Compression \& Advanced Features (NEW)

### Batch Operations

- `/compress last 3` → Compress 3 responses individually OR merged
- `/compress all after "milestone"` → Compress everything after marker
- `/compress conversation` → Create full conversation summary

**Output Options:**

- Individual: Each response separate + combined metrics
- Merged: Coherent summary document with aggregated metrics


### Strategy Preferences (NEW)

- `/compress set-default balanced` → Auto-apply unless overridden
- `/compress reset-default` → Return to prompting


### Content Type Examples (NEW)

Included in extended documentation:

- Technical documentation (450 words) → All 4 strategies
- Code-heavy response (850 words) → All 4 strategies
- List-based instructions (380 words) → All 4 strategies

***

## Error Handling (User-Friendly)

**Format:**

```
[Icon] Problem
  
💡 Why: [Specific reason]
🔧 Fix: [Concrete actions]
📋 Alternatives: [Options]
```


### Common Errors

| Error | Recovery |
| :-- | :-- |
| No target found | "Nothing to compress yet. Send message first, then `/compress`" |
| Ambiguous range | Show candidates, ask user to select (\#1-3) |
| Text not found | Suggest longer snippets; show last 5 responses; offer `/compress alone` |
| Content too short | Warn (< 30 words); ask to proceed anyway |
| Critical element lost | Abort compression; flag specific element; suggest Conservative |


***

## Session Memory \& Restore

### `/restore` Command

```
Purpose: Show original uncompressed text

Behavior:
- Max 3 restore points (FIFO queue)
- Available this session only
- Shows: original text + timestamp + reduction metrics

Output:
📄 Original Text Restored
[Original uncompressed text]

---
💾 Timestamp: [When compressed]
📊 Was: 325 words → 168 words (48% reduction)
🔄 Options: /compress [other strategies] | /compress more | /compress less
```


***

## Performance \& Implementation Tiers

### Tier 1: Basic (Rule-Based)

**Minimum viable:** Pattern matching + filler removal + word count

### Tier 2: Intermediate (Recommended - Modern LLMs)

**Add:** Sentence parsing, voice detection, embeddings-based similarity, fuzzy matching

## Prohibited Compressions \& Safeguards

**Never compress without custom allowance:**

- Code blocks, formulas, URLs, citations, command syntax, schema definitions, error troubleshooting, legal/compliance text

**Auto-checks before delivery:**

1. Key facts present?
2. Critical instructions preserved?
3. Technical terms unchanged?
4. Links/citations intact?
5. Code blocks safe?

***

## Implementation Checklist

- [ ] Trigger detection (`/compress`, `/compress #N`, `/compress "text"`)
- [ ] All 4 strategies + algorithm library
- [ ] Text range parsing with normalization + fuzzy matching
- [ ] Metrics calculation (standard + advanced)
- [ ] Preview + confirmation workflow
- [ ] Validation protocol (automatic pre-delivery checks)
- [ ] Domain presets (6 types)
- [ ] Batch operations (`/compress last 3`, `/compress all after`)
- [ ] `/restore` with session memory
- [ ] State management (mode stack)
- [ ] Iterative refinement (`/compress more`, `/compress less`, `/compress adjust`)
- [ ] User-friendly error messages
- [ ] Performance monitoring
- [ ] Framework integration tested

***

## Quick Reference

```
SYNTAX:
  /compress [strategy] [range|#N|"text"|domain=X|custom="..."]

STRATEGIES:
  ruthless | balanced | conservative | custom

EXAMPLES:
  /compress                                    (Last response, prompt strategy)
  /compress balanced                           (Direct application)
  /compress #3                                 (3rd-to-last response)
  /compress "start...end"                      (Text range)
  /compress domain=code                        (Domain preset)
  /compress custom="keep code, compress prose" (Custom rules)
  /compress last 3                             (Batch)
  /compress set-default balanced               (Session preference)

REFINEMENT:
  /compress more | /compress less | /compress adjust="..." | /restore

METRICS SHOWN:
  Word/char reduction % | Quality score | Info density | Techniques | Readability delta
```
## Original Requirements Map (Addressed)

✅ **Command:** `/compress` (all variants)
✅ **Let user decide:** Strategy selection + `set-default` + `custom`
✅ **Output format:** Compressed text + metrics (word %, techniques, quality score)
✅ **Main instructions:** Auto-targets last response or user-specified range
✅ **Compression strategies:** 4 standard + custom
✅ **Target selection:** Last response + text range + response indexing

**END OF `/compress` COMMAND SPECIFICATION v2.0**
