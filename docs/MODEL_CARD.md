# Model Card: MiniLM-L6 IoT TLM

## Model Details

```text
Model family: MiniLM
Base checkpoint: nreimers/MiniLM-L6-H384-uncased
Approximate parameters: 22.8M
Task: IoT command understanding
Language scope: English IoT-style command utterances
Release type: summary only
```

The fine-tuned checkpoint is not publicly released in this repository.

## Intended Use

This TLM is intended for lightweight IoT command understanding, where a short command utterance is converted into:

- one intent label
- slot spans needed by downstream IoT command execution logic
- a confidence score

## Architecture

```text
MiniLM-L6 encoder
  ├─ intent classification head
  └─ token classification head
       └─ CRF decoder for BIO slot labels
```

## Training Summary

The model was trained with supervised fine-tuning on an internal IoT command dataset.
Each example contains a command utterance, an intent label, and slot annotations.

Only a high-level training summary is disclosed:

- multi-task fine-tuning
- intent classification loss
- slot tagging loss
- CRF-based slot decoding
- max sequence length 64

Loss weights used in the internal run:

```text
Stage 1: intent 0.6 / slot 0.4
Stage 2: intent 0.5 / slot 0.5
```

## Evaluation Summary

Internal held-out evaluation:

```text
Intent accuracy: 97.8%
Intent F1: 97.8%
Slot F1: 97.8%
Slot F1 without O label: 96.2%
```

These are aggregate internal metrics. The dataset and checkpoint are not included, so the exact numbers are not reproducible from this public repository alone.

## Non-Release Items

The following artifacts are intentionally excluded:

- training dataset
- validation/test dataset
- fine-tuned model checkpoint
- training notebooks
- prompt and curation notes
- paper-specific ablation details

## Limitations

- The model is trained for IoT command-style utterances, not open-domain conversation.
- Public release does not include weights, so this repository is documentation-oriented.
- Metrics should be interpreted as internal evaluation results, not benchmark claims.
