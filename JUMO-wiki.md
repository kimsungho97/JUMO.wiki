## 목차
[1. 이동 평균 지표를 이용한 거래 전략](https://github.com/kimsungho97/JUMO/wiki/이동-평균-지표를-이용한-거래-전략)

[2. 프로젝트 ERD와 엔티티 다이어그램](https://github.com/kimsungho97/JUMO/wiki/프로젝트-ERD와-엔티티-다이어그램)

## 1. 이동 평균 지표를 이용한 거래 전략
**이동 평균 교차점(Moving Average Crossover)**: 주식 시장 기술 분석에서 이동 평균 교차점은 두 이동 평균이 서로 교차 하는 시점을 의미합니다. 이중 이동 평균 교차 거래 전략이란 단기 이동 평균이 장기 이동 평균 위로 r교차할 때 매수(또는 장기 보유) 신호를 나타내고 장기 이동 평균선이 단기 이동 평균선 위로 교차하면 매도(또는 단기 보유)를 알라는 신호를 나타냅니다.

>매수 신호: 단기 이동 평균선 > 장기 이동 평균선
>
>매도 신호: 단기 이동 평균선 < 장기 이동 평균선

**3개의 지수 이동 평균선을 이용하는 교차 전략**: 다양한 길이의 3가지(Short, Middle, Long) 지수 이동 평균을 사용하는 거래 방법입니다. 이 전략은 Middle의 이동 평균선이 Long 이동 평균을 넘어서고 Short 이동 평균이 Middle 이동 평균을 넘어갈 때를 매수 타이밍이라고 합니다. 또한, 이 전략에서 Short 이동 평균이 Middle 이동 평균 아래로 교차하는 경우를 매도 타이밍이라고 합니다.

>매수 신호: Middle > Long
>
>매도 신호: Short > Middle



<img src="https://user-images.githubusercontent.com/58928739/140644531-ddebd026-cd9a-41f7-8e22-74947a3c4d10.png" width="50%" height="50%"/><br/>
**이동 평균 수렴/발산 (Moving Average Convergence/Divergence, MACD)** 크로스 오버 : 이동 평균 수렴/발산의 줄임말인 MACD는 주가의 기술적 분석에 사용되는 거래 지표 중 한가지입니다. MACD 지표가 신호선을 교차하면 이는 주가의 모멘텀을 받으며 변화할 것임을 의미합니다. 예를 들어 MACD 지표가 신호선보다 크면 이는 강세 크로스 오버로 간주되어 매수하기 좋은 시점을 나타내며, MACD 지표가 신호선보다 작으면 약세 크로스 오버로 간주되어 매도하기에 좋은 시점을 나타냅니다.

>매수 신호: 이동 평균 수림/발산 > 신호선
>
>매도 신호: 이동 평균 수렴/발산 < 신호선

<img src="https://user-images.githubusercontent.com/58928739/140644533-0d2c365d-b20a-4268-bc11-25314ed42267.png" width="50%" height="50%"/><br/>
## 2. 프로젝트 ERD와 엔티티 다이어그램

1. ERD<br/>
<img src="https://user-images.githubusercontent.com/58928739/140644685-3d177186-9cbc-46bd-8e53-06ef2f0c9d07.png" width="60%" height="60%"/><br/>
2. 엔티티 다이어그램<br/>
<img src="https://user-images.githubusercontent.com/58928739/140644693-3744c2f2-fc07-4624-9a05-48035fbf0dba.png" width="60%" height="60%"/><br/>