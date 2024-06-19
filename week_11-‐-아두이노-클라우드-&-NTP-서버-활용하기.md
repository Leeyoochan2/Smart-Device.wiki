# 목차
### NTP
### 아두이노 클라우드 실습
### NTP 서버 활용 실습 1
### NTP 서버 활용 실습 2

# NTP
* What is Network Time Protocol (NTP)?
> Network Time Protocol (NTP) is an internet protocol used to synchronize with
 computer clock time sources in a network. It belongs to and is one of the oldest parts 
of the TCP/IP suite. The term NTP applies to both the protocol and the client-server programs
 that run on computers.

* How does NTP work?
> The following three steps are involved in the NTP time synchronization process:

1. The NTP client initiates a time-request exchange with the NTP server.
2. The client is then able to calculate the link delay and its local offset and adjust its local clock to match the clock at the server's computer.
3. As a rule, six exchanges over a period of about five to 10 minutes are required to initially set the clock.
Once synchronized, the client updates the clock about once every 10 minutes, usually requiring only a single message exchange, in addition to client-server synchronization.
 This transaction occurs via User Datagram Protocol (UDP) on port 123. NTP also supports broadcast synchronization of peer computer clocks.


* What are stratum levels? 
> Degrees of separation from the UTC source are defined as strata. The various strata include the following:

* Stratum 0. A reference clock receives true time from a dedicated transmitter or satellite navigation system. It is categorized as stratum 0.
* Stratum 1. A device is directly linked to the reference clock. 
* Stratum 2. A device receives its time from a stratum 1 computer.
* Stratum 3. A device receives its time from a stratum 2 computer.


# 아두이노 클라우드 실습

* 하드웨어는 다음과 같이 연결한다.

![스크린샷 2024-05-23 000708](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/10040c47-084a-4a5f-9396-0e4e7a08d3e5)

### 클라우드 세팅순서
* https://cloud.arduino.cc/ 로 들어가서 SIGN IN 으로 로그인을 한 후 우측 상단의 구름모양을 클릭한다.
* 좌측에 여러 카테고리가 있는데 이 중 "Things" 를 클릭하고 create 한다.
* 아래의 사진처럼 항목들의 이름을 rename할 수 있고 ADD를 클릭 후 사진과 같이 설정한다.

![스크린샷 2024-05-23 001008](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/628935b0-1f14-4665-b29b-cba01cfe007c)

LED 상태를 제어하기 위한 led_state 변수 추가

![스크린샷 2024-05-23 001013](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/6a190355-660e-4ef1-afef-62419877e39e)

온습도 센서를 모니터링하기 위한 temperature변수 추가

![스크린샷 2024-05-23 001020](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/8266db35-b01c-4984-938b-dfc79d93c405)

* Associated Device 안의 클립모양 아이콘을 클릭하고 “SET UP NEW DEVICE”를 선택한 뒤, “Set up a 3rd Party device”선택
* ESP32를 선택하고 드롭다운 메뉴에서 “DOIT ESP32 DEVKIT V1”을 선택한다. Device의 이름을 임의로 정할 수 있다.
* **(중요)"Security Key" 는 이 과정에서만 복사할 수 있으므로 pdf를 다운받거나 key값을 미리 저장해둔다.**
* setup - Network 섹션에서 Configure 버튼 클릭

![스크린샷 2024-05-23 001806](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/4e82e53a-d4e8-469e-8a68-7c2ecaafd9d2)

자신의 네트워크 환경에 맞게 작성 후 복사한 Security Key를 붙여넣으면 된다.

### SKETCH 탭에 대해
일반적인 “.ino” 파일과 구조가 같다. 다만, 네트워크 및 클라우드에 연결하기 위한 몇 가지 추가 코드가 있는데 예를 들어 읽기 권한을 가진 클라우드 변수를 사용하여 저장하는 코드이다. 스케치가 업로드되면 일반 스케치로 작동하지만 동시에 클라우드 변수도 업데이트된다. 또한, 읽기 및 쓰기 권한이 활성화된 변수를 생성하면 스케치 파일 하단에 함수도 생성된다. 이 변수가 변경될 때마다 실행되는 함수이다. 계속 실행돼야 하는 코드는 기존 아두이노 코드와 같이 loop() 함수에 작성하면 된다.

* 코드
```
#include "thingProperties.h"
#include "DHT.h"

int led_pin = 23;
int dh11_pin = 13;

DHT dht(dh11_pin, DHT11);

void setup() {
  pinMode(led_pin, OUTPUT);
  dht.begin();
  // Initialize serial and wait for port to open:
  Serial.begin(9600);
  // This delay gives the chance to wait for a Serial Monitor without blocking if none is found
  delay(1500);

  // Defined in thingProperties.h
  initProperties();

  // Connect to Arduino IoT Cloud
  ArduinoCloud.begin(ArduinoIoTPreferredConnection);

  /*
     The following function allows you to obtain more information
     related to the state of network and IoT Cloud connection and errors
     the higher number the more granular information you’ll get.
     The default is 0 (only errors).
     Maximum is 4
  */
  setDebugMessageLevel(2);
  ArduinoCloud.printDebugInfo();
}

void loop() {
  ArduinoCloud.update();
  // Your code here
  // Read temperature as Celsius (the default)
  temperature = dht.readTemperature();

  // Check if any reads failed and exit early (to try again).
  if (isnan(temperature)) {
    Serial.println(F("Failed to read from DHT sensor!"));
    return;
  }
  
  Serial.print(F("Temperature: "));
  Serial.println(temperature);
  
  delay(1000);
}

/*
  Since LedState is READ_WRITE variable, onLedStateChange() is
  executed every time a new value is received from IoT Cloud.
*/
void onLedStateChange()  {
  // Add your code here to act upon LedState change
  Serial.print("LED state is changed : ");
  Serial.println(led_state);
  if (led_state) {
    digitalWrite(led_pin, HIGH);
  }
  else {
    digitalWrite(led_pin, LOW);
  }
}

```

* 출력 


https://github.com/Leeyoochan2/Smart-Device/assets/163286129/6aa6f363-20f6-4b6c-a6b4-b9173a3de20d


# NTP 서버 활용 실습 1
* 하드웨어 구성

![스크린샷 2024-05-23 002239](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/1a621172-5643-43e7-9487-be75c1d09f64)


이번 실습에서는 아래의 라이브러리가 필요하다.


![스크린샷 2024-05-23 002308](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/e0f72fd4-af71-411b-a473-a47cbbaffc2d)

* 코드
```
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

void setup() {
  Serial.begin(9600);

  // OLED 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("SSD1306 오류");
    while (true);
  }

  // OLED 디스플레이 클리어
  display.clearDisplay();
}

void loop() {
  // "Hello, World!"를 크기가 다른 세 개의 텍스트로 표시
  display.clearDisplay();
  
  // 크기 6의 폰트로 텍스트 표시
  display.setTextSize(1);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);
  display.println("Hello, World!");

  // 크기 8의 폰트로 텍스트 표시
  display.setTextSize(2);
  display.setTextColor(WHITE);
  display.setCursor(0, 15);
  display.println("Hello, World");

  display.display();
  delay(2000);
}
```
아래의 코드를 수정하여 OLED 화면에서의 글자 위치/출력 글자를 수정할 수 있다.
```
display.setCursor(0, 0);
display.println("Hello, World!");
```

* 출력


![KakaoTalk_20240522_235828771](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/65ef1737-121b-4683-b827-3133ca8e2e71)

# NTP 서버 활용 실습 2
* NTP 정보를 활용하여 ESP32에서 시간 동기화를 수행하거나 시간 기반 작업을 수행할 수 있다. 현재 시간을 NTP서버에서 받아와 OLED에 표시하는 디지털시계를 구현해보자.

* 코드
```
#include <WiFi.h>  // WiFi 통신을 위한 라이브러리
#include <time.h>  // 시간과 관련된 함수를 위한 라이브러리

#include <Adafruit_GFX.h>      // 디스플레이를 위한 그래픽 라이브러리
#include <Adafruit_SSD1306.h>  // SSD1306 OLED 디스플레이를 위한 라이브러리
// SSD1306 디스플레이 객체 초기화
Adafruit_SSD1306 display = Adafruit_SSD1306(128, 32, &Wire, -1);

const char* ssid = "Your_SSID";          // 여기에 사용하는 WiFi 네트워크 이름 (SSID)을 입력하세요
const char* password = "Your_Password";  // 여기에 사용하는 WiFi 네트워크 비밀번호를 입력하세요

int GMTOffset = 60 * 60 * 9;  // 시간 오프셋 설정, 한국은 UTC/GMT +9입니다.
int daylightOffset = 0;       // 국가에서 서머타임을 사용하는 경우 오프셋 값을 설정하세요.

const String weekDays[7] = { "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat" };  // 요일 이름 배열

void setup() {
  Serial.begin(115200);  // 디버깅을 위한 시리얼 통신 시작

  // SSD1306 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println(F("SSD1306 초기화 실패"));
    while (1)
      ;  // 디스플레이 초기화에 실패하면 프로그램 실행 중지
  }

  delay(2000);                  // 2초 동안 대기
  display.clearDisplay();       // 디스플레이 지우기
  display.setTextSize(1);       // 텍스트 크기를 1로 설정
  display.setCursor(0, 0);      // 커서 위치를 디스플레이 왼쪽 위 모서리로 설정
  display.setTextColor(WHITE);  // 텍스트 색상을 흰색으로 설정

  WiFi.begin(ssid, password);  // 제공된 SSID와 비밀번호를 사용하여 WiFi 네트워크에 연결
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting...");
  }

  Serial.println("Connected to Wi-Fi!");
  // 시간 설정을 위한 NTP 서버 설정
  configTime(GMTOffset, daylightOffset, "pool.ntp.org", "time.nist.gov");
}


void loop() {

  // 현재 시간 가져오기
  time_t rawtime = time(nullptr);
  struct tm* timeinfo = localtime(&rawtime);

  // 시리얼 모니터에 날짜 출력
  Serial.print(timeinfo->tm_mday);
  Serial.print("/");
  Serial.print(timeinfo->tm_mon + 1);
  Serial.print("/");
  Serial.print(timeinfo->tm_year + 1900);

  Serial.print(" ");

  // 시리얼 모니터에 시간 출력
  Serial.print("Time: ");
  Serial.print(timeinfo->tm_hour);
  Serial.print(":");
  Serial.print(timeinfo->tm_min);
  Serial.print(":");
  Serial.println(timeinfo->tm_sec);

  // OLED 디스플레이 초기화
  display.clearDisplay();
  display.setTextSize(3);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);

  // 시간 출력
  if (timeinfo->tm_hour < 10)
    display.print("0");
  display.print(timeinfo->tm_hour);

  display.print(":");

  if (timeinfo->tm_min < 10)
    display.print("0");
  display.print(timeinfo->tm_min);

  display.print(":");

  // 초 출력
  display.setTextSize(2);
  display.setCursor(102, 5);

  if (timeinfo->tm_sec < 10)
    display.print("0");
  display.print(timeinfo->tm_sec);

  // 날짜 출력
  display.setTextSize(1);
  display.setCursor(0, 25);
  display.print(timeinfo->tm_mday);
  display.print("/");
  display.print(timeinfo->tm_mon + 1);
  display.print("/");
  display.print(timeinfo->tm_year + 1900);

  display.print(" ");
  display.print(weekDays[timeinfo->tm_wday]);

  // 디스플레이에 표시
  display.display();

  delay(1000);
}
```

* 출력


![KakaoTalk_20240522_235828771_01](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/97ec953b-9945-4393-abfc-d3fd6700af55)

