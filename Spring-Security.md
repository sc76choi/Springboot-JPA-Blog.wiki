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
