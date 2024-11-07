# 얼굴 추적 FaceTracking

모터 제어 

HS-311 모터

![image](https://github.com/user-attachments/assets/10efac92-7508-4a9c-99c5-1998c6045f44)
<img src="https://github.com/user-attachments/assets/4c11a9ab-9665-44ae-9fc8-4e56e82fdf2d" width="300" height="200" />

## 얼굴 인식 테스트

openCV의 "haarcascade_frontalface_default.xml" 얼굴인식 모델을 이용하여 테스트를 진행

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

얼굴이 감지 되었을때 Serial통신을 통해 아두이노에 1, 0값을 전송

```cpp
faceCascade.detectMultiScale(frame, faces, 1.1, 10);
```
얼굴 감지 함수
* frame : 입력 이미지, 얼굴을 감지 
* faces : std::vector<cv::Rect> 타입의 벡터이며, 객체는 감지된 얼굴의 위치와 크기를 저장함. faces[i]는 i 번째로 감지된 얼굴의 좌표 크기 정보(x,y, width, height)를 담고있음.
* 1.1 (scaleFactor) : 이미지 크기를 줄이는 비율을 나타냄. 기본값은 1.1이며, 1보다 큰 값을 사용하여 이미지를 단계적으로 줄여가며 얼굴을 감지, 이 값이 1.1이라면 탐지할 때마다 이미지 크기를 10% 씩 줄임. 작은 값일 수록 더 많은 크기 변화를 체크해 정확도가 올라가지만, 속도는 느려 질 수 있음.
* 10 (minNeighbors) :  얼굴로 간주하기 위해 필요한 인접 객체의 수를 의미. 값이 높을수록 정확도가 높아져 잘못된 검출이 줄어들지만, 탐지할 수 있는 얼굴도 줄어들 수 있음. 예를 들어 10으로 설정했을 경우 주변에 겹치는 영역이 충분히 많을 때 얼굴로 인식됨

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
cpp코드의 Serial통신을 통해 전송받은 값(1,0)에 따라 LED on,off 제어

## 트레이싱 구현
```cpp
#include <opencv2/opencv.hpp>
#include <iostream>
#include "SerialPort.hpp"

using namespace cv;
using namespace std;

int main() {
    // 시리얼 포트 연결
    SerialPort arduino("COM3"); // Arduino 연결 포트

    if (!arduino.isConnected()) {
        cout << "Arduino에 연결되지 않았습니다." << endl;
        return -1;
    }

    // 얼굴 인식 모델 로드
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

    // 해상도 및 각 구역 크기 설정
    int frameWidth = 640;
    int frameHeight = 480;
    int smallCenterSize = 100;
    int largeWidth = (frameWidth - smallCenterSize) / 2;
    int largeHeight = (frameHeight - smallCenterSize) / 2;

    // 각 구역 정의
    Rect rect1(0, 0, largeWidth, largeHeight);                      // 좌상단
    Rect rect2(largeWidth, 0, smallCenterSize, largeHeight);        // 상단 중앙
    Rect rect3(largeWidth + smallCenterSize, 0, largeWidth, largeHeight); // 우상단
    Rect rect4(0, largeHeight, largeWidth, smallCenterSize);        // 좌측 중단
    Rect rect5(largeWidth, largeHeight, smallCenterSize, smallCenterSize); // 중앙
    Rect rect6(largeWidth + smallCenterSize, largeHeight, largeWidth, smallCenterSize); // 우측 중단
    Rect rect7(0, largeHeight + smallCenterSize, largeWidth, largeHeight); // 좌하단
    Rect rect8(largeWidth, largeHeight + smallCenterSize, smallCenterSize, largeHeight); // 하단 중앙
    Rect rect9(largeWidth + smallCenterSize, largeHeight + smallCenterSize, largeWidth, largeHeight); // 우하단

    while (true) {
        Mat frame;
        cap >> frame;

        // 얼굴 인식 및 구역 판별
        vector<Rect> faces;
        faceCascade.detectMultiScale(frame, faces, 1.1, 10);

        for (Rect face : faces) {
            // 얼굴 중심 좌표
            Point faceCenter(face.x + face.width / 2, face.y + face.height / 2);
            int regionNumber = 0;

            // 얼굴이 위치한 구역 확인
            if (rect1.contains(faceCenter)) regionNumber = 1;
            else if (rect2.contains(faceCenter)) regionNumber = 2;
            else if (rect3.contains(faceCenter)) regionNumber = 3;
            else if (rect4.contains(faceCenter)) regionNumber = 4;
            else if (rect5.contains(faceCenter)) regionNumber = 5;
            else if (rect6.contains(faceCenter)) regionNumber = 6;
            else if (rect7.contains(faceCenter)) regionNumber = 7;
            else if (rect8.contains(faceCenter)) regionNumber = 8;
            else if (rect9.contains(faceCenter)) regionNumber = 9;

            // 구역 번호 전송
            if (regionNumber != 0) {
                string data = to_string(regionNumber) + "\n";
                arduino.writeSerialPort(data.c_str(), data.length());
                cout << "구역 번호: " << regionNumber << endl;
            }

            // 얼굴 표시
            rectangle(frame, face, Scalar(255, 0, 0), 2);
        }

        // 각 구역의 사각형 표시
        rectangle(frame, rect1, Scalar(0, 255, 0), 1);
        rectangle(frame, rect2, Scalar(0, 255, 0), 1);
        rectangle(frame, rect3, Scalar(0, 255, 0), 1);
        rectangle(frame, rect4, Scalar(0, 255, 0), 1);
        rectangle(frame, rect5, Scalar(0, 0, 255), 3); // 중앙은 빨간색
        rectangle(frame, rect6, Scalar(0, 255, 0), 1);
        rectangle(frame, rect7, Scalar(0, 255, 0), 1);
        rectangle(frame, rect8, Scalar(0, 255, 0), 1);
        rectangle(frame, rect9, Scalar(0, 255, 0), 1);

        // 프레임 디스플레이
        imshow("Face Detection with 9-grid Overlay", frame);
        if (waitKey(30) >= 0) break;
    }

    cap.release();
    destroyAllWindows();
    return 0;
}
```
웹캠 640x480화질 기준 중앙 100x100 크기의 중앙위치를 기준으로 9등분하여 각 위치에 따라 위치 값을 아두이노에 Serial통신으로 전송

## 아두이노 코드

```ino
#include <Servo.h>

Servo servoX;  // X축 서보 모터
Servo servoY;  // Y축 서보 모터

int angleX = 75;
int angleY = 60;

const int minAngle = 0;
const int maxAngle = 180;

void setup() {
  Serial.begin(9600);    // 시리얼 통신 시작
  servoX.attach(5);      // 서보 모터 X축 핀 설정
  servoY.attach(6);      // 서보 모터 Y축 핀 설정
  servoX.write(angleX);  // 초기 각도 설정
  servoY.write(angleY);  // 초기 각도 설정
}

void loop() {
  if (Serial.available() > 0) {

    int regionNumber = Serial.parseInt();
    Serial.println(regionNumber);

    if (regionNumber >= 1 && regionNumber <= 9) {
      if (regionNumber == 1) {
        angleX = min(maxAngle, angleX - 1);
        angleY = min(maxAngle, angleY + 1);
      } else if (regionNumber == 2) {
        angleY = min(maxAngle, angleY + 1);
      } else if (regionNumber == 3) {
        angleX = max(minAngle, angleX + 1);
        angleY = min(maxAngle, angleY + 1);
      } else if (regionNumber == 4) {
        angleX = min(maxAngle, angleX - 1);
      } else if (regionNumber == 5) {
        // Center position, no change
      } else if (regionNumber == 6) {
        angleX = max(minAngle, angleX + 1);
      } else if (regionNumber == 7) {
        angleX = min(maxAngle, angleX + 1);
        angleY = max(minAngle, angleY - 1);
      } else if (regionNumber == 8) {
        angleY = max(minAngle, angleY - 1);
      } else if (regionNumber == 9) {
        angleX = max(minAngle, angleX - 1);
        angleY = max(minAngle, angleY - 1);
      }
      
      // 서보 모터에 새 각도 적용
      servoX.write(angleX);
      servoY.write(angleY);
    }
  }
}
```

Serial통신으로 받은 값에 따라 카메라가 중앙에 위치 할 수 있도록 모터를 제어

