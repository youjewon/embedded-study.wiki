# Raspberry Page

##  step 0. Raspberry_pi 개발환경 준비하기
라즈베리파이는 영국 잉글랜드의 라즈베리파이 재단이 학교와 개발도상국에서 기초 컴퓨터 과학의 교육을 증진시키기 위해서 개발한 신용카드 크기의 싱글 보드 컴퓨터다. 운영체제는 리눅스의 Debian을 사용하고 대부분 라즈비안이라고 부른다.

_위키 백과 참고하여 작성함_

> 라즈베리파이 핀맵 이미지(라즈베리파이3)<br>

<img src="https://user-images.githubusercontent.com/35909740/214217208-6311a419-878f-4f91-888e-0707f34a948f.png" height="500" width="600">

> 라즈베리파이 핀맵 이미지(라즈베리파이4)<br>

![detail_2](https://github.com/youjewon/embedded-study/assets/35909740/b303a8c3-cdbd-4ce7-a3a2-358a9d121e15)

<br><br>

 **라즈베리파이 os 설치하기 (window version)**<br>
라즈베리파이 설치기는 이미지 파일로 파일을 만든다고 해서 라즈베리파이 이미저를 사용해서 os를 설치한다.<br>
8GB이상의 sd카드를 카드 리더기에 꽂고 pc와 연결한다. <br>
그리고 라즈베리파이 이미저로 해당 sd카드에 라즈베리파이os를 설치한다.

[다운로드 페이지](https://www.raspberrypi.com/software/)

<img src="https://user-images.githubusercontent.com/35909740/214218281-0b937980-b015-4ca2-9355-1e250f8895fc.png" height="500" width="800">

> 

** 톱니 모양의 설정을 눌러서 **

라즈베리파이의 이름, ssh 사용, 사용자 이름과 비밀번호, Wifi 설정, 무선랜 국가 KR을 설정해준다.

<img src="https://user-images.githubusercontent.com/35909740/214222603-75b49c46-6b05-4bfb-9186-1a8352ecd6e5.png" height="300" width="500">

<br><br>

 **윈도우 cmd(명령 프롬프트) 라즈베리파이 ssh로 접속하기**

윈도우 설정 중 에서 "앱" 탭에서 선택적 기능에 들어가 **OpenSSH 클라이언트가** 설치 되어있는지 확인한다.(기본적으로 설치되어있음)

<img src="https://user-images.githubusercontent.com/35909740/214250554-ebc97e54-182f-44ff-990e-0ef5087930cb.png" height="300" width="500">

<img src="https://user-images.githubusercontent.com/35909740/214252269-b6cc0ab3-1445-4e6f-8f7d-a560bcf9da19.png" height="100" width="500">

<br>

라즈베리파이를 부팅하고 윈도우에서 cmd(명령 프롬프트)에서 다음과 같이 입력한다.<br>
ssh [라즈베리파이 이름]@[접속한ip주소]  입력후 접속 허용와 비밀번호를 입력해준다.(**주의**! 비밀번호는 입력해도 보이지 않으니 틀리지 않게 입력한다.)

<img src="https://user-images.githubusercontent.com/35909740/214259455-f02e1569-07da-4a37-92e9-a165bef91533.png" height="300" width="500">

<br><br>
 **VNC를 이용하기 위한 설정**
[VNC 다운로드 링크](https://www.realvnc.com/en/connect/download/viewer/)
먼저 VNC를 다운로드 받아준다.

이후 ssh로 접속한 라즈베리파이에서 다음 명령어를 입력해서 VNC관련 설정을 해준다.

**sudo raspi-config**

<img src="https://user-images.githubusercontent.com/35909740/214261101-567656e6-7fe7-4b0f-8fb5-ebc1da9f0579.png" height="500" width="700">

여기서 Display 는 1920x1080 으로 변경해주고, Interface 옵션은 VNC를 활성화하는 설정을 해준다. 

위의 설정을 마무리고 finish를 선택하면 라즈베리파이를 재부팅을 요청하는데 재부팅을 해준다.

<img src="https://user-images.githubusercontent.com/35909740/214262360-4d558b4b-4072-4451-87b9-d6b2aa90312e.png" height="500" width="700">

재부팅 이후에 VNC프로그램으로 라즈베리파이의 ip를 입력하면 정상적으로 접속되는 것을 볼 수 있다.


**vscode에서의 작업환경 만들기**

VNC에서 작업을 하기에는 Latency(지연시간)이 발생하기 때문에 vscode에서 ssh로 접속해서 작업을 하도록 하려고 한다.

<img src="https://user-images.githubusercontent.com/35909740/214264571-a4d6c594-67c9-4f8e-9356-07b219c138ef.png" height="300" width="700">

vscode에서 Extension에서 ssh를 검색해서 Remote-ssh를 install해준다.

<img src="https://user-images.githubusercontent.com/35909740/214264946-755a603d-cd36-4335-b813-c239ecfe163a.png" height="500" width="700">

죄측하단의 ><부분을 클릭하면 ssh로 접속할 수 있는 창이 나온다. 새창에서 혹은 기본창에서 접속을 선택하고 ip를 입력하고 비밀번호를 입력하면

명령프롬프트에서 접속한것처럼 접속이 가능하다. 접속한 이후 개발환경에 대해서 물어보는데 Linux를 선택해줘야 한다.

이제 마지막 단계이다. 기본적으로 파일 관리에 대해서 비활성화 되어있기 때문에 ssh에서 파일을 만들고 지우는것에 제한이 있다.

이것을 해결해주는 명령어인 

sudo chown -R pi * vscode에서 접속한 ssh의 터미널에 입력해 권한을 가져온다.

<img src="https://user-images.githubusercontent.com/35909740/214267432-719cf8f4-7199-42c1-bef1-383cf3ec4325.png" height="500" width="700">

접속한 ssh에서 파이썬도 설치를 진행해주고....

여기까지 하면 라즈베리파이의 개발환경은 거의 마무리 되었다. 마지막으로 Project파일을 만들고 마무리 하도록 하겠다.

터미널에서 sudo mkdir Project로 파일을 만들고 sudo namo main.py로 파이썬 파일을 만들고 - 끝 -

<img src="https://user-images.githubusercontent.com/35909740/214271514-f42c42ba-c05a-4fb8-bc31-53b1dca5d3de.png" height="500" width="700">


***

 [돌아가기](https://github.com/youjewon/embedded-study/wiki)


***
# 라즈베리파이 python 제어문 

**GPT 해줘해줘**


**콜백 함수**(Callback function)는 다른 함수나 이벤트가 호출되거나 발생할 때 실행되는 함수를 말합니다. 콜백 함수는 프로그램의 비동기적인 동작과 이벤트 처리를 간단하게 구현하는 데 사용됩니다.

_**비동기 처리(Asynchronous processing)는 프로그램이 여러 작업을 동시에 처리하는 방식을 말합니다. 일반적으로 프로그램은 순차적으로 실행되어 코드 라인마다 하나의 작업을 처리합니다. 그러나 비동기 처리를 사용하면 하나의 작업이 완료되기를 기다리지 않고 다른 작업을 동시에 처리할 수 있습니다.**_

_**비동기 처리는 특히 입출력(IO) 작업이나 네트워크 요청 등 시간이 오래 걸리는 작업을 효율적으로 처리하기 위해 사용됩니다. 이러한 작업들은 일반적으로 블로킹(Blocked) 작업으로, 해당 작업이 완료될 때까지 프로그램이 다른 작업을 수행하지 못합니다. 하지만 비동기 처리를 사용하면 작업이 완료될 때까지 기다리지 않고 다른 작업을 수행할 수 있으므로, 프로그램의 성능과 반응성을 향상시킬 수 있습니다.**_


간단한 버튼 제어 예제를 통해 콜백 함수의 동작을 설명하겠습니다. 라즈베리파이에서 GPIO 버튼의 입력을 읽어서 버튼이 눌렸을 때 메시지를 출력하는 간단한 예제를 만들어보겠습니다.

먼저, 필요한 라이브러리와 GPIO 핀을 설정합니다.

```python
import RPi.GPIO as GPIO

button_pin = 17

GPIO.setmode(GPIO.BCM)
GPIO.setup(button_pin, GPIO.IN, pull_up_down=GPIO.PUD_UP)
```
다음으로, 버튼이 눌렸을 때 호출될 콜백 함수를 정의합니다. 이 예제에서는 버튼이 눌리면 "Button is pressed!"라는 메시지를 출력하는 콜백 함수를 정의합니다.


```python
def button_callback(channel):
    print("Button is pressed!")
```
콜백 함수의 이름은 button_callback로 정의했습니다. 이 함수는 channel 인수를 가지고 있으며, channel 인수는 해당 콜백 함수가 호출된 GPIO 핀 번호를 나타냅니다. 이 예제에서는 사용하지 않으므로 무시해도 됩니다.

이제 콜백 함수를 GPIO 핀에 연결하여 버튼 입력을 감지할 준비가 되었습니다.

```python
GPIO.add_event_detect(button_pin, GPIO.FALLING, callback=button_callback, bouncetime=200)
```
위 코드에서 GPIO.add_event_detect 함수를 사용하여 button_pin에 이벤트 감지를 설정합니다. GPIO.FALLING은 버튼이 눌렸을 때를 감지하고, callback=button_callback은 해당 이벤트가 발생할 때 button_callback 함수가 호출되도록 합니다. bouncetime은 디바운싱을 위한 시간으로, 버튼 입력이 안정화되도록 설정합니다.

이제 버튼이 눌렸을 때 button_callback 함수가 호출되어 "Button is pressed!"라는 메시지가 출력됩니다. 이렇게 콜백 함수를 사용하면 비동기적인 이벤트 처리를 간단하게 구현할 수 있습니다.


***

