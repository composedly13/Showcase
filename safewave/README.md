# <img src="images/logo.png" width="48" align="absmiddle" alt="SafeWave logo"> SafeWave

<img src="images/badge-silver.png" width="20" align="absmiddle" alt=""> **Silver Award**, Hanshin AI·SW Festival 2026 (capstone design)<br>
<img src="images/badge-gold.png" width="20" align="absmiddle" alt=""> **Gold Award**, student paper contest, DCS Fall Conference 2026<br>
<img src="images/badge-bronze.png" width="20" align="absmiddle" alt=""> **Bronze Award**, student paper contest, DCS Summer Conference 2026

**Notices a fall at home without a camera or anything to wear.** Five small Wi-Fi boards feel the movement, a microphone
hears the impact or a call for help, and a language model judges the situation before the caregiver's app is alerted.

- **47 of 50** falls acted out in a real home were caught by the sound model.
- **3,361 parameters:** the Wi-Fi model is small enough to run on the ESP32-S3 board itself, in 15 ms.
- **About 1 second** from a call for help to the alert, with a laptop GPU.

## How it works

![From the sensors to the caregiver](images/system.png)

No single signal decides. The three scores are added, and the language model is called only when the sum reaches 0.6 or
when someone asks for help.

## What we measured

| Part | Result |
|---|---|
| Wi-Fi fall model | ROC-AUC 0.948 per clip, on two people left out of training (public WiFall data) |
| Sound model | 47 of 50 acted falls; 4.03 false detections per hour of household sound |
| Speech model | 92.16% of keywords recognised |
| Language model | matched the rule-based risk level in 96 of 98 synthetic cases |

**The limit was the small computer.** On a Raspberry Pi 5 each of the three sound and language models needed 6 to 11
seconds, and continuous sound delayed the response to a call for help by more than a minute. Making the system light enough is the next step.

## About this work

- **Papers:** T. Kim, J. Roh, M. So, D. Lee and Y. Lee, 「독거 노인 낙상 감지 시스템 구현을 위한 Wi-Fi CSI · 음향 도메인의
  멀티모달과 LLM 융합 판단 성능 평가」, DCS Fall Conference 2026, pp. 323-324; design paper, first author M. So, DCS Summer
  Conference 2026, pp. 740-742.
- **Team:** Taeyoun Kim, Jinsan Roh, Minseob So and Daegyeong Lee, advised by Yangsun Lee.
- **Taeyoun Kim's part:** board firmware, Wi-Fi recording, the Wi-Fi fall model and first author of the fall paper.
- **Built with:** ESP32-S3, Raspberry Pi 5, TensorFlow Lite Micro, ONNX, llama.cpp.
- **Code and recordings:** private until the journal paper is published. Contact: [composedly13@hs.ac.kr](mailto:composedly13@hs.ac.kr)

© 2026 Taeyoun Kim, Jinsan Roh, Minseob So, Daegyeong Lee and Yangsun Lee. All rights reserved.

## 한국어 요약

카메라나 착용 기기 없이 집 안의 낙상을 알아차리는 시스템입니다. 와이파이 보드 5대가 움직임을, 마이크가 충격음과 구조 요청을
감지하고, 언어 모델이 상황을 종합 판단해 보호자 앱에 알립니다. 실제 주거 공간에서 재현한 낙상 50회 중 47회를 소리 모델이
감지했습니다. 라즈베리파이 5에서는 모델마다 6~11초가 걸려 경량화가 과제로 남았습니다. 캡스톤디자인 프로젝트로 한신 AI·SW
페스티벌 은상, 한국디지털콘텐츠학회 추계 금상과 하계 동상을 받았습니다.
