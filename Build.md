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

`yarn build` 명령어를 사용하여 React를 빌드할 수 있음.

빌드된 페이지는 Tomcat이나 Apache에서도 배포가 가능한 형태이므로, 굳이 Node.js 서버를 구성하지 않아도 무망함.

<br />

`yarn build:windows`는 GitHub Pages에 배포하기 위해 `build` 폴더를 `docs`로 변경하여 빌드하는 명령어로, 빌드 결과물이 `docs` 폴더에 생성되는 것 외에 차이는 없다.
