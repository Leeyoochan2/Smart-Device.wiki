# 목차
* ESP 개발환경 설정 및 구축
* ESP32 LED 점멸 실습
* 에러 해결

# ESP 개발환경 설정 및 구축
## 1. 아두이노(IDE 2.0) 설치
![스크린샷 2024-03-18 221503](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/695a34a7-a26b-4c2a-83c6-74eaec170e5f)
설치 중에는 따로 설정할 내용없이 다음 버튼을 계속 누르면 설치가 완료된다.

## 2. https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json 을 파일 -> 기본설정 -> 추가 보드 관리자 URL
에 붙여넣기 
![스크린샷 2024-03-18 222410](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/3ce3129d-cf68-44d8-a173-edc549359231)

## 3. 보드매니저에서 ESP32 검색 후 by Espressif Systems 설치 
![스크린샷 2024-03-18 222552](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/4bacbcf5-d78d-4020-a0a8-e7f5e20bc9de)

## 4. 보드 및 포트 선택 -> DOIT ESP32 DEVKIT V1 선택
![스크린샷 2024-03-18 222748](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/5d956896-0717-45a0-bdc8-b8ff474e73de)

## 5. CP210x 드라이버 다운로드
![스크린샷 2024-03-18 235341](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/edfc8beb-1fbe-4b9f-ad0f-05947079ed97)

CP210x Universal Windows Driver 를 받으면 된다.

## 6. 드라이버 업데이트 및 보드 및 포트 선택 -> COM1 Serial Port (USB) 선택
![스크린샷 2024-03-18 232804](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/5170120b-f866-4912-bd66-807ca70936fc)

# ESP32 LED 점멸 실습
![스크린샷 2024-03-18 235624](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/00a8a1af-94f9-4bd4-b1d9-703cfee485ed)


https://github.com/Leeyoochan2/Smart-Device/assets/163286129/88a25024-9311-47a0-88d6-1cb4bb7c895d


# 에러 해결
처음에 4. 과정에서 보드 선택을 DOIT ESP DEVKIT V1 으로 했는데 컴파일 과정에서 계속 오류가 있었고 이를 ESP32 Dev Module 로 바꾸면서 실행이 되었다. 
ESP32에 여러 종류가 있다고 들었는데 시행착오 끝에 다행히 종류와 버전에 맞는 보드를 선택해 점멸 실습을 완료해 좀 더 여러가지 방면에서 생각할 수 있었다.