# 목차
### 인터넷이란?
### 웹 서버 실습

# 인터넷이란?
인터넷은 컴퓨터로 연결하여 TCP/IP라는 통신 프로토콜을 이용해 정보를 주고받는 컴퓨터 네트워크이자, 네트워크와 장치 사이의 통신을 목적으로 상호 연결된
'글로벌 컴퓨터 네트워크 시스템'(global system of interconnected computer networks)이다.

## TCP와 IP
TCP/IP는 패킷 통신 방식의 인터넷 프로토콜인 IP (인터넷 프로토콜)와 전송 조절 프로토콜인TCP (전송 제어 프로토콜)로 이루어져 있다. 
IP는 패킷 전달 여부를 보증하지 않고, 패킷을 보낸 순서와 받는 순서가 다를 수 있다. 
TCP는 IP 위에서 동작하는 프로토콜로, 데이터의 전달을 보증하고 보낸 순서대로 받게 해준다.HTTP, FTP, SMTP 등 TCP를 기반으로 한 
많은 수의 애플리케이션 프로토콜들이 IP 위에서 동작하기 때문에, 묶어서 TCP/IP로 부르기도 한다.

## 인터넷 프로토콜 스택의 계층 구조
![461px-Application_Layer](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/abe7e66e-959d-4652-94dc-7ee4106cb40c)


![스크린샷 2024-04-09 225637](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/a08bfe6d-c400-4dc4-8f22-3995099bd589)



**OSI 모델과 비교**


![스크린샷 2024-04-09 230305](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/d26e694e-9010-4060-98f6-ff9a282615e9)


# 웹 서버 실습

코드
```
#include <WiFi.h>        // WiFi 라이브러리를 포함합니다.
#include <WebServer.h>   // WebServer 라이브러리를 포함합니다.

const char* ssid = "iPhone.L";             // 연결할 Wi-Fi의 SSID를 입력합니다.
const char* password = "qwer1234";     // Wi-Fi의 비밀번호를 입력합니다.

WebServer server(80);                          // 포트 번호 80을 사용하여 WebServer 객체를 생성합니다.

void handleRoot() {
  server.send(200, "text/plain", "Hello from ESP32!");   // "/" 경로에 대한 요청을 처리하는 핸들러 함수입니다.
}

void setup() {
  Serial.begin(115200);                         // 시리얼 통신을 초기화합니다.

  WiFi.begin(ssid, password);                    // Wi-Fi에 연결합니다.
  Serial.println("Connected to WiFi");           
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }

  server.on("/", handleRoot);                    // "/" 경로에 대한 요청을 handleRoot() 함수로 처리합니다.

  while (WiFi.status() != WL_CONNECTED) {        // Wi-Fi 연결이 완료될 때까지 대기합니다.
      delay(500);
      Serial.print(".");
  }

  Serial.println("");
  Serial.println("WiFi connected.");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());                // Wi-Fi의 로컬 IP 주소를 출력합니다.

  server.begin();                                // 서버를 시작합니다.
}

void loop() {
  server.handleClient();                         // 클라이언트의 요청을 처리합니다.
}

```
위 코드로 ESP32를 웹 서버로 사용하게되고, 브라우저에서 시리얼 모니터에 출력된 IP로 접속을 하면 Hello from ESP32! 문구를 확인할 수 있다.

![스크린샷 2024-04-03 153539](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/97cb4d2f-d355-4db2-865d-1b14b038ca59)

![스크린샷 2024-04-09 231507](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/f2a15fbf-e994-40a1-9bef-910eaac1b905)

## HTML을 이용한 간단한 문자 형태변경
코드
```
void handleRoot() {
 // HTML 코드를 사용하여 메시지 형태를 변경
 String html = "<!DOCTYPE html><html><head>";
  html += "<style>body { font-family: 'Sunflower', sans-serif; background-color: #f0f0f0; color: #e2703a; }</style>";
  html += "</head><body>";
  html += "<h1>Hello from ESP32!</h1>";
  html += "</body></html>";
  server.send(200, "text/html", html);
```
위와 같이 코드를 수정하여 글꼴, 크기, 색을 바꿀 수 있다.

![스크린샷 2024-04-09 234738](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/db66ff4c-d11c-43d4-8025-a9d30dfcdcaf)



