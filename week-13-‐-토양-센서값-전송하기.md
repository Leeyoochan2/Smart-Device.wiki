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






