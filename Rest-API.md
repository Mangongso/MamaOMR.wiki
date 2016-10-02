MamaOMR의 Rest API는 MamaOMR에 등록되어 있는 문제집 정보를 ISBN번호를 기반으로 제공하는 API와 문제집 고유번호와 테스트 고유 번호를 기반으로 답안을 전송하여 정답과 오답을 확인하는 API로 구성됩니다.
본 API의 활용 목적은 MamaOMR과 앱 등을 연결하는 용도로 사용됩니다.

## API Key 설정
API Key는 Controller/_Config/MamaOMR.conf.php 파일에서 다음과 같이 설정합니다.

` define("REST_API_KEY","MAMAOMR12345678"); `

## 문제집 정보 확인 API
### API URL
**http(s)://www.yourdomain.com/MAMA_OMR_ROOT/api/get-test-book.php?ISBN=9788979148879&result_type=xml**
### Parameters
<table>
<tr>
<th>Key</th>
<th>Value</th>
<th>Description</th>
</tr>
<tr>
<td>api_key</td>
<td>MAMAOMR12345678</td>
<td>설정파일에서 설정한 API Key</td>
</tr>
<tr>
<td>ISBN</td>
<td>8931431309</td>
<td>ISBN번호 "-"없이 숫자로 구성</td>
</tr>
<tr>
<td>result_type</td>
<td>xml 또는 json</td>
<td>Data 반환 형식</td>
</tr>
</table>

### Result
    <omr>
        <book_info>
            <isbn_code>ISBN코드</isbn_code>
            <title>문제집 명</title>
            <pub_name>출판사</pub_name>
            <pub_year>출판년도</pub_year>
            <cover_url>표지 이미지 URL/cover_url>
            <create_date>등록일</create_date>
            <pub_date>출판일</pub_date>
            <test_info>
                <item0>
                    <subject>테스트 명</subject>
                    <example_numbering_style>보기 넘버링 타입(숫자)</example_numbering_style>
                    <test_question_cnt>문제수(숫자)</test_question_cnt>
                    <questions>
                        <item0>
                            <question_number>문제번호(숫자)</question_number>
                            <question_type>문제 형식(숫자)</question_type>
                            <example_type>보기형식(숫자)</example_type>
                            <tags>유형태그</tags>
                            <example>
                                <item0>
                                    <example_type>보기형식</example_type>
                                    <answer_flg>정답여부(숫자:1=정답,0=오답)</answer_flg>
                                </item0>
                                <item1>
                                    <example_type>보기형식</example_type>
                                    <answer_flg>정답여부(숫자:1=정답,0=오답)</answer_flg>
                                </item1>
                                <item2>
                                    <example_type>보기형식</example_type>
                                    <answer_flg>정답여부(숫자:1=정답,0=오답)</answer_flg>
                                </item2>
                                <item3>
                                    <example_type>보기형식</example_type>
                                    <answer_flg>정답여부(숫자:1=정답,0=오답)</answer_flg>
                                </item3>
                                <item4>
                                    <example_type>보기형식</example_type>
                                    <answer_flg>정답여부(숫자:1=정답,0=오답)</answer_flg>
                                </item4>
                            </example>
                        </item0>
                    </questions>
                </item0>
            </test_info>
        </book_info>
    </omr>

## 정답 확인 API - 제공 예정
### API URL
**http(s)://www.yourdomain.com/MAMA_OMR_ROOT/api/set-answer.php**
### Parameters(Post)
<table>
<tr>
<th>Key</th>
<th>Value</th>
<th>Description</th>
</tr>
<tr>
<td>api_key</td>
<td>MAMAOMR12345678</td>
<td>설정파일에서 설정한 API Key</td>
</tr>
<tr>
<td>book_seq</td>
<td>3275</td>
<td>문제집 고유 값 - 문제집 정보 확인 API 참조</td>
</tr>
<tr>
<td>test_seq</td>
<td>2234</td>
<td>테스트 고유 값 - 문제집 정보 확인 API 참조</td>
</tr>
<tr>
<td>answer</td>
<td>521313244523435</td>
<td>테스터 입력 값을 순차적으로 배열</td>
</tr>
</table>

상기 예제값은 총 15문제의 값을 5,2,1,3,1,3 .. 순으로 입력한 예제입니다.
값을 입력하지 않은 문제는 입력 값을 0으로 처리

### Result
    <omr_result>
        <book_info>
            <isbn_code>ISBN코드</isbn_code>
            <title>문제집 명</title>
            <pub_name>출판사</pub_name>
            <pub_year>출판년도</pub_year>
            <cover_url>표지 이미지 URL/cover_url>
            <create_date>등록일</create_date>
            <pub_date>출판일</pub_date>
            <test_info>
                <item0>
                    <subject>테스트 명</subject>
                    <example_numbering_style>보기 넘버링 타입(숫자)</example_numbering_style>
                    <test_question_cnt>문제수(숫자)</test_question_cnt>
                    <questions>
                        <item0>
                            <question_number>문제번호(숫자)</question_number>
                            <tags>유형태그</tags>
                            <answer_flg>정답여부(숫자:1=정답,0=오답)</answer_flg>                           
                            <user_answer>입력답안(숫자)</user_answer>
                            <correct_answer>문제정답(숫자)</correct_answer>   
                        </item0>
                    </questions>
                </item0>
            </test_info>
        </book_info>
    </omr_result>