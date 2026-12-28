# <img src="images/logo.png" width="48" align="absmiddle" alt="Drrk logo"> Drrk

<img src="images/badge-grand.png" width="20" align="absmiddle" alt=""> **Grand Prize**, RAIL x AIR AI Mobility Hackathon 2026 (KORAIL and Incheon International Airport Corporation)

**"Drrk" is the rattle of suitcase wheels.** An airport does not jam all at once: one section does first.
Drrk is a prototype for airport operators. It listens for luggage rolling past and turns the flow into congestion data,
so that they can decide where to send staff and when to act. It was built at the hackathon and is not installed at the
airport.

## Why luggage

The congestion data we found cover the places where people wait, such as departure halls and security checks, not the
sections people move through: escalators, moving walkways and the way to the train. A crowd with large suitcases can
also take more room and move more slowly than the same number of people without them. Drrk measures the flow of luggage,
not the number of people, and adds that layer to what CCTV already shows.

## How it works

Flight data say how many people arrive, but not when they start to move. Contact microphones on a surface pick up
the vibration of rolling wheels and measure the flow of luggage. The service joins that flow with airport and train
data and compares it with what the facility can take.

![From rolling luggage to congestion data for operators](images/service.png)

- **Operator dashboard:** the luggage flow and the congestion, live.
- **Operator map:** a screen design that shows which escalator or moving walkway is crowded.
- **Built so far:** one measuring point and one congestion score, for the Airport Railroad platform at the next train.
  One score per section is the next step.

The sensing method and its results will be added after they are published.

## About this work

- **Team Drrk (드르륵):** Taeyoun Kim, Ingeun Yoo, Jaewon Seo and Hungi Kang.
- **Taeyoun Kim's part:** team lead; contact-microphone sensing, recording, analysis and the model.
- **Built with:** contact microphones, Jetson Orin Nano, PyTorch, Spring Boot, RabbitMQ, React, AWS.
- **Press (Korean):** [Joongboo Ilbo](https://www.joongboo.com/news/articleView.html?idxno=363734069), 18 August 2026;
  [Kyeongin Ilbo](https://www.kyeongin.com/article/1770048), 1 September 2026.
- **Code and recordings:** private. Contact: [composedly13@hs.ac.kr](mailto:composedly13@hs.ac.kr)

© 2026 Taeyoun Kim, Ingeun Yoo, Jaewon Seo and Hungi Kang. All rights reserved.

## 한국어 요약

"드르륵"은 여행용 캐리어 바퀴가 구르는 소리입니다. 공항은 전체가 한꺼번에 막히지 않고 한 구간부터 막히지만, 에스컬레이터나
무빙워크 같은 이동구간의 혼잡 정보는 부족합니다. 드르륵은 접촉식 마이크로 캐리어의 흐름을 재고 공항과 철도 정보를 합쳐, 공항 운영자가
인력 배치와 안전관리, 시설운영을 판단할 근거를 만드는 시제품입니다. 지금은 측정 지점 1곳과 공항철도 승강장의 혼잡도까지 구현했고, 구간별
혼잡도가 다음 단계입니다. 내일路 해커톤 2026(한국철도공사, 인천국제공항공사)에서 대상을 받았습니다. 감지 방법과 결과는 발표한 뒤에 추가할 예정입니다.
