# 아두이노 메모리 게임

프로젝트는 아래 링크를 참고하여 진행하였다.
https://kocoafab.cc/make/view/679



## ArcadeButton 60mm

학교 동아리엑스포라는 행사에서 사용하게 될 작품 메모리게임을 만들때 알게된 내용을 다룰것이다.
![button](https://github.com/youjewon/embedded-study/assets/35909740/4c3c366c-4054-43bf-a12f-66483abc02a1)

본 제품은 LED를 연결 할 수 있는 + - 핀과 버튼입력을 받을수 있는 COM과 NO로 이루어져있는 제품이다.


진행과정중 푸시버튼과 아케이드 버튼의 차이점이 있었다.
![buttonLogic](https://github.com/youjewon/embedded-study/assets/35909740/63a556d0-3c4b-4a15-85ba-9af9fc068a65)

일반적으로 교육중에 사용되는 푸쉬버튼 다음과 같이 회로가 되어있어 저항을 사용하는 방법에 따라서 풀업,풀다운 형식을 바꿀수 있는 반면
이번에 사용한 아케이드 버튼은 앞서 말했듯 COM과 NO로 이루어져있기에 디지털핀과 GND에 연결할때 이상하게 튀는 값을 받거나 정상적인 작동을 하기에 어려움을 느꼈다.

이것을 해결하는 방법은 IDE에서 pinMode를 설정시에 INPUT이 아닌 INPUT_PULLDOWN형태로 선언해서 풀업버튼으로 사용해야한다는것이다.
여기서 pinMode에 대해서는 다음에 아두이노의 헤더파일을 파해처 보는 시간에 다시 깊게 다뤄볼 예정이다.

## 결과물

![memore](https://github.com/youjewon/embedded-study/assets/35909740/ce55255f-b5e9-43c5-8e9b-6a2434818e7c)



