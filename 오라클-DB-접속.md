### DB 서버 생성
```
- 메뉴 > Oracle Database > 자율운영 데이터베이스
- 자율운영 데이터베이스 생성 클릭
- 표시 이름 : IFreedomDB_20230331
- 데이터베이스 이름 : IFreedomDB20230331
- 작업 로드 유형 선택 : 트랜잭션 처리 선택
- 배치 유형 선택 : 공유 인프라
- 데이터베이스 구성 : 항상 무료 구성 옵션만 표시(7일 동안 계속 사용되지 않을 경우 데이터베이스가 자동으로 정지)
- ADMIN 유저 패스워드 설정
- 네트워크 액세스 선택 : 모든 곳에서 보안 액세스 선택
- 라이센스 및 Oracle Database 에디션 선택 : 라이센스 포함됨
- 생성
- 데이터베이스 접속 클릭
- 전자지갑 다운로드(비번 지정 필요)
- 구글에서 'OJDBC 다운받기' 검색 > 19c용 다운로드 [중요] 반드시 전체 자르 파일이 포함 된 파일 다운 받아야 함
- dbeaver 실행
- Database > New Database Connection > Oracle 선택 > 
- jdbc:oracle:thin:@데이터베이스 이름_medium?TNS_ADMIN=/전자지갑경로/Wallet_데이터베이스 이름/
- jdbc:oracle:thin:@IFreedomDB20230331_medium?TNS_ADMIN=D:/Users/######/Downloads/Wallet_IFreedomDB20230331
- Edit Driver settins > Default port 1521->1522로 변경 > 
- 반드시 전체 자르 파일을 추가 해야 SSL 오류 발생 안한다.
- Test Connection 버튼을 클릭하여 정상 연결 확인
```
![image](https://user-images.githubusercontent.com/118089135/228993827-b74925de-c445-49b4-b9fd-f4b645650870.png)
---
![image](https://user-images.githubusercontent.com/118089135/228994729-ddf9f142-6d0b-43cb-8c86-5bbe6bb4fcbd.png)
---
![image](https://user-images.githubusercontent.com/118089135/228995922-4e273e76-4bb3-471a-8254-a842bb17ed2e.png)
---
![image](https://user-images.githubusercontent.com/118089135/228996571-3743e53f-6bd4-46fb-a31b-a036bf76a05d.png)
---
![image](https://user-images.githubusercontent.com/118089135/228996822-6a3d59ba-66b8-4d0a-8564-303329babd80.png)
---
![image](https://user-images.githubusercontent.com/118089135/229000578-d9813eff-b4d5-40e6-b94f-e8a8ad4612fd.png)
---
![image](https://user-images.githubusercontent.com/118089135/228997949-6cd29762-e9ba-4b8f-b653-05ab307e0ec7.png)
---
![image](https://user-images.githubusercontent.com/118089135/228998151-19ae6a7a-65e6-4a1e-95ad-bd4ad1bd4664.png)
---
![image](https://user-images.githubusercontent.com/118089135/228999923-e6695531-c65f-4b3c-83d5-32cc6ec9541f.png)
---
![image](https://user-images.githubusercontent.com/118089135/229000004-cb13b5f4-7e2f-4ac1-9b3d-5a868b55b0af.png)
---
![image](https://user-images.githubusercontent.com/118089135/229000918-e6af8194-2625-439b-ba4d-17f4cd513b92.png)
---
![image](https://user-images.githubusercontent.com/118089135/229001092-ce911b43-a093-4d8f-8620-bd617fa2847b.png)
