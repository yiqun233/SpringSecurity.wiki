# spring security #

## 简介 ##

程序安全性的两个主要方面是“认证”和”授权“，这两个概念都很好理解。

### 认证 ###

Spring Security 支持多种认证模式。这些验证绝大多数都是要么由第三方提供，或由相关的标准组织，如互联网工程任务组开发。另外Spring Security 提供自己的一组认证功能。

目前Spring Security支持一下认证

- HTTP BASIC authentication headers (an IETF RFC-based standard)

- HTTP Digest authentication headers (an IETF RFC-based standard)
- HTTP X.509 client certificate exchange (an IETF RFC-based standard)
- LDAP (a very common approach to cross-platform authentication needs, especially in large environments)
- Form-based authentication (for simple user interface needs)
- OpenID authentication
- Authentication based on pre-established request headers (such as Computer Associates Siteminder)
- Jasig Central Authentication Service (otherwise known as CAS, which is a popular open source single sign-on system)
- Transparent authentication context propagation for Remote Method Invocation (RMI) and HttpInvoker (a Spring remoting protocol)
- Automatic "remember-me" authentication (so you can tick a box to avoid re-authentication for a predetermined period of time)
- Anonymous authentication (allowing every unauthenticated call to automatically assume a particular security identity)
- Run-as authentication (which is useful if one call should proceed with a different security identity)
- Java Authentication and Authorization Service (JAAS)
- Java EE container authentication (so you can still use Container Managed Authentication if desired)
- Kerberos
- Java Open Source Single Sign-On (JOSSO) *
- OpenNMS Network Management Platform *
- AppFuse *
- AndroMDA *
- Mule ESB *
- Direct Web Request (DWR) *
- Grails *
- Tapestry *
- JTrac *
- Jasypt *
- Roller *
- Elastic Path *
- Atlassian Crowd *
- Your own authentication systems (see below)

(*表示第三方提供)

### 授权
授权方向主要有三种权限：

1. url权限：(authorizing web requests)授权web请求,允许url的跳转

2. 方法权限：(authorizing whether methods can be invoked)授权方法是否可以被调用

3. 数据权限：(authorizing access to individual domain object instances)授权可以访问数据域

## 配置

可以在application.yml文件中配置信息。

### 依赖
使用Maven可能会用到以下依赖：
```
<dependency>
	<groupId>org.springframework.security</groupId>
	<artifactId>spring-security-web</artifactId>
</dependency>
<dependency>
	<groupId>org.springframework.security</groupId>
	<artifactId>spring-security-config</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>org.thymeleaf.extras</groupId>
    <artifactId>thymeleaf-extras-springsecurity4</artifactId>
</dependency>
```

### java配置

使用spring security前的一些java配置
```
package com.example.conf;

public class SecurityWebApplicationInitializer
	extends AbstractSecurityWebApplicationInitializer {

	public SecurityWebApplicationInitializer() {
		super(WebSecurityConfig.class);
	}
}
```
SecurityWebApplicationInitializer作用：

- 自动为应用程序的每个URL注册 springSecurityFilterChain过滤器.

- 添加一个ContextLoadListener 用来载入 WebSecurityConfig(下面的).

```
package com.example.conf;

@EnableWebSecurity
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {

	@Autowired
	public void configureGlobal(AuthenticationManagerBuilder auth)
			throws Exception {
		auth.inMemoryAuthentication().withUser("yiqun").password("123456")
				.roles("USER");
	}
}
```
WebSecurityConfig配置功能：

- 在你的应用程序中对每个URL进行验证

- 为你生成一个登陆表单（默认的，可以自己写新的）

- 允许使用用户名 ”yiqun“和密码 ”123456“使用验证表单进行验证。（并设置权限）

- 允许用户登出

- CSRF attack CSPF攻击防范

- Session Fixation Session保护

- 安全 Header 集成
  - HTTP Strict Transport Security 对安全要求严格的HTTP传输安全
  - X-Content-Type-Options X-Content-Type-Options集成
  - 缓存控制（稍后可以允许你缓存静态资源）
  - X-XSS-Protection X-XSS-Protection集成
  - X-Frame-Options 集成防止点击劫持 Clickjacking
- 和以下 Servlet API 方法集成
  - HttpServletRequest#getRemoteUser()
  - HttpServletRequest.html#getUserPrincipal()
  - HttpServletRequest.html#isUserInRole(java.lang.String)
  - HttpServletRequest.html#login(java.lang.String, java.lang.String)
  - HttpServletRequest.html#logout()

### HttpSecurity
在WebSecurityConfig可以添加以下配置：
```
	public void configure(WebSecurity web) throws Exception {
		web.ignoring().antMatchers("/other/**"); 
		//可以将CSS,JS等静态资源放在目录位置，将全部忽略跳过
	}
```
WebSecurity和HttpSecurity 的区别是HttpSecurity 只能是url请求。

```
protected void configure(HttpSecurity http) throws Exception {
		http.authorizeRequests()
				.antMatchers("/signup", "/about").permitAll() // #1
				.antMatchers("/admin/**").hasRole("ADMIN") // #2
				.anyRequest().authenticated() // #3 
				.and()
			.formLogin()
				.loginPage("/login") //#4
				.permitAll() //#5
				.and()
			.logout() //#6        
				.logoutRequestMatcher(new AntPathRequestMatcher("/logout")) //#7
				.logoutUrl("/logout") //#8
				.logoutSuccessUrl("/login") //#9                                             
				.logoutSuccessHandler(logoutSuccessHandler) //#10 
				.invalidateHttpSession(true) //#11
				.addLogoutHandler(logoutHandler) //#12 
				.deleteCookies(cookieNamesToClear)  //#13                                     
				.and()
			.httpBasic(); //#14
		http.csrf()
				.disable(); //#15
				.csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse()); //#16
		
	}
```
1. 允许所有权限访问指定URL
2. 设置只有指定 权限的人才能访问指定URL
3. 除了以上指定URL ， 其他访问都需要验证
4. 自己指定登录URL，需要自己在controller写一个
5. 允许所有用户访问所有基于表单登录的URL
6. 提供注销支持 ，AntPathRequestMatcher会自动应用  
7. 提供注销支持并且指定跳转页面
8. 设置触发注销操作的URL (默认是/logout,可以不写)， 如果CSRF内启用（默认是启用的）的话这个请求的方式被限定为POST。
9. 注销成功后跳转的URL（默认是/login?logout），指定url之后会跳到指定的注销页面，不会注销后二次登陆
10. 自己设置logoutSuccessHandler,如果指定了这个选项那么logoutSuccessUrl()的设置会被忽略。             
11. 指定是否在注销时让HttpSession无效。 默认设置为 true 。
12. 添加一个LogoutHandler.SecurityContextLogoutHandler默认添加最后一个LogoutHandler	
13.  允许指定在注销成功时将移除的cookie。	
14. 允许用户使用HTTP基于验证进行认证	
15. 禁用CSRF
16. 相当于等于disable

登录页login：
```
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org"
	xmlns:sec="http://www.thymeleaf.org/thymeleaf-extras-springsecurity4">
<!-- Thymeleaf为我们提供的Spring Security的标签支持 -->
<head>
<meta charset="UTF-8" />
<title>登录页</title>
</head>
<body>
<form name='f' action='login' method='POST'>
<table>
	<tr>
		<td>用户名:</td>
		<td><input type='text' name='username' value='yiqun'/></td>
	</tr>
	<tr>
		<td>密码:</td><td><input type='password' name='password' value='123456'/></td>
	</tr>
	<tr>
		<td colspan='2'><input name="submit" type="submit" value="Login"/></td>
	</tr>
	<input type="hidden"                        
		th:name="${_csrf.parameterName}"
		th:value="${_csrf.token}"
		th:if="${_csrf}"/>
</table>
</form>
</body>
</html>
```
用户页hello：
```
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org"
	xmlns:sec="http://www.thymeleaf.org/thymeleaf-extras-springsecurity4">
<!-- Thymeleaf为我们提供的Spring Security的标签支持 -->
<head>
<meta content="text/html;charset=UTF-8" />
<title sec:authentication="name"></title>
<!-- 获得当前用户的用户名 -->
</head>
<body>
	登录用户:<span sec:authentication="name"></span>
	<br></br>
	登录角色:<span sec:authentication="principal.authorities"></span>
	<ul sec:authorize="isAnonymous()" >
		<li><a th:href="@{/login}">Login </a></li>
		<li><a th:href="@{/register}">Sign Up</a></li>
	</ul>
	<ul sec:authorize="isAuthenticated()"
		class="nav navbar-nav navbar-right">
		<li><a th:href="@{/admin/list}">list</a></li>
		<li><a th:href="@{logout}">Log out</a></li>
		<li><a href=" " th:href="logout"> 退出</a></li>
	</ul>
</body>
</html>
```
controller:
```HTML
@Controller
public class DemoController {
	@GetMapping("/login")
	public String login() {
		return "login";
	}
	
	@GetMapping("/")
	public String hello(Model model) {
		UserDetails userDetails = (UserDetails) SecurityContextHolder.getContext()
			    .getAuthentication()
			    .getPrincipal();
		model.addAttribute(userDetails);
		return "hello";
	}
}
```