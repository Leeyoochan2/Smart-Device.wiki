# 목차
# NODE-RED
# NODE-RED 설치와 실행

# NODE-RED
## NODE-RED란?
Node-RED(노드 레드)는 하드웨어 장치들, API, 온라인 서비스를 사물인터넷의 일부로 와이어링(배선화)시키기 위해 IBM이 개발한 시각 프로그래밍을 위한 플로 기반 개발 
도구이다. Node-RED는 사물 인터넷(IoT) 애플리케이션을 비롯한 다양한 용도의 비주얼 프로그래밍도구로 사용자가 브라우저 기반의 그래픽 사용자 인터페이스(GUI)를 
통해 다양한 노드를 연결하고 데이터 흐름을 시각적으로 프로그래밍할 수 있게 한다. 

## NODE-RED의 주요 구성 요소
1. 노드(Node):
* 노드는 데이터 처리를 수행하는 기본 단위
* 예를 들어, 입력 노드(HTTP 요청, MQTT 구독 등), 처리 노드(함수, 데이터 변환 등), 출력 노드(HTTP 응답, MQTT 발행 등)가 있다.

2. 플로우(Flow):
* 플로우는 여러 노드를 연결하여 데이터 흐름을 정의하는 작업 공간
* 하나의 플로우에는 여러 노드가 포함될 수 있으며, 서로 연결되어 데이터를 주고받는다.


3. 대시보드(Dashboard):
* 대시보드는 플로우에서 실시간 데이터 시각화를 위해 사용된다.
* 사용자 인터페이스(UI) 요소를 사용하여 데이터를 표시하고, 제어할 수 있다.

## NODE-RED의 사용사례
* IoT 애플리케이션: 센서 데이터를 수집하고 처리하며, 이를 클라우드 서비스에 전송하거나 데이터베이스에 저장
* API 통합: 다양한 API를 통합하여 복합 기능을 수행하는 애플리케이션 구축
* 자동화: 가정 자동화 시스템, 업무 프로세스 자동화 등
* 실시간 데이터 시각화: 데이터 스트림을 실시간으로 모니터링하고 시각화

# NODE-RED 설치와 실행
* Node RED를 사용하기 위해 Node js를 우선적으로 설치(https://nodejs.org/en)
* 설치 후 cmd 창에서 ```npm install -g --unsafe-perm node-red``` 입력
* 입력 후 ```npm install node-red-dashboard``` 추가입력
* 마지막으로 ```node-red``` 입력
* 아래 스크린샷은 위의 과정을 정상적으로 수행했을 때 나오는 사진

![스크린샷 2024-06-25 181055](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/2b1a1f42-859c-4886-ae50-b088f2f4d453)


![스크린샷 2024-06-25 181203](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/c9c65dd3-333c-40eb-beed-08d3ae61445c)


* http://localhost:1880 를 주소창에 입력하면 아래 사진과 같이 NODE-RED를 실행할 수 있다.

![스크린샷 2024-06-25 181130](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/98f45d09-feaa-4f49-b602-7241fb9c76bb)



