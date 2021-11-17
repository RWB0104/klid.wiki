# 도로명주소 업무 시스템 Frontend 구조

이 문서는 도로명주소 업무 시스템 Frontend의 구조에 대해 기술함.

<br />
<br />
<br />









# 구조

`src`를 기준으로, 크게 아래와 같이 구분할 수 있음.

* `/api`: API 호출을 담당하는 모듈 폴더
* `/components`: 컴포넌트 폴더
* `/fonts`: 폰트 저장 폴더
* `/global`: 전역 요소 모듈 폴더
* `/pages`: 페이지 컴포넌트 폴더
* `/pages-style`: 페이지 스타일 폴더

모든 컴포넌트는 `tsx` 파일로 선언되며, 컴포넌트가 아닌 모듈은 `ts` 파일로 선언됨. 스타일의 경우 `scss` 파일로 선언되며, 사용되는 컴포넌트와 동일한 경로에 위치함.

<br />





## src

React의 소스를 관리하는 가장 최상위 폴더.

* `App.tsx`: 도로명주소 업무 시스템 웹 애플리케이션 컴포넌트. 모든 컴포넌트를 감싸는 컴포넌트다.
* `index.tsx`: 컴포넌트를 렌더링하는 가장 최상단 컴포넌트. `App.tsx`를 `main` 태그에 렌더링한다.

<br />





## api

도로명주소 업무 시스템 Backend의 API 호출을 담당하는 모듈 폴더.

Backend의 API 컨트롤러 별로 구분하여 관리한다. Backend에서 제공하는 API는 `/list`, `/statistics` 두 가지가 있으므로, Frontend 역시 두 개의 API 모듈을 보유한다.

* `/api/ListAPI.ts`: `/list` API 호출 모듈. ListAPI 관련 호출은 전부 이 파일에 기술되어있다.
* `/api/Statistics.ts`: `/statistics` API 호출 모듈. StatisticsAPI 관련 호출은 전부 이 파일에 기술되어있다.

API의 기본 URL은 `/global/variables.ts`에 일괄적으로 관리하고 있다. 기본 설정은 `api.itcode.dev/klid/api`이며, 개인적으로 서버를 구축해서 사용 중일 경우 변수의 값을 자신의 서버 URL로 변경하자.

<br />





## components

도로명주소 업무 시스템에 사용되는 모든 컴포넌트를 관리하는 폴더. 컴포넌트의 용도에 따라 여러 하위 폴더로 나누어 관리한다.



### footer

페이지의 하단 영역인 footer 컴포넌트를 관리하는 폴더.

* `/components/footer/Footer.tsx`: footer 컴포넌트. 모든 페이지에 공통으로 나타나는 하단 영역의 UI를 기술한다.



### global

전역으로 사용되는 컴포넌트를 관리하는 폴더.

컴포넌트의 특성 상 다양한 영역에 걸쳐 사용되는 컴포넌트들이 있으며, 해당 컴포넌트는 이 폴더에서 관리한다.

* `/components/global/Section.tsx`: 페이지 컴포넌트에 사용되는 wrapper 컴포넌트.



### header

페이지의 상단 영역인 header 컴포넌트를 관리하는 폴더.

* `/components/header/Header.tsx`: header 컴포넌트. 모든 페이지에 공통으로 나타나는 상단 메뉴 영역의 UI를 기술한다.
* `/components/header/Meta.tsx`: 메타 정보 관리 컴포넌트. `html`의 `head` 영역을 관리한다.



### home

Home 페이지에서 사용되는 컴포넌트를 관리하는 폴더.

* `/components/home/CalendarChart.tsx`: 캘린더 차트 컴포넌트. `@nivo/calendar`를 통해 방문 현황 그래프 UI를 기술한다.
* `/components/home/ChartError.tsx`: 차트 오류 컴포넌트. 차트 렌더링에 실패할 경우 나타나는 UI를 기술한다.
* `/components/home/CheckCount.tsx`: 정기점검 일정 카운트 컴포넌트. 정기점검 기한까지 남은 시간, 수행 여부 등을 시각적으로 표시하는 UI를 기술한다.
* `/components/home/PieChart.tsx`: 파이 차트 컴포넌트. `@nivo/calendar`를 통해 작업 현황 그래프 UI를 기술한다.
* `/components/home/WorkCount.tsx`: 마지막 방문 기간 카운트 컴포넌트. 적절한 텀을 두고 방문할 수 있도록 마지막 방문 일자를 시작적으로 표시하는 UI를 기술한다.



### list

List 페이지에서 사용되는 컴포넌트를 관리하는 폴더.

* `/components/list/ItemViewer.tsx`: 업무 리스트 아이템 뷰어 컴포넌트. 아이템 생성/조회/갱신/삭제 기능이 포함된 `form` UI를 기술한다.
* `/components/list/WorkItem.tsx`: 업무 아이템 컴포넌트. 각 아이템의 데이터를 받아 `tr` 태그로 렌더링한다.
* `/components/list/WorkList.tsx`: 업무 리스트 컴포넌트. `WorkItem`이 담길 전체 `table`을 렌더링한다.



### report

Report 페이지에서 사용되는 컴포넌트를 관리하는 폴더.

* `/components/report/Dropper.tsx`: 드로퍼 컴포넌트. 업무 양식을 다운로드 받거나, 작성한 양식을 Drag & Drop 혹은 선택할 수 있는 UI를 기술한다.
* `/components/report/ReportItem.tsx`: 보고서 아이템 컴포넌트. 각 아이템의 데이터를 받아 `article` 태그로 렌더링한다.
* `/components/report/ReportList.tsx`: 보고서 리스트 컴포넌트. `ReportItem`이 담길 전체 `div`를 렌더링한다.



### statistics

Statistics 페이지에서 사용되는 컴포넌트를 관리하는 폴더.

* `/components/report/DetailTable.tsx`: 세부 통계 테이블 컴포넌트. 업무 타입별 통계를 제공하는 `table` UI를 기술한다.
* `/components/report/MonthTable.tsx`: 월별 통계 테이블 컴포넌트. 월별 개요 통계를 제공하는 `table` UI를 기술한다.
* `/components/report/TotalTable.tsx`: 개요 통계 테이블 컴포넌트. 개요 통계를 제공하는 `table` UI를 기술한다.

<br />





## fonts

폰트를 관리하는 폴더. `scss`에서 폰트를 사용하기 위해 생성된 폴더로, 개발적으로 기술할만한 사항은 없다.

이 폰트는 `/global/apple.scss`에서 참조한다.

<br />





## global

시스템에 전역으로 사용되는 모듈을 관리하는 폴더.

* `/global/props.ts`: 전역 프로퍼티 모듈. 여러 컴포넌트에서 사용하는 프로퍼티를 기술한다.
* `/global/reportWebVitals.ts`: 분석 모듈. `CRA` 생성 시 기본으로 생성되는 모듈로, 넘어가도 무방하다.
* `/global/state.ts`: 전역 상태 모듈. `recoil` 라이브러리를 활용하여 여러 컴포넌트에서 사용하는 상태를 기술한다.
* `/global/util.ts`: 전역 코드 모듈. 여러 곳에서 범용적으로 자주 사용하는 코드를 기술한다.
* `/global/variable.ts`: 전역 변수 모듈. 여러 곳에서 범용적으로 자주 사용하는 변수를 기술한다.

<br />





## pages

페이지 컴포넌트를 관리하는 폴더.

* `/pages/Home.tsx`: 홈 페이지 컴포넌트. `/klid/#/`의 페이지 UI를 기술한다.
* `/pages/List.tsx`: 리스트 페이지 컴포넌트. `/klid/#/list`의 페이지 UI를 기술한다.
* `/pages/Report.tsx`: 보고서 페이지 컴포넌트. `/klid/#/report`의 페이지 UI를 기술한다.
* `/pages/Statistics.tsx`: 통계 페이지 컴포넌트. `/klid/#/statistics`의 페이지 UI를 기술한다.

월별 업무 현황 데이터는 `Home.tsx`에 JSON Array 형태로 하드코딩 되어있다.

<br />





## pages-style

페이지 컴포넌트에 사용되는 스타일을 관리하는 폴더.