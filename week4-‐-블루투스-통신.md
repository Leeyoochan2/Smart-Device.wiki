# 목차
### 블루투스
### 클래식 방식의 데이터 송수신
## BLE 방식의 데이터 송수신1
## BLE 방식의 데이터 송수신2

# 블루투스
# 클래식 방식의 데이터 송수신
클래식 방식으로 데이터를 송수신 하는 과정은 다음과 같다.

파일 -> 예제 -> BluetoothSerial -> SerialToSerialBt

![스크린샷 2024-04-01 235426](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/857cf5cd-ba8d-4bfa-a889-23f27db887e1)

순서대로 클릭하면 새로운 창이 열리면서 다음의 코드가 작성되어 있다.

'''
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
'''


