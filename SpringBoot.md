## Spring Boot
- Spring Framework 문제점
	- Spring으로 프로그램을 구현할 때 Transaction Manager, Hibernate Datasource, Entity Manager, Session Factory와 같은 설정을 하는데에 어려움이 많다.
	- 스프링 프레임워크의 가장 대표적인 단점은 모든 설정을 xml 로 사용 하고 applicationContext.xml 이외에 mybatis, log4j , 프로필별 xml 등 설정을 위한 작업이 많다.
	
- Spring Boot 의 특징
	- 내장 된 WAS
	- 부트는 기본이 jar 이다. java 개발자라면 아주 익숙한 자바 실행 파일이다. 단순한 데몬형태로 실행이 가능하기때문에 딱히 was 사용법과 명령어를 알필요가 없다.
	- 스프링부트는 자동설정(AutoConfiguration)을 이용하였고 어플리케이션 개발에 필요한 모든 내부 디펜던시를 관리합니다.  개발자가 해야하는건 단지 어플리케이션을 실행할 뿐입니다. 
	- 스프링의 jar파일이 클래스 패스에 있는 경우 Spring Boot는 Dispatcher Servlet으로 자동 구성합니다. 
	- 마찬가지로 만약 Hibernate의 jar파일이 클래스 패스내에 존재한다면 이를 datasource로 자동설정하게 됩니다. 스프링부트는 미리설정된 스타터 프로젝트를 제공합니다.
	- 사용하려는 jar, 사용할 jar 버전, 함께 연결하는 방법이 필요합니다. Spring 에서는 이러한 jar들의 서로 호환되는 버전들을 따로 선택을 해주어야 했습니다. 이런 복잡도를 줄이기 위해서 스프링 부트는 SpringBoot Starter라고 불리는 것을 도입했습니다.
- SpringBoot Starter
	* spring-boot-starter-web-services : SOAP 웹 서비스
	* spring-boot-starter-web : Web, RESTful 응용프로그램
	* spring-boot-starter-test : Unit testing, Integration Testing
	* spring-boot-starter-jdbc : 기본적인 JDBC
	* spring-boot-starter-hateoas : HATEOAS 기능을 서비스에 추가
	* spring-boot-starter-security : 스프링 시큐리티를 이용한 인증과 권한
	* spring-boot-starter-data-jpa : Spring Data JPA with Hibernate	
	* spring-boot-starter-cache : 스프링 프레임워크에 캐싱 지원 가능
	* spring-boot-starter-data-rest : Spring Data REST를 사용하여 간단한 REST 서비스 노출
>출처:
[Spring과 Spring boot 차이](https://sas-study.tistory.com/274) /
[Spring boot 장정](https://ellune.tistory.com/38)