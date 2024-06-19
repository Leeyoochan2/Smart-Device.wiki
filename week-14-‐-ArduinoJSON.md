# 목차
## ArduinoJSON
## AWS
## JSON활용 실습

# ArduinoJSON
## ArduinoJSON 이란?
JavaScript Object Notation (JSON)은 데이터를 저장하고 교환하기 위해 사용되는 가벼운 데이터 교환 형식이다. 
JSON은 사람이 읽고 쓰기 쉽고, 기계가 구문 분석하고 생성하기 쉽도록 설계되었다. 또한 JSON은 대부분의 프로그래밍 언어에서 지원됩니다.

## JSON의 장단점
JSON의 장점
1. 가독성: 사람이 읽고 쓰기 쉬움
2. 간결성: XML 등 다른 데이터 교환 형식에 비해 더 간단하고 가벼움
3. 언어 독립적: 대부분의 프로그래밍 언어에서 JSON을 쉽게 처리할 수 있음
4. 유연성: 다양한 데이터 구조를 표현 가능

JSON의 단점
1. 데이터 타입 제한: JSON은 기본 데이터 타입만 지원하며, 함수나 날짜 객체 등은 직접 표현할 수 없음
2. 스키마 없음: JSON 자체에는 데이터 구조에 대한 스키마가 없어서 데이터 유효성 검사가 어려움
3. 오버헤드: 매우 큰 데이터 세트의 경우, 구문 분석과 생성에 시간이 많이 걸릴 수 있음

## JSON의 직렬화/역직렬화
직렬화는 객체나 데이터를 JSON 형식의 문자열로 변환하는 과정이다. 역직렬화는 JSON 문자열을 다시 객체나 데이터로 변환하는 과정이다.

* 직렬화 (Serialization)
직렬화는 데이터나 객체를 JSON 문자열로 변환하는 과정이다. 예를 들어, JavaScript에서 객체를 JSON 문자열로 변환하려면 JSON.stringify() 메서드를 사용한다.

* 역직렬화 (Deserialization)
역직렬화는 JSON 문자열을 객체나 데이터로 변환하는 과정이다. 예를 들어, JavaScript에서 JSON 문자열을 객체로 변환하려면 JSON.parse() 메서드를 사용한다.


# AWS
## AWS란
AWS(Amazon Web Services)는 Amazon.com에서 제공하는 클라우드 컴퓨팅 플랫폼으로, 다양한 클라우드 기반 서비스(컴퓨팅, 스토리지, 데이터베이스, 네트워킹, 머신 러닝, 보안 등)를 제공한다. AWS는 전 세계적으로 분산된 데이터 센터에서 운영되며, 사용자들이 필요에 따라 클라우드 리소스를 즉시 사용할 수 있게 한다.

### 주요 서비스
* 컴퓨팅 (Computing)
EC2 (Elastic Compute Cloud): 가상 서버를 제공합니다.
Lambda: 서버리스 컴퓨팅을 지원하여, 코드 실행을 트리거할 때만 비용이 발생합니다.
ECS (Elastic Container Service), EKS (Elastic Kubernetes Service): 컨테이너 오케스트레이션을 지원합니다.

* 스토리지 (Storage)

S3 (Simple Storage Service): 객체 스토리지를 제공합니다.
EBS (Elastic Block Store): 블록 스토리지를 제공합니다.
Glacier: 저렴한 장기 보관용 스토리지를 제공합니다.
* 데이터베이스 (Database)

RDS (Relational Database Service): 관리형 관계형 데이터베이스 서비스를 제공합니다.
DynamoDB: NoSQL 데이터베이스 서비스를 제공합니다.
Aurora: 고성능 관리형 관계형 데이터베이스를 제공합니다.
* 네트워킹 (Networking)

VPC (Virtual Private Cloud): 가상 네트워크를 제공합니다.
CloudFront: 콘텐츠 전송 네트워크(CDN) 서비스를 제공합니다.
Route 53: DNS 웹 서비스입니다.
* 보안, ID 및 컴플라이언스 (Security, Identity, and Compliance)

IAM (Identity and Access Management): 사용자와 리소스에 대한 접근 제어를 제공합니다.
AWS KMS (Key Management Service): 암호화 키 관리 서비스를 제공합니다.
* 머신 러닝 (Machine Learning)

SageMaker: 머신 러닝 모델을 쉽게 구축, 학습, 배포할 수 있는 서비스를 제공합니다.
Rekognition: 이미지 및 비디오 분석 서비스를 제공합니다.

# JSON활용 실습1
* Arduinojson by Benoit Blanchon 라이브러리 설치

![스크린샷 2024-06-19 144622](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/ac59c4d0-e438-4a24-b909-5813b84a1e5e)

* 버퍼 사이즈 계산을 위해 다음의 링크로 접속. https://arduinojson.org/v6/assistant/#/step1
* 그림과 같이 Processor와 Mode, Input type 설정

![스크린샷 2024-06-19 144631](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/66d04212-bdc9-44fe-b085-a85b98c1b7b3)

* 아래 코드를 복사 및 붙여넣기
```
"token_type":"bearer",
"access_token":"c281d73b097",
"expires_in":43199,
"refresh_token":"0a0c90af08f",
"refresh_token_expires_in":5184000,
"scope":"account_email profile"
```
![스크린샷 2024-06-19 144939](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/9453d948-05aa-45e2-8405-14083f1e90dc)

* recommended buffer size 체크

![스크린샷 2024-06-19 145056](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/bcf6c2c5-f5c0-471a-a33b-fe66070d2481)


* 코드
```
#include <ArduinoJson.h>
void setup() {
  // Initialize serial port
  Serial.begin(115200);
  while (!Serial) continue;
  delay(3000);
  // JSON 문서 할당
  //
  // 괄호 안의 200은 메모리 풀의 용량(바이트)입니다.
  // JSON 문서와 일치하도록 이 값을 변경하는 것을 잊지 마십시오.
  // https://arduinojson.org/v6/assistant 를 사용하여 용량을 계산합니다.
  StaticJsonDocument<256> doc;
  // StaticJsonDocument<N>은 스택에 메모리를 할당합니다.
  // 힙에 할당하는 DynamicJsonDocument로 대체할 수 있습니다.
  // DynamicJsonDocument doc(200);
  // JSON 입력 문자열.
  char json[] = R"rawliteral({
    "token_type":"bearer",
    "access_token":"c281d73b097",
    "expires_in":43199,
    "refresh_token":"0a0c90af08f",
    "refresh_token_expires_in":5184000,
    "scope":"account_email profile"
  })rawliteral";
  Serial.println(json);
  // Deserialize the JSON document
  DeserializationError error = deserializeJson(doc, json);
  // Test if parsing succeeds.
  if (error) {
    Serial.print(F("deserializeJson() failed: "));
    Serial.println(error.f_str());
    return;
  }
  // Fetch values.
  const char* access_token = doc["access_token"];
  const char* refresh_token = doc["refresh_token"];
  long expires_in = doc["expires_in"];
  // Print values.
  Serial.print("Access token : ");
  Serial.println(access_token);
  Serial.print("Refresh token : ");
  Serial.println(refresh_token);
  Serial.print("Expire time : ");
  Serial.println(expires_in);
}
void loop() {
  // not used in this example
}
```

* 출력

![스크린샷 2024-06-18 231613](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/7c488664-d749-4216-b3ac-917ce2b7e2ae)

JSON문자열의 데이터를 파싱하여 출력된 것을 알 수 있다.


# 실습 2
* 실습1과 같이 https://arduinojson.org/v6/assistant/#/step1 에 들어가 configuration 을 아래와 같이 설정

![스크린샷 2024-06-19 145445](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/17644cb3-0853-4155-8bd8-da1ce1376172)

* 
* 코드
```
#include <ArduinoJson.h>

void setup() {
  // Initialize Serial port
  Serial.begin(115200);
  while (!Serial) continue;

  delay(3000);

   // JSON 문서 할당
   //
   // 괄호 안의 200은 이 문서에 할당된 RAM입니다.
   // 요구 사항에 맞게 이 값을 변경하는 것을 잊지 마십시오.
   // https://arduinojson.org/v6/assistant를 사용하여 용량을 계산합니다.
  StaticJsonDocument<256> doc;

   // StaticJsonObject는 스택에 메모리를 할당하고,
   // 힙에 할당하는 DynamicJsonDocument로 대체할 수 있습니다.
   //
   // DynamicJsonDocument doc(200);

   // 문서에 값 추가
  doc["object_type"] = "text";
  doc["text"] = "텍스트 영역입니다. 최대 " + String(200)+ "자 표시 가능합니다.";

  doc["link"]["web_url"]  = "https://developers.kakao.com";
  doc["link"]["mobile_web_url"] = "https://developers.kakao.com";

  doc["button_title"] = "바로 확인";

  String jsonString ;
  String jsonPretyString ;

  // 최소화된 JSON을 생성하여 직렬 포트로 보냅니다.
  //
  serializeJson(doc, jsonString);
  Serial.println(jsonString);
  // The above line prints:
  /*
   { "object_type": "text", "text": "텍스트 영역입니다. 최대 200자 표시 가능합니다.", "link": { "web_url": "https://developers.kakao.com", "mobile_web_url": "https://developers.kakao.com" }, "button_title": "바로 확인" }
  */

  // Start a new line
  Serial.println();

  // prettified JSON을 생성하고 직렬 포트로 보냅니다.
  //
  serializeJsonPretty(doc, jsonPretyString);
  Serial.println(jsonPretyString);
  /*
   {
        "object_type": "text",
        "text": "텍스트 영역입니다. 최대 200자 표시 가능합니다.",
        "link": {
            "web_url": "https://developers.kakao.com",
            "mobile_web_url": "https://developers.kakao.com"
        },
        "button_title": "바로 확인"
    }
  */
}

void loop() {
  // not used in this example
}
```

* 출력

![스크린샷 2024-06-19 134151](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/1cfa030a-18ab-41a6-a046-8932fa8db475)

* 주어진 data를 JSON문자열로 출력됨을 확인할 수 있다.

# 실습 3 - 토양 센서값 응용실습
* 코드
```
#include <WiFi.h>
#include <HTTPClient.h>
#include <ArduinoJson.h>

const char* ssid = "Your_SSID";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "Your_Password";  // 사용하는 WiFi 네트워크 비밀번호

const String rest_api_key = "REST API KEY";
String access_token = "Access token";
String refresh_token = "Refresh token";

#define MsgSendInterval 3600  // 60 * 60 초, 즉 한시간 간격으로 전송
long timeout = 3600;          //시간을 초로 나타냄
int sensorValue = 0;
int sensorPin = 34;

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
    if (isAccessTokenExpired() == true) {
      if (update_access_token() == false) {
        Serial.println("Access token update failed");
      }
    }
    sensorValue = analogRead(sensorPin);
    send_message();
    timeout = 0;
  }

  delay(1000);
}


// str문자열에서 start_string와 end_string사이의 문자열을 추출하는 함수
/*
String extract_string(String str, String start_string, String end_string)
{
  int index1 = str.indexOf(start_string) + start_string.length();
  int index2 = str.indexOf(end_string, index1);
  String value = str.substring(index1, index2);
  return value;
}
*/

bool isAccessTokenExpired() {
  HTTPClient http;
  bool returnVal = true;

  StaticJsonDocument<100> doc;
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
      // Deserialize the JSON document
      DeserializationError error = deserializeJson(doc, payload);
      long expire_time = doc["expires_in"];
      Serial.println(expire_time);
      if (expire_time > 0) {
        returnVal = false;
      } else {
        returnVal = true;
      }
    }
  } else {
    Serial.printf("[HTTP] GET... failed, error: %s\n",
                  http.errorToString(httpCode).c_str());
  }
  http.end();
  return returnVal;
}

void send_message() {
  HTTPClient http;

  StaticJsonDocument<300> doc;

  String url = "https://kapi.kakao.com/v2/api/talk/memo/default/send";
  if (!http.begin(url)) {
    Serial.println("\nfailed to begin http\n");
  }

  http.addHeader("Authorization", "Bearer " + access_token);
  http.addHeader("Content-Type", "application/x-www-form-urlencoded");

  int http_code;
  /* 카카오톡 default 템플릿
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
  doc["object_type"] = "text";
  doc["text"] = "토양 센서 값 :" + String(sensorValue);
  //doc["link"]["web_url"] = "https://www.naver.com";
  JsonObject obj = doc.createNestedObject();
  doc["link"] = obj;

  String data;
  // Generate the minified JSON and send it to the Serial port.
  //
  serializeJson(doc, data);
  Serial.println(data);

  http_code = http.POST("template_object=" + data);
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
  StaticJsonDocument<400> doc;

  String url = "https://kauth.kakao.com/oauth/token";
  String nrefresh_token = "";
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

    // Deserialize the JSON document
    DeserializationError error = deserializeJson(doc, response);

    const char* atoken = doc["access_token"];
    const char* rtoken = doc["refresh_token"];

    Serial.print("Access token : ");
    Serial.println(atoken);
    Serial.print("New refresh token : ");
    Serial.println(rtoken);

    access_token = atoken;
    //만료 1개월전부터 갱신되므로 data가 없을 수도 있음
    if (rtoken != NULL) {
      refresh_token = rtoken;
    }

    retVal = true;
  } else {
    retVal = false;
  }
  http.end();
  return retVal;
}
```
* 위의 코드에서 api key, access token 값들은 토양센서 실습에서 미리 알아낸 값이다.
```
const String rest_api_key = "6d9fe2fd1874d959ba24c2ff4867e971"; 
String access_token = "5g9fG_XcxoxvQgf4TKfPMBYuqmn5gL2mAAAAAQo9dBEAAAGP55Ou9LZbzBbpXusm";
String refresh_token = "rUk9tdwM40xVpqX4Ul1e5K7WUYSTcftEAAAAAgo9dBEAAAGP55Ou77ZbzBbpXusm";
```

* 출력

![KakaoTalk_20240619_140907597](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/503e3f98-3a85-4702-9610-c086fcb4c88f)

* 위의 코드에서는 시간 간격이 1시간으로 되어있어 코드를 조금 수정해 짧은 간격으로 출력을 할 수도 있다.
* 아래는 수정할 코드(자신이 원하는 시간 간격에 맞춰 수정하면 된다.)
```
#define MsgSendInterval 3600  // 60 * 60 초, 즉 한시간 간격으로 전송
long timeout = 3600;          //시간을 초로 나타냄
```



