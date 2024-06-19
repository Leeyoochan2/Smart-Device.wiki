# 목차
### firebase 프로젝트 만들기
### firebase 설정
### 실습 1
### 실습 2
### 실습 3 - 빛 센서 값 변화량 실시간 표시 앱
### 실습 4 - 웹사이트 호스팅

# firebase 프로젝트 만들기


![스크린샷 2024-05-21 231848](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/f6ba32a4-b74e-422f-b5be-4089092745ab)


![스크린샷 2024-05-21 231858](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/e5798c24-d386-4e7f-8017-0aca1a9627a5)

* 프로젝트 만들기를 클릭후 위와같이 이름을 입력한다. 프로젝트를 만들 때 Google 애널리틱스 약관에 동의함을 체크 후 프로젝트를 만든다.

* 데이터베이스 설정에서는 실시간 데이터 베이스 위치를 미국으로 하고, "테스트 모드"애서 시작한다.

![스크린샷 2024-05-21 232506](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/5c5fb577-437b-483e-9e3a-a33b0505af2d)

규칙은 위와같이 설정한다.

이후 Authentication을 익명으로 시작하면 프로젝트 설정에서 아래와같은 정보를 얻을 수 있다.


![스크린샷 2024-05-21 232806](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/71863c1b-b131-4671-ae7b-944e041da931)

# 실습 1

코드
```
#include <WiFi.h>
#include <FirebaseESP32.h>

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "your_firebase_host"
#define FIREBASE_AUTH "your_firebase_auth"
#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();

  // API 키를 할당합니다.(필수)
  config.api_key = FIREBASE_AUTH;

  //RTDB URL을 할당합니다.(필수)
  config.database_url = FIREBASE_HOST;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")) {
    Serial.println("ok");
    signupOK = true;
  } else {
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
  config.token_status_callback = tokenStatusCallback;

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
  // 내장 LED 핀 설정
  pinMode(LED_PIN, OUTPUT);

  // "/ledState" 경로를 0으로 초기화
  if (Firebase.ready() && signupOK) {
    if (Firebase.RTDB.setInt(&firebaseData, "/ledState", 0)) {
      Serial.println("PASSED");
      Serial.println("PATH: " + firebaseData.dataPath());
      Serial.println("TYPE: " + firebaseData.dataType());
    } else {
      Serial.println("FAILED");
      Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}
void loop() {
  // Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
  if (Firebase.ready() && signupOK && (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();

    // Firebase에서 LED 상태 가져오기
    int ledState = 0;
    if (Firebase.RTDB.getInt(&firebaseData, "/ledState")) {
      if (firebaseData.dataType() == "int") {
        ledState = firebaseData.intData();
        Serial.println(ledState);
        if (ledState == 1) {
          digitalWrite(LED_PIN, HIGH);
        } else {
          digitalWrite(LED_PIN, LOW);
        }
      }
    } else {
      Serial.println(firebaseData.errorReason());
    }
  }
}

```
## 출력

https://github.com/Leeyoochan2/Smart-Device/assets/163286129/ed2b5d7a-d648-490d-842e-18e5289b41bc


# 실습 2

코드
```
#include <WiFi.h>
#include <FirebaseESP32.h>

// 토큰 생성 프로세스 정보 제공
#include "addons/TokenHelper.h"
// RTDB 페이로드 출력 정보 및 기타 도움 함수 제공
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "your_firebase_host"  // URL
#define FIREBASE_AUTH "your_firebase_auth"  // API key
#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"


// Firebase 객체 정의
FirebaseData fbdo;
FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;

// 데이터베이스 주 경로
String databasePath = "/room1";
String sensorPath = "/lightsensor";
String timePath = "/timestamp";

/// 부모 노드 (현재 시간 정보로 매 루프마다 업데이트)
String parentPath;

int timestamp;
FirebaseJson json;

const char* ntpServer = "pool.ntp.org";

// 빛 센서 핀
int sensorPin = 34;

// 타이머 변수 (새로운 측정 값을 20초마다 전송)
unsigned long sendDataPrevMillis = 0;
unsigned long timerDelay = 60000;  //1 minutes

// WiFi 초기화
void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
// 현재 epoch 시간을 가져오는 함수
unsigned long getTime() {
  time_t now;
  struct tm timeinfo;
  if (!getLocalTime(&timeinfo)) {
    //Serial.println("Failed to obtain time");
    return (0);
  }
  time(&now);
  return now;
}

void setup() {
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();
  configTime(0, 0, ntpServer);

  // API 키 할당 (필수)
  config.api_key = FIREBASE_AUTH;

  // RTDB URL 할당 (필수)
  config.database_url = FIREBASE_HOST;

  Firebase.reconnectWiFi(true);
  fbdo.setResponseSize(4096);

  /* 회원 가입 */
  if (Firebase.signUp(&config, &auth, "", "")) {
    Serial.println("ok");
    signupOK = true;
  } else {
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 장기 실행 토큰 생성 작업에 대한 콜백 함수 할당
  config.token_status_callback = tokenStatusCallback;

  // 토큰 생성 최대 재시도 횟수 할당
  config.max_token_generation_retry = 5;

  // Firebase 인증 및 설정과 함께 라이브러리 초기화
  Firebase.begin(&config, &auth);
}

void loop() {

  // Send new readings to database
  if (Firebase.ready() && signupOK
      && (millis() - sendDataPrevMillis > timerDelay
          || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();

    // 현재 타임스탬프 가져오기
    timestamp = getTime();
    Serial.print("time: ");
    Serial.println(timestamp);

    parentPath = databasePath + "/" + String(timestamp);

    json.set(sensorPath.c_str(), String(analogRead(sensorPin)));
    json.set(timePath, String(timestamp));
    Serial.println("Set json... ");
    if (Firebase.setJSON(fbdo, parentPath.c_str(), json))
      Serial.println("ok");
    else
      Serial.println(fbdo.errorReason());
  }
}

```
## 출력

https://github.com/Leeyoochan2/Smart-Device/assets/163286129/26f97577-aa7f-4a4f-8ad8-09300f14cb4b


![스크린샷 2024-05-20 232606](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/b51f008a-e859-4e20-a6dd-752cd77fb9da)


# 실습 3 - 빛 센서 값 변화량 실시간 표시 앱

* "</>" 아이콘을 클릭 후에 웹 닉네임에 "Light-Sensor-Web-App" 작성
* <script> 태그 사용으로 클릭 후 아래의 사진의 코드를 복사하기

![스크린샷 2024-05-21 233852](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/3b5e6362-8eec-4b48-a5f2-24c1d2d17111)


* 아래의 코드를 index.html로 저장해야함

코드
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate" />
    <meta http-equiv="Pragma" content="no-cache" />
    <meta http-equiv="Expires" content="0" />
    <title>ESP 데이터 기록 Firebase 앱</title>
    <style>
        #chart_div {
            width: 1200px;
            height: 500px;
        }
    #gauge_div {
        height: 300px;
    }

    div {
        display: table;
        margin-right: auto;
        margin-left: auto;
    }
</style>
<!-- Firebase SDK 포함 -->
<script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>

<!-- 필요한 Firebase 기능만 포함 -->
<script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-auth.js"></script>
<script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>

&lt;script>
// 웹 앱의 Firebase 구성
const firebaseConfig = {
    apiKey: "API 키",
    authDomain: "esp32-light-sensor-49d0d.firebaseapp.com",
    databaseURL: "https://esp32-light-sensor-49d0d-default-rtdb.firebaseio.com",
    projectId: "esp32-light-sensor-49d0d",
    storageBucket: "esp32-light-sensor-49d0d.appspot.com",
    messagingSenderId: "473819592135",
    appId: "1:473819592135:web:f839002c4c51d1daa4d5e2"
};

// Firebase 초기화
firebase.initializeApp(firebaseConfig);

// 인증과 데이터베이스 참조 생성
const auth = firebase.auth();
const db = firebase.database();
&lt;/script>

</head>
<body>

<div>
<div id="chart_div">
</div>
<div>
<div id="gauge_div">
</div>
<script type="text/javascript"
src="https://www.gstatic.com/charts/loader.js"></script>
<script>
// 현재 차트 패키지 로드
google.charts.load('current', {
packages: ['corechart', 'line', 'gauge'],
});
// API가 로드되었을 때 콜백 함수 설정
google.charts.setOnLoadCallback(drawChart);
function drawChart() {
// 기본 값으로 데이터 객체 생성
let data = google.visualization.arrayToDataTable([
['Time', 'Light Sensor'],
["00:00", 0],
]);

let gauge_data = google.visualization.arrayToDataTable([
['Light Sensor'],
[0],
]);

// 제목, 색상 등이 포함된 옵션 객체 생성
let options = {
max: 2048, //4096,
hAxis: {
//textPosition: 'none',
},
vAxis: {

},
};

// 차트 그리기
let chart = new google.visualization.LineChart(
document.getElementById('chart_div')
);
chart.draw(data, options);

let gauge_chart = new google.visualization.Gauge(
    document.getElementById('gauge_div')
);
gauge_chart.draw(gauge_data, options);

// 데이터베이스 경로
var dbPath = 'room1';

// 데이터베이스 참조
var dbRef = firebase.database().ref(dbPath);

// 표시할 최대 데이터 행 수
let maxDatas = 50;

// 최신 측정값 가져와서 차트에 표시 (표시되는 측정값 수는 chartRange 값에 해당)
dbRef.orderByKey().limitToLast(maxDatas).on('child_added', snapshot =>{
var jsonData = snapshot.toJSON(); // 예: {lightsensor: 2502, timestamp:1641317355}

// 값 저장
var lightsensor = Number(jsonData.lightsensor);
var timestamp = epochToDateTime(jsonData.timestamp);

// 차트에 값 표시
if (data.getNumberOfRows() > maxDatas) {
data.removeRows(0, data.getNumberOfRows() - maxDatas);
}
data.addRow([timestamp, lightsensor]);
chart.draw(data, options);

gauge_data.setValue(0, 0, lightsensor);
gauge_chart.draw(gauge_data, options);
});
}
// 에포크 Time을 JavaScript Date 객체로 변환
function epochToJsDate(epochTime){
return new Date(epochTime*1000);
}

// Time을 사람이 읽을 수 있는 형식 (HH:MM)으로 변환
function epochToDateTime(epochTime) {
var epochDate = new Date(epochToJsDate(epochTime));
var dateTime =
("00" + epochDate.getHours()).slice(-2) +
":" +
("00" + epochDate.getMinutes()).slice(-2);
return dateTime;
}
&lt;/script>

</body>
</html>

```

# 출력

![스크린샷 2024-05-21 235038](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/05b3130a-073e-4d44-8190-372c6105497d)


# 실습 4 - 웹사이트 호스팅

* [https://firebase.google.com/docs/cli?hl=ko에서](https://firebase.google.com/docs/cli?hl=ko%EC%97%90%EC%84%9C) Firebase CLI 설치
*  독립 실행형 바이너리 - Windows용 Firebase CLI설치
* 설치 후 실행
* 다음 일련의 과정을 실행한다.

![스크린샷 2024-05-21 235432](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/dc02b83d-da83-4f99-a27d-1d598b17c7d6)

다음 명령어를 실핼하여 Firebase 프로젝트 리스트를 확인

![스크린샷 2024-05-21 235450](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/e68a2a98-fcf8-410b-a172-b691d9e65bcf)

다음 명령어를 실행하여 프로젝트 및 hostiong 설정을 진행.

![스크린샷 2024-05-21 235501](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/3563a3d8-effe-4975-b017-622a7905de9f)

![스크린샷 2024-05-21 235510](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/3334ebd1-4186-4903-adb7-da7fc8206c9f)

index.html을 c or d 폴더로 복사

![스크린샷 2024-05-21 235518](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/d9d41f7a-c5c2-4239-ae41-1cdd09749292)

명령어를 사용하여 웹 앱 호스팅을 시작

![스크린샷 2024-05-21 234811](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/6854185d-9235-4228-8d3f-42b22e7b4914)

## 출력

![스크린샷 2024-06-19 143953](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/51cdeb3b-7573-4dbc-a4f1-a76fef4995bf)




