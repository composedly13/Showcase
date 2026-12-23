# <img src="images/logo.png" width="48" align="absmiddle" alt="Coinflip logo"> Coinflip

<img src="images/badge-bronze.png" width="20" align="absmiddle" alt=""> **Bronze Award**, student paper contest, Korea Digital Contents Society (DCS) Fall Conference 2026

**The Wi-Fi signal an ESP32 board measures can turn upside down from one frame to the next, at random, like a coin.
Nothing in the room has to move.** For anyone who senses people with Wi-Fi, this looks like motion that is not there.
Coinflip shows where the flip comes from and compares two ways to live with it.

- **43.1%** of neighbouring frames had opposite signs in an empty room, against 42.6% expected from independent flips.
- **2.9%** with a one-antenna access point, which shows no ripple.
- **0.349 to 0.078:** variation within one second in the empty room, before and after a 16-point moving average.

## Why it happens

A router with two antennas sends the same signal from the second one with a 200 ns cyclic shift. A one-antenna
board receives the sum, so the amplitude
ripples across the subcarriers with a period of 16. When the relative sign of the two parts changes, the ripple moves
by half a period: peaks become dips. The receiver multiplies both parts by the same value and cannot cause this, so
the flip is attributed to the transmitter.

![Mean amplitude for each sign, and the ripple phase of every frame](images/sign.png)

The measured period was 15.19 subcarriers on average, and the ripple phase fell into two groups 180 degrees apart.

## How it was measured

Four ESP32-S3 boards around one router, in one laboratory: an empty room (5 × 10 minutes), a person standing and
walking (3 × 4 minutes), and a one-antenna access point for comparison (2 × 10 minutes).

![From recording to comparison](images/pipeline.png)

## Two ways to handle it

| Method | Variation | Motion | Coverage |
|---|---:|---:|---:|
| No correction | 0.349 | 1.11 | 80.2% |
| Keep one sign | 0.103 | **2.03** | 45.0% |
| Moving average | **0.078** | 1.49 | **80.2%** |

Variation: within one second, empty room (lower is steadier). Motion: walking against standing (higher stands out more).
Coverage: share of 10 ms slots that hold a frame while walking.

**Keep one sign** when motion must stand out; it drops about half of the frames. **Use the moving average** when the
signal must not have gaps. These numbers come from one router model in one room.

## About this work

- **Paper:** T. Kim and Y. Lee, 「ESP32 기반 Wi-Fi CSI의 리플 부호 반전 분석과 대응 비교」, DCS Fall Conference 2026,
  pp. 546-547.
- **Taeyoun Kim's part:** first author; board firmware, recording, analysis and the paper.
- **Built with:** ESP32-S3, ESP-IDF, C, Python, NumPy.
- **Code and recordings:** private, shared on request: [composedly13@hs.ac.kr](mailto:composedly13@hs.ac.kr)

© 2026 Taeyoun Kim and Yangsun Lee. All rights reserved.

## 한국어 요약

안테나가 2개인 공유기의 Wi-Fi 신호를 ESP32 보드로 측정하면, 아무도 없는 방에서도 신호 모양이 프레임마다 동전 던지기처럼
무작위로 뒤집힙니다. 이웃한 프레임의 부호가 바뀐 비율은 43.1%로, 서로 무관할 때의 기대값 42.6%와 거의 같았습니다. 한쪽
부호만 쓰면 동작이 가장 잘 드러나지만 프레임을 절반가량 버리게 되고, 16점 이동평균은 프레임을 버리지 않으면서 흔들림을
0.349에서 0.078로 줄입니다. 한국디지털콘텐츠학회 2026 추계 대학생논문경진대회 동상 논문의 소개 페이지입니다.
