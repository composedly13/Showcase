# <img src="images/logo.png" width="48" align="absmiddle" alt="TokenRobber logo"> TokenRobber

<img src="images/badge-sponsor.png" width="20" align="absmiddle" alt=""> **Sponsor Award (Team Sparta)**, AI·SW Digital Competition 2026, AI track. 9th of 269 teams.

**An AI coding agent reads files, searches, edits and runs tests. Which of 14 actions will it take next?** The model had
to answer within 1 GB of files and 10 minutes, so a large language model does not fit. This page is about my line of
experiments: teaching a small model, Qwen3-0.6B, with the judgment of larger ones (knowledge distillation).

- **0.7779 to 0.7882:** public score (macro-F1) after changing the teacher from HyperCLOVA X 1.5B to Gemma or Llama.
- **+0.0174:** gain over training without a teacher in a rerun in December 2026 (95% interval 0.0119 to 0.0231).

## How it works

A large teacher gives a chance for every action, not only the right one. The small student learns from that answer and
from the true label together, and is then stored with 8-bit weights.

![From teacher to small student](images/method.png)

## Which teacher is best?

| Teacher | Public score |
|---|---:|
| HyperCLOVA X 1.5B | 0.7779 |
| Llama 3.1 8B | **0.7882** |
| Gemma 4 12B | **0.7882** |

Gemma and Llama ended at the same score. The team's final submission scored 0.7977 with another student model.

## Does a teacher help at all?

I trained the student again in December 2026 on about 80% of the sessions and scored it on the other 14,001 samples.

| Student | Macro-F1 |
|---|---:|
| No teacher | 0.7639 |
| With the Gemma teacher | **0.7813** |

Each score is one training run. This teacher had also seen the scoring sessions, so the real gain may be smaller; a test
with teachers that never saw them comes next.

## About this work

- **Team TokenRobber (토큰강도):** Taeyoun Kim, Jinsan Roh, Junhyeon Lim and Wonju Mok.
- **Taeyoun Kim's part:** the Qwen3-0.6B distillation experiments, the presentation slides and the poster.
- **Built with:** PyTorch, Transformers, INT8.
- **Not included:** competition data, code and model files. Contact: [composedly13@hs.ac.kr](mailto:composedly13@hs.ac.kr)

© 2026 Taeyoun Kim. All rights reserved.

## 한국어 요약

AI 코딩 도구가 다음에 할 행동을 14가지 중에서 맞히는 대회였습니다. 파일 1 GB와 실행 10분이라는 제한 때문에 큰 모델을 쓸 수
없어, 큰 모델의 판단을 작은 Qwen3-0.6B에 옮겨 가르치는 실험을 맡았습니다. 가르치는 모델을 HyperCLOVA X 1.5B에서 Gemma나
Llama로 바꾸자 공개 점수가 0.7779에서 0.7882로 올랐습니다. 2026 AI·SW중심대학 디지털 경진대회 AI부문에서 팀 토큰강도로
후원기업상(팀스파르타)을 받았습니다. 팀의 최종 제출 모델은 이 모델이 아닙니다.
