## Basic Rule
- 친절하게 알려주기
- 못된 말 하지 않기 (예쁜 말, 고운 말, 바른 말, 인성조심~!)
- 어려움에 부딪히면 즉각적으로 디스코드 채널에 올려서 같이 고민해보자-!
- 지각하지 않기

***

## 갈등 해결 방안
- 다수결, 동률은 사다리 타기

***

## Time Rule
시간  | 일정
----- | -----
09:00 | Stand-Up 미팅
10:00 | Dev
12:00 | 점심 시간
13:00 | Dev
18:00 | 저녁 시간
21:00 | 코드 리뷰
21:30 | Dev

- 휴식 규칙
  - 50분 코딩, 10분 휴식
  - 점심 시간: 12:00 - 13:00
  - 저녁 시간: 18:00 - 21:00
  - 주말(토, 일) 13:00 - 21:00

***

## Version Rule
- Node (v16.14.2)
- NPM (8.5.0)

***

## Commit Message Rule
- git add . 사용을 금지합니다. 반드시 git add 파일명, commit 메시지 세분화를 부탁 드립니다.
- 전면 수정, 버전 변경, 이동, 이름 변경은 반드시 팀원과 협의 부탁 드립니다

Type | Description | Alert
----- | ----- | -----
수정 | [Client/Server] 수정: 설명 | -----
추가 | [Client/Server] 추가: 설명 | -----
삭제 | [Client/Server] 삭제: 설명 | -----
단순화 | [Client/Server] 단순화: 설명 | -----
전면 수정 | [Client/Server] 전면 수정: 설명 | 반드시 팀원과 상의
버전 변경 | [Client/Server] 버전 변경: 설명 | 반드시 팀원과 상의
이동 | [Client/Server] 이동: 설명 | 반드시 팀원과 상의
이름 변경 | [Client/Server] 이름 변경: 설명 | 반드시 팀원과 상의

***

## Lint Rule
- var는 사용하지 않습니다.
- 변수명은 camelCase를 사용합니다. ex) adminLogin
- 파일명은 PascalCase를 사용합니다. ex) AdminLogout

- ESLint
```
module.exports = {
  env: {
    browser: true,
    es6: true,
    node: true,
  },
  extends:['airbnb','prettier/react', 'eslint:recommended','plugin:prettier/recommended'],
  rules:{
    'react/jsx-filename-extension': 
    ['error', { 'extensions': [".js", ".jsx"] }],
  }
};
```

- Prettier
```
module.exports = {
    singleQuote: true,
    semi: true,
    useTabs: true,
    trailingComma: 'all',
    printWidth: 80,
    arrowParens: 'always',
};
```

***

## Branch Name Rule
Type | Description | Alert
----- | ----- | -----
main| main | 가장 최신의 배포된 버전
dev| dev | Release 계획에 따라 기본 브랜치로 지정합니다.
feature | feature/이슈번호-이름 | dev 병합 전 사용하기
hotfix | hotfix/이슈번호 | 메인 병합에 사용, merge 전 반드시 팀원과 협의하기

![BNF](https://user-images.githubusercontent.com/75208878/161593376-da9b36bb-2c0d-48e6-8f43-6da528bbcad6.jpeg)

***

## Pull Request Rule <br/>
* 불필요한 PR 금지, PR Time: 21:00 <br/>

* 줄바꿈과 같은 사소한 변경사항도 반드리 리뷰를 체크하고, comment를 작성 <br/>

* 작업 중, PR 필요한 경우 팀원에게 리뷰 요청을 부탁 드립니다. <br/>

* PR 작성 예시
```
[Client] / feature/1-branch-name to hotfix / 수정: 55번 줄 부터 57번 줄
[Server] / feature/2-branch-name to hotfix / 수정: 로그인 함수 수정
```