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





