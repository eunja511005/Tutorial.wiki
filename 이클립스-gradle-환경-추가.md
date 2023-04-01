### Gradle 환경 준비 되어 있는지 확인
```
마켓에서 buildship 

build.gradle의 자바 버젼과 project facet의 자바 버젼이 동일하도록 project facet의 버젼을 변경해야 정상 빌드 

작업할 내용을 선택/입력 해주고
Working Directory 선택 > Gradle Tasks Add-bootjar 입력 > Apply > Run
Run시 해당 프로젝트 폴더 하위 /build/libs 경로에 작업한 .jar 파일이 생성 되게 됩니다.
해당 파일은
java -jar run_jar_name.jar 로 실행 및 확인 할 수 있습니다
```
![image](https://user-images.githubusercontent.com/118089135/229285820-428852c1-ca4f-427f-989d-d4275f9212cc.png)
---
![image](https://user-images.githubusercontent.com/118089135/229286527-eed19916-1d59-48d4-8f7a-64cb29bf3aa9.png)
---
![image](https://user-images.githubusercontent.com/118089135/229287243-f9d769e7-d75d-4859-8e15-4fac635c5873.png)
---
![image](https://user-images.githubusercontent.com/118089135/229287320-07c1bc25-cee3-45c5-8468-54f432f87962.png)
---
![image](https://user-images.githubusercontent.com/118089135/229287894-0411778e-58ec-4094-9417-335b8ddabbc3.png)
