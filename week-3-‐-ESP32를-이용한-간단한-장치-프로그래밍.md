# 옴의 법칙
ESP 32도 결국 회로와 밀접한 관련이 있기 때문에 기본적인 옴의 법칙을 알면 도움이 된다.

![스크린샷 2024-03-24 105742](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/57710f06-5b74-4385-a5a1-6a37fc2af90d)
![스크린샷 2024-03-24 110001](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/01bc80e9-0b77-4389-b6a0-7a9931de035b)
![스크린샷 2024-03-24 110258](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/2ec8db10-02d7-469d-9bef-372fd7bc99ba)
![스크린샷 2024-03-24 110408](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/e9f76f77-4d20-4394-b548-098aee18bd2e)



# pwm이란?
마이크로프로세서의 디지털 출력을 통해 아날로그 회로를 제어하는 ​​방식으로 측정, 통신, 전력 제어등의 분야에 활용되는 변환기술

## 장점
프로세서에서 제어되는 시스템까지의 PWM 신호가 모두 디지털 형식이며 디지털-아날로그 변환이 필요하지 않기 때문에 가변 주파수 드라이브의 효율성이 크게 향상된다는 것이다. 신호를 디지털 형태로 유지함으로써 노이즈의 영향을 최소화할 수 있다. 노이즈가 로직 1을 로직 0으로 변경하거나 로직 0을 로직 1로 변경할 만큼 충분히 강할 때만 노이즈가 디지털 신호에 영향을 미칠 수 있다.

![스크린샷 2024-03-24 104914](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/99eac149-957e-40bf-b2a5-8729d105c38e)



# ESP32 kit 구성품
![스크린샷 2024-03-23 172754](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/a6f106a4-ffa1-4396-bece-53040c03d054)

앞으로 ESP32와 ESP32 확장 실드를 결합한 것을 'ESP 보드세트' 라고 할 것이다.

# 실습
## 1. LED 점멸
준비물 : ESP 보드세트, LED 모듈, 점퍼케이블


![스크린샷 2024-03-23 172857](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/f2e4889b-5ffd-4b48-8a70-67e5e3859c7c)

연결



![스크린샷 2024-03-23 171444](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/a0155cc0-8467-40d6-9c75-f1468ae1dbd5)

코드입력

https://github.com/Leeyoochan2/Smart-Device/assets/163286129/f0572c0c-ffa9-4958-b2bf-da3fdc052a52

출력 확인

## 2. LED 세기 조절

준비물 : ESP 보드세트, LED 모듈, 점퍼케이블

![스크린샷 2024-03-23 172857](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/e66e52d9-a611-4688-b199-250ff989348f)


연결

![스크린샷 2024-03-23 171138](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/875b94d9-8b49-4f2b-9841-b71ae81e8acc)

코드입력


https://github.com/Leeyoochan2/Smart-Device/assets/163286129/b237f0ac-dc2d-45d9-9cc5-1746d5218f83

출력확인

위에서 설명한 pwm을 적용된다.


## 3. 버튼 모듈을 이용해 LED on/off

준비물 : ESP 보드세트, LED 모듈, 버튼 모듈, 점퍼케이블


![스크린샷 2024-03-23 172933](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/9e9b134f-a760-4210-b4ed-52ecba037121)

연결

![스크린샷 2024-03-23 171744](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/4349fd00-fbc3-49b6-9d62-6a5c1fc13e60)

코드 입력


https://github.com/Leeyoochan2/Smart-Device/assets/163286129/da5fd6a7-02f7-44ed-b644-1c168032baea

출력 확인


## 4. 가변저항 모듈을 이용해 LED 세기 조절

준비물 : ESP 보드세트, LED 모듈, 가변저항 모듈, 점퍼케이블

![스크린샷 2024-03-23 172948](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/2d19328b-9b4f-47f3-8256-71018c2054db)


연결

![스크린샷 2024-03-23 172006](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/f15e006f-4ec0-406b-a5c3-38f07ca586f4)

코드 입력

https://github.com/Leeyoochan2/Smart-Device/assets/163286129/69426ab1-f1eb-4d0a-aecd-9113db92f963

출력 확인



