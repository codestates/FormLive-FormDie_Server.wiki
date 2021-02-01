## YangSikDang Directory Structure
<br>

<img src="https://user-images.githubusercontent.com/67185299/105071422-ead8ca80-5ac7-11eb-975e-73b9206a9f19.png" width="1000"></img>
<br>

### Frontend
- components : 리액트의 컴포넌트들을 관리하기 위한 폴더 
- containers : 폼, 카드 등 상자 안에 형식을 갖추고 있는 컴포넌트들을 관리하기 위한 폴더
- pages : Next JS 기반이 되는 폴더로, page 별로 나누어 관리하기 위한 폴더 
- public : 로고, 이미지, 폰트 등 정적인 자료들을 모아놓은 폴더
  - font : css에 사용되는 폰트들을 보관해놓은 폴더
  - image : 아이콘, 이미지, 로고 등을 보관해놓은 폴더
- styles : css 파일을 모듈 단위로 나누어 관리하는 폴더
  - common : font, color 등을 변수화한 css 파일이 담겨져 있는 폴더
- reducers : 리덕스의 reducer를 관리하기 위한 폴더
- sagas : 리덕스의 saga를 관리하기 위한 폴더
- utils : 모든 컴포넌트에서 공통적으로 사용될 수 있는 유용한 컴포넌트 혹은 훅을 보관하기 위한 폴더

### Backend
- entity : TypeORM을 사용하여 DB Schema를 정의하기 위한 폴더
- passport : passport js로 Oauth, 이메일 로그인에 대한 로직을 작성하는 폴더
- migration : 스키마의 변동 사항을 기록하고 있는 폴더
- types : 타입스크립트의 typeRoot 폴더로 타입 정의를 구현하기 위한 폴더
- routes : 클라이언트의 요청에 맞게 데이터 베이스를 조작하기 위한 로직이 담겨있는 폴더
- uploads : 업로드된 유저 이미지를 보관하기 위한 폴더
