# <code>실시간 채팅 APP</code>
사용자들이 서로 실시간으로 채팅하는 서비스를 제공하는 애플리케이션입니다.

## 주요 기능(overview)
1. **회원가입 및 로그인**

   - 사용자 계정을 생성하고 로그인할 수 있습니다.
2. **채팅방 목록**

   - 사용자가 채팅방을 생성하고 조회, 삭제할 수 있습니다.

   - 사용자가 참여한 채팅방의 이름을 수정할 수 있습니다.

   - 특정 채팅방의 알림을 조회할 수 있습니다.
3. **채팅방 검색**

   - 사용자가 참여할 수 있는 채팅방을 검색을 통해 조회할 수 있습니다. 

4. **실시간 채팅**

   - 사용자가 실시간으로 채팅방에서 채팅 메세지를 전송할 수 있습니다.
   - 사용자가 실시간으로 채팅방에서 채팅 메세지를 수신할 수 있습니다.
   - 사용자가 읽지 않은 메세지 기록을 확인할 수 있습니다
   - 사용자가 채팅방을 떠날 수 있습니다.

## 요구사항 명세서

### 1. 회원가입 및 로그인
- 회원가입: 사용자가 새로운 계정을 생성합니다.
- 로그인: 기존 사용자가 계정으로 로그인합니다.

### 2. 채팅방 목록
- 생성: 채팅방을 생성합니다.
- 조회: 참여 가능한 모든 채팅방을 조회합니다.
- 수정: 참여한 채팅방의 이름을 수정합니다.
- 삭제: 사용자가 참여한 채팅방에서 나옵니다.

### 3. 채팅방 검색
- 조회: 검색한 채팅방을 조회합니다.

### 4. 실시간 채팅
- 전송: 사용자가 채팅방 참여자들에게 채팅 메세지를 전송합니다.
- 수신: 사용자가 채팅방 참여자들로부터 채팅 메세지를 수신합니다.
- 조회: 사용자가 읽지 않은 메세지를 조회합니다.
- 나가기: 사용자가 채팅방을 나갑니다.

## 기술 스택

### **Frontend**
<img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=React&logoColor=white">
<img src="https://img.shields.io/badge/React Router-CA4245?style=for-the-badge&logo=React Router&logoColor=white">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=TypeScript&logoColor=white">

### **Backend**
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=Node.js&logoColor=white">
<img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=Express&logoColor=white">
<img src="https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=Socket.io&logoColor=white">
<img src="https://img.shields.io/badge/Nodemailer-0072C6?style=for-the-badge&logo=Nodemailer&logoColor=white">

### **Database**
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=MySQL&logoColor=white">

### **Authentication**
<img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=JSON Web Tokens&logoColor=white">



## 프로젝트 구조
```sh
live-chat/
│
├── client/               # 프론트엔드 코드
│   ├── src/
│   └── public/
│
├── server/               # 백엔드 코드
│   ├── src/
│   └── config/
│
├── .env                  # 환경 변수 파일
├── package.json          # 패키지 설정 파일
└── README.md             # 리드미 파일
```