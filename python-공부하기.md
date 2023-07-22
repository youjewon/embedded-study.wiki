### GPT 해줘해줘


**콜백 함수**(Callback function)는 다른 함수나 이벤트가 호출되거나 발생할 때 실행되는 함수를 말합니다. 콜백 함수는 프로그램의 비동기적인 동작과 이벤트 처리를 간단하게 구현하는 데 사용됩니다.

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