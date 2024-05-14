# 목차
###  MQTT
### MQTT란
### MQTT구성요소

## 실습
### 초음파 센서 거리측정
### 초음파 센서 값 Publish
### 능동 부저 제어
### 능동 부저 Subscriber


# MQTT
### MQTT란
MQTT는 머신 대 머신 통신에 사용되는 표준 기반 메시징 프로토콜이다. 스마트 센서, 웨어러블 및 기타 사물 인터넷(IoT) 디바이스는 일반적으로 리소스 제약이 있는 네트워크를 통해 제한된 대역폭으로 데이터를 전송하고 수신해야 한다. 이러한 IoT 디바이스는 MQTT를 데이터 전송에 사용하는데, 구현이 쉽고 IoT 데이터를 효율적으로 전달할 수 있기 때문이다. MQTT는 디바이스에서 클라우드로, 클라우드에서 디바이스로의 메시징을 지원한다.

![스크린샷 2024-05-14 221347](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/7f548399-2385-4306-93f7-80c00fad02f2)


### MQTT 구성요소
MQTT는 아래와 같이 클라이언트와 브로커를 정의하여 게시/구독 모델을 구현한다.

* MQTT 클라이언트    
MQTT 클라이언트는 서버부터 MQTT 라이브러리를 실행하는 마이크로컨트롤러에 이르는 모든 디바이스가 될 수 있다. 클라이언트는 메시지를 보내는 경우 게시자 역할을, 메시지를 수신하는 경우 수신자 역할을 한다. 기본적으로 네트워크를 통해 MQTT를 사용하여 통신하는 모든 디바이스를 MQTT 클라이언트 디바이스라고 할 수 있다.

* MQTT 브로커    
MQTT 브로커는 여러 클라이언트 간의 메시지를 조정하는 백엔드 시스템이. 브로커는 메시지 수신 및 필터링, 각 메시지를 구독하는 클라이언트 식별, 메시지 전송 등과 같은 작업을 담당한다. 또한 다음과 같은 다른 태스크도 처리한다.

1.  MQTT 클라이언트 권한 부여 및 인증
2.  추가 분석을 위해 다른 시스템으로 메시지 전달
3.  누락된 메시지 및 클라이언트 세션 처리
* MQTT 연결       
클라이언트와 브로커는 MQTT 연결을 사용하여 통신을 시작한다. 클라이언트는 CONNECT 메시지를 MQTT 브로커로 보내 연결을 시작한다. 브로커는 CONNACK 메시지로 응답하여 연결이 설정되었음을 확인한다. MQTT 클라이언트와 브로커는 모두 TCP/IP 스택이 있어야 통신할 수 있다. 클라이언트는 서로 연결되지 않으며 브로커에만 연결다.

### MQTT 와HTTP 비교

![스크린샷 2024-05-14 222130](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/3c8e00a1-cc9e-479d-b4f5-bd9c392299bf)
![스크린샷 2024-05-14 222145](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/d747205e-537e-4a89-aa0a-0455ed3015b8)


# 실습
### 초음파 센서 거리측정

## 구성

![스크린샷 2024-05-14 222323](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/bd78b077-6889-4544-833d-5393143a04d3)

## 코드
```
const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

long duration;          // 음파의 왕복 시간(마이크로초)
float distanceCm;       // 거리(cm)
float distanceInch;     // 거리(인치)

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (통신 속도: 115200bps)
  pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력으로 설정
  pinMode(echoPin, INPUT);   // 에코 핀을 입력으로 설정
}

void loop() {
  digitalWrite(trigPin, LOW);           // 트리거 핀 LOW로 초기화
  delayMicroseconds(2);                 // 2 마이크로초 대기
  digitalWrite(trigPin, HIGH);          // 트리거 핀 HIGH로 설정하여 초음파 송신
  delayMicroseconds(10);                // 10 마이크로초 동안 
  digitalWrite(trigPin, LOW);           // 초음파 송신 종료
  
  duration = pulseIn(echoPin, HIGH);     // 에코 핀에서 초음파의 왕복 시간 측정
  
  distanceCm = duration * 0.034/2; // 거리 계산
  
  distanceInch = distanceCm * 0.393701; // 인치로 변환
  
  Serial.print("Distance: ");
  Serial.print(distanceCm);              // 거리 (cm)
  Serial.print("(cm)  ");
  Serial.print(distanceInch);            // 거리 (인치)
  Serial.println("(inch)");
  
  delay(1000);                           // 1초 대기
}
```

## 출력

![스크린샷 2024-05-14 223446](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/9cff7b15-00ae-44d7-9026-4580d10b0957)

거리에따라 Distance값이 바뀜을 시리얼 모니터를 통해 확인할 수 있다.

# 초음파 센서 값 Publish
## 코드
```
#include <WiFi.h>          //Wi-Fi 연결 관련 라이브러리
#include <PubSubClient.h>  //MQTT 프로토콜을 사용하기 위한 라이브러리

// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "iptimeyc_5G";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "0314440778";  // 사용하는 WiFi 네트워크 비밀번호

const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883;

WiFiClient espClient;
PubSubClient client(espClient);

long lastMsgTime = 0;

void setup() {
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, mqttPort);

  pinMode(echoPin, INPUT);  // 에코 핀을 입력으로 설정
  // 트리거 핀 초기화
  pinMode(trigPin, OUTPUT);
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
}

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void reconnect() {
  // 연결이 될 때까지 반복
  while (!client.connected()) {
    Serial.print("MQTT 연결 시도 중...");
    // 랜덤 클라이언트 ID 생성
    String clientId = "ESP32Client-";
    clientId += String(random(0xffff), HEX);
    Serial.print("클라이언트 ID: ");
    Serial.println(clientId);
    // 연결 시도
    if (client.connect(clientId.c_str())) {
      Serial.println("연결됨");
    } else {
      Serial.print("실패, rc=");
      Serial.print(client.state());
      Serial.println(" 5초 후 다시 시도");
      // 5초 대기 후 다시 시도
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  // 클라이언트가 메시지를 처리하고 서버와 연결 유지
  client.loop();

  long now = millis();
  if (now - lastMsgTime > 1000) {  //1초 간격
    lastMsgTime = now;
    // 초음파 센서 값을 읽어옵니다.
    float sensorValue = readUltrasonicSensor();
    char sensorString[8];
    dtostrf(sensorValue, 1, 2, sensorString);
    client.publish("user1/esp32/ultra", sensorString);
  }
}

float readUltrasonicSensor() {
  // 트리거 핀을 10 마이크로초 동안 HIGH로 설정하여 초음파를 발사합니다.
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // 에코 핀에서 펄스의 지속 시간을 측정합니다.
  pinMode(echoPin, INPUT);
  float duration = pulseIn(echoPin, HIGH);

  // 소리의 속도를 기준으로 거리를 계산합니다.(343m/s로 가정)
  float distance = duration * 0.0343 / 2.0;

  return distance;
}
```
## 연결
![스크린샷 2024-05-14 223446](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/bffbb768-4f84-48b3-b962-a6eb9f9c1376)

연결 확인 후 앱 설치 및 이하의 과정 사진첨부 


![스크린샷 2024-05-14 231102](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/587ee941-3565-4680-aa6b-d6ef8af7d701)

connection 설정 후 생성한 connection 들어가고 위와같이 작성한다. 

![스크린샷 2024-05-14 231124](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/cc88fd7c-1d14-45d5-b8db-345973517d88)


panel을 추가하고  
필드	값

Panel Name	초음파센서값

Topic	user1/esp32/ultra

Max visible Line	1
으로 작성 후에 실행하면 앱에서 실시간으로 Distance를 알 수 있다.

# 능동 부저 제어
## 구성

![스크린샷 2024-05-14 222403](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/bced6e3d-96e7-4ad1-ab3a-95c5c35629b8)

## 코드
```
const int buzzerPin = 2; //led 핀 번호 설절
 
void setup (){
  pinMode (buzzerPin,OUTPUT );//buzzerPin 을 출력으로 설정
}
 
void loop (){
  digitalWrite (buzzerPin, HIGH ); //buzzerPin 에 HIGH 값 쓰기
  delay (500 ); // 0.5 초 기다리기
  digitalWrite (buzzerPin, LOW ); //buzzerPin 에 LOW 값 쓰기
  delay (1000 ); // 1 초 기다리기
}
```

## 출력

https://github.com/Leeyoochan2/Smart-Device/assets/163286129/75462424-d931-441c-b13e-043afedc75fa


# 능동 부저 Subscriber
## 코드
```
#include <WiFi.h>
#include <PubSubClient.h>
 
// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "iPhone.L";
const char* password = "qwer1234";

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883 ;
const char * mqttTopic = "user1/esp32/buzzer"; // 사용자에 맞게 변경
const int buzzerPin = 2 ; // 부저에 연결된 GPIO 핀 번호
 
WiFiClient espClient;
PubSubClient client(espClient);

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
 
void setup(){
    // 시리얼 통신 초기화
  Serial.begin(115200);
  // Wi-Fi 연결 설정
  setup_wifi();

  client.setServer(mqtt_server, mqttPort);
  client.setCallback(callback);
 
  // 부저 핀을 출력 모드로 설정
  pinMode(buzzerPin,OUTPUT);
}
 
void loop(){
  if(!client.connected()){
    reconnect();
  }
  client.loop();//MQTT 클라이언트를 유지하기 위해 호출
}
 
void callback(char*topic , byte *payload , unsigned int length){
  Serial.print("Receivedmessage: ");
  Serial.print(topic);
  Serial.print(" ");
  for(int i = 0 ; i <length;i++){
    Serial.print((char)payload[i]);
  }
  Serial.println();
 
  if(strcmp(topic, mqttTopic)== 0){
    if(payload[0] == '1'){
     // 부저를 켜는 코드 작성
     digitalWrite(buzzerPin, HIGH); 
    }else if(payload[0] == '0'){
     // 부저를 끄는 코드 작성
     digitalWrite(buzzerPin, LOW); 
    }
  }
}
 
void reconnect(){
  while(!client.connected()){
    Serial.print("Connectingto MQTT Broker...");
   String clientId = "ESP32Client-";
   clientId += String(random(0xffff), HEX);
    if(client.connect(clientId.c_str())){
     Serial.println("Connected to MQTT Broker");
     client.subscribe(mqttTopic);
    }else {
     Serial.print("Failed, rc=");
     Serial.print(client.state());
     Serial.println("Retrying in 5 seconds...");
     delay(5000);
    }
  }
}
```
## 연결
새로운 대시보드 생성하고 앞선 Publish처럼 패널을 추가적으로 생성한다.

![스크린샷 2024-05-14 234216](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/1cbdc9a1-6bbd-4ce0-af50-f1e82d91f50e)


부저 스위치를 on/off로 바꾸면서 소리를 제어할 수 있다.

![스크린샷 2024-05-14 234228](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/d4574366-1f6e-491a-9337-d383206a89e2)





















