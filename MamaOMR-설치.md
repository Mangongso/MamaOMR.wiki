## Quick Guide
![](https://github.com/Mangongso/Docs/blob/gh-pages/images/2_user_guide_install.png?raw=true)

(!) MamaOMR 을 설치하기 위해서는 리눅스 기반의 웹서버와 DB서버(MySQL v5+)가 필요 합니다.

## Step 1 소스 다운로드 및 서버에 업로드 
https://github.com/Mangongso/MamaOMR 에 접속하여 Branch를 클릭하여 Tag를 선택하고 원하는 버전을 선택합니다.
git clone을 생성 하거나 

`git clone https://github.com/Mangongso/MamaOMR.gi`

zip파일을 다운로드 받아 압축을 풉니다. 

`wget https://github.com/Mangongso/MamaOMR/archive/master.zip;unzip mamaomr.zip`

서버의 계정 디렉터리에 다래와 같은 구조의 디렉터리가 생성 되어야 합니다.

    [USER HOME]
    └── [MAMA OMR UNPACK DIR]
        ├── Controller
        ├── Model
        └── View

이때 View 디렉터리가 웹서버의 Document Root 이어야 합니다.
만약 Document Root 디렉터리 구조다 다르면 서버의 Document Root 구저에 맞도록 수정 합니다.

    [USER HOME]
    ├── Controller
    ├── Model
    └── public_html(or docs)

소스 생성이 완료 되었으면 브라우저로 접속하여 설치를 진행 합니다.

## Step 2 Install

![](https://github.com/Mangongso/Docs/blob/gh-pages/images/install1.png)

소스 생성이 완료 되면 브라우저를 열어 웹서버에 접속 합니다.
웹서버에 접속하면 인스톨페이지가 표시됩니다.
우선 인스톨전에 설정파일 및 외부프로그램 등을 체크합니다.

인스톨 체크는 모두 3부분으로 구분됩니다.

* Connector File Setup - 커넥터 파일의 생성여부 및 설정확인
* Config File Setup - 설정파일의 생성 여부 및 설정 확인
* Dependency Check - 외부 라이브러리의 버전 및 의존성 확인

        Connector 파일과 Config 파일은 Apache wweb server의 conf 파일이나 
        wordpress 또는 drupal 의 설정 파일과 같이 설정 부분을 분리하여 
        설정 파일과 구동 파일을 분리하여 구조화 하였습니다.

모든 항목이 pass 상태이어야 다음 단계로 진행이 가능합니다.

각 항목의 세부 사항은 아래와 같으며 인스톨 페이지에서도 확인 가능 합니다.

각 항목을 설정 후 화면 하단의 Check Install 버튼을 클릭하시면 설정 여부를 확인 하실 수 있습니다.

### Connector File Setup
* Connector File 생성 - View/_connector/yellow.501.default.php 파일을 yellow.501.php 로 복사합니다.
* yellow.501.php 파일에 ini_set("include_path",""); 를 설정 하세요. - MamaOMR 이 업로드 된 디렉터리
* yellow.501.php 파일에 define("QUESTION_FILE_DIR",""); 를 설정 하세요. - [MamaOMR 이 업로드 된 디렉터리]/Files/Questions
* yellow.501.php 파일에 define("OMR_FILE_DIR","");	를 설정 하세요. - [MamaOMR 이 업로드 된 디렉터리]/Files/OMR
* /home/zmania/git/MamaOMR/Files 디렉터리를 퍼미션은 777(rwxrwxrwx)로 생성하세요.

### Config File Setup
* Config File 생성 - Controller/_Config/MamaOMR.conf.default.php 파일을 MamaOMR.conf.php 로 복사합니다.
* MamaOMR.conf.php 파일의 $DB_info['MAIN_SERVER']에 DB 연결 정보를 설정하세요.
* MamaOMR.conf.php 파일의 $DB_info['MAIN_SERVER']설정 값에 따라 DB 연결을 확인합니다.
* MamaOMR.conf.php 파일의 $API_key에 SNS Auth Key 를 설정하세요. Kakao,Naver,Facebook 중 한곳은 입력하여야 합니다. - SNS Auth API 바로가기 ( [네이버](https://developers.naver.com/docs/login/overview) | [Kakao](https://developers.kakao.com/docs/js-reference#kakao_auth) | [Facebook](https://developers.facebook.com/docs/facebook-login/web) )
* MamaOMR.conf.php 파일의 define("BOOK_SEARCH_API_KEY","BOOK_SEARCH_API_KEY"); 에 도서검색 API key 를 설정하세요. - [다음 책 검색 API 바로가기](https://developers.daum.net/services/apis/search/book)
* MamaOMR.conf.php 파일의 define("TMP_DIR","/tmp"); 에 임시파일 디렉터리를 설정 하세요.
* MamaOMR.conf.php 파일의 define("OCR_TYPE","ocr.space"); 에 사용할 OCR을 설정하세요. - ocr.space 또는 tesseract
* MamaOMR.conf.php 파일의 define("OCR_API_KEY","OCR_API_KEY"); 에 OCR API Key를 설정하세요. - [ocr.space API Key 발급안내](https://ocr.space/OCRAPI).

### Dependency Check
* PHP Version은 5.4 이상이어야 합니다. - 현재버전 7.0.8-0ubuntu0.16.04.2
* MamaOMR 는 PHP GD Library v2.1.1 이 필요 합니다. - PHP GD Library 문서 보기 ([한글](http://php.net/manual/kr/book.image.php) | [영문](http://php.net/manual-lookup.php?pattern=manualen%2Fbook.image.php&lang=kr&scope=404quickref))
* MamaOMR 는 PHP libxml v2.9.3 이 필요 합니다. - PHP GD Library 문서 보기 ([한글](http://php.net/manual/kr/book.libxml.php) | [영문](http://php.net/manual/en/book.libxml.php))
* OpenOMR을 [MamaOMR 설치디렉터리]/ExternalApps/openomr 에 업로드 하세요. [OpenOMR GitHub 바로가기](https://github.com/Mangongso/openomr/)
* tesseract-ocr-for-php를 [MamaOMR 설치디렉터리]/ExternalApps/tesseract-ocr-for-php 에 업로드 하세요. [tesseract-ocr-for-php GitHub 바로가기](https://github.com/Mangongso/tesseract-ocr-for-php)

상기 내용을 모두 확인하여 모두 Pass 상태이면 하단의 Check Install 버튼이 Install 로 바뀌고 해당 버튼을 클릭하면 설치가 시작됩니다.

## Step 3 관리자 설정

![](https://github.com/Mangongso/Docs/blob/gh-pages/images/set_admin.png?raw=true)

MamaOMR 은 SNS 기반 로그인을 사용하기 때문에 설치 이후 SNS 로그인을 통해 관리자가 설정 됩니다.
관리자는 모든 OMR 을 수정 할 수 있습니다.

이전단계에서 설정한 SNS Auth API 에 따라 해당 SNS 계정으로 로그인이 가능 합니다.

로그인이 완료되면 설치가 완료되고 MamaOMR 메인 화면으로 이동 합니다.

(!) 설치가 완료되면 `View/smart_omr/install` 디렉터리의 퍼미션을 wrx------(0700) 으로 설정하여 다른 사용자의 접근을 차단합니다.

## 사용자 메뉴얼 링크
* [설치준비하기](설치준비하기)
* [MamaOMR 설치](MamaOMR-설치)
* [OMR 등록 하기](OMR-등록-하기)
* [테스트 참여하기](테스트-참여하기)
* [오답 확인 및 오답노트 등록 하기](오답-확인-및-오답노트-등록-하기)
* [학습매니저 등록 요청하기](학습매니저-등록-요청하기)
* [학습매니저 등록 요청 수락 및 학습결과 모니터링 하기](학습매니저-등록-요청-수락-및-학습결과-모니터링-하기)

