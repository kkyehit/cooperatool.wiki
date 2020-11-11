# CORS(교차 출처 리소스 공유 표준)
- Cross-Origin Resource Sharing(CORS)은 추가적인 HTTP header를 사용해서 애플리케이션이 다른 origin의 리소스에 접근할 수 있도록 하는 메커니즘을 말한다.
- Origin은 최초 자원이 서비스된 출처를 의미한다. 즉 CORS는 동일한 출처가 아니여도 다른 출처에서의 자원을 요청하여 쓸 수 있게 허용하는 구조를 뜻한다. 
- 하지만 다른 origin에서 내 리소스에 함부로 접근하지 못하게 하기 위해 사용되기도 한다.
- 서버 데이터에 부작용을 일으킬 수 있는 HTTP 요청 메서드([`GET`]을 제외한 HTTP 메서드)에 대해, CORS 명세는 브라우저가 요청을 [`OPTIONS`] 메서드로 "프리플라이트"(preflight, 사전 전달)하여 지원하는 메서드를 요청하고, 서버의 "허가"가 떨어지면 실제 요청을 보내도록 요구하고 있다.
- 스프링 부트에서는 @CrossOrigin 어노테이션 혹은 WebConfig를 통해 CORS를 적용하는 방법을 제공 하고 있다.

- 요청 헤더 목록
	-   **Origin**
		- 최초 자원이 서비스된 출처
	-   **Access-Control-Request-Method**
	    -   `preflight`요청을 할 때 실제 요청에서 어떤 메서드를 사용할 것인지 서버에게 알리기 위해 사용.
	-   **Access-Control-Request-Headers**
	    -   `preflight`요청을 할 때 실제 요청에서 어떤 header를 사용할 것인지 서버에게 알리기 위해 사용.

- 응답 헤더 목록

	-   **Access-Control-Allow-Origin**
	    -   브라우저가 해당 origin이 자원에 접근할 수 있도록 허용. 혹은  `*`은 credentials(신용 증명이 되는, 신임의, 신용, 신임장)이 없는 요청에 한해서 모든 origin에서 접근이 가능하도록 허용.
	-  **Access-Control-Expose-Headers**
	    -   브라우저가 액세스할 수있는 서버 화이트리스트 헤더를 허용.
	-   **Access-Control-Max-Age**
	    -  얼마나 오랫동안  `preflight`요청이 캐싱 될 수 있는지를 나타낸다.
	    - "3600" 이면 최소 1시간 안에는 서버로 재요청 되지 않는다.
	-   **Access-Control-Allow-Credentials**
	    -   `Credentials`가 true 일 때 요청에 대한 응답이 노출될 수 있는지를 나타낸다.
	    -  	 `preflight`요청에 대한 응답의 일부로 사용되는 경우 실제 자격 증명을 사용하여 실제 요청을 수행 할 수 있는지를 나타낸다.
	    -   간단한 GET 요청은  `preflight`되지 않으므로 자격 증명이 있는 리소스를 요청하면 헤더가 리소스와 함께 반환되지 않으면 브라우저에서 응답을 무시하고 웹 콘텐츠로 반환하지 않는다.
	-   **Access-Control-Allow-Methods**
	    -   `preflight`요청에 대한 대한 응답으로 허용되는 메서드들을 나타낸다.
	-  **Access-Control-Allow-Headers**
	    -   `preflight`요청에 대한 대한 응답으로 실제 요청 시 사용할 수 있는 HTTP 헤더를 나타낸다.

- preflight요청을 하지 않는 경우 (Simple Request인 경우)
	- method가 `GET`, `HEAD`, `POST` 인 경우
	- 커스텀 헤더(`Accept, Accept-Language`, `Content-Language`, `Content-Type`,`DPR`, `Downlink`, `Save-Data`, `Viewport-Width`, `Width` 외의 헤더)가 전송되지 않는 경우
	- `post`의 경우 `Content-Type header`가 `application/x-www-form-urlencoded`  `multipart/form-data` `text/plain`인경우
	- 위 세가지를 모두 만족하면 Simple Request를 한다.
<br>

***

## 해결 방법
- **controller에 @CrossOrigin("*") 추가**
	> ``` java
	> @CrossOrigin("**")  
	> @RequestMapping("/users")  
	> @RestController
		- Request header field content-type is not allowed by Access-Control-Allow-Headers in preflight response. 에러 발생
		- 
- **config 파일을 이용한 전역 cors 설정**
	> ``` java
	> @Configuration  
	> public class WebConfig implements WebMvcConfigurer {  
  	> 
  	>   @Override  
	>   public void addCorsMappings(CorsRegistry registry) {  
	>         registry.addMapping("/**")  
	>                 .allowedOrigins("*");  
	>   }  
	> }	
		- 해결이 되지 않음

- **filter 사용**
	> ``` java
	> public class filter implements Filter {  
	> 
	> ...
	>  	@Override  
	> 	public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain) throws IOException, ServletException { 
	>     	HttpServletResponse response = (HttpServletResponse) res;  
	>     	response.setHeader("Access-Control-Allow-Origin", "*");   //허용할 요청 url , "*" 의 경우 모두 허용  
	>  		response.setHeader("Access-Control-Allow-Methods", "POST, GET, DELETE, PUT"); //허용할 request http METHOD 
	>		response.setHeader("Access-Control-Max- Age", "3600"); //브라우저 캐시 시간	
	>		response.setHeader("Access-Control-Allow-Headers", "Content-Type, X-Requested-With"); 	//실제 요청 시 사용할 수 있는 HTTP 헤더 ajax :  X-Requested-With, application/json : Content-Type
	>  
	>	}
	> ...
	> 
	 >}
      
	>  ``` java
	>@Configuration  
	>public class filterConfig {  
	>	@Bean  
	>	public FilterRegistrationBean getFilterRegistrationBean()  
	>	{  
	>  		FilterRegistrationBean registrationBean = new FilterRegistrationBean(new filter());  
	>			/*registrationBean.addUrlPatterns("/*"); // 서블릿 등록 빈 처럼 패턴을 지정해 줄 수 있다.*/  
	>			return registrationBean;  
	>		}  
	>}
		- 해결 되었다.
		- context-type이 application/json인 경우 "Access-Control-Allow-Headers"에 Content-Type을 추가하여 처리해주어야 한다.
  
  <br>
 ***
 
 ### 출처 및 참고

 - cors
	- [헤더의 역할](https://hannut91.github.io/blogs/infra/cors)
	- [simple request와 preflight request](https://homoefficio.github.io/2015/07/21/Cross-Origin-Resource-Sharing/)
	- [MDN web docs](https://developer.mozilla.org/ko/docs/Web/HTTP/CORS)
- 해결 방법
	- [CrossOrigin](https://engkimbs.tistory.com/781)  
- `Filter` vs `Interceptor`
	- [참고](https://supawer0728.github.io/2018/04/04/spring-filter-interceptor/)
 ***