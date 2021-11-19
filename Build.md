# 도로명주소 업무 시스템 Frontend 빌드하기

이 문서는 도로명주소 업무 시스템 Frontend를 빌드하는 방법에 대한 내용을 기술함.

<br />
<br />
<br />










# 준비물

* Node.js
* yarn

이 문서에서는 `yarn`을 기준으로 설명함.

<br />
<br />
<br />










# 빌드하기

`yarn dist` 명령어를 사용하여 React를 빌드할 수 있음.

빌드된 페이지는 Tomcat이나 Apache에서도 배포가 가능한 형태이므로, 굳이 Node.js 서버를 구성하지 않아도 무방함.

`react-snap`을 사용하여 정적으로 빌드하므로, `BrowserRouter`를 사용해도 Tomcat에서 구동이 가능하게 됨.

<br />

`yarn dist:windows`는 GitHub Pages에 배포하기 위해 `build` 폴더를 `docs`로 변경하여 빌드하는 명령어로, 빌드 결과물이 `docs` 폴더에 생성되는 것 외에 차이는 없다.

<br />





## 서브도메인 적용하기

제공되는 소스는 기본적으로 `klid`라는 서브도메인이 적용되도록 설정되어있다.

즉, `yarn start` 시 `http://localhost:3000/klid`로 URL이 구성된다.

만약 `klid`가 아닌 다른 서브도메인을 적용하고 싶다면 아래의 두 항목을 변경한다.

* `package.json`의 `homepage` 값
* `App.tsx`의 `BrowserRouter`의 `basename` 값

현재 두 값은 모두 `klid`로 지정되어있다. 두 값을 변경하여 원하는 서브도메인을 지정할 수 있다.

두 값을 삭제하면 최상위 경로(/)로 빌드된다.