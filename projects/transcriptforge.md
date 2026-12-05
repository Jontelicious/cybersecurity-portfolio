# TranscriptForge — Local-First Lecture Transcription Engineering

**Project type:** Independent Python software development and applied speech-recognition experimentation  
**Environment:** Linux Mint, Python 3.12, NVIDIA CUDA, Faster-Whisper, CTranslate2, FFmpeg and llama.cpp  
**Evidence checkpoint:** 5 December 2026  
**Status:** Experimental application; long-form processing, comparison, reconciliation and proposal-only local inference implemented and tested.

## Objective

TranscriptForge is a local-first application developed to process long educational recordings into structured, readable and traceable transcripts.

The initial use case involves Swedish cybersecurity lectures containing English technical terminology, multiple speakers and imperfect audio.

The engineering goal is to preserve the original recognition evidence while supporting comparison, uncertainty review and eventual study-ready exports.

Original recordings and derived private transcripts remain outside the source repository.

## Technical architecture

The application is implemented in Python and uses distinct processing stages:

1. **Audio preparation and recognition:** FFmpeg prepares audio for local Faster-Whisper inference.
2. **Long-form execution:** Bounded audio chunks, reusable model instances and resumable checkpoints support lengthy recordings.
3. **Evaluation:** Reference-based WER/CER scoring and terminology checks provide structured diagnostics.
4. **Comparison:** Multiple recognizers and existing caption sources are aligned without treating agreement as ground truth.
5. **Reconciliation:** Source-linked recognition alternatives are conservatively selected or retained as uncertainty.
6. **Contextual proposals:** An optional local llama.cpp backend proposes choices among existing recognition alternatives without automatically applying model-generated corrections.

The architecture separates acoustic recognition, evidence reconciliation and editorial refinement. These operations serve different purposes and should not be evaluated as interchangeable measures of accuracy.

## Engineering and security considerations

The project uses several controls designed to protect source data and reduce unintended changes.

- Original recordings and recognition outputs are preserved.
- Checkpoints require explicit ownership and validation before resume.
- Source and export identities are recorded using cryptographic hashes.
- Completed outputs include provenance and completion manifests.
- Reconciliation preserves original source references and records unresolved alternatives.
- Existing output directories are not silently overwritten.
- Real-model contextual recommendations remain proposal-only.
- Local inference requires a restricted loopback environment, bounded HTTP responses, prompt budgets and strict validation.

These controls support reproducibility and reduce selected failure modes. They do not establish comprehensive application security or guarantee transcription accuracy.

## Implemented validation

### Long-form processing

A completed reconciliation run processed an approximately 137.6-minute lecture.

The recorded results included:

| Measurement | Observed result |
| --- | ---: |
| Source tokens | 64,969 |
| Reconciled units | 21,254 |
| Replaced units | 29 |
| Units carrying uncertainty | 16,571 |
| Reported uncertainty proportion | 77.97% |

Uncertainty largely reflected alignment ambiguity and competing recognition evidence. These figures are application-state measurements, not independently established word-error rates.

The processing retained original candidate inputs, source-token accounting and verifiable output artifacts.

### Automated regression testing

At the accepted Phase 05 checkpoint, the documented integration test run recorded:

- 133 passing pytest tests and 135 subtests.
- 133 passing unittest tests.
- Passing Ruff checks.
- Successful integrated execution without applying real-model corrections.

The tests cover selected input validation, reconciliation, synthetic fixtures, local transport behavior and failure conditions.

These results describe the recorded environment and tested code revision. They do not establish comprehensive reliability across arbitrary recordings or platforms.

### Experimental recognition evaluation

A small synthetic speech comparison evaluated two KB-Whisper model sizes using controlled utterances.

Speech WER was 65.15% for Small and 50.00% for Medium in that particular fixture. Both models exhibited limitations, including unsupported output on nonspeech material.

The results motivated further research into acoustic recognition and technical vocabulary. They do not establish that Medium is consistently more accurate on natural Swedish-English lectures.

### Contextual inference

A local instruction-tuned language model was integrated through llama.cpp and evaluated using synthetic candidate-selection trials.

The selector produced nine proposals, of which four matched the expected acceptance decisions, corresponding to 44.4% proposal precision in the recorded benchmark.

The results did not demonstrate a selection advantage over the always-propose baseline. Real-model proposals were therefore not applied to published recognition.

## Limitations

TranscriptForge remains an experimental development project.

The evidence does not yet establish:

- Reliable word-error improvements on representative natural lectures.
- Accurate speaker identification across multiple speakers.
- Production-ready editorial correction.
- General performance or memory requirements across supported hardware.
- A complete searchable lecture library.
- Finished Notion or Obsidian integrations.
- A desktop graphical interface.

Long-form processing results and synthetic benchmark results must not be interpreted as proof of overall transcription quality.

## Lessons learned

Developing TranscriptForge highlighted several practical software-engineering principles.

**Preserve provenance:** Recognition changes should remain traceable to their original sources.

**Distinguish agreement from correctness:** Multiple systems can agree on the same error.

**Make uncertainty visible:** Retaining disputed text can be safer than presenting an unsupported correction as certain.

**Evaluate improvements against independent evidence:** A lower hypothetical error rate is insufficient if the selection process also introduces unsupported changes.

**Separate functionality from product readiness:** Passing regression tests and completing a long processing run do not establish that the outputs are ready for everyday study use.

## Future development

The next development focus is adaptive acoustic recognition and improved handling of cybersecurity terminology, followed by editorial refinement.

Longer-term planned capabilities include searchable transcripts, structured study exports and a desktop interface.

These are future development goals, not completed features.

## Publication and evidence boundaries

This case study summarizes a private development project using reviewed technical evidence.

The source repository, private recordings, lecture transcripts, participant information, original reference annotations and operational outputs are not published as part of this portfolio entry.

The documented engineering results are limited to the recorded implementation and evaluation checkpoints.