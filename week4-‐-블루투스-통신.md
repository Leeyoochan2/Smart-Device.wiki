# 목차
*  블루투스
*  클래식 방식의 데이터 송수신
*  BLE 방식의 데이터 송수신1
*  BLE 방식의 데이터 송수신2

# 블루투스
## 블루투스의 간단한 역사
블루투스는 스웨덴의 통신 장비 회사인 에릭슨이 1994년 시작한 무선 기술 연구를 시작으로, 비영리 단체 ‘블루투스 SIG(Special Interest Group)’을 통해 
1998년 본격적으로 개발됐다.

## 블루투스의 특징
블루투스는 산업, 과학, 의료용으로 할당된 ISM(Industrial Scientific and Medical) 주파수 대역인 2402~2480MHz 범위에 있는 총 79개의 채널을 사용한다. ISM은 전 세계가 공통적으로 할당된 주파수이기 때문에 전파 사용에 대한 허가를 받을 필요가 없는 영역대이다. 이러한 이유로 시스템간의 전파 간섭이 생길 우려가 있어 블루투스는 주파수 호핑 방식을 취하고 있다. 주파수 호핑이란 많은 수의 채널을 특정 패턴에 따라 빠르게 이동하며 데이터를 조금씩 전송하는 기법이다. 
즉, 블루투스는 할당된 79개 채널을 1초당 1,600번 호핑해 전파 간섭을 최소화하고 있는 것이다.

## Bluetooth Classic 과 Bluetooth Low Energy(BLE)

![스크린샷 2024-04-02 003349](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/63a409bb-b3a0-4f7a-bbb0-5110492059c5)


![스크린샷 2024-04-02 004202](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/7752d24e-547b-420c-9214-30814936832d)
![스크린샷 2024-04-02 004211](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/2b224d4a-dab6-4879-b4b4-760542ccbb95)



## Bluetooth Classic
Bluetooth 클래식 라디오라고도 한다. Bluetooth 기본 속도/향상된 데이터 속도(BR/EDR)는 2.4GHz 무면허 산업, 과학 및 의료(ISM) 주파수 대역에서 79개 채널을 통해 데이터를 스트리밍하는 저전력 라디오이다. 지점 간 장치 통신 지원, Bluetooth 클래식은 주로 [무선 오디오 스트리밍]을가능하게 하는 데 사용되며 무선 스피커, 헤드폰 및 차량 내 엔터테인먼트 시스템 뒤에 있는 표준 무선 프로토콜이 되었다. Bluetooth 클래식 라디오는 모바일 프린팅을 포함한 데이터 전송 애플리케이션도 사용할 수 있다.

## Bluetooth Low Energy(BLE)
Bluetooth 저에너지(LE) 라디오는 매우 낮은 전력 작동을 위해 설계되었다. 2.4GHz 무면허 ISM 주파수 대역에서 40개 이상의 채널을 통해 데이터를 전송하고, Bluetooth LE 라디오는 개발자에게 시장의 고유한 연결 요구 사항을 충족하는 제품을 구축할 수 있는 엄청난 유연성을 제공한다. Bluetooth LE는 여러 통신 을 지원하여 지점에서 방송으로 확장하고, 가장 최근에는 mesh사용 Bluetooth 신뢰할 수 있는 대규모 [장치 네트워크]생성을 지원하는 기술이다. 처음에는 장치 통신 기능으로 알려져 있지만, Bluetooth LE는 또한 높은 정확도의 실내 위치 서비스에 대한 증가하는 수요를 해결하기 위해 장치 포지셔닝 기술로 널리 사용되고 있다. Bluetooth LE에는 이제 한 장치가 다른 장치의 존재, 거리 및 방향을 확인할 수 있는 기능이 포함되어 있다.


# 클래식 방식의 데이터 송수신
클래식 방식으로 데이터를 송수신 하는 과정은 다음과 같다.

파일 -> 예제 -> BluetoothSerial -> SerialToSerialBt

![스크린샷 2024-04-01 235426](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/857cf5cd-ba8d-4bfa-a889-23f27db887e1)

순서대로 클릭하면 새로운 창이 열리면서 다음의 코드가 작성되어 있다.

```
#include "BluetoothSerial.h"

//#define USE_PIN // Uncomment this to use PIN during pairing. The pin is specified on the line below
const char *pin = "1234"; // Change this to more secure PIN.

String device_name = "ESP32-BT-SSJ02"; //"ESP32-BT-SSJ02"로 디바이스 이름을 설정합니다. 다른 블루투스 디바이스에서 이 이름으로 검색할 수 있습니다.

#if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED)
#error Bluetooth is not enabled! Please run `make menuconfig` to and enable it
#endif

#if !defined(CONFIG_BT_SPP_ENABLED)
#error Serial Bluetooth not available or not enabled. It is only available for the ESP32 chip.
#endif

BluetoothSerial SerialBT;

void setup() {
  Serial.begin(115200);
  SerialBT.begin(device_name); //Bluetooth device name
  Serial.printf("The device with name \"%s\" is started.\nNow you can pair it with Bluetooth!\n", device_name.c_str());
  //Serial.printf("The device with name \"%s\" and MAC address %s is started.\nNow you can pair it with Bluetooth!\n", device_name.c_str(), SerialBT.getMacString()); // Use this after the MAC method is implemented
  #ifdef USE_PIN
    SerialBT.setPin(pin);
    Serial.println("Using PIN");
  #endif
}

void loop() {
  if (Serial.available()) {
    SerialBT.write(Serial.read());
  }
  if (SerialBT.available()) {
    Serial.write(SerialBT.read());
  }
  delay(20);
}
```
이후 사진처럼 "Serial Bluetooth termianl" 를 설치 후 스마트폰의 블루투스 연결설정을 하면 된다.

![스크린샷 2024-04-02 001522](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/a20d7eb9-bb11-4dad-9f40-99729a7338df)


![스크린샷 2024-04-02 001530](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/dc90cfca-c588-474e-b21e-42e0434329fb)

앱 실행 후 사진과 동일한 방식으로 연결을 진행하면 된다.
![스크린샷 2024-04-02 001549](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/4bef4560-38d0-4138-9a63-5bb04c2c0534)

정상적으로 연결되면 connected 라는 문구를 볼 수 있다.

![스크린샷 2024-04-02 002318](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/b51b0be2-bb45-4705-a834-ad680ce0ff8f)

만약 통신이 제대로 안된다면 시리얼 모니터창 오른쪽 끝 데이터 속도를 위의 코드와 동일하게 115200baud로 되어있는지 확인한다.
![스크린샷 2024-04-01 234125](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/53a7b383-16a5-456f-aedb-0a713cdc3fa5)



영상으로 보면 다음과 같다.

https://github.com/Leeyoochan2/Smart-Device/assets/163286129/e42816f9-a1a5-4900-98ea-6e07f965f298


# BLE 방식의 데이터 송수신1
### BLE로 RGB LED 색 변경하기

회로 연결 사진

![스크린샷 2024-04-02 202836](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/08e00767-be5a-4f3a-96b1-6e09e1d6019b)



코드
```
#define RED_PIN 4   // 빨간색 핀
#define GREEN_PIN 15 // 초록색 핀
#define BLUE_PIN 2  // 파란색 핀

void setup() {
  pinMode(RED_PIN, OUTPUT);
  pinMode(GREEN_PIN, OUTPUT);
  pinMode(BLUE_PIN, OUTPUT);
  
  // 모든 핀을 HIGH로 설정하여 LED를 꺼진 상태로 초기화합니다.
  digitalWrite(RED_PIN, HIGH);
  digitalWrite(GREEN_PIN, HIGH);
  digitalWrite(BLUE_PIN, HIGH);
}

void loop() {
  // 빨강
  analogWrite(RED_PIN, 0);
  analogWrite(GREEN_PIN, 255);
  analogWrite(BLUE_PIN, 255);
  delay(1000);

  // 초록
  analogWrite(RED_PIN, 255);
  analogWrite(GREEN_PIN, 0);
  analogWrite(BLUE_PIN, 255);
  delay(1000);

  // 파랑
  analogWrite(RED_PIN, 255);
  analogWrite(GREEN_PIN, 255);
  analogWrite(BLUE_PIN, 0);
  delay(1000);

  // 백색
  analogWrite(RED_PIN, 0);
  analogWrite(GREEN_PIN, 0);
  analogWrite(BLUE_PIN, 0);
  delay(1000);

  // 끄기
  analogWrite(RED_PIN, 255);
  analogWrite(GREEN_PIN, 255);
  analogWrite(BLUE_PIN, 255);
  delay(1000);
}
```

출력확인

https://github.com/Leeyoochan2/Smart-Device/assets/163286129/7c14a49a-05ec-412c-bfba-df51f90bb9fc




# BLE 방식의 데이터 송수신2

회로 연결은 'BLE 방식의데이터 송수신1'과 동일하다.

코드

```
#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>
#include <BLE2902.h>
//서비스와 특성에 대한 UUID를 정의합니다.
#define SERVICE_UUID        "4fafc201-1fb5-459e-8fcc-c5c9c331914b"
#define RGB_CHARACTERISTIC_UUID "beb5483e-36e1-4688-b7f5-ea07361b26a8"
#define NOTYFY_CHARACTERISTIC_UUID "d501d731-f0f9-4121-a7f6-2c0f959f1583"
//RGB LED에 사용될 핀 번호를 정의합니다
#define RED_PIN   4
#define GREEN_PIN 15
#define BLUE_PIN  2
//BLE 관련 객체를 선언합니다.
BLEServer *pServer; //BLE 서버 객체
BLEService *pService; // BLE 서비스 객체
BLECharacteristic *pRGBCharacteristic = NULL; //BLE 특성 객체
BLECharacteristic* pCharacteristic = NULL; //BLE 특성 객체
//RGB 값을 저장할 변수들을 초기화합니
int redValue = 0;
int greenValue = 0;
int blueValue = 0;
//BLE 특성에 대한 콜백 클래스를 정의합니다.
class MyCallbacks : public BLECharacteristicCallbacks {
  //특성의 값을 읽어와 RGB 값을 파싱하고 LED를 제어합니다.
  void onWrite(BLECharacteristic *pCharacteristic) {
    String value = pCharacteristic->getValue().c_str(); //특성의 값을 문자열로 읽어옵니다.

    // 값이 유효한 경우에만 처리
    if (value.length() > 0) {
      // RGB 값을 파싱하여 각각의 변수에 저장
      int delimiterPos1 = value.indexOf(',');
      int delimiterPos2 = value.lastIndexOf(',');

      if (delimiterPos1 != -1 && delimiterPos2 != -1 \
             && delimiterPos2 < value.length() - 1) {
        redValue = value.substring(0, delimiterPos1).toInt();
        greenValue = value.substring(delimiterPos1 + 1, delimiterPos2).toInt();
        blueValue = value.substring(delimiterPos2 + 1).toInt();

        // RGB 값을 LED의 밝기로 변환하여 제어합니다.
        analogWrite(RED_PIN, 255 - redValue);
        analogWrite(GREEN_PIN, 255 - greenValue);
        analogWrite(BLUE_PIN, 255 - blueValue);
      }
    }
  }
};

void setup() {
  // BLE 초기화하고 이름을 "RGB LED Control"로 설정합니다
  BLEDevice::init("RGB LED Control");
  pServer = BLEDevice::createServer();
  pService = pServer->createService(SERVICE_UUID);
  
  // RGB 특성 생성 및 설정
  pRGBCharacteristic = pService->createCharacteristic(
    RGB_CHARACTERISTIC_UUID,
    BLECharacteristic::PROPERTY_WRITE
  );  
  pRGBCharacteristic->setCallbacks(new MyCallbacks());

  // Notify/Indicate 특성 생성 및 설정
  pCharacteristic = pService->createCharacteristic(
                      NOTYFY_CHARACTERISTIC_UUID,
                      BLECharacteristic::PROPERTY_NOTIFY |
                      BLECharacteristic::PROPERTY_INDICATE
                    );
    // Create a BLE Descriptor
  pCharacteristic->addDescriptor(new BLE2902());

  // 서비스를 서버에 추가
  pService->start();

  // BLE 광고 시작
  BLEAdvertising *pAdvertising = pServer->getAdvertising();
  pAdvertising->start();

    // 모든 핀을 HIGH로 설정하여 LED를 꺼진 상태로 초기화합니다.
  digitalWrite(RED_PIN, HIGH);
  digitalWrite(GREEN_PIN, HIGH);
  digitalWrite(BLUE_PIN, HIGH);
}

void loop() {
  // RGB 값을 16진수 형태로 변환하여 Notify
  char hexValue[8]; 
  sprintf(hexValue, "#%02X%02X%02X", redValue, greenValue, blueValue);
  //Notify 특성의 값을 hexValue로 설정합니다.
  pCharacteristic->setValue(hexValue); 
  pCharacteristic->notify(); //Notify를 통해 값을 전달합니다.

  delay(100);  // 알림 간격을 조절할 수 있습니다.
}
```
실행 결과를 "nRF Connect for Mobile”APP을 설치하여 확인해 보자.
사진의 순서대로 설치하고 설정하면 쉽게 따라할 수 있다.


![스크린샷 2024-04-02 201117](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/f86e89d8-d477-4414-9b2f-9d1b1ee23899)

RGB LED control을 connect 한다.

![스크린샷 2024-04-02 201448](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/5f86b886-29aa-44ac-9ba6-c62866062a98)


![스크린샷 2024-04-02 200719](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/399c3447-8629-4636-91f2-fa01e789cbbd)

![스크린샷 2024-04-02 200820](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/0464095b-a674-4d07-9f44-c92a68e5b717)

출력 확인

![스크린샷 2024-04-02 202117](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/68051d82-f7e4-49de-aa04-0c6d70466960)
