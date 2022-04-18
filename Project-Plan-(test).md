## Project Idea
* 가장 나다운 모습을 찾는 블라블라

* 프로젝트의 개성과 강점 <br/>
  - 호잇
  - Component 단위 작성

***

## About Project

### Bare minimum requirements (수정 예정)
- 사용자
  - 회원 가입, 회원 탈퇴
  - JWT 토큰 기반 로그인, 로그아웃
  - OAuth2.0 구글 로그인
  - 비밀번호, 닉네임 수정
  - 마이페이지

- 게시판
  - 전체 유저 게시물 조회
  - (인증된 사용자) 게시물 작성
  - (게시물 작성자) 게시물 수정
  - (게시물 작성자) 게시물 삭제

- 댓글
  - 전체 유저 댓글 조회
  - (인증된 사용자) 댓글 작성
  - (댓글 작성자) 댓글 수정
  - (댓글 작성자) 댓글 삭제

### Advanced (수정 예정)
- 이메일 인증
- 관리자 권한
- 조회수에 따른 게시물 추천

### Nightmare (수정 예정)
- 실시간 채팅 기능
- 다크 모드

***

## Wireframe (수정 예정)
* **메인 페이지**
![gamestates-01](https://user-images.githubusercontent.com/75208878/161678984-d8486e32-ab78-4751-813c-0e6c12b8ee04.png)
* **로그인 페이지**
![gamestates-02](https://user-images.githubusercontent.com/75208878/161678992-8c8751ff-6beb-4f37-ab17-4725a6d93fdd.png)
* **마이페이지**
![gamestates-03](https://user-images.githubusercontent.com/75208878/161679001-14a325cc-0c7e-4d67-8dc2-0e7a587d1240.png)
* **회원가입 페이지**
![gamestates-04](https://user-images.githubusercontent.com/75208878/161679008-af0b2cab-8657-4915-946a-52757fe86800.png)
* **게시판 페이지**
![gamestates-05](https://user-images.githubusercontent.com/75208878/161679014-a2a229c6-fcd2-4b3e-a66e-506eb2c6e621.png)

***

## DB Schema (수정 예정)
![GameStates (5)](https://user-images.githubusercontent.com/43470398/162812918-c4596266-8a0a-4b4a-8786-6104d197655d.png)



***

## API (수정 예정)
[GameStates API Document](https://clout-tv.gitbook.io/api-docs-1/)


***
## Architectural Diagram (수정 예정)
![awschecklist1-1024x576](https://user-images.githubusercontent.com/75208878/161597642-34ef95ec-51f4-416f-a331-c83f3dd9fd4c.png)


***

## Deploy <br/>
- Client: S3 <br/>
- Server: EC2 <br/>
- Database: RDS <br/>

