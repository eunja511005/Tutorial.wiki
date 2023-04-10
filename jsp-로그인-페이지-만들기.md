### 로그인 시 /signin 으로 이동 하도록 설정
```
- 로그인 페이지 URL 설정
  . /Tutorial/src/main/java/com/eun/tutorial/config/MyWebSecurityConfigurerAdapter.java
- 로그인 페이지는 인증없이 접근 가능하도록 세팅
  . /Tutorial/src/main/java/com/eun/tutorial/config/MyWebSecurityConfigurerAdapter.java
- 로그인 페이지 URL에 해당하는 controller 설정
  . /Tutorial/src/main/java/com/eun/tutorial/controller/MyWebInitController.java 
- JSP 페이지 prefix, suffix 설정
  . /Tutorial/src/main/resources/application.properties
- JSP 페이지 토큰 설정
  . init.jsp 파일에 토큰 가져 오도록 설정
  . signin.jsp 파일에 submit 버튼 클릭시 토큰 보내도록 세팅
  . signin.jsp 파일에 정상 로그인시 index.html 파일로 가도록 세팅
- json 형태 데이터 주고 받을 수 있도록 의존성 추가
  . pom.xml 파일 수정
- ajax로 로그인 요청 시 json 형태로 리턴
- 크롬 개발자 도구에서 /signin post 방식으로 호출시 csrf 토큰 정상 호출 여부 확인
  . X-XSRF-TOKEN : 816fc229-a5fb-4b27-ad2d-2aa9cfe399c4
- 로그인 성공시 정상 페이지 이동 확인
```
!![image](https://user-images.githubusercontent.com/118089135/230835613-5e035bdf-f3cd-41cf-a2a1-40cf20d9204b.png)
---
![image](https://user-images.githubusercontent.com/118089135/230836175-88c0e445-5b95-4a3d-ba61-29d22c10382f.png)
---
![image](https://user-images.githubusercontent.com/118089135/230835734-04c71f9c-0c7b-475f-9d2c-01af8c9a9653.png)
---
![image](https://user-images.githubusercontent.com/118089135/230800728-c420adc7-343b-4e9d-87f4-5a68b5a76129.png)
---
![image](https://user-images.githubusercontent.com/118089135/230836665-58d6e345-d547-4e4e-9d8d-ddfa61237792.png)
---
![image](https://user-images.githubusercontent.com/118089135/230837282-d066ea4e-a5ac-4a1b-aad1-e2042c5ca5f9.png)
---
![image](https://user-images.githubusercontent.com/118089135/230837595-188d24c4-070f-478f-9083-7eedd981d7bb.png)
---
![image](https://user-images.githubusercontent.com/118089135/230838096-bfb086ee-b56e-4cf2-981a-eebeb21c4c40.png)
---
![image](https://user-images.githubusercontent.com/118089135/230839236-b9a93383-fa6e-4f99-ae1e-13da92e1d48e.png)
---
![image](https://user-images.githubusercontent.com/118089135/230838987-8e538c17-d176-4527-a405-592cb2cb4c60.png)
---
![image](https://user-images.githubusercontent.com/118089135/230839403-08eb4e38-6ecb-4736-abcc-e49652739b3e.png)

### html 소스 다운 로드 및 프로젝트로 복사
```
- 접속 주소 : https://getbootstrap.com/
- Examples 탭 클릭
- 다운로드
- 압축해제
- bootstrap-5.3.0-alpha3-examples.zip\bootstrap-5.3.0-alpha3-examples\sign-in 디렉토리로 이동
- index.html 파일 열어서 내용 복사 후 /Tutorial/src/main/webapp/WEB-INF/signin.jsp 파일 만든 후 붙여 넣기
- sign-in.css 복사(webapp 하위로 일단 복사하고 나중에 css 디렉토리 하위로 바꾸고 jsp 파일 내부에서 참조 위치도 css 하위로 바꿔야 함)
- asset 디렉토리 복사
```
![image](https://user-images.githubusercontent.com/118089135/230799909-f7e02aad-cab1-4022-a152-ef20d7102f8d.png)
---
![image](https://user-images.githubusercontent.com/118089135/230799944-cb2e43ef-25d6-46e2-ae61-32f4bc0078bc.png)
---
![image](https://user-images.githubusercontent.com/118089135/230800000-c0e90dc3-f075-47ea-8979-9ef8139c5f45.png)
---
![image](https://user-images.githubusercontent.com/118089135/230800098-9cda22b0-79ab-45ad-950f-387e8db15d34.png)
---
![image](https://user-images.githubusercontent.com/118089135/230800049-af6cab2b-176a-498c-8041-d6cf5d0d9dd9.png)
---

### 결과 확인
```
http://localhost:8080/
```
![image](https://user-images.githubusercontent.com/118089135/230800888-4f653aee-28cf-4b8a-bf26-56fbfac3b550.png)


### Commit & Push
```
- Git CMD 실행
- d:
- cd D:\Users\ywbes\git\Tutorial
- git status
- git add
- git commit
- commit 메세지 수정
- 저장후 note++ 종료
- git push
- 업로드 확인 : https://github.com/eunja511005/Tutorial
```
![image](https://user-images.githubusercontent.com/118089135/230801146-3d76fc68-5f28-41e4-b1ac-99bb654dc34c.png)
---
![image](https://user-images.githubusercontent.com/118089135/230801236-fef91424-790b-4057-a74a-a7500cbe540b.png)


### 다른 로그인 페이지 참고
```
- 구글에서 검색 : bootstrap signin signup
- 복사
- login.jsp 파일 만들기
- i + tab
- 헤더와 바디에 부트 스트랩 css, js 추가
    <link href="../bootstrap-5.3.0-alpha3-dist/css/bootstrap.min.css" rel="stylesheet">
    <script src="../bootstrap-5.3.0-alpha3-dist/js/bootstrap.bundle.min.js"></script>
- .container + tab
- 붙여 넣기
```
![image](https://user-images.githubusercontent.com/118089135/230813247-c7b05058-fac1-44d8-95f0-bc4a62eea06b.png)
---
![image](https://user-images.githubusercontent.com/118089135/230813371-63a0c206-8e6f-43f3-9e53-f22131270d78.png)

