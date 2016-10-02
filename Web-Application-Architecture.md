![](https://github.com/Mangongso/MamaOMR/blob/ziman/Docs/Images/WebApplicationArchitecture.png?raw=true)

MamaOMR Web Application Architecture 는 MVC(Model, View, Controller)형태로 구성되어 있으며 독자작인 방식으로 Model, View, Controller 간에 통신을 통해 웹 어플리케이션을 구동합니다.

## Model
Model은 MamaOMR 에서 필요한 Class 들로 구성되며 아래와 같은 형태로 구성되어 있습니다.
 
    Model
    ├── Core
    │   ├──DBmanager - DB 관련
    │   ├──DataManager - 파일, 쿠키 등의 Data 관련
    │   ├──Debugger - 디버깅 관련
    │   ├──Functions - Function 모음
    │   ├──Mail - 메일 발송 관련
    │   ├──Mapper - Controller 와  View 연결 관련
    │   ├──Secure - 보안관련
    │   ├──Socket - 소켓관련
    │   ├──Util - 이미지, 페이징 등의 Utility 모음
    │   └──XMLmanager - XML관련(Mapper 에서 참조함)
    ├── Package 1 - 사용패키지 1
    ├── Package 2 - 사용패키지 2
    └── Package n - 사용패키지 N

기능을 추가할 경우 Package 디렉터리를 추가하여 구현 하며 각각의 페키지 디렉터리는 아래와 같은 형태로 구성됩니다.

    Package N
    ├── SQL
    │   └── MySQL
    │       └── [CLASS FILE NAME] - 각 클레스에서 사용하는 SQL
    └── [CLASS FILES]

## View
View 는 View 와 Controller 을 구성하는 Connector 파일과 PHP 마크업으로 구성되며 구성은 아래와 같은 형태로 구성됩니다.

    View
    ├── MamaOMR Document Root - MamaOMR 설치 디렉터리
    │   ├──_common - Include 파일, Header, Footer 등의 공통파일
    │   ├──_css - CSS 파일
    │   ├──_images - 이미지 파일
    │   ├──_js - Javascript 파일
    │   ├──api - MamaOMR REST API
    │   ├──bbs - 문제코멘트
    │   ├──exercise_book - 문제집
    │   ├──ext_lib - JQuery, Bootstrap 등의 외부 라이브러리
    │   ├──guide - 개인정보보호 안내, 이용약관등의 안내파일(설치되는 서비스별로 수정)
    │   ├──index - MamaOMR Index
    │   ├──install - Web Install 파일
    │   ├──introduce - Web Site 소개(설치되는 서비스별로 수정)
    │   ├──locale/en_IN/LC_MESSAGES - i18n 기반의 Message 파일
    │   ├──mail - 메일 발송 관련 파일
    │   ├──my_page - 마이페이지
    │   └──registration - OMR 등록관련
    ├──_Connector - Controller 과 통신을 위한 Connector 파일 
    └──index.php - MamaOMR Document Root 로 리다이렉트

View 의 웹 페이지들은 모두 고유한 viewID 를 가지고 있으며 페이지의 viewID 를 기반으로 connector 를 통해 Controller을 호출하고 Controller 는 Model 을 조합하여 Data 를 만들어 View 로 전달한다.

### View sample 

    <? $viewID = "SOMR_PROVISION"; ?>
    <? include("../_common/include/header.php"); ?>
    <h5>샘플페이지 입니다</h5>
    <p><?=$array_output['contents];?></p>
    <? include("../_common/include/footer.php"); ?>

Connector 는 header.php 에 포함됩니다.

### _common/include/header.php

    <? include($_SERVER["DOCUMENT_ROOT"]."/_connector/yellow.501.php"); ?>
    <!doctype html>
    <html lang="ko">
    <head>
    <title>MamaOMR</title>
    </head>
    <body>

### _common/include/footer.php

    </body>
    </html>

## Controller
Controller 은 Model 을 통해 Data 를 정제하여 View 로 전달 합니다. 이때 전달되는 Data 는 $arr_output 에 담아 View 로 전달 되며 구조는 아래와 같은 형태로 구성됩니다.

    Controller
    ├── _Config - 설정파일
    │   ├──MamaOMR.conf.default.php - 설정파일 Sample
    │   └──MamaOMR.conf.php - Sample 설정파일을 복사한 설정파일
    ├── _Lib - 기본 라이브러리 파일
    │   ├──Constant.php - 상수 정의 파일
    │   ├──Constant.php - 상수 정의 파일
    │   └──ControllerMapping.xml - viewID에 따라 Controller 과 View 를 연결하는 정보를 가지고 있는 XML파일
    ├──Controller Group 1
    │   ├──Controller1.php
    │   ├──Controller2.php
    │   └──ControllerN.php
    ├──Controller Group 1
    ├──Controller Group 1 
    └──Controller Group N

### ControllerMapping.xml

    <?xml version="1.0"?>
    <web-app> 
        <controller-mapping>
            <controller viewID="GET_OMR">
                <controller-name>CONTROLLER FILE(Controller파일 ex:SOMR/OMR/getOMR.php)</controller-name>
                <presentation-name>VIEW FILE(View파일[OPTIONAL] ex:/smart_omr/Test/test_list.php)</presentation-name>
                <parameter>PARAMETER(Controller에서 사용하는 변수 ex:omr_id=1|omr_name=test omr</parameter>
                <js>JAVASCRIPT FILE(웹페이지에서만 사용하는 Javasactip파일. ex:/smart_omr/_js/omr.js)</js>
                <css>CSS FILE(웹페이지에서만 사용하는 CSS 파일. ex:/smart_omr/_css/get_omr.css)</css>				
            </controller>	
        </controller-mapping>
    </web-app>

## 동작 프로세스
1. 사용자의 Request
2. ht<span>tp://</span>www.mam<span>aomr.com/sam</span>ple.php 접속
3. sample.php 의 $viewID 확인
4. header.php 파일 Include 및 Connector 파일(_connector/yellow.501.php) Include
5. $viewID 에 해당하는 Controller 파일을 ControllerMapping.xml 에서 확인
6. SampleController.php 파일에서 Model 을 통해 Data 정제
7. 정제된 data를 $arr_output 배열에 저장
8. $arr_output 배열을 sample.php 에 전달
9. sample.php View 파일에서 $arr_output 배열에 저장된 Data 를 출력
10. 사용자에게 Response
