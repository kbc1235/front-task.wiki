## 과제컨셉

프론트엔드 프로젝트 생성 + 간단한 로그인페이지 구현

## 요구사항

1. react + vite + ts 프로젝트 생성
2. 아래 dir구조 생성

![Untitled](https://github.com/kbc1235/front-task/assets/55612761/7c5831eb-c2e2-4698-ac90-0a6174bd04c3)


1. **api** 폴더내부에 index.ts를 만들고 `axios` 를 사용하여 아래 url에서 `POST` 메소드로 데이터를 요청하는 로직을 구현
    1. URL : http://dev-api.riskzero.ai/auth/authenticate
    2. 헤더의  `Authorization` key 에 토큰을 넣어서 보내기
    3. **type**폴더에서 정의한 Session type을 사용해서 session값만 useState에 담아주기.
    4. CORS이슈가 발생하면 `SOP`와 `CORS`가 무엇인지 공부하고 블로그에 따로 정리까지 추천. 
    5. CORS 해결방법 모르겠으면  SOP와 CORS 까지 정리한거 설명하면 알려줌
    6. DTO는 아래 Postman 캡쳐 참고 
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/aabb3a66-ddf3-41db-bb5e-8177fdae56a3/Untitled.png)
    
2. **components**폴더에는 공통으로 사용할 `input.tsx` 컴포넌트 하나를 생성
    1. input은 `value`와 `setValue`를 props로 받는다
    2. 간단히 css로 꾸미기
3. **route** 폴더에 `react-router-dom` 의 라우터 로직 구현 ( 홈, 서브페이지 1개 )
    1. “/” : 홈
    2. “/signin” : 로그인페이지
4. **style**폴더에  `styled-components` 를 사용한 GlobalStyle 생성 (간단히)
5. **type**폴더에는 공통으로 사용할법한  type  정의
    1. interface 1개, enum 1개씩 정의
    2. enum명은 InputType이고 “text”, “password”, “email” 3개의 enum 타입을 가짐.
    3. interface 명은 Session, 로그인시에 응답값으로 내려오는 값중 하나임.
    
![Untitled (1)](https://github.com/kbc1235/front-task/assets/55612761/5fd27b5b-fa94-4f4c-aeb0-3e8db65dba06)

   
    
6. **store**폴더에는 `redux` 또는 `redux-toolkit` 또는 `zustand` 를 사용하여 간단한 count를 조작하는 store를 만들기 
7. **pages**폴더에는 Home, Signin 페이지 정의
    1. Home : 로그인시 받은 session값들을 간단히 뿌려주는 페이지
    2. SIgnin : 공통 input에 이메일, 비밀번호를 받아 로그인 요청하는 페이지
    - 단 로그인 성공시 Home으로 라우팅처리.
8. 최상단의 `.env` 에 아래 내용 정의해서 가져다 쓰기
    1. baseURL
9. git 올릴때 env는 빼서 올리기

## 제출

- ~~깃허브에 레포지토리 생성해서 올린뒤 아래 이메일 collaborator로 추가~~

`~~aptakqmf12@gmail.com~~`

- master, dev 브랜치 생성해서 gitflow 방식으로 작업
- `README` 에 실행방법, 프로젝트설명 간단히 정리
- 작업단위로 commit 하시오

## 주의사항

- css에 시간 쓰지말고 프로젝트 구조와 로직 짜는데만 집중
- 모르는 내용은 한번 구글링 해보고 잘 안되면 질문 ㄱ
- **chatGPT 사용금지**