# YouTube Clone — 유튜브 클론 코딩 프로젝트

> 학교 캡스톤 프로젝트의 일환으로, 아래 강의를 학습하며 동영상 공유 플랫폼 **YouTube**를 클론 코딩한 결과물입니다.
>
> **학습 강의:** [따라하며 배우는 노드, 리액트 - 유튜브 만들기 (인프런)](https://www.inflearn.com/course/%EB%94%B0%EB%9D%BC%ED%95%98%EB%A9%B0-%EB%B0%B0%EC%9A%B0%EB%8A%94-%EB%85%B8%EB%93%9C-%EB%A6%AC%EC%95%A1%ED%8A%B8-%EC%9C%A0%ED%8A%9C%EB%B8%8C-%EB%A7%8C%EB%93%A4%EA%B8%B0?cid=324582)

---

## 1. 프로젝트 개요

본 프로젝트는 캡스톤 프로젝트 진행에 앞서, 웹 서비스 개발에 필요한 기술 역량을 확보하기 위해 진행한 **학습 기반 클론 코딩**입니다.
위 인프런 강의를 학습하며 동영상 공유 플랫폼 YouTube의 핵심 기능을 직접 구현하였고, 그 과정에서 다음 기술들을 실무 수준으로 다루는 것을 목표로 하였습니다.

- React 기반의 SPA(Single Page Application) 개발
- Node.js + Express 기반의 REST API 서버 구축
- JWT(쿠키) 기반 인증/인가 및 NoSQL 데이터베이스 모델링
- 동영상 파일 업로드 및 FFmpeg를 활용한 썸네일·메타데이터 추출
- 프론트엔드와 백엔드의 분리 및 연동, 빌드/배포 구성

## 2. 주요 기능

| 영역 | 구현 내용 |
|------|-----------|
| **인증** | 회원가입, 로그인/로그아웃 (JWT 쿠키 기반, 비밀번호 암호화) |
| **동영상 업로드** | mp4 파일 업로드(multer), FFmpeg를 통한 썸네일 생성 및 재생시간 추출 |
| **동영상 조회** | 메인 페이지 동영상 목록, 상세 페이지 재생 |
| **댓글** | 댓글 작성 및 대댓글(답글) 표시 |
| **좋아요/싫어요** | 동영상·댓글 단위 좋아요/싫어요 토글 |
| **구독** | 채널 구독/구독 취소, 구독자 수 표시, 구독 채널 동영상 모아보기 |

## 3. 기술 스택

### Frontend
- **React 16**
- **Redux** (redux-thunk, redux-promise)
- **Ant Design** (UI 컴포넌트)
- **axios** (HTTP 통신)
- **React Router**, **react-dropzone** (파일 드래그 앤 드롭)

### Backend
- **Node.js**, **Express**
- **MongoDB** + **Mongoose (ODM)**
- **JWT (jsonwebtoken)** 기반 인증, **bcrypt** (비밀번호 암호화)
- **multer** (동영상 파일 업로드)
- **fluent-ffmpeg** (썸네일 생성 및 재생시간 추출)

## 4. 프로젝트 구조

```
react-youtube-clone-master/
├── client/             # 프론트엔드 (React + Redux)
│   └── src/
│       ├── components/views/   # 페이지 컴포넌트 (Landing, Login, Register, Upload, Detail, Subscription)
│       ├── _actions/           # Redux 액션 (user_actions, types)
│       ├── _reducers/          # Redux 리듀서
│       └── hoc/                # 인증 HOC (auth.js)
│
└── server/             # 백엔드 (Express + MongoDB)
    ├── routes/         # REST API 라우터 (users, video, comment, like, subscribe)
    ├── models/         # 데이터베이스 모델 (User, Video, Comment, Like, Dislike, Subscriber)
    ├── middleware/     # 인증 미들웨어 (auth.js)
    ├── config/         # DB 접속 정보 (dev/prod 분기)
    └── index.js        # 서버 진입점
```

> 업로드된 동영상과 FFmpeg로 생성된 썸네일은 루트의 `uploads/` 디렉터리에 저장됩니다.

## 5. 실행 방법

### 사전 준비
- [Node.js](https://nodejs.org) 설치
- [MongoDB](https://www.mongodb.com/) 데이터베이스 (로컬 또는 Atlas)
- [FFmpeg](https://ffmpeg.org/) 설치 (동영상 썸네일·재생시간 추출용)

### 백엔드 (루트 디렉터리)
```bash
npm install                  # 서버 의존성 설치
# server/config/dev.js 파일을 생성하고 MongoDB 접속 정보(mongoURI)를 입력
npm run backend              # 백엔드 서버 실행 (http://localhost:5000)
```

> `server/routes/video.js` 의 FFmpeg / FFprobe 실행 경로는 설치 환경에 맞게 설정해야 합니다.

### 프론트엔드 (`client/`)
```bash
cd client
npm install                  # 프론트엔드 의존성 설치
npm start                    # 개발 서버 실행 (http://localhost:3000)
```

> 루트에서 `npm run dev` 를 실행하면 백엔드와 프론트엔드를 동시에 구동할 수 있습니다.

## 6. 학습 성과

본 클론 코딩을 통해 다음을 학습하였으며, 이후 캡스톤 본 프로젝트에 적용할 예정입니다.

- **REST API 설계**: 동영상·댓글·좋아요·구독 등 도메인별 라우터 분리 및 CRUD 구현
- **인증/인가**: JWT를 쿠키에 저장하고 미들웨어로 검증하는 인증 흐름 구현
- **미디어 처리**: multer를 통한 파일 업로드와 FFmpeg를 활용한 썸네일·메타데이터 추출
- **데이터 모델링**: 사용자–동영상–댓글–구독 간 참조 관계를 Mongoose로 설계
- **상태 관리**: Redux를 활용한 전역 상태 관리 및 비동기 액션 처리

---

> 본 프로젝트의 코드는 위 인프런 강의의 학습 목적으로 작성되었습니다.
