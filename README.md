# IoT TLM MiniLM-L6

MiniLM-L6 기반 IoT 명령 이해용 Tiny Language Model 실험 요약입니다.
이 저장소는 모델 구조와 성능 요약만 공개하며, 학습 데이터셋과 fine-tuned checkpoint는 포함하지 않습니다.

## Overview

```text
User utterance
  -> MiniLM-L6 encoder
  -> intent classification head
  -> BIO slot tagging head + CRF decoder
  -> structured IoT command understanding result
```

이 모델은 짧은 IoT 음성 명령을 대상으로 다음 두 작업을 함께 수행하도록 학습했습니다.

- Intent classification: 사용자의 명령 의도를 분류
- Slot filling: 명령에 필요한 device, location, time, value 등 slot span 추출

## Public Release Scope

이 공개 저장소에 포함하는 내용:

- 모델 개요
- 공개 가능한 성능 요약
- 입출력 schema 예시
- 공개하지 않는 산출물 범위

이 공개 저장소에 포함하지 않는 내용:

- 학습 데이터셋 원문
- 검증/테스트 데이터셋 원문
- fine-tuned `.pt` checkpoint
- 학습 노트북
- 데이터 생성 또는 정제 과정의 세부 절차
- 논문용 ablation, prompt, curation note

## Model Summary

```text
Base model: nreimers/MiniLM-L6-H384-uncased
Parameter count: about 22.8M
Task: IoT command understanding
Architecture: MiniLM encoder + intent head + BIO slot head + CRF decoder
Max sequence length: 64
Output: intent, confidence, slot spans
```

## Training Data Summary

학습 데이터는 IoT 명령 utterance와 intent/slot annotation으로 구성된 내부 데이터셋입니다.
공개 범위에서는 데이터셋 원문, 생성 방식, 정제 기준, split 파일을 제공하지 않습니다.

공개 가능한 수준의 설명은 다음과 같습니다.

- Domain: smart home / IoT command understanding
- Input: short natural-language command utterances
- Labels: intent label and BIO-style slot annotations
- Training type: supervised fine-tuning

## Training Method

학습 방식은 일반적인 multi-task supervised fine-tuning입니다.

- Shared encoder: MiniLM-L6
- Intent branch: sentence-level classification
- Slot branch: token-level BIO tagging
- Slot decoding: CRF
- Objective: intent loss와 slot loss의 weighted sum

공개 가능한 학습 설정:

```text
Stage 1
- intent loss weight: 0.6
- slot loss weight: 0.4
- learning rate: 3e-5
- max sequence length: 64

Stage 2
- intent loss weight: 0.5
- slot loss weight: 0.5
- learning rate: 1e-5
- max sequence length: 64
```

위 설정은 재현을 위한 전체 레시피가 아니라, 모델이 어떤 방식으로 학습되었는지 이해하기 위한 요약입니다.

## Internal Evaluation

아래 지표는 내부 held-out split에서 측정한 aggregate 결과입니다.
데이터셋과 checkpoint를 공개하지 않기 때문에, 이 저장소만으로 완전 재현 가능한 수치는 아닙니다.

```text
Intent accuracy: 97.8%
Intent F1: 97.8%
Slot F1: 97.8%
Slot F1 without O label: 96.2%
```

## Output Schema

```json
{
  "text": "turn on the living room light",
  "intent": "TURN_ON_LIGHT",
  "confidence": 0.98,
  "slots": [
    {
      "slot_type": "location_name",
      "slot_value": "living room"
    },
    {
      "slot_type": "device_type",
      "slot_value": "light"
    }
  ]
}
```

## Repository Boundary

This repository is a public summary of the MiniLM-L6 IoT TLM experiment.
It is not a full training release and does not include model weights or datasets.
