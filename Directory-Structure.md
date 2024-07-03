## 디렉토리 구조

### Client

```sh
client/
├── src/
└── public/
```

### Server

```sh
server/
└── src/
    ├── config/			# 환경 설정 (db 연결 설정, nodemailer 설정, Socket.IO 설정 등)
    ├── routes/			# API 엔드포인트 정의 및 소켓 라우트 정의
    ├── controllers/		# 요청에 대한 진입과 응답 반환
    ├── middlewares/		# Express 미들웨어 함수(인증, 유효성 검사 등)  
    ├── services/	        # 비즈니스 로직  
    ├── models(optional)/	# 데이터베이스 스키마나 모델 정의(ORM 사용 시)
    ├── db(optional)/    	# 데이터베이스 접근 (ORM 미사용시)  
    ├── utils/			# 유틸리티 함수 모음(유효성 검사 유틸리티 함수 등)
    ├── app.ts/			# Express 애플리케이션의 진입점 및 설정
    └── index.ts/		# 서버 시작점
```