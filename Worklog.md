## 폼생폼사 Worklog

<details>
<summary>이영모</summary>
<div markdown="2">
<br>

![badge](https://img.shields.io/static/v1?label=Github&message=yeongbba&color=blue&style=for-the-badge&logo=github)  

- **Role** : Team Leader  
- **Position** : Front-end
- **Stack** : Typescript, React, React Hooks, Next JS, Redux, Redux-Saga, Postcss, HTML, Nginx, HTTPS, EC2, Route53 
- **Works** :  
  1. UI Design 문서 작성  
      - UI & UX를 중심으로, 실제 화면과 같이 구현하는 작업 진행
      - 메인 소개, 로그인, 홈, 폼 작성 페이지 등 약 15장의 페이지 UI 구현
      - 구현된 화면들을 토대로 백엔드에서부터 프론트엔드까지의 데이터 흐름에 대한 내용 정립
  2. https 설정 및 Deploy 환경 구축
      - AWS EC2와 Nginx를 사용하여, 클라이언트와 서버 배포 환경 세팅
      - Freenom, Route53을 사용하여 도메인 설정을 한 후, letsencrypt로 https 적용
  3. 프론트엔드 스택들의 연결 및 작업 환경 설정
      - Typescript, Next JS, React, Redux, Redux-Saga의 Config 환경 설정 및 연결 작업 진행
      - css에 사용될 font 파일과 아이콘 svg 파일 준비
      - postcss를 이용해 공통적으로 사용될 color와 font 값 변수화
  4. User CRUD
      - User 가입, 프로필 확인, 수정, 삭제 UI 제작
      - 회원가입 및 수정, 삭제 시 유효성 검사 기능 추가
      - FormData를 활용하여 이미지 프리뷰 기능과 업로드 기능 제작
  5. Main & Home Page
      - Main Page & Home Page UI 구현
      - 로그인 여부, Path 종류에 따라 분류하여, 다르게 SSR이 작동되도록 처리
  6. Form & Form Group Page
      - Form Page & Form Group Page UI 구현
      - React의 useState를 활용해 여러 개 중 한 개만 선택, 한 번에 여러 개 선택 하는 기능을 구현
  7. Form Write Page
      - react-hook-form을 사용ㅎForm Page & Form Group Page UI 구현
      - React의 useState를 활용해 여러 개 중 한 개만 선택, 한 번에 여러 개 선택 하는 기능을 구현


</div>
</details>
<br>

<details>
<summary>백승용</summary>
<div markdown="1">
<br>

![badge](https://img.shields.io/static/v1?label=Github&message=baekseungyong&color=blue&style=for-the-badge&logo=github)  

- **Role** : Team Member  
- **Position** : Front-end
- **Stack** : React, React Hooks, Redux, React-Saga, Next JS, CSS, Javascript, HTML, AWS S3
- **Works** :  
  1. 와이어프레임 작성
      - 페이지 구성 및 와이어프레임 작성을 위해 prototype을 작성
      - prototype을 기반으로 PPT로 와이어프레임 작성
  2. Index Page 
      - 루트(/) 페이지 UI 구현
      - 웹 서비스 설명을 위해 css animation 및 @keyframes를 사용하여 슬라이드 애니메이션 구현
      - css flex를 사용하여 레이아웃 배치
  3. 로그인 / 회원가입 페이지 UI 구현
      - css transition을 통해 사이드에서 나타나게 구현
      - useForm을 사용하여 input 구현
      - css ::placeholer를 사용하여 placeholder의 색상과 위치 조정
      - css flex를 사용하여 레이아웃 배치
  4. 파일 업로드하여 서버에 파일 보내는 기능 구현
      - FormData로 파일 업로드와 useForm을 사용하여 파일 업로드한 것을 서버로 전송할 수 있게 기능 구현
  5. History 페이지 UI 및 데이터 렌더
      - next js의 getInitProps를 사용하여 서버에서 데이터를 받아온 후에
        redux-saga를 통해 state 값을 변경하여 데이터 값을 렌더함
  6. @react-pdf/renderer 라이브러리를 통해 이미지 및 텍스트 미리보기 구현
      - pdf에 이미지와 텍스트의 위치 값을 고정 시킴
      - next js에서 이미지 불러오기 위해 next-images를 추가 설치
      - 이미지 위에 텍스트를 얹혀놓기 위해 StyleSheet를 사용
</div>
</details>
<br>

<details>
<summary>금교중</summary>
<div markdown="3">
<br>

![badge](https://img.shields.io/static/v1?label=Github&message=david419kr&color=blue&style=for-the-badge&logo=github)  

- **Role** : Team Member  
- **Position** : Back-end
- **Stack** : nodejs, Javascript, MySQL, aws EC2, aws RDS, React, passport, typeORM
- **Works** :  
  1. 프로토타입에 기반하여 스키마 설계 및 제작
      - dbDiagram을 이용하여 뼈대를 설계
      - 그 뼈대를 토대로 typeORM으로 모델을 작성.
      - typeORM은 typescript에서 이용하기 아주 편리하나, 공식문서의 질이 sequelize에 비해 많이 떨어지는듯한 느낌을 받았다.
  2. 엔드포인트 설계 및 API 문서 작성
      - REST API에 대하여 약간이나마 공부하고 그에 기반하여 엔드포인트를 설계함
      - 엔드포인트 설계한 것에 따라 GitBook을 이용하여 API 문서를 작성
  3. passport을 이용한 인증 구현
      - 이전에는 jwt를 써보았으니 이번에는 passport를 이용하여 세션 인증을 구현.
      - 소셜 로그인도 이전에는 맨땅에서부터 구현해보았으나, 이번에는 passport를 이용해서 구현하였다.
  4. 유저 프로필 사진 업로드 기능 구현
      - multer를 이용하여 이미지를 업로드 받은 후 이를 이용 할 수 있도록 DB에 정보를 저장.
  5. 유저가 작성한 양식을 업로드, 수정, 삭제, 로드 할 수 있도록 구현
      - JSON 형태로 폼 데이터를 받아 이를 DB에 저장.
  6. 그 외 ORM과 DB 쿼리 관련 전반
      - relation과 join을 이용한 데이터 쿼리 처리
  7. aws EC2 HTTPS 배포 설정
      - .env를 이용하여 환경변수 관리.
      - 로컬에서 실행시에는 HTTP로 실행되며 EC2에서 실행 될 때는 자동으로는 HTTPS로 실행되도록 설정.

</div>
</details>
<br>
<details>
<summary>함승균</summary>
<div markdown="4">
<br>

![badge](https://img.shields.io/static/v1?label=Github&message=hsk9210&color=blue&style=for-the-badge&logo=github)  

- **Role** : Team Member  
- **Position** : Back-end
- **Stack** :  nodejs, Javascript, TypeScript, TypeORM, passport, MySQL, aws EC2, React-pdf
- **Works** :  
  0. 플로우차트 설정
     - 전체 프로젝트의 UI에 따른 플로우차트 기록
  1. 개발환경 설정
     - `typeorm-model-generator`등 연관모듈을 통해 ORM 엔티티 생성 테스트.
  2. 개발용 아키텍처 및 테크트리 설계 평가
     - 초기에 도입할 인증관리(passport.js), DB(mongoDB, MySQL)와 ORM(Sequelize, TypeORM)을
       기획안에 따른 테스트를 통해 어느 기술을 도입할지에 대한 적합성 평가.
  3. 회원가입 구현
     - 로컬에서는 `passport`, `bcrypt`를 이용한 회원가입 구현
     - OAuth 2.0 에서는 Naver OAuth를 대상으로 개발.
  4. 회원탈퇴
     - `session` id 체크를 통해 회원탈퇴
     - 탈퇴 후 Home 루트로 리다이렉트 처리
  5. user controller 리팩토링
     - 기존 코드를 재사용이 가능하게 각 메소드를 전역으로 분리.
  6. GET /form API
     - 페이지네이션, 조회순&최신순 정렬, 검색어Like, 총 양식 개수 등 범용 api로 작성.
  7. GET /user API
     - 작성 후 API response 스펙 변경에 따른 리팩토링.
  8. PATCH, GET /group API
     - 초기 SQL 버전 쿼리문 작성.
  9. POST /suggestion
     - Multer를 통한 client to server 파일 업로드 API 구현.
  10. React-pdf(front)
     - 초기 NextJS 페이지에 붙일 테스트 페이지 작성.
</div>
</details>
