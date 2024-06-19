# 목차
## 토양센서값 전송실습 1
## 토양센서값 전송실습 2

# 토양센서값 전송실습 1
* 하드웨어 구성

![스크린샷 2024-06-05 170919](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/c7c16d3b-322c-45fe-8baf-72f9e8387176)

* 코드
```
/*
# 0 ~1500 건조한 토양
# 1500~2000 정상 습토
# 2000이상 물속
*/
const int soilSensorPin = 34;
void setup(){
Serial.begin(115200);
}
void loop(){
Serial.print("토양 습도 센서 값:");
Serial.println(analogRead(soilSensorPin));
delay(1000);
}

```
* 출력

![스크린샷 2024-06-05 151317](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/f189030c-b3c8-4932-8e3a-720b5a2918d3)


# 토양센서값 전송실습 2
* 카카오톡 앱 설정

![스크린샷 2024-06-05 171254](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/2546bcd1-6f3e-400a-be8b-761041f5c270)

* 애플리케이션 추가
* REST API키 복사

![스크린샷 2024-06-05 171312](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/5ecf5a9d-2293-41f5-916d-dba2eb00da80)


* Web플랫폼 등록
* 사이트 도메인 등록

![스크린샷 2024-06-05 171323](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/122ebf8a-b2fd-47ec-9dcd-f6a129ede8f3)


* 카카오톡 로그인 활성화
* Redirect URL에 “https://www.example.com/oauth”를 저장

![스크린샷 2024-06-05 171402](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/f7be0a9d-7792-4f3d-a634-ec58b9c145d4)


* “동의항목” 메뉴 -> “카카오톡 메시지 전송” 항목 설정
* “선택 동의”로 선택 저장

![스크린샷 2024-06-05 171412](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/3751dedf-4cfb-48c5-889f-298ab83e1a2a)


* Redirect URI로 인가 코드
(Authorization code) 전달받기
* 브라우져 주소창에서 code= 이후의 값을 복사

![스크린샷 2024-06-05 171420](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/65a7c781-d84a-4932-8538-4a7f3d5cd9f4)

* 윈도우즈 cmd창을 열어 명령 프롬프트에 아래 명령어를 입력해 준다.

![스크린샷 2024-06-05 175203](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/04b7d01b-22d8-4abb-bb86-1f0ac29e407a)

* 혹은 아래와같이 파이썬으로 작업해도 같은 정보를 얻을 수 있다.

![스크린샷 2024-06-10 130404](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/97478ccf-92e4-40b6-bc13-342f148632b4)

* 파이썬코드
```
import requests
import json
url = 'https://kauth.kakao.com/oauth/token'
client_id = 'REST API KEY'
redirect_uri = 'https://www.example.com/oauth'
code = 'AUTHORIZATION CODE'
data = {
'grant_type':'authorization_code',
'client_id':client_id,
'redirect_uri':redirect_uri,
'code': code,
}
response = requests.post(url, data=data)
tokens = response.json()
print(tokens)
```

* 실습코드
```
#include <WiFi.h>
#include <HTTPClient.h>

const char *ssid = "iPhone.L";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char *password = "qwer1234";  // 사용하는 WiFi 네트워크 비밀번호

const String rest_api_key = "6d9fe2fd1874d959ba24c2ff4867e971"; 
String access_token = "5g9fG_XcxoxvQgf4TKfPMBYuqmn5gL2mAAAAAQo9dBEAAAGP55Ou9LZbzBbpXusm";
String refresh_token = "rUk9tdwM40xVpqX4Ul1e5K7WUYSTcftEAAAAAgo9dBEAAAGP55Ou77ZbzBbpXusm";

#define MsgSendInterval 3600 // 60 * 60 초, 즉 한시간 간격으로 전송
long timeout = 3600;  //시간을 초로 나타냄
int sensorValue = 0;
int sensorPin = 34; // 토양 습도 센서 핀

void setup() {
  Serial.begin(115200);

  WiFi.begin(ssid, password);
  Serial.println("Connecting");
  while (WiFi.status() != WL_CONNECTED) {
    Serial.print(".");
    delay(1000);
  }
  Serial.print("\nConnected to WiFi : ");
  Serial.println(WiFi.localIP());
}
void loop() {
  if (timeout++ > MsgSendInterval)  // 1시간(60 * 60)에 1번씩 전송
  {
    if (isAccessTokenExpired() == true) { //access token 만료 여부 확인
      if (update_access_token() == false) { // access token 재발급
        Serial.println("Access token update failed");
      }
    }
    sensorValue = analogRead(sensorPin);//토양 센서값 읽기
    send_message();
    timeout = 0;
  }

  delay(1000);
}


// str문자열에서 start_string와 end_string사이의 문자열을 추출하는 함수
String extract_string(String str, String start_string, String end_string) {
  int index1 = str.indexOf(start_string) + start_string.length();
  int index2 = str.indexOf(end_string, index1);
  String value = str.substring(index1, index2);
  return value;
}

bool isAccessTokenExpired() {
  HTTPClient http;
  bool returnVal = true;
/*
curl -v -X GET "https://kapi.kakao.com/v1/user/access_token_info" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}"
*/
  if (!http.begin("https://kapi.kakao.com/v1/user/access_token_info")) {
    Serial.println("\nfailed to begin http\n");
  }
  http.addHeader("Authorization", "Bearer " + access_token);

  int httpCode = http.GET();

  // httpCode will be negative on error
  if (httpCode > 0) {
    // file found at server
    if (httpCode == HTTP_CODE_OK) {
      String payload = http.getString();
      Serial.println(payload);
      String expireT = extract_string(payload, "\"expires_in\":", ",");
      Serial.println(expireT.toInt());
      if (expireT.toInt() > 0) {
        returnVal = false;
      } else {
        returnVal = true;
      }
    }
  } else {
    Serial.printf("[HTTP] GET... failed, error: %s\n", http.errorToString(httpCode).c_str());
  }
  http.end();
  return returnVal;
}

void send_message() {
  HTTPClient http;
  String url = "https://kapi.kakao.com/v2/api/talk/memo/default/send";
  if (!http.begin(url)) {
    Serial.println("\nfailed to begin http\n");
  }
  http.addHeader("Authorization", "Bearer " + access_token);
  http.addHeader("Content-Type", "application/x-www-form-urlencoded");

  int http_code;
  /*
   template_object={
        "object_type": "text",
        "text": "텍스트 영역입니다. 최대 200자 표시 가능합니다.",
        "link": {
            "web_url": "https://developers.kakao.com",
            "mobile_web_url": "https://developers.kakao.com"
        },
        "button_title": "바로 확인"
    }
    */
  String data = String("template_object={") + 
                String("\"object_type\": \"text\",") + 
                String("\"text\": \"") + String("토양 센서 값 :") + 
                String(sensorValue) +  //토양 센서 값
                String("\",\"link\": {}}"); //link가 없으면 오류메세지 받음
  Serial.println(data);
  http_code = http.POST(data);
  Serial.print("HTTP Response code: ");
  Serial.println(http_code);

  String response;
  if (http_code > 0) {
    response = http.getString();
    Serial.println(response);
  }

  http.end();
}

/*
curl -v -X POST "https://kauth.kakao.com/oauth/token" \
 -H "Content-Type: application/x-www-form-urlencoded" \
 -d "grant_type=refresh_token" \
 -d "client_id=${REST_API_KEY}" \
 -d "refresh_token=${USER_REFRESH_TOKEN}"
*/
bool update_access_token() {
  HTTPClient http;
  bool retVal = false;

  String url = "https://kauth.kakao.com/oauth/token";
  String new_refresh_token = "";
  if (!http.begin(url)) {
    Serial.println("\nfailed to begin http\n");
  }
  http.addHeader("Content-Type", "application/x-www-form-urlencoded");
  int http_code;
  String data = "grant_type=refresh_token&client_id=" + rest_api_key + "&refresh_token=" + refresh_token;
  Serial.println(data);
  http_code = http.POST(data);
  Serial.print("HTTP Response code: ");
  Serial.println(http_code);

  String response;
  if (http_code > 0) {
    response = http.getString();
    Serial.println(response);
    access_token = extract_string(response, "{\"access_token\":\"", "\"");
    new_refresh_token = extract_string(response, "\"refresh_token\":\"", "\"");
    //만료 1개월전부터 갱신되므로 data가 없을 수도 있음
    if (new_refresh_token != "") {
      refresh_token = new_refresh_token;
    }
    retVal = true;
  } else {
    retVal = false;
  }
  http.end();
  return retVal;
}

```
* 출력

![KakaoTalk_20240611_232200533](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/e49966c7-6ce0-41f2-97cc-7a32b979cfd0)

위와같이 카카오톡으로 토양 센서값을 받을 수 있다.

