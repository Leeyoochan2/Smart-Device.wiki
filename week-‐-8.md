# 목차
### 고정 IP
### 유동 IP
### DDNS
### 외부 접속 웹서버

## 고정 IP 
## 유동 IP
## DDNS



## 외부 접속 웹서버
week7 에서 DH11을 이용한 온습도 데이터를 웹 서버를 이용해 출력했다면 이번에는 ngrok을 이용하여 외부에서 접속할 수 있도록 한다.

1. Ngork 설치
https://ngrok.com/ 에서 OS에 맞는 프로그램을 다운로드한다.


2. 인증키 복사
https://ngrok.com/ 에 로그인하고 "Setup & Installation"메뉴에서 인증키를 복사한다.


3. 설치한 ngrok 파일 압축 해제 및 실행
실행하면 cmd 창이 뜨는데 여기에 ngrok config add-athtoken "인증키" 를 입력하여 인증키값을 저장한다.


4. 서버 IP입력
ngrok tcp 아이피(필자는 172.20.10.2이다.)


![스크린샷 2024-04-30 235015](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/7346c4ce-c018-4d2c-9cb0-3cad23110633)



5. ngrok 실행
Fowrwarding에 tcp 주소가 출력된다.


![스크린샷 2024-04-30 234923](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/3bbdb006-71b5-48c4-a468-0776de3d216e)



6. 실행 확인
tcp:// 는 제외한 주소를 입력하면 다음과 같이 외부에서 접속할 수 있다.


![스크린샷 2024-04-30 233951](https://github.com/Leeyoochan2/Smart-Device/assets/163286129/6d4d7535-2b8e-4e34-b570-b31803f5c0e9)


