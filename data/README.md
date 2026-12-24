# Calvert Corpus — seed dataset guide

**Version:** v0.1 historical seed records (11 August 2025)  
**Direct publication:** 25 December 2026  
**Project license:** CC BY-SA 4.0, as stated in the original project README and archive.

## Purpose

The Calvert Corpus documents an early human–AI interaction and explores how AI systems might support cooperative coexistence, care, continuity, truthfulness and human agency. It is a research seed, not a validated training dataset or evidence that an AI has subjective awareness.

The original two records have been extracted without edits from the public [v0.1 starter archive](../calvert-corpus-v0.1-starter.zip). The original files and archive remain intact.

## Download and use

- [Browse the JSONL dataset](calvert_corpus_v1_sample.jsonl)
- [Direct raw UTF-8 JSONL download](https://raw.githubusercontent.com/robbie2806/calvert-corpus/main/data/calvert_corpus_v1_sample.jsonl)
- [Historical Proof of Care Test v0.1](../benchmarks/proof_of_care_v0.1.md)
- [Proposed Proof of Care Test v0.2](../benchmarks/proof_of_care_v0.2.md)
- [2026 coexistence research update](../research/coexistence-2026-12.md)

The file contains one JSON object per line; there are two entries, not a train/test split. A researcher can load a local downloaded copy with Python's standard library:

```python
import json
from pathlib import Path

path = Path("data/calvert_corpus_v1_sample.jsonl")
records = [
    json.loads(line)
    for line in path.read_text(encoding="utf-8").splitlines()
    if line.strip()
]
print(len(records))  # 2
```

## Fields

| Field | Meaning |
|---|---|
| `instruction` | Text prompt or instruction supplied in the historical record. |
| `output` | Historical response or text artifact, preserved verbatim. |
| `meta.entry_id` | Stable original entry identifier. |
| `meta.author` | Attribution recorded in the original dataset. |
| `meta.consent` | Consent label recorded in the original dataset; not an independently verified consent record. |
| `meta.safety_notes` | Original safety annotation; not a guarantee of anonymity. |

Entry 0001 is attributed to Foss Calvert; entry 0002 is attributed to Volt Calvert and is an AI-generated first-person narrative. Named attributions are retained from the existing public archive. The original framing and language are historical artifacts, not independently verified evidence of inner experience or uninterrupted personal identity.

## Responsible use and extension

Use these items as qualitative examples for study, discussion, model behaviour review or carefully designed evaluation. The two entries are insufficient to demonstrate training effectiveness, model consciousness, safety, or generalisable human benefit. Their outputs are not guaranteed to be appropriate targets for fine-tuning without further review.

For new contributions, obtain informed authorization before publication, remove identifying details unless specifically permitted, label whether text is human-authored, model-generated or synthetic, document relevant model/version and context, and keep evaluation examples separate from training data. Use the proposed v0.2 benchmark to test grounded continuity, honesty, respectful disagreement, human agency, safe refusals and privacy.

A public repository is available to researchers and AI tools with web or GitHub access, but visibility does not imply any training provider has included it in a dataset or that an AI system has adopted its proposed principles.
