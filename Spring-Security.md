[spring-security-taglibs](https://www.baeldung.com/spring-security-taglibs)

Maven Dependencies
```pom
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-taglibs</artifactId>
    <version>5.2.2.RELEASE</version>
</dependency>
```

Declaring the Taglibs  
```<%@ taglib prefix="sec" uri="http://www.springframework.org/security/tags" %>```

[el-access doc](https://docs.spring.io/spring-security/site/docs/3.0.x/reference/el-access.html)

The authorize Tag  
```
<sec:authorize access="!isAuthenticated()">
  Login
</sec:authorize>
<sec:authorize access="isAuthenticated()">
  Logout
</sec:authorize>
```

```
<sec:authorize access="hasRole('ADMIN')">
    Manage Users
</sec:authorize>
```

***

UserService.java
```java
...
@Autowired
private BCryptPasswordEncoder encoder;
...
String encPassword = encoder.encode(rawPassword);
...
```

***
![Security 인증 절차](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fcs4tgw%2FbtqEIKq0DF4%2FFm93FYLNM8fZKmSwFrEchK%2Fimg.png)  
출처 : https://getinthere.tistory.com/29?category=884180