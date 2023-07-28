# 팬모터 제어

![image](https://github.com/youjewon/embedded-study/assets/35909740/308fdbc5-cb87-439b-895a-6dc9db39ed9d)

라즈베리파이의 제어할 GPIO핀은 (B) Base에 연결한다.
라즈베리파이의 GND핀은 (C) Collector에 연결한다.
팬모터의 양극 한곳은 (E) Emitter에 음극은 GND에 여결한다.

```python
import RPi.GPIO as GPIO
import time

GPIO.setmode(GPIO.BCM)

# 모터를 연결한 GPIO 핀 설정
motor_pin = 18
GPIO.setup(motor_pin, GPIO.OUT)

# PWM 객체 생성
pwm = GPIO.PWM(motor_pin, 100)  # 주파수 100Hz로 PWM 객체 생성

# 모터를 제어하는 함수
def set_motor_speed(speed):
    # PWM 듀티 사이클 설정 (0 ~ 100 사이의 값)
    pwm.start(speed)

try:
    while True:
        # 팬 모터 속도 설정 (0 ~ 100 사이의 값)
        set_motor_speed(50)  # 50% 속도로 회전
        time.sleep(2)

        set_motor_speed(100)  # 100% 속도로 회전
        time.sleep(2)

except KeyboardInterrupt:
    pwm.stop()
    GPIO.cleanup()
```

ㄴㄴㄴ