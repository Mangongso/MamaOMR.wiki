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

기능을 추가할 경우 Package 디렉터리를 추가하여 구현 하며 각각의 페키지 디렉터리는 아래와 같은 형태로 구성된다

    Package N
    ├── SQL
    │   └── MySQL
    │       └── [CLASS FILE NAME] - 각 클레스에서 사용하는 SQL
    └── [CLASS FILES]