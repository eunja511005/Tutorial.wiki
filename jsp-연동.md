# 1. porm.xml파일에서 jasper와jstl 의존성 추가
```
<dependency> 
        <groupId>org.apache.tomcat.embed</groupId> 
        <artifactId>tomcat-embed-jasper</artifactId> 
        <scope>provided</scope> </dependency> 
 
        <!-- jstl 라이브러리 --> 
        <dependency> 
        <groupId>javax.servlet</groupId> 
        <artifactId>jstl</artifactId> 
        
</dependency>
```
---
---
# 2-1. application.properties
```
     spring.mvc.view.prefix=/WEB-INF/
     spring.mvc.view.suffix=.jsp

위와 같이 view 이름 predix, suffix에 붙는 것들을 설정할 수 있다. 예를들면 jsp 폴더 앞에 경로는 webapp/WEB-INF/test.jsp 이다. 
prefix는 앞에 폴더의 경로이고 suffix는 Controller를 통해서 view의 이름을 통해서 return 하면 뒤에 .jsp가 붙게 해주는 역할을 한다.
폴더구조는 위와 같고 webapp 디렉토리를 만들어야 한다. 
이유는 아마도 webapp 이라는 디렉토리 경로가 default로 내부적으로 설정이 되어 있는 것 같다.
```
# 2-2. Application 클래스에서 setupViewResolver클래스 생성 후 Prefix,Suffix 경로 지정해준다음 빈 등록
```
     @Bean
     public InternalResourceViewResolver setupViewResolver() {
     
            InternalResourceViewResolver resolver = new InternalResourceViewResolver();
     
            resolver.setPrefix("/WEB-INF/views/");
            resolver.setSuffix(".jsp");
            return resolver;
     }
```
# 2-3. WebMvcConfigurer는 자동구성된 스프링 MVC 구성에 Formatter, MessageConverter등 일부 기능만 추가 등록할 수 있다. 
       WebMvcRegistrations는 RequestMappingHandlerMapping, RequestMappingHandlerAdapter와 ExceptionHandlerExceptionResolver를 재정의할 때 사용한다.
```
     @Configuration
     public class WebMvcConfig implements WebMvcConfigurer, WebMvcRegistrations {
     }

자동구성된 스프링 MVC 구성을 개발자가 완벽히 제어하는 방법은 다음과 같다.
     @Configuration   
     @EnableWebMvc   
     public class WebMvcConfig {}
--


</code></pre><!--EndFragment-->
</body>
</html>
```