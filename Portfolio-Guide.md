# 성균관대학교 멀티모달 AI 챌린지 · 설계와 검증

## 데이터 구조

샘플 ID와 입력 → 모델 원문 → 상세 CSV와 제출 CSV. 이 그림은 기능을 설명하는 논리 데이터 구조입니다.

```mermaid
flowchart LR
    N0["샘플 ID와 입력"] --> N1["모델 원문"] --> N2["상세 CSV와 제출 CSV"]
```

## 데이터 흐름

```mermaid
flowchart LR
    N0["이미지와 문맥"] --> N1["프롬프트"] --> N2["모델 응답"] --> N3["레이블 CSV"]
```

추론 원문은 분석용 상세 CSV에, 샘플 ID와 레이블은 제출 CSV에 나눠 저장합니다. 두 출력을 비교하면 답을 고른 근거와 형식 오류를 분리해 볼 수 있습니다.

## 어디서 확인할 수 있나

| 단계 | 구현·기록 |
|---|---|
| 프롬프트 | [src/prompt.py](https://github.com/jinsan02/26_06_monthly_dacon/blob/c49b6f6edf4c7ba6d7dffa35f3652d29bd3dee62/src/prompt.py) |
| 모델 추론 | [src/infer_qwen.py](https://github.com/jinsan02/26_06_monthly_dacon/blob/c49b6f6edf4c7ba6d7dffa35f3652d29bd3dee62/src/infer_qwen.py) |
| 제출 형식 검사 | [scripts/check_submission.py](https://github.com/jinsan02/26_06_monthly_dacon/blob/c49b6f6edf4c7ba6d7dffa35f3652d29bd3dee62/scripts/check_submission.py) |

## 검증 결과와 범위

시각·문맥 근거를 먼저 읽는 v2는 0.8063, Unknown 우선 v3는 0.7750이었습니다. 최종 59위/263팀입니다.

[기존 상세 문서](https://github.com/jinsan02/26_06_monthly_dacon/blob/c49b6f6edf4c7ba6d7dffa35f3652d29bd3dee62/README.md)

## 결과를 다시 확인하는 방법

상세 CSV에서 원문 응답을 읽고 제출 CSV의 레이블을 같은 sample_id로 대조합니다. Unknown을 먼저 고르는 규칙이 실제로 더 나았는지는 프롬프트별 점수로 확인합니다.
