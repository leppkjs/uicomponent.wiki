개요
전사 웹 프론트 프레임워크에서 재사용 가능한 UI 컴포넌트를 사용하여 일관된 품질로 빠르게 개발이 가능하고 변경 요구 사항을 빠르게 대응할 수 있는 구조를 확보한다.



요구사항
사업부, 고객사(CP)사의 다양하고 독창적인 요구사항를 수용
Time to Market 대응 (사업부가 원하는 시기에 빠르고 적시에 오픈 가능)


전략
동적으로 UI구성 가능 (동적레이아웃, 컨테이너)
전사표준 UI 컴포넌트
모든 프로젝트 동일 컴포넌트에 대해서 동일한 룩앤필, 기능 제공
새로운 프로젝트 진행 시 UI 컴포넌트 조합으로 구현
단순 룩앤필(색상, 모양)변경은 CSS SKIN 지원


추친방법
UI 스킨
국지적인 스타일 적용 (지역화, vue scoped, 웹컴포넌트)
계층형 선택자 활용


역할분리
레이아웃 매니저
컨테이너의 배치
정렬, 2차원 그리드, ...
컨테이너
다른 컴포넌트를 수용할 수 있는 UI
높이 넓이 패딩 마진 지정(프레임의 경우 타이틀바, 닫기버튼이 옵션에 따라서 생성될 수 있음)
컨테이너가 될 수 있는 컴포넌트 (Frame, Panel)
컴포넌트
요소 (자신의 크기와 배치는 컨테이너에 의해 결정됨)


UI 컴포넌트화 대상
고도화 필요 항목 23건
개발 진행 5건
개발 예정 29건
구분	컨포넌트명	설명	상태	개발 협력 요청 대상자	우선 순위
Modal


Alert	얼럿	고도화 필요	


1차
Confirm	컨펌	고도화 필요	
1차
Dialog Container	다이얼로그 레이어	고도화 필요	
1차
Form Element

Radio Button	라디오 버튼	고도화 필요	
1차
Select Box	셀렉트 박스	고도화 필요	
1차
Paging	Pagination	페이징 버튼 영역	고도화 필요	
1차
Infinity Scroll	무한 스크롤	고도화 필요	
1차
Layout Element



GNB	상단 헤더 메뉴 영역	개발 예정	지원 개발 팀 장현석 주임	1차
LNB	왼쪽 메뉴 영역	개발 예정	
2차
Footer	공통 푸터	고도화 필요	
2차
Menu	트리 노드형 메뉴	고도화 필요	
1차

Viewer




Viewer	컨텐츠 뷰어	개발 진행	
1차
Detail	컨텐츠 뷰어 기반의 상세 보기	개발 진행	
1차
Thread Detail	쓰레드형 상세 보기	개발 예정	
2차
Writer


Editor	에디터 연동 모듈	개발 예정	서비스 개발 팀 심일권 과장	1차
Writer	에디터 모듈과 연동한 쓰기 모듈	개발 예정	
1차
Simple Writer	간단 쓰기 모듈	개발 예정	
2차

List






Card List	앨범형 카드 리스트	개발 예정	
1차
Card Item	카드 아이템	고도화 필요	
1차
List	일반 리스트	개발 예정	
1차
List Item	일반 리스트 아이템	개발 예정	
1차
Thread List	쓰레드형 리스트	개발 예정	
2차
Thread Item	쓰레드형 리스트 아이템	개발 예정	
2차
Simple List	간편형 리스트	개발 예정	
2차
Simple Item	간편형 리스트 아이템	개발 예정	
2차

Replay





Replay Container	댓글 표시 영역	
개발 진행

서비스 개발 팀 이동주 과장	1차
Replay List	댓글 목록	개발 진행	
1차
Replay Item	댓글 아이템	개발 진행	
1차
Replay Writer	댓글 쓰기	개발 예정	
1차
Thread Replay List	쓰레드형 댓글 리스트	개발 예정	
1차
Thread Replay Item	쓰레드형 댓글 아이템	개발 예정	
2차
Thread Replay Writer	쓰레드형 댓글 쓰기	개발 예정	
2차
ETC

Share	공유하기	개발 예정	
1차
Report	신고하기	개발 예정	
1차
Login/Logout	로그인/로그아웃	개발 예정	
1차
User Profile	유저 프로필 영역	개발 예정	
1차
tool tip	툴팁	개발 예정	
1차
calendar	달력	개발 예정	
1차
slider	이미지 슬라이더	개발 예정	
2차
image Cropper	이미지 편집기	개발 예정	
2차
Server Check Notification
서버 점검 알림창	개발 예정	
2차
Toast	토스트 알림차	개발 예정	
2차
우선 순위 1차는 Seed 기반 프로젝트(입점 시스템, 패키지 상점, CFC) 고도화에 사용 될 확률이 높을 것으로 예상되는 것들임

서비스




BI Log Service	BI 연동 서비스	고도화 필요	1차
File Upload Service	Pipe API 연동 파일 업로드 서비스	고도화 필요	1차
Launcher Service	런처 실행 서비스	고도화 필요	1차
Specification Check Service	사양 체크 서비스	고도화 필요	1차
Protocol Handler Service	어플리케이션 프로토콜 실행 서비스	고도화 필요	1차
Authority Service	권한 관리 서비스	고도화 필요	1차
Global Domain Service	GDS 통신 정보 서비스	고도화 필요	1차
infinity Scroll Service	무한 스크롤 서비스	고도화 필요	1차
기타 모듈








validate	유효성 검증 모듈	고도화 필요	1차
mask	입력값 마스킹	고도화 필요	1차
meta	SEO 동적 메타 테그 생성	고도화 필요	1차
mock	개발 생산성 향상을 위한 목업 데이터 주입	고도화 필요	1차
참고

http://developers-dev.onstove.com



실행 계획
2019년 실행 계획



1~5월	UI 컴포넌트 기반 마련	
웹표준 프레임워크 구축하고 이를 토대로 UI 컴포넌트 모듈화 기반 마련

신규 서비스 적용으로 레퍼런스 확보 및 요구 사항 고도화

필수적인 UI컴포넌트 및 서비스 제공

6월	UI 컴포넌트 도출 및 AS-IS 기능 분석	
재사용 가능한 UI 컴포넌트를 도출하고 개발하려는 기능 분석

7월	UI 컴포넌트 모듈화 설계	
UI 컴포넌트 플렉시블 하면서 다양성을 줄 수 있는 방안 설계

8~9월	PC용 UI 컴포넌트 개발	PC용 UI 컴포넌트 개발 완료
10월	Mobile 및 SDK용 UI 컴포넌트 개발	Mobile용 UI 컴포넌트 개발 완료
11월	커뮤니티 별 CSS 및 Layout Template 백오피스 연계	
동적 CSS File 및 Layout Template Import 및 백오피스 계획 공유 및 연동 방안 협의

12월 ~ 2020년 2월	CP Page Seed 기반 리뉴얼	CP Page Seed 기반 리뉴얼 진행 + 커뮤니티 별 동적 CSS 주입 및 Layout Template 적용 협의
