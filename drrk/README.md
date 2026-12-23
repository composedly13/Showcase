# <img src="images/logo.png" width="48" align="absmiddle" alt="Drrk logo"> Drrk

<img src="images/badge-grand.png" width="20" align="absmiddle" alt=""> **Grand Prize**, RAIL x AIR AI Mobility Hackathon 2026 (KORAIL and Incheon International Airport Corporation)

**"Drrk" is the rattle of suitcase wheels.** After a flight lands, nobody knows when its passengers will reach the train.
Drrk is a prototype that listens for luggage rolling past and tells passengers which part of the Airport Railroad
platform will be less crowded. It was built at the hackathon and is not installed at the airport.

## How it works

Flight data say how many people arrive, but not when they walk to the station. Contact microphones on a surface pick up
the vibration of rolling wheels and measure the flow of luggage. The service joins that flow with airport and train data.

![From rolling luggage to platform guidance](images/service.png)

- **Passengers** see the congestion on an airport map, the next train and a recommended route.
- **Operators** see the luggage flow and the congestion live on a dashboard.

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

"드르륵"은 여행용 캐리어 바퀴가 구르는 소리입니다. 비행기가 도착해도 승객이 언제 공항철도 승강장에 올지는 알기 어렵습니다.
드르륵은 접촉식 마이크로 캐리어의 흐름을 재고 공항과 철도 정보를 합쳐, 승강장에서 덜 붐비는 위치와 경로를 안내하는 시제품입니다. 내일路
해커톤 2026(한국철도공사, 인천국제공항공사)에서 대상을 받았습니다. 감지 방법과 결과는 발표한 뒤에 추가할 예정입니다.
