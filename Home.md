# 졸업프로젝트 기획안
## 첫번째 프로젝트
### 감자 클럽
<img src="https://private-user-images.githubusercontent.com/78341411/366089917-23e752b2-f591-49c9-b9ee-6ed1f6ea724b.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjYwMzI1NDcsIm5iZiI6MTcyNjAzMjI0NywicGF0aCI6Ii83ODM0MTQxMS8zNjYwODk5MTctMjNlNzUyYjItZjU5MS00OWM5LWI5ZWUtNmVkMWY2ZWE3MjRiLmpwZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA5MTElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwOTExVDA1MjQwN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTNjMmIxYWE2YTdlYmQwNzhmOTFlZWVkZDhlZjAyOGEwMGM1ODgzMDkyZGJiZDgxZmE4MzE2NWE4YWRiMjdiNGUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.p8ZkwSYXjE0S413r9VGpw2KoSEo67Y6Tuf1i3iN2wBY">

- 간단한 방법으로 **배포**하기 위한 프로젝트 입니다.
- 기존에 학생으로써 배포서비스를 이용하기 어려운 점을 보완하기 위해 쉽고 편리하게 업로드, 유지보수, 권한 관리까지 하는 것을 목표로 하고있습니다.
1. 회원가입 & 로그인 화면
2. 메인화면 ( Dashboard )
- 프로젝트별 접속 현황
- 프로젝트별 리소스 사용 현황
3. 프로젝트 관리 화면
- 프로젝트 로그
- 프로젝트 수정
- 프로젝트 버전 업로드
- 프로젝트 유저 권한 관리
4. 프로젝트 화면
- 외부에서 접근하는 프로젝트 배포사이트
5. 유저 화면
- 외부에서 접근하는 유저 프로필 페이지


## 두번째 프로젝트
### 라이브노트
<img src="https://private-user-images.githubusercontent.com/78341411/366089940-5055305a-ff87-4b5e-a42a-21db31f2541e.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjU5ODAxODIsIm5iZiI6MTcyNTk3OTg4MiwicGF0aCI6Ii83ODM0MTQxMS8zNjYwODk5NDAtNTA1NTMwNWEtZmY4Ny00YjVlLWE0MmEtMjFkYjMxZjI1NDFlLmpwZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA5MTAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwOTEwVDE0NTEyMlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWU1N2YxMjk5MDI4MGZkZTc1YzE0YmI4YzQ2NTE1MGM1YmUyOTk4MDhlMTlkNTcyOGMwMjZkMjU4YTgyZGFhMmEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.JBCCNJHXiInTMoEBhsdKBIdCQQEjclWwRmZ5WmjJ3nk">

- 음성 회의를 **회의록**으로 작성해주는 프로젝트 입니다.
- Discord와 같은 기존 음성 채팅 프로그램에 bot과 같은 서비스로 접근하여 실시간 음성 데이터를 텍스트화 합니다.

- 실시간으로 입력된 음성 데이터를 데시벨이 낮을때 자르는 방식을 사용하여 Open AI 사에서 제공하는 [Whisper]를 통해 텍스트화 하고, Notion이나 Evernote와 같은 앱에 자동으로 기록해주는 시스템입니다.
https://github.com/openai/whisper
- Notion은 공개된 API를 통해 등록이 가능하며
- Whisper는 JAVA나 Python을 통해 사용합니다.



## 세번째 프로젝트
### 체커
<img src="https://private-user-images.githubusercontent.com/78341411/366089949-38d507e0-76d8-4374-8263-b0b3ca2f8f5a.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjU5ODAxODIsIm5iZiI6MTcyNTk3OTg4MiwicGF0aCI6Ii83ODM0MTQxMS8zNjYwODk5NDktMzhkNTA3ZTAtNzZkOC00Mzc0LTgyNjMtYjBiM2NhMmY4ZjVhLmpwZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA5MTAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwOTEwVDE0NTEyMlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTA4OTc5ZGNkZWYwMmYxOGZmNzQxODg5ZjU1YTIwMWZkNjNhOTc2ZDgwMDI0YjZlMTc4OTYxMjNlM2RiMzQxZDImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.p_J1VeappCdJ8blP6DdIzry-oO_S4Hsp2AViJRW4wGU">

- 어플리케이션이 설치된 모바일 기기를 가진 채로 **특정 게이트를 지나면**자동으로 결제 및 출입 관리가 가능한 시스템입니다.
- 여러대의 연속적인 Beacon을 통해 진행 방향 및 진행된 정도를 확인할 수 있으며 이를 통해 필요한 경우 결제까지도 자동으로 진행할 수 있습니다.
- 백그라운드 네트워크 서비스는 'Notification'을 통해 진행하며, 필요에 따라 체크인만 기록할 수도 있습니다.

