# 얼굴 추적 FaceTracing

모터 제어 

HS-311 모터

![image](https://github.com/user-attachments/assets/10efac92-7508-4a9c-99c5-1998c6045f44)
<img src="https://github.com/user-attachments/assets/4c11a9ab-9665-44ae-9fc8-4e56e82fdf2d" width="300" height="200" />

## 얼굴 인식 테스트
### cpp코드
```cpp
#include <opencv2/opencv.hpp>
#include <iostream>
#include "SerialPort.hpp" // 시리얼 포트 라이브러리 사용

using namespace cv;
using namespace std;

int main() {
    // 시리얼 포트 연결 설정
    SerialPort arduino("COM3"); // COM 포트는 Arduino 연결 포트에 따라 변경

    if (!arduino.isConnected()) {
        cout << "Arduino에 연결되지 않았습니다." << endl;
        return -1;
    }

    // 얼굴 인식 설정
    CascadeClassifier faceCascade;
    faceCascade.load("haarcascade_frontalface_default.xml");

    if (faceCascade.empty()) {
        cout << "얼굴 인식 모델을 로드할 수 없습니다." << endl;
        return -1;
    }

    VideoCapture cap(0); // 웹캠 연결

    if (!cap.isOpened()) {
        cout << "카메라에 연결할 수 없습니다." << endl;
        return -1;
    }

    while (true) {
        Mat frame;
        cap >> frame;

        vector<Rect> faces;
        faceCascade.detectMultiScale(frame, faces, 1.1, 10);

        for (Rect face : faces) {
            rectangle(frame, face, Scalar(255, 0, 0), 2);
            // 얼굴이 감지되었을 때 Arduino에 신호 보내기
            arduino.writeSerialPort("1", 1); // '1'은 LED를 켜라는 신호
        }

        if (faces.empty()) {
            arduino.writeSerialPort("0", 1); // '0'은 LED를 끄라는 신호
        }

        imshow("Face Detection", frame);
        if (waitKey(30) >= 0) break;
    }

    cap.release();
    return 0;
}
```

### 아두이노 코드

```ino
#define r 9
#define g 10
#define b 11


void setup() {
    pinMode(r, OUTPUT);
    pinMode(g, OUTPUT);
    pinMode(b, OUTPUT);
    Serial.begin(9600);
}

void loop() {
    if (Serial.available() > 0) {
        char command = Serial.read();

        if (command == '1') {
            digitalWrite(r, HIGH); // LED 켜기
        } else if (command == '0') {
            digitalWrite(r, LOW);  // LED 끄기
        }
    }
}
```
웹캠을 통해 CPP로 얼굴인식을 하면 Serial을 통해서 신호를 보내고 값에 따라 LED를 제어하는 코드



