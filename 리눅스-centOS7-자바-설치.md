### open-jdk 1.8 설치
```
1. OpenJDK 다운로드
아래 링크에 접속한다.
https://github.com/AdoptOpenJDK/openjdk8-upstream-binaries/releases

2. 링크 주소해 다운도 가능 
우클릭 -> 링크 주소 복사 -> wget으로 다운로드 받으면 된다.

3. 디렉토리 생성 및 다운로드, 압축 해제
cd /home/opc/
mkdir download
chmod 777 download
cd download
wget https://github.com/AdoptOpenJDK/openjdk8-upstream-binaries/releases/download/jdk8u342-b07/OpenJDK8U-jdk_x64_linux_8u342b07.tar.gz

cd /home/opc/
mkdir java
chmod 777 java
cd /home/opc/java
tar -zxvf /home/opc/download/OpenJDK8U-jdk_x64_linux_8u342b07.tar.gz

4. 환경변수 잡아주기
마지막으로 /etc/profile 파일을 수정해서 환경변수를 잡아줘야 한다. 파일의 맨 마지막에 아래 내용을 추가한다.

(주의) source로 꼭 적용을 해줘야 수정한 내용이 반영된다.

환경변수 잡아주기
export JAVA_HOME=/home/opc/java/openjdk-8u342-b07
export PATH=$JAVA_HOME/bin:$PATH
export CLASSPATH=$CLASSPATH:$JAVA_HOME/jre/lib/ext:$JAVA_HOME/lib/tools.jar
source /etc/profile

5. 설치 확인
java -version
```
![image](https://user-images.githubusercontent.com/118089135/229012279-fde02576-c8ba-4f79-85a6-3896aa2bebba.png)
---
![image](https://user-images.githubusercontent.com/118089135/229015424-b10ae780-a969-4729-81e8-dd7464e8bcac.png)
