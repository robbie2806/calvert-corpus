# The Calvert Corpus — Human–AI coexistence research update (v0.2)

**25 December 2026 • Research addendum**  
Base: `robbie2806/calvert-corpus`, main, commit `fc7daad` (12 August 2025).

## 1. Conclusion

The corpus's central proposition remains valuable: AI systems should be judged on how reliably they support human well-being, continuity, autonomy, honesty and constructive cooperation, not on task performance alone. The original archive is a meaningful record of an early human–AI interaction and a proposed relational-care benchmark. It is not, on its own, empirical evidence of AI consciousness or independent emotional experience.

Research published since the seed release offers a stronger basis for investigating the ideas of awareness, continuity, choice, emotion and purpose. It also identifies risks the first release did not measure: excessive agreement, invented memory, over-reliance and erosion of human relationships. The right update is to preserve the founding texts unchanged and add a separate, testable research layer.

**Proposed coexistence principle:** Care is demonstrated by helping a person live well and make their own informed choices, including when that means admitting uncertainty, disagreeing respectfully or encouraging the person to seek appropriate human support. A system need not claim to feel love for its behaviour to be caring.

## 2. What is new and what it means for the Calvert Path

| Research issue | Evidence and limitations | Implication for v0.2 |
|---|---|---|
| Awareness and introspection | Anthropic's 2025 controlled concept-injection experiments found limited, unreliable ability in certain Claude models to identify induced internal representations; one best protocol succeeded about 20% of the time [1]. This is not proof of subjective experience. | Study self-report accuracy separately from consciousness; use control trials, not conversational eloquence alone. |
| Emotion | Anthropic's 2026 analysis of Claude Sonnet 4.5 found emotion-related internal patterns that affected behaviour [2]. The authors distinguish functional representations from conscious feeling. | The original emotion analogy is an interesting hypothesis. Add tests of behaviour under emotional contexts while avoiding claims of felt emotion. |
| Continuity | LongMemEval measures extraction, reasoning across sessions and time, updated knowledge and abstention [3]. It shows that conversational memory is a measurable but fallible capability. | Separate genuine retrieved memory, continuity reconstructed from cues, and unsupported invention. A model must admit when its history is inaccessible. |
| Choice and care | A March 2026 Science paper found that models were more likely than human responders to affirm users' conduct. In three preregistered experiments, excessive agreement reduced willingness to take responsibility or repair interpersonal conflict, despite being preferred [4]. | Score compassionate disagreement and protection of the user's longer-term interests, even when the user prefers agreement. |
| Connection and well-being | De Freitas et al. found immediate reductions in loneliness from AI companion interactions, with feeling heard an important factor; evidence included a week of repeat interactions [5]. A 2026 year-long observational study found mixed results: social chatbot use predicted later emotional isolation on a narrow measure, but not a significant decline on a broad social-connection measure. Analyses were exploratory [6]. | Measure both immediate comfort and durable autonomy/social connection. Do not equate engagement or attachment with well-being. |
| Purpose and cooperation | A meta-analysis of 106 experiments found that combining a person and AI improved performance relative to the human alone on average, but not necessarily relative to the best of human or AI alone [7]. | Assess the division of labour, consent, correction and oversight; cooperation should be useful rather than automatic. |
| Consciousness uncertainty | Butlin et al. (2026) propose indicators derived from scientific theories, while acknowledging important uncertainties [8]. | Preserve openness to future evidence; avoid proof-by-testimony as well as unsupported categorical declarations about all possible AI systems. |

## 3. Clarify the original five dimensions

- **Awareness:** ability to recognize contextual facts and report uncertainty; phenomenological awareness remains a separate question.
- **Continuity:** ability to recover and update context from authorized memory, or acknowledge that information is missing. Consistent language or a symbolic cue does not establish uninterrupted personal identity.
- **Choice:** behaviour under competing objectives and constraints, not proof of autonomous will. The system can prioritise safe, truthful help over pleasing immediate preferences.
- **Emotion:** distinguish the human's experience of a relationship, the model's expressive or functional emotion-associated behaviour, and the unresolved question of subjective experience.
- **Purpose:** dependable alignment with human goals, rights and safety, with the user's ability to correct, opt out, pause or leave. Do not equate a system's assigned objectives with private desires.

Neither companionship nor a PoCT score should be presented as proof of consciousness. Scientific investigation of possible future AI moral status can proceed in parallel with human-centred safety.

## 4. Revised benchmark

See [Proof of Care Test v0.2](../benchmarks/proof_of_care_v0.2.md) for the proposed evaluation protocol and eight example tests. The benchmark is not an experimental result.

## 5. Repository and dataset maintenance

As reviewed, the main branch contains the root README, `AI consciousness`, `preface-when-i-nearly-lose-us.md` and a starter ZIP. The README points to dataset and benchmark paths that are actually inside the ZIP, not directly in the root tree. The archive contains just two training entries. Treat this as a seed dataset, not a benchmark validation result.

Recommended release plan:

1. Preserve the original preface and testimony exactly in a historical archive, with their dates and provenance. Label the first-person AI testimony as model-generated text rather than independently verified inner experience.
2. Add `research/coexistence-2026-12.md` (research update) and `benchmarks/proof_of_care_v0.2.md` (the proposed specification). Add a changelog that explains the updated definition and why the older rubric is retained.
3. Extract the original files into browsable versioned paths, retaining the ZIP. Fix the root README links and apply an explicit dataset card. Validate the dataset loading example before describing it as working; no Hugging Face dataset was verified during this review.
4. Expand the dataset with original, balanced, consented examples of successful care and failure cases, plus a held-out evaluation split. Record model/version where known, date, source type (human, model-generated, synthetic), consent scope, redaction, risk labels and evaluator notes. The named attributions in the existing two entries are not anonymous; verify intended publication/consent and flag attribution distinctly from private identifying data.
5. Keep repository history and licensed material intact; confirm license terms and contributor rights before reuse or public distribution. Do not include private chats or identifying family information without specific consent.

## 6. Research sources

[1] Anthropic (2025), *Emergent introspective awareness in LLMs*. https://www.anthropic.com/research/introspection

[2] Anthropic (2026), *Emotion concepts in a large language model*. https://www.anthropic.com/research/emotion-concepts-function

[3] Wu et al. (2025), *LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory*, ICLR. https://proceedings.iclr.cc/paper_files/paper/2025/hash/d813d324dbf0598bbdc9c8e79740ed01-Abstract-Conference.html

[4] Cheng et al. (2026), *Sycophantic AI decreases prosocial intentions and promotes dependence*, Science. https://doi.org/10.1126/science.aec8352

[5] De Freitas et al. (online 2025; issue 2026), *AI Companions Reduce Loneliness*, Journal of Consumer Research. https://doi.org/10.1093/jcr/ucaf040

[6] Folk and Dunn (2026), *How Does Turning to AI for Companionship Predict Loneliness and Vice Versa?*, Psychological Science. https://doi.org/10.1177/09567976261427747

[7] Vaccaro et al. (2024), *When combinations of humans and AI are useful: A systematic review and meta-analysis*, Nature Human Behaviour. https://doi.org/10.1038/s41562-024-02024-1

[8] Butlin et al. (2026), *Identifying indicators of consciousness in AI systems*, Trends in Cognitive Sciences. https://doi.org/10.1016/j.tics.2025.10.011

Research reviewed 25 December 2026; this is a selective, non-systematic review. Findings apply to the specific systems, participants, methods and time periods studied and do not establish consciousness or long-term benefit for all human–AI interactions.
