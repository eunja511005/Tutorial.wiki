### 환경 변수 세팅
```
- ROOT 비밀번호 최초 설정하기 : sudo passwd root
                              sudo passwd opc
- ROOT 계정으로 변경 : su - root
- vi /etc/profile
- 파일 내용 변경
- 변경 내용 적용 : source /etc/profile

/etc/profile : 시스템 전역 쉘 변수(자바나 메이븐 등은 이걸로 세팅 필요)
~/.bash_profile : 유저 개인의 환경 설정
~/.bashrc : 유저 개인의 alias 및 변수 설정

/etc/bash.bashrc 파일을 열어서 맨 마지막 줄에 적용하고자 하는 환경 변수를 export 명령어로 설정한다. 
=> 그런데 여기는 저장이 안됨 ㅜㅜ

만약 특정 유저에게만 환경 변수를 영구적으로 적용하고 싶은 경우에는 ~/.bashrc 파일을 같은 방법으로 수정
```

### 단축키 세팅
```
vi ~/.bashrc
wq
source ~/.bashrc
```

### 자바 설치 하기
```
1. 설치 파일 찾기
OpenJDK

2. 다운 받기
cd /home/opc/
mkdir download
chmod -R 777 download
cd download
wget https://github.com/AdoptOpenJDK/openjdk8-upstream-binaries/releases/download/jdk8u342-b07/OpenJDK8U-jdk_x64_linux_8u342b07.tar.gz

3. 압축 해제
cd /home/opc/
mkdir java
chmod -R 777 java
cd /home/opc/java
tar -zxvf /home/opc/download/OpenJDK8U-jdk_x64_linux_8u342b07.tar.gz

4. 환경변수 잡아주기
sudo passwd root
su - root
vi /etc/profile
Shift + g
i
JAVA_HOME=/home/opc/java/openjdk-8u342-b07
JRE_HOME=$JAVA_HOME/jre
Esc
wq
source /etc/profile

5. 설치 확인
java -version
```

### 톰캣 설치 하기
```
1. 톰캣 설치 파일 찾기
https://tomcat.apache.org/download-80.cgi
Core > tar.gz > 우클릭 > Copy Link Address

2. 다운로드
cd /home/opc/download
wget https://dlcdn.apache.org/tomcat/tomcat-8/v8.5.87/bin/apache-tomcat-8.5.87.tar.gz

3. 압축 해제
cd /home/opc/
tar -zxvf /home/opc/download/apache-tomcat-8.5.87.tar.gz
mv /home/opc/apache-tomcat-8.5.87 /usr/local/lib
cd /usr/local/lib
mv /usr/local/lib/apache-tomcat-8.5.87 /usr/local/lib/tomcat

4. 환경변수 잡아주기
vi /etc/profile
Shift + g
i
JAVA_HOME=/home/opc/java/openjdk-8u342-b07
JRE_HOME=$JAVA_HOME/jre

CATALINA_HOME=/usr/local/lib/tomcat
CLASSPATH=.:$JAVA_HOME/lib/tools.jar:$CATALINA_HOME/lib/jsp-api.jar:$CATALINA_HOME/webapps/ROOT/WEB-INF/lib/servlet-api.jar:$CATALINA_HOME/webapps/ROOT/*

PATH=$PATH:$JAVA_HOME/bin:$JRE_HOME/bin:$CATALINA_HOME/bin

export JAVA_HOME
export JRE_HOME
export CLASSPATH CATALINA_HOME
export LANG=ko_KR.UTF-8
Esc
wq
source /etc/profile

5. 오라클 클라우드 포트 열기(이거 안해주면 타임아웃 오류 남)
firewall-cmd --permanent --add-port=8080/tcp
firewall-cmd --reload

6. 오라클 클라우드에서도 수신 규칙 추가
- 컴퓨트 > 인스턴스 > 서브넷 클릭 > 좌측 보안 목록 클릭
- 보안목록 세부정보 페이지로 이동
- 수신규칙 추가 : 
  1) 소스 CIDR부분에 0.0.0.0/0 추가
  2) 대상포트 범위에 8080추가
  3) 설명에 간단하게 무슨포트인지를 적어놓습니다.
    ※ 0.0.0.0/0 은 모든아이피의 접속을 허용하겠다는 뜻입니다.

sudo iptables -I INPUT 1 -p tcp --dport 80 -j ACCEPT
sudo iptables -I INPUT 1 -p tcp --dport 443 -j ACCEPT
sudo iptables --list



7. 톰캣 실행
/usr/local/lib/tomcat/bin/startup.sh

8. 자신의 ip 확인
ifconfig

9. 톰캣 접속 확인
http://193.123.233.105:8080/
curl -X GET http://localhost:8080

10. 톰캣 중지
/usr/local/lib/tomcat/bin/shutdown.sh
```

### 메이븐 설치 하기
```
cd /home/opc/download
wget https://dlcdn.apache.org/maven/maven-3/3.9.1/binaries/apache-maven-3.9.1-bin.tar.gz
tar -zxvf /home/opc/download/apache-maven-3.9.1-bin.tar.gz
mv /home/opc/download/apache-maven-3.9.1 /usr/local/lib
cd /usr/local/lib
mv /usr/local/lib/apache-maven-3.9.1 /usr/local/lib/maven

- 환경 변수
JAVA_HOME=/home/opc/java/openjdk-8u342-b07
JRE_HOME=$JAVA_HOME/jre

CATALINA_HOME=/usr/local/lib/tomcat

M2_HOME=/usr/local/lib/maven
MAVEN_HOME=/usr/local/lib/maven

CLASSPATH=.:$JAVA_HOME/lib/tools.jar:$CATALINA_HOME/lib/jsp-api.jar:$CATALINA_HOME/webapps/ROOT/WEB-INF/lib/servlet-api.jar:$CATALINA_HOME/webapps/ROOT/*

PATH=$PATH:$JAVA_HOME/bin:$JRE_HOME/bin:$CATALINA_HOME/bin:${M2_HOME}/bin

export JAVA_HOME
export JRE_HOME
export M2_HOME
export MAVEN_HOME
export CLASSPATH CATALINA_HOME
export LANG=ko_KR.UTF-8

- 환경 변수 적용 
source /etc/profile

- 확인
mvn -version
```

### GitHub 설치 하기
```
sudo yum install git
git --version
cd /home/opc
mkdir git
chmod -R 777 git
cd git
git clone https://github.com/eunja511005/Tutorial.git
cd Tutorial
git status
```