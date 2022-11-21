![image](https://user-images.githubusercontent.com/118089135/202934596-68620d81-ee1f-4e2d-86d7-7632ffa917af.png)
---
![image](https://user-images.githubusercontent.com/118089135/202934714-d9f7f098-5ca2-4d91-863b-15054a1948ec.png)
---
![image](https://user-images.githubusercontent.com/118089135/202934733-37f30ebc-1836-41cd-ae88-82eb040629f3.png)
---
![image](https://user-images.githubusercontent.com/118089135/202934766-4211c235-91ff-433a-aae2-a93a21e86be9.png)
---
![image](https://user-images.githubusercontent.com/118089135/202934825-7e85e8dd-ce5c-40e4-a1b8-58d90e0cc2df.png)
---
![image](https://user-images.githubusercontent.com/118089135/202934905-22968a83-b7cc-495f-bb31-a90d4489972a.png)
---
```
-- database 생성
CREATE DATABASE sp; 
-- database 확인 하기
show databases;
-- database 선택하기
use sp;
-- 유저 생성
CREATE USER 'admin'@'localhost' IDENTIFIED BY '1234';
-- 권한 부여
GRANT ALL PRIVILEGES ON sp.* TO 'admin'@'localhost';
-- 테이블 확인
show tables;
-- 현재 시간 확인
SELECT NOW();
```
