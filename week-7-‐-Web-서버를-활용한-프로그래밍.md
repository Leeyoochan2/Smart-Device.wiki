# 목차
### 강의요약
### DHT 온습도 제어 실습1
### DHT 온습도 제어 실습2
### Web 서버를 이용한 내부 LED 점등1
### Web 서버를 이용한 내부 LED 점등2

## 강의요약

### 포트
인터넷 프로토콜 스위트에서 포트(port)는 운영 체제 통신의 종단점이다. 컴퓨터와 컴퓨터 또는 컴퓨터와 다른 장치들(프린터, 마우스 등)을 연결하는 하드웨어 인터페이스를 의미하기도 한다. 이 용어는 하드웨어 장치에도 사용되지만, 소프트웨어에서는 네트워크 서비스나 특정 프로세스를 식별하는 논리 단위이다. 주로 포트를 사용하는 프로토콜은 전송 계층 프로토콜이라 하며, 예를 들어 전송 제어 프로토콜(TCP)와 사용자 데이터그램 프로토콜(UDP)가 있다. 각 포트는 번호로 구별되며 이 번호를 포트 번호라고 한다. 포트 번호는 IP 주소와 함께 쓰여 해당하는 프로토콜에 의해 사용된다.

URI 문법에 의해서 사용 및 표기할 수 있으며, IP 주소와 함께 URL을 표기하는 예는 다음과 같다.

ftp://000.000.000.000:21
위 표기에서 ftp://는 URI 스킴과 구분 기호를, 000.000.000.000은 IP 주소를 의미하며 : 다음의 21은 포트 번호를 의미한다.

포트 번호를 생략 가능한 경우가 있는데 예를 들면,

http://000.000.000.000
위와 같은 같은 월드 와이드 웹 URL은 기본적으로 80번 포트를 사용하므로 웹 브라우저는 자동적으로 이를 다음과 같은 의미로 처리한다.

http://000.000.000.000:80


## 포트 포워딩
네트워크에서 특정 포트로 들어오는 트래픽을 다른 포트로 리디렉션하는 프로세스를 뜻한다. 이는 일반적으로 공유 인터넷 연결이나 방화벽 뒤에 있는 사설 네트워크의 장치들이 외부에서 접근할 수 있도록 하는 데 사용된다.
작동원리는 라우터나 방화벽은 포트 포워딩 규칙을 설정하여 특정 포트로 들어오는 트래픽을 내부 네트워크의 특정 장치로 전송하게 하거나
외부에서 내부 서비스에 접속하려는 경우, 라우터는 외부에서 들어오는 요청을 내부 서비스가 사용하는 포트로 리디렉션하여 내부 서비스에 접속할 수 있도록 한다.



## DHT 온습도 제어 실습1

* 실습 준비물 : ESP32, ESP32 확장실드, DH11 센서모듈

* 라이브러리 설치 : "DHT sensor library by Adafruit"를 설치해준다.

* 구성

![스크린샷 2024-04-23 180107](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/ee811d35-bcad-4bc4-8933-cd107705d961)



코드
```
#include 

#define DHTPIN 18          // DHT11 센서에 연결된 핀 번호

// 사용 중인 센서 유형으로 변경하세요. DHT11, DHT22, DHT21
#define DHTTYPE DHT11     // DHT 센서 유형

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  dht.begin();
}

void loop() {
  delay(2000);  // 2초마다 센서 값을 읽습니다.

  // 온도 및 습도 값 읽기
  float temperature = dht.readTemperature();
  float humidity = dht.readHumidity();

  // 센서 값 출력
  Serial.print("온도: ");
  Serial.print(temperature);
  Serial.print(" °C, 습도: ");
  Serial.print(humidity);
  Serial.println(" %");
}

```
## 출력


![스크린샷 2024-04-23 180346](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/45afb77c-da10-4419-8a76-c6d78af93990)


DH11 센서가 온도와 습도를 측정해 2초 간격(delay(2000))으로 시리얼 모니터에 측정 값을 출력한다.


### DHT 온습도 제어 실습2

코드
```
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>
#include <Adafruit_Sensor.h>
#include <DHT.h>

// 실습 환경의 WIFI아이디와 비밀번호로 수정하세요.
const char* ssid = "네트워크_SSID";
const char* password = "네트워크_비밀번호";

#define DHTPIN 18     // DHT 센서에 연결된 디지털 핀

// 사용 중인 센서 유형으로 변경하세요. DHT11, DHT22, DHT21
#define DHTTYPE    DHT11     // 
// 온습도 센서 객체 생성
DHT dht(DHTPIN, DHTTYPE);

// 80번 포트에서 AsyncWebServer 객체 생성
AsyncWebServer server(80);

// DHT 온도 읽기 함수
String readDHTTemperature() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  // 기본값으로 섭씨로 온도 읽기
  float t = dht.readTemperature();
  // 화씨로 온도 읽으려면 매개 변수를 true로 설정
  //float t = dht.readTemperature(true);
  // 읽기 실패 시 조기에 종료하고 다시 시도합니다.
  if (isnan(t)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(t);
    return String(t);
  }
}

// DHT 습도 읽기 함수
String readDHTHumidity() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  float h = dht.readHumidity();
  if (isnan(h)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(h);
    return String(h);
  }
}

// 인덱스 HTML 페이지
const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE HTML>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" 
    href="https://use.fontawesome.com/releases/v5.7.2/css/all.css" 
    integrity=
    "sha384-fnmOCqbTlWIlj8LyTjo7mOUStjsKC4pOpQbqyi7RrhN7udi9RwhKkMHpvLbHG9Sr" 
    crossorigin="anonymous">
  <style>
    html {
      font-family: Arial;
      display: inline-block;
      margin: 0px auto;
      text-align: center;
    }
    h2 { font-size: 3.0rem; }
    p { font-size: 3.0rem; }
    .units { font-size: 1.2rem; }
    .dht-labels {
      font-size: 1.5rem;
      vertical-align: middle;
      padding-bottom: 15px;
    }
  </style>
</head>
<body>
  <h2>ESP32 DHT Server</h2>
  <p>
    <i class="fas fa-thermometer-half" style="color:#059e8a;"></i>
    <span class="dht-labels">온도</span>
    <span id="temperature">%TEMPERATURE%</span>
    <sup class="units">&deg;C</sup>
  </p>
  <p>
    <i class="fas fa-tint" style="color:#00add6;"></i>
    <span class="dht-labels">습도</span>
    <span id="humidity">%HUMIDITY%</span>
    <sup class="units">&percnt;</sup>
  </p>
</body>
<script>
setInterval(function() {
  // XMLHttpRequest 객체를 사용하여 "/temperature" 엔드포인트로 GET 요청을 전송
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      // 요청이 완료되고 성공적인 응답을 받았을 때, 온도 값을 업데이트합니다.
      document.getElementById("temperature").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/temperature", true);
  xhttp.send();
}, 2000); // 2초 간격으로 업데이트합니다.

setInterval(function() {
  // XMLHttpRequest 객체를 사용하여 "/humidity" 엔드포인트로 GET 요청을 전송
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      // 요청이 완료되고 성공적인 응답을 받았을 때, 습도 값을 업데이트합니다.
      document.getElementById("humidity").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/humidity", true);
  xhttp.send();
}, 2000); //2초 간격으로 업데이트합니다.
</script>
</html>
)rawliteral";

// 플레이스홀더를 DHT 값으로 대체하는 함수
String processor(const String& var){
  if(var == "TEMPERATURE"){
    return readDHTTemperature();
  }
  else if(var == "HUMIDITY"){
    return readDHTHumidity();
  }
    return String();
}

void setup(){
  // 디버깅용 시리얼 포트 설정
  Serial.begin(115200);

  dht.begin();

  // Wi-Fi 연결
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Wi-Fi에 연결 중...");
}

// ESP32 로컬 IP 주소 출력
Serial.println(WiFi.localIP());

// 루트(/) 웹 페이지 라우팅
server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/html", index_html, processor);
});

// "/temperature" 엔드포인트에 대한 GET 요청 처리
server.on("/temperature", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/plain", readDHTTemperature().c_str());
});

// "/humidity" 엔드포인트에 대한 GET 요청 처리
server.on("/humidity", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/plain", readDHTHumidity().c_str());
});

// 서버 시작
server.begin();
}

void loop(){

}
```

출력

![스크린샷 2024-04-23 183628](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/71bab2cf-0170-4adf-b44b-070fed2432ef)



시리얼 모니터에 나타난 Ip(172.20.10.2)로 접속해보면 위 사진과 같이 온습도를 보여주는 화면이 출력된다.


작동원리
1. WI-FI연결
2. html의 body에 자리표시자 %TEMPERATURE% ,%HUMIDITY% 지정
3. 2초마다 GET방식으로 온도값을 요청하는 script함수를 정의. ESP32로 부터 받은 Text를 html의자리 표시자에 업데이트.





## Web 서버를 이용한 내부 LED 점등1
아래의 코드는 html을 활용하여 버튼은 생성하고 누를 때마다 Wifi를 통해 보드의 LED가 점등된다.

코드
```
// Import required libraries
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>

// Replace with your network credentials
const char* ssid = "iPhone.L";
const char* password = "qwer1234";

// 현재 출력 상태를 저장하는 보조 변수
String output2State = "off";

// GPIO 핀에 출력 변수 할당
const int output2 = 2;

// Create AsyncWebServer object on port 80
AsyncWebServer server(80);

const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="data:,">
  <style>
    html { font-family: Helvetica; display: inline-block; 
            margin: 0px auto; text-align: center; }
    .button { background-color: #4CAF50; border: none; 
              color: white; padding: 16px 40px; text-decoration: none; 
              font-size: 30px; margin: 2px; cursor: pointer; }
    .button2 { background-color: #555555; }
  </style>
</head>
<body>
  <h1>ESP32 웹 서버</h1>
  <p>GPIO 2 - 상태 %STATE%</p>
  %BUTTON%
</body>
</html>
)rawliteral";

// Replaces placeholder with button section in your web page
String processor(const String& var){
  //Serial.println(var);
  if(var == "STATE")
  {
    return output2State;
  }
  if(var == "BUTTON"){
    String buttons = "";
    
    if (output2State == "off")
    {
      buttons += "<p><a href=\"/2/on\"> \
                  <button class=\"button\">ON</button></a></p>";
    }
    else
    {
      buttons += "<p><a href=\"/2/off\"> \
                  <button class=\"button button2\">OFF</button></a></p>";
    }
    return buttons;
  }
  return String();
}

void setup(){
  // Serial port for debugging purposes
  Serial.begin(115200);
  delay(3000);

  // 출력 변수를 출력으로 초기화
  pinMode(output2, OUTPUT);
  // 출력을 LOW로 설정
  digitalWrite(output2, LOW);
  
  // SSID와 비밀번호로 Wi-Fi 네트워크에 연결
  Serial.print("연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  // 로컬 IP 주소 출력 및 웹 서버 시작
  Serial.println("");
  Serial.println("Wi-Fi 연결됨.");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
  
  // Route for root / web page
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/on 
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/off
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    request->send_P(200, "text/html", index_html, processor);
  });
  
  // Start server
  server.begin();
}

void loop() {

}
```
## 출력

https://github.com/Leeyoochan2/Smart-Device/assets/163286129/81e6b578-047f-49e9-adbc-9a206e9eaa89



시리얼 모니터에 출력된 IP주소를 접속하면 위와 같이 실행됨을 알 수 있다.

## Web 서버를 이용한 내부 LED 점등2

이번에는 웹 서버의 주소 뒤에 명령어를 직접 입력하여 LED를 컨트롤하려고 한다.

코드
```
#include <WiFi.h>
#include <ESPAsyncWebServer.h>
#include <AsyncTCP.h>

const char* ssid = "yourSSID";          // WiFi 네트워크 이름
const char* password = "yourPassword";  // WiFi 비밀번호

String output2State = "off";  // GPIO 핀의 초기 상태
const int output2 = 2;        // GPIO 핀 번호

AsyncWebServer server(80);    // 서버 포트 설정

void handleRoot(AsyncWebServerRequest *request) {
  String message = "GPIO 2 현재 상태: " + output2State;
  request->send(200, "text/plain", message);
}

void handleGpioOn(AsyncWebServerRequest *request) {
  Serial.println("GPIO 2 ON");
  output2State = "on";
  digitalWrite(output2, HIGH);
  String message = "GPIO 2 변경됨: ON";
  request->send(200, "text/plain", message);
}

void handleGpioOff(AsyncWebServerRequest *request) {
  Serial.println("GPIO 2 OFF");
  output2State = "off";
  digitalWrite(output2, LOW);
  String message = "GPIO 2 변경됨: OFF";
  request->send(200, "text/plain", message);
}

void setup() {
  Serial.begin(115200);
  pinMode(output2, OUTPUT);
  digitalWrite(output2, LOW);

  // WiFi에 연결
  WiFi.begin(ssid, password);
  Serial.print("WiFi 연결 중");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.println("연결된 WiFi 네트워크: " + String(ssid));
  Serial.println("IP 주소: " + WiFi.localIP().toString());

  // 루트 경로 설정
  server.on("/", HTTP_GET, handleRoot);

  // GPIO 핀 ON 설정 경로
  server.on("/2/on", HTTP_GET, handleGpioOn);

  // GPIO 핀 OFF 설정 경로
  server.on("/2/off", HTTP_GET, handleGpioOff);

  server.begin();  // 웹 서버 시작
}

void loop() {
  // 메인 코드에 특별한 실행 로직이 없는 경우 loop()는 비워둘 수 있습니다.
}
```
출력
실행 후 시리얼 모니터의 Ip주소로 접속하면 아래의 화면이 출력된다.

![스크린샷 2024-04-23 185708](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/91b5b8c2-bc83-46d6-9e74-703ac99fae22)


코드에서 이미 
```
  // GPIO 핀 ON 설정 경로
  server.on("/2/on", HTTP_GET, handleGpioOn);

  // GPIO 핀 OFF 설정 경로
  server.on("/2/off", HTTP_GET, handleGpioOff);
```
처럼 /2/on, /2/off를 주소끝에 입력하면 각각 연동된 함수가 실행되어 보드 내부의 LED를 컨트롤한다.



https://github.com/Leeyoochan2/Smart-Device/assets/163286129/fc32912b-bd16-4aae-ab98-2949efaeff74


