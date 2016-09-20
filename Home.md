## MamaOMR 이란?

<p align="center">
<img src="https://github.com/Mangongso/MamaOMR/blob/ziman/Docs/Images/mamaomr.png?raw=true" align="center"/>
</p>

MamaOMR 은 기존에 발간된 문제집을 기반으로 OMR을 생성하여 PC, 모바일 기기, 인쇄된 OMR 용지로 문제집의 테스트를 풀고 OMR을 전송하여 문제의 유형분석 테그에 의한 취약점을 분석하고 같은 테스트에 참여한 참여자들간에 자신의 학습성적 위치를 확인 할 수 있는 교육용 웹 어플리케이션입니다.

또한 오답노트를 제공하여 틀린문제를 반복적으로 풀이하여 학습 성취도를 높일수 있으며 학습 메니저징스템으로 테스트 참여자들의 성적을 학습메니저가 모니터링 할 수도 있습니다.

## MamaOMR의 주요기능
* ISBN 코드 기반의 문제집 등록
* 문제집 내 테스트의 정답 및 유형 태그를 OMR 기반으로 등록
* 스마트 OMR 을 이용한 PC,모바일기기에서의 실시간 문제풀이 결과 분석
* 인쇄된 OMR에 마킹을 하고 스캔한 후 서버에 업로드하여 OMR의 마킹 정보를 확인하여 문제풀이 결과를 분석
* 오답을 확인하고 사진 또는 텍스트 입력으로 오답노트를 작성
* 사진으로 입력된 오답의 텍스트를 추출하여 오답노트에 반영 (문제OCR)
* 테스트 참여자가 학습 메니저를 등록
* 등록된 학습 메니저가 테스트 참여자의 문제풀이 결과를 모니터링하여 참여자의 학습 성취도를 모니터링
* REST 방식의 문제정보 및 정답확인을 할 수 있는 API 를 제공하여 앱등의 외수 서비스에서 활용 가능

## 분석 및 설계문서
* <a href="https://goo.gl/xBQRc0" target="_blank">요구사항 분석서 보기</a>
* [메뉴 구조 및 화면 명세서](https://goo.gl/OzZ4uj)
* <a href="https://goo.gl/9dOUES" target="_blank">화면정의서 보기</a>
* [System Architecture](System-Architecture)
* [Web Application Architecture](Web-Application-Architecture)
* [ERD](ERD)
* [Use Case Diagram](Use-Case-Diagram)
* [Class Diagram](Class-Diagram)
* [Sequence Diagram](Sequence-Diagram)

## 테스트 문서
* [웹접근성 및 표준코딩 테스트 결과서](https://docs.google.com/spreadsheets/d/1tOyRe4xm3EYxLCktkxlwGlK-zBbk0hzO8ohoO4vh0OE/edit#gid=651159913)
* [통합테스트 결과서](https://docs.google.com/spreadsheets/d/1tOyRe4xm3EYxLCktkxlwGlK-zBbk0hzO8ohoO4vh0OE/edit#gid=292313985)

## 관련문서
* 사용자 메뉴얼
* 개발가이드
* <a href="http://mamaomr.hanbnc.com/docs/api" target="_blank">Application API</a>
* [REST API](Rest-API)