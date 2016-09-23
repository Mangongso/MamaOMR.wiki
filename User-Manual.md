## 사용자 메뉴얼
본 메뉴얼은 MamaOMR 의 설치 부터 사용법 까지를 내용으로 합니다.
기능을 추가하거나 디자인을 변경하시려면 개발가이드를 참조하세요.

[개발가이드 보기](Development-Document)

사용자 메뉴얼은 다음과 같은 내용으로 구성되어 있습니다.

* 사용준비하기
* MamaOMR 설치
* OMR 등록 하기
* 테스트 참여하기
* 오답 확인 및 오답노트 등록 하기
* 학습메니저 등록 요청하기
* 학습네니저 등록 요청 수락 및 학습결과 모니터링 하기
* MamaOMR 설치
* OMR 등록 하기
* 테스트 참여하기
* 오답 확인 및 오답노트 등록 하기
* 학습메니저 등록 요청하기
* 학습네니저 등록 요청 수락 및 학습결과 모니터링 하기

### 사용준비하기
MamaOMR을 사용하기 위해서는 다음의 요소들이 필요합니다.
* SNS Auth API - Naver API Key,FaceBook API Key, Kakao API Key (1가지는 필수로 필요 합니다)
* OCR Space API Key - 문자 인식 API [OCR.space 바로가기](https://ocr.space/OCRAPI)
* Tesseract OCR - 문자 인식 오픈소스 [Tesseract GitHub 바로가기](https://github.com/tesseract-ocr/tesseract)
* Tesseract OCR for php 라이브러리 - Tesseract PHP Library [Tesseract for PHP GitHub 바로가기](https://github.com/thiagoalessio/tesseract-ocr-for-php)
* open OMR - OMR 리더 오픈소스 [OpenOMR GitHub 바로가기](https://github.com/henricavalcante/openomr)

#### Naver API 신청 및 키 정보 확인
[네이버 개발자센터](https://developers.naver.com)에 접속 후 로그인을 하고 Application > 애플리케이션 등록을 클릭하고 입력 항목을 모두 입력 한 후 등록하기 버튼을 클릭합니다.

이때 "이용 목적"은 "로그인 오픈 API"로 "로그인 오픈 API
서비스 환경" 은 "웹"으로 설정 하시면 됩니다.
서비스 환경을 웹으로 선택하시면 추가 정보 입력 항목이 나오는데
PC 웹의 서비스 URL 은 MamaOMR을 설치하고 사용할 도메인 주소(http://www.YOURDOMAIN.com)를 입력 하시고 네이버아이디로로그인 Callback URL은 http://www.YOURDOMAIN.com/smart_omr/_common/elements/naver_auth_callback.php 로 입력 하시면 됩니다.

(!) www.YOURDOMAIN.com 은 꼭 사용하는 도메인으로 변경 하세요.

Mobile 웹 항목도 PC웹 항목과 동일하게 입력합니다.

등록이 완료 되면 Client ID 와 Client Secret 를 확인 하실 수 있습니다.
Client ID 와 Client Secret는 Application > 내 어플리케이션 메뉴에서 등록한 어플리게이션 이름을 클릭하여 확인 하실 수 도 있습니다.

등록된 Application 의 Client ID 와 Client Secret, callback_url,서비스 URL, 네이버아이디로로그인 Callback URL은 MamaOMR 설치 후 Config 파일에 설정 하여야 합니다.

#### Facebook Login 을 위한 API Key 신청 및 정보 확인
[Facebook 개발자 사이트](https://developers.facebook.com)에 접속 합니다. 로그인 후 좌측 상단에 "내앱"을 클릭하여 "새앱추가"를 클릭합니다. 
표시된 Add a New App 창에서 웹사이트(WWW)를 클릭합니다. 안내에 따라 다음단계로 진행하여 앱을 생성 합니다.

앱을 생성 후 아래의 정보를 설정 합니다.

#### Kakao Talk Login 을 위한 API Key 신청 및 정보 확인
[Kakao Talk 개발자 사이트](https://developers.kakao.com/)에 접속후 로그인 합니다. 로그인이 완료되면 개발자 등록을 하고 안내에 따라 앱을 등록 합니다.

앱을 생성 후 아래의 정보를 설정 합니다.

#### OCR Space API Key 받기
OCR Space API는 오답노트의 이미지에서 텍스트를 추출하는데 사용 됩니다.
[OCR.space](https://ocr.space/OCRAPI) 에 접속 합니다.
Get Your Free OCR API Key 의 register here for your free OCR API key 를 클릭하여 정보를 입력 하신 후 이메일을 통해 API Key 를 받습니다.

발급 받은 API Key 는 MamaOMR 설치 후 Config 파일에 설정 하여야 합니다.

#### Tesseract 설치하기
Tesseract는 오답노트의 이미지에서 텍스트를 추출하는데 사용 됩니다.
Ubuntu 계열의 경우 apt-get install tesseract로 설치 가능하며 centos(redhat)계열의 경우 yum install tesseracy 로 손쉽게 설치가 가능 합니다.
궂이 복잡하고 지루한 소스 컴파일을 하신다면 아래 링크에서 컴파일 가이드를 확인 하실 수 있습니다.
[Tesseract Compilation guide](https://github.com/tesseract-ocr/tesseract/wiki/Compiling)

보다 상세한 가이드는 [Tesseract wiki](https://github.com/tesseract-ocr/tesseract/wiki) 에서 확인 하실 수 있습니다.

#### Tesseract OCR for php 라이브러리 다운로드
Tesseract PHP Library 는 Tesseract 를 PHP 를 통해 구동 하도록 해주는 PHP Library 입니다.
[Tesseract for PHP GitHub](https://github.com/thiagoalessio/tesseract-ocr-for-php) 에서 다운받습니다.
다운받은 소스는 MamaOMR 설치 후 ExternalApps 디렉터리에 업로드 하여 사용합니다.

#### Tesseract OCR for php 라이브러리 다운로드
Tesseract PHP Library 는 Tesseract 를 PHP 를 통해 구동 하도록 해주는 PHP Library 입니다.
[Tesseract for PHP GitHub](https://github.com/thiagoalessio/tesseract-ocr-for-php) 에서 다운받습니다.
다운받은 소스는 MamaOMR 설치 후 ExternalApps/yesseract-ocr-for-php 디렉터리에 업로드 하여 사용합니다.

* open OMR 다운로드 
openOMR 은 PHP OMR 스케너 라이브러리 입니다.
[OpenOMR GitHub](https://github.com/henricavalcante/openomr)에서 다운받습니다.
다운받은 소스는 MamaOMR 설치 후 ExternalApps/openomr 디렉터리에 업로드 하여 사용합니다.

### MamaOMR 설치
https://github.com/Mangongso/MamaOMR 에서 Tag(Beta) 버전을 다운로드 받습니다.
다운로드한 zip 파일을 서버에 업로드 하고 압축을 해제 합니다.
이때 웹서버의 Document ROOT 는 View 디렉터리입니다.

http://www.YOUR_DOMAIN.com/smart_omr/install 디렉터리에 접속합니다.
안내문구에 따라 설치를 진행 합니다.


### OMR 등록 하기
### 테스트 참여하기
### 오답 확인 및 오답노트 등록 하기
### 학습메니저 등록 요청하기
### 학습네니저 등록 요청 수락 및 학습결과 모니터링 하기
### MamaOMR 설치
### OMR 등록 하기
### 테스트 참여하기
### 오답 확인 및 오답노트 등록 하기
### 학습메니저 등록 요청하기
### 학습네니저 등록 요청 수락 및 학습결과 모니터링 하기
