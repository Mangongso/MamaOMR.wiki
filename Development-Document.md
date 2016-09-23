# 개발 가이드
본 개발 가이드는 MamaOMR의 Web Application Architecture를 이해하고 있다고 가정하고 기술되었습니다.
Web Application Architecture페이를 먼저 살펴보시고 가이드를 보시면 보다 빠르게 가이드를 이해 할 수 있습니다.

[Web Application Architecture 페이지로 이동](Web-Application-Architecture)

본 가이드는 MamaOMR의 개발과 커스터마이징에 관한 내용을 기술하며 설치 및 사용 방법은 사용자가이드를 참조하세요.
[ User Manual 페이지로 이동]( User-Manual)

본 가이드는 아래의 항목으로 구성되어 있습니다.

* Quick Guide
* 디자인 변경하기
* 새로운 페이지 만들기 - 일반페이지
* 새로운 페이지 만들기 - 기능이 포함된 페이지
* 기능 추가하기
 
## Quick Guide
### 로고 변경
MamaOMR 을 설치 후 서비스하고자 하는 웹사이트에 맞게 로고를 변경하는 과정입니다.
MamaOMR 은 Model,View,Controller 로 명확하게 구분되어 구성되어 있습니다.
로고 및 디자인 관련 사항을 수정하고자 할 경우 View 디렉터리에 존재하는 파일을 수정하여 변경 가능합니다.

View 디렉터리는 아래와 같이 구성되어 있습니다.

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

이미지 파일들은 `MamaOMR Document Root > _images`  디렉터리에 위치합니다.
MamaOMR 설치 후 브라우저에서 개발자도구를 통해 해당 이미지의 위치를 손쉽에 확인 하실 수 있습니다.

[크롬 개발자 도구 가이드 바로가기](https://developer.chrome.com/devtools)

로고 이미지는 `/smart_omr/_images/mama-omr-h-logo.png' 에 위치 합니다.

새로운 로고 이미지를 위와 같은 이름으로 만들고 서버에 업로드 하면 로고 이미지를 변경하실 수 있습니다.

로고 이미지 파일명을 다르게 만들고 서버에 업로드한 경우 로고 이미지를 노출 하는 IMG 테그를 변경하여 로고이미지를 바꿀수도 있습니다.

파일명이 다른 경우 로고이미지를 변경하는 방법은 로고이미지출 파일( [GNB.php](https://github.com/Mangongso/MamaOMR/blob/master/View/smart_omr/_common/include/GNB.php#L11) )에서 IMG 테그의 src 속성을 업로드한 이미지의 URL 로 변경합니다.
수정되 내용을 서버에 반영 후 브라우를 새로고침 하시면 로고가 변경 된 것을 확인 할 수 있습니다.

### 메뉴 변경
MamaOMR 설치 후 [GNB.php](https://github.com/Mangongso/MamaOMR/blob/master/View/smart_omr/_common/include/GNB.php#L38) 파일을 열어 `<!-- GNB MENU LIST START -->` 아래 부분을 수정 합니다.

수정되 내용을 서버에 반영 후 브라우를 새로고침 하시면 로고가 변경 된 것을 확인 할 수 있습니다.

### 서비스 소개 페이지 변경
서비스 소개페이지의 경우 특별한 기능 없이 누구에게나 공개되는 페이지로 HTML 마크업 수정만으로 페이지의 디자인 및 내용 변경이 가능합니다.
서비스 소개 페이지의 URL 에 해당되는 `/MamaOMR Document Root/introduce/index.php` 파일을 수정하여 서비스 소개 패이지를 변경 할 수 있습니다.

### 문제집 상세 페이지에 출판사 정보 추가하기
MamaOMR 의 Web Application Architecture는 View -> Controller -> Model -> Controller -> View 의 형태로 Data 를 요청하고 받습니다.
따라서 문제집 상세 페이지에 출판사 정보를 넣기 위해서는 문제집 상세페이지(View)가 어떤 Controller 를 사용하는지 파악해야 합니다.
Controller 를 확인 하기위해서는 해당 웹페이지도 이동하여 소스보기를 합니다.
소스의 상단 에서 viewID를 확인 합니다.

    <head>
        ...
        <meta name="viewID" content="SOMR_EXERCISE_BOOK_DETAIL">
        ...
    </head>

viewID 확인 후  View 와 Controller 연결 정보를 가지고 있는 [ControllerMapping.xml](https://github.com/Mangongso/MamaOMR/blob/master/Controller/_Lib/ControllerMapping.xml) 파일을 열고 `SOMR_EXERCISE_BOOK_DETAIL` 를 찾습니다.

		<controller viewID="SOMR_EXERCISE_BOOK_DETAIL">
			<controller-name>SOMR/ExerciseBook/SomrExerciseBookDetail.php</controller-name>
			<presentation-name></presentation-name>
			<parameter></parameter>
			<js>
				<s1>/smart_omr/_js/registration.js</s1>
				<s2>/smart_omr/ext_lib/valums-ajax-upload/ajaxupload.js</s2>			
			</js>
			
			<css></css>				
		</controller>

위와 같은 구조의 View 와 Controller 의 연결 정보가 확인되며 viewID `SOMR_EXERCISE_BOOK_DETAIL`에 해당하는 Controller 파일은 `SOMR/ExerciseBook/SomrExerciseBookDetail.php` 임이 확인 됩니다.

CONTROLLER_DICTORY/SOMR/ExerciseBook/SomrExerciseBookDetail.php 파일을 열어 하단에 

    echo "<pre>";
    print_r($arr_output);
    echo "</pre>";
    exit;
과 같이 출력 값을 확인 합니다.

MamaOMR 은 Controller 에서 $arr_output Array 모든 값을 담아 View 로 전달하기 때문에 위의 코드를 이용하면 View 에서 사용될 모든 값을 확인 하실 수 있습니다.

다시 브라우저로 돌아가 문제집 상세페이지를 새로고침 하면 array 정보가 표시됩니다.

arr_output 값중 문제집 정보에 해당되는 값을 살펴보면

        [book_info] => Array
        (
            [0] => Array
                (
                    [seq] => 33
                    [isbn_code] => 9788979149999
                    [writer_seq] => 38314443
                    [sub_writer_seq] => 38314442
                    [title] => MySQL Troubleshooting
                    [pub_name] => 한빛미디어
                    [pub_year] => 
                    [cover_url] => http://t1.daumcdn.net/book/KOR9788979149999?moddttm=20160728060426
                    [category_seq] => 39
                    [create_date] => 2016-08-05 19:52:23
                    [modify_date] => 
                    [delete_flg] => 0
                    [pub_date] => 20130220
                    [author] => 스베타 스머노바
                    [writer_info] => Array
                        (
                        )

                )

        )

위와 같은 값이 확인 되며 $arr_output[book_info][0][pub_name] 값이 출판사명임을 확인 할 수 있습니다.
확인된 출판사 정보는 문제집 정보 상세보기 웹페이지 파일에서 인클루드 되고 있는 [sub_content_common_header.php](https://github.com/Mangongso/MamaOMR/blob/ziman/View/smart_omr/_common/elements/sub_content_common_header.php#L21)파일에서 다음과 같이 추가 가능 합니다.

	<ul>
		<li><h3><?=$arrBookInfo['title']?></h3></li>
		<li><span><i class="fa fa-ticket" aria-hidden="true"></i> 테스트 수</span> <?=count($arr_output['book_test_list'])?></li>
		<li><span><i class="fa fa-bars" aria-hidden="true"></i> 문항 수</span> <?=$arr_output['book_total_question_cnt']?> <small>문항</small></li>
		<li><span><i class="fa fa-users" aria-hidden="true"></i> 참가자 수</span> <?=$arr_output['book_join_count']?><small>명</small></li>
		<li><span><i class="fa fa-line-chart" aria-hidden="true"></i> 평균점수</span> <?=$arr_output['book_score_avarage']?><small>점</small></li>
		<li><span><i class="fa fa-history" aria-hidden="true"></i> 생성일</span> <?=substr($arrBookInfo['create_date'],0,10)?></li>
	</ul>

상기 HTML에 아래와 같이 출판사 내용을 추가합니다.

	<ul>
		<li><h3><?=$arrBookInfo['title']?></h3></li>
		<li><span><i class="fa fa-ticket" aria-hidden="true"></i> 테스트 수</span> <?=count($arr_output['book_test_list'])?></li>
		<li><span><i class="fa fa-bars" aria-hidden="true"></i> 문항 수</span> <?=$arr_output['book_total_question_cnt']?> <small>문항</small></li>
		<li><span><i class="fa fa-users" aria-hidden="true"></i> 참가자 수</span> <?=$arr_output['book_join_count']?><small>명</small></li>
		<li><span><i class="fa fa-line-chart" aria-hidden="true"></i> 평균점수</span> <?=$arr_output['book_score_avarage']?><small>점</small></li>
		<li><span><i class="fa fa-history" aria-hidden="true"></i> 생성일</span> <?=substr($arrBookInfo['create_date'],0,10)?></li>
                <!-- 출판사 정보 추가 -->
		<li><span><i class="fa fa-history" aria-hidden="true"></i> 출판사</span> <?=$arr_output['book_info'][0]['pub_name']?></li>
	</ul>

Controller 파일에서 arr_output 정보 출력 영역을 제거하고 브라우를 새로고침 하시면 출판사 정보가 추가 된 것을 확인 할 수 있습니다.

### 문제집 목록 기능 추가하기
MamaOMR에 문제집 목록 페이지를 기반으로 문제집 목록을 가져오는 방법을 설명 합니다.

먼저 사용할 viewID 를 정합니다. viewID 는 EXERCISE_BOOK_LIST_SAMPLE 이라고 정하고 [ControllerMapping.xml](https://github.com/Mangongso/MamaOMR/blob/master/Controller/_Lib/ControllerMapping.xml) 파일을 열어 아래와 같이 Controller 와 View 의 연결 정보를 생성 합니다.

		<controller viewID="EXERCISE_BOOK_LIST_SAMPLE ">
			<controller-name>Sample/ExerciseVookListSample.php</controller-name>
			<presentation-name>/smartr_omr/exercise_book/book_list_sample.php</presentation-name>
			<parameter></parameter>
			<js></js>			
			<css></css>				
		</controller>

Controller 디렉터리에 `Sample/ExerciseVookListSample.php` 파일을 만들고 아래와 같이 코딩 합니다.

    <?
    /* include package */
    require_once("Model/Core/DBmanager/DBmanager.php");
    require_once('Model/ManGong/Book.php');
    
    /* set variable */ 
    $intPage = $_POST['page']?$_POST['page']:1;

    /* create object */
    $resMangongDB = new DB_manager('MAIN_SERVER');
    $objBook = new Book($resMangongDB);

    /*main process*/
    $arrPaging = array('page'=>$intPage ,'result_number'=>8,'block_number'=>10,'param'=>null);
    $arrBooks = $objBook->getBook($arrSearch,array(),$arrPaging);

    /* make output */
    $arr_output['book_list'] = $arrBooks;
    ?>

`Sample/ExerciseVookListSample.php` 에 사용된 Class 들의 설명은 [Application API](http://mamaomr.hanbnc.com/docs/api/) 에서 확이 가능 합니다.

Controller 코딩이 완료되면 View디렉터리에 문제집 목록 HTML 페이지를 생성합니다.
`/smartr_omr/exercise_book/book_list_sample.php'
생성한 파일에 아래와 같이 마크업 합니다.

    <? viewID='BOOK_LIST_SAMPLE'; ?>
    <? include("../_common/include/header.php"); ?>
    <? 
    print "<pre>";
    print_r($arr_output);
    print "</pre>";
    ?>
    <? include("../_common/include/bottom.php"); ?>

View 파일을 저장하고 서버에 반영 후 브라우저를 통해 /smartr_omr/exercise_book/book_list_sample.php 에 접급하면 Controller 에서 만들어진 $arr_output['book_list'] 의 내용이 아래와 같이 확인 됩니다.

    [book_list] => Array
        (
            [0] => Array
                (
                    [seq] => 37
                    [isbn_code] => 8931431309
                    [writer_seq] => 38314443
                    [sub_writer_seq] => 38314453
                    [title] => 그림으로 설명하는 UML 사전
                    [pub_name] => 영진닷컴
                    [pub_year] => 
                    [cover_url] => http://t1.daumcdn.net/book/KOR9788931431308?moddttm=20150529083918
                    [category_seq] => 33
                    [create_date] => 2016-09-12 19:22:33
                    [modify_date] => 
                    [delete_flg] => 0
                    [pub_date] => 20050430
                    [author] => TECHNOLOGIC ART
                    [question_count] => 10
                    [total_record] => Array
                        (
                            [0] => Array
                                (
                                    [seq] => 
                                    [total_user_score] => 0
                                    [total_score] => 0
                                    [user_count] => 0
                                )

                        )

                    [avarage_score] => 0
                    [book_cover_img] => http://t1.daumcdn.net/book/KOR9788931431308?moddttm=20150529083918
                )
                ....
      )

위 내용을 기반으로 View 파일을 아래와 같이 수정합니다.

    <? viewID='BOOK_LIST_SAMPLE'; ?>
    <? include("../_common/include/header.php"); ?>
    <? foreach($arr_output['book_list'] as $intKey=>$arrBooks){ ?>
    <ul>
        <li>문제집 명 : <?=$arrBooks['title'];?></li>
        <li>ISBN Code: <?=$arrBooks['isbn_code'];?></li>
        <li>참여자 수 : <?=$arrBooks['total_record'][0]['user_count'];?></li>
        <li>평균 점수 : <?=$arrBooks['avarage_score'];?></li>
        <li>커버이미지: <img src="<?=$arrBooks['book_cover_img'];?>"/></li>
    </ul>
    ----------------------------
    <? } ?>
    <? include("../_common/include/bottom.php"); ?>

View 파일을 저장하고 서버에 반영 후 브라우저를 통해 /smartr_omr/exercise_book/book_list_sample.php 에 접급하면 아래와 같이 표시 됩니다.

* 문제집 명 : 다시쓰인 한국사 2
* ISBN Code: 13456789
* 참여자 수 : 50
* 평균 점수 : 85
* 커버이미지: [이미지표시]
------------------------------
* 문제집 명 : 다시쓰인 한국사 2
* ISBN Code: 13456789
* 참여자 수 : 50
* 평균 점수 : 85
* 커버이미지: [이미지표시]
-----------------------------

