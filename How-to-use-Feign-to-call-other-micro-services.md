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