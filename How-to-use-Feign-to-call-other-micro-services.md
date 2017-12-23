## The Feign Configuration
Feign Configuration (Feign OAuth2 authentication) was included into to operr-v3-common
```java
/**
 * Feign OAuth2 authentication
 * @version 0.1
 * @since 12/21/17
 */
@Slf4j
public class OAuth2FeignRequestInterceptor implements RequestInterceptor {
    private static final String AUTHORIZATION_HEADER = "Authorization";
    private static final String BEARER_TOKEN_TYPE = "Bearer";

    @Override
    public void apply(RequestTemplate template) {
        OAuth2AuthenticationDetails details = (OAuth2AuthenticationDetails) SecurityContextHolder.getContext().getAuthentication().getDetails();
        log.info("Constructing Header {} for Token {} Value {}", AUTHORIZATION_HEADER, BEARER_TOKEN_TYPE, details.getTokenValue());
        template.header(AUTHORIZATION_HEADER, String.format("%s %s", BEARER_TOKEN_TYPE, details.getTokenValue()));
    }
}
```

```java
/**
 * Feign OAuth2 authentication
 * @version 0.1
 * @since 12/21/17
 */
@Configuration
public class OAuth2FeignAutoConfiguration {
    @Bean
    public RequestInterceptor oauth2FeignRequestInterceptor() throws IOException {
        return new OAuth2FeignRequestInterceptor();
    }

    @Bean
    public Request.Options options() {
        return new Request.Options(1000, 1500);
    }
}
```

## ACTIVATING FEIGN CLIENTS
With Feign added on the classpath, only 1 annotation is needed to make everything work with default configuration properties.
```
@EnableFeignClients
```
Right now, Feign Client were activated for all micro servivces

## CREATING A REST CLIENT
Creating a Rest Client is really easy, and most of the time, all we need to do is create an interface and add some annotations. Our environment will create the implementation at runtime, **find the endpoint from our Eureka registry and delegate it to the proper services through the Ribbon load balancer.**

```java
/**
 * @version 0.1
 * @since 12/22/17
 */
@FeignClient(name = "operr-v3-driver")
public interface DriverService {
    @RequestMapping(path = "/api/v3/vehicle/{id}", method = RequestMethod.GET)
    ResponseEntity<Response> readDriver(@PathVariable("id") long id);
}
```

```operr-v3-driver```: micro service name, since our micro service is a Eureka Client, Ribbon will look for an entry in the registry, and translate it to the proper hostname or ip and port.


