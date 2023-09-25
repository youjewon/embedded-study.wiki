## LoRa 무선 통신 RC제어

(주의)
LoRa에서 사용하는 주파수대역은 엄격히 관리되는 주파수 내역이라 내맘대로 사용하다 문제가 발생 할 수 있음
무선통신에서 사용하는 파라미터들이 제대로 된것인가? 확인

국내 인증 제품도 검토 필요


LoRa(Long Range)는 저전력 장거리 무선 통신 기술로, 센서 네트워크, 원격 모니터링 및 제어 시스템, 스마트 시티 등 다양한 분야에서 사용되고 있습니다. LoRa는 기존의 무선 통신 기술보다 더 긴 거리를 커버하면서도 소비 전력을 최소화하여 배터리 수명을 연장할 수 있는 장점이 있습니다. 이러한 특성으로 인해 LoRa는 RC(라디오 컨트롤) 장치를 제어하는 데에도 이용될 수 있습니다.

<img src="https://github.com/youjewon/embedded-study/assets/35909740/6eaafedb-3dd9-4fe5-994d-b32d354dc0a2" alt="image1" width="300" height="200">
<img src="https://github.com/youjewon/embedded-study/assets/35909740/f7c6bc69-2c2d-434c-a673-41b928d6badc" alt="image" width="300" height="200">


Arduino 보드 (예: Arduino Uno)와 SX1276 LoRa 모듈을 연결합니다.
조이스틱, 버튼 등의 입력 장치를 사용하여 RC카의 움직임을 컨트롤할 수 있도록 코드를 작성합니다.
SX1276 LoRa 모듈을 사용하여 컨트롤 신호를 RC카에 전송합니다.
RC카 측 (SX1278 + 아두이노 보드):

다른 Arduino 보드와 SX1278 LoRa 모듈을 연결합니다.
SX1278 LoRa 모듈을 사용하여 컨트롤러 측에서 전송된 신호를 수신합니다.
수신한 신호를 해석하여 RC카의 모터를 제어하여 움직입니다.
두 개의 아두이노 보드 간에 무선 통신을 구현하기 위해 LoRa 모듈을 사용하면 원격에서 RC카를 컨트롤할 수 있습니다. 원하는 방향으로 이동하거나 속도를 조절하는 등의 컨트롤 신호를 보내어 RC카가 해당 명령에 따라 움직이도록 할 수 있습니다.

## 프로젝트 구상
RC카 컨트롤러 측 (SX1276 + 아두이노 보드):

Arduino 보드 (예: Arduino Uno)와 SX1276 LoRa 모듈을 연결합니다.
조이스틱, 버튼 등의 입력 장치를 사용하여 RC카의 움직임을 컨트롤할 수 있도록 코드를 작성합니다.
SX1276 LoRa 모듈을 사용하여 컨트롤 신호를 RC카에 전송합니다.
RC카 측 (SX1278 + 아두이노 보드):

다른 Arduino 보드와 SX1278 LoRa 모듈을 연결합니다.
SX1278 LoRa 모듈을 사용하여 컨트롤러 측에서 전송된 신호를 수신합니다.
수신한 신호를 해석하여 RC카의 모터를 제어하여 움직입니다.
두 개의 아두이노 보드 간에 무선 통신을 구현하기 위해 LoRa 모듈을 사용하면 원격에서 RC카를 컨트롤할 수 있습니다. 원하는 방향으로 이동하거나 속도를 조절하는 등의 컨트롤 신호를 보내어 RC카가 해당 명령에 따라 움직이도록 할 수 있습니다.

이와 같이 SX1276과 SX1278을 각각 컨트롤러와 RC카에 사용하여 양방향 무선 통신을 구현하면, 안전하고 원격에서 제어할 수 있는 아두이노 RC카를 만들 수 있습니다. 이러한 프로젝트는 로봇공학과 무선통신 분야에 관심이 있는 분들에게 흥미로운 경험을 제공할 수 있습니다.


![image](https://github.com/youjewon/embedded-study/assets/35909740/116fe54a-e9a4-45f8-9a7d-9695d0b4b6c2)


***
다양한 LoRa 제품

https://www.youtube.com/watch?v=5XII1h-AkEk
https://www.youtube.com/watch?v=CVisxbkwZCQ
https://www.youtube.com/watch?v=u3F81wJ0PF8

***
nRF24L01 예시
https://m.blog.naver.com/roboholic84/221139363425


***
LoRa 사용 예시 자료



***
패러글라이딩 원리
https://www.youtube.com/watch?v=nMEEFraLf6o

이륙방법
https://www.youtube.com/watch?v=yycEE4_XFYk


***
4채널 모터드라이버

https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=roboholic84&logNo=221067674147
https://blog.naver.com/roboholic84/221067674147

모터드라이버 선택 팁
https://m.blog.naver.com/roboholic84/222857966667

***
sLory 제어 영상
https://github.com/youjewon/embedded-study/issues/1