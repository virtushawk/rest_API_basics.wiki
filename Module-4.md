## 1. Dependencies(Gradle)
* **implementation group: 'org.springframework.boot', name: 'spring-boot-starter-security', version: '2.5.2'** - Spring Security
* **implementation group: 'org.keycloak', name: 'keycloak-spring-boot-starter', version: '14.0.0'** - Keycloak
* **id "io.spring.dependency-management" version "1.0.11.RELEASE"** - PLUGIN FOR GRADLE

```Gradle
dependencyManagement {
    imports {
        mavenBom "org.keycloak.bom:keycloak-adapter-bom:14.0.0"
    }
}
```

## 2. Keycloak server 
Download here : https://www.keycloak.org/downloads

To run server you just need this command : 
`standalone.bat -Djboss.socket.binding.port-offset=100`

Default port is 8080, so with help of this command your port will be 8180.

After server is up, you need to create account : http://localhost:8180/auth/

and click on the administration console.

Create new Realm and add new client to it(Client protocol should be openid-Connect)

* ### Client settings
  * Access Type - confidential
  * Service Accounts Enabled - ON
  * Authorization Enabled - ON
  * Valid Redirect URIs - URI after redirect
  * ID Token Signature Algorithm - HS256
  * User Info Signed Response Algorithm - HS256
  * Request Object Signature Algorithm - HS256
  * In credentials, Client Authenticator - Client id and Secret

* ### Roles
  * admin
  * user

* ### Identify Providers
  * To create one, just click on Identify Providers tab -> add provider and choose one. In settings you just need to specify Client ID, and Client Secret. To obtain them, you need to create application on indetify provider you choose

## 3. Spring application configuration
First of all, add specific values to application.properties:

* keycloak.realm= Realm name
* keycloak.auth-server-url=http://localhost:8180/auth
* keycloak.ssl-required=external
* keycloak.resource= Client id(Name)
* keycloak.credentials.secret=Client secret(Credentials tab)

**WebSecurityConfig**

```Java
@KeycloakConfiguration
@EnableGlobalMethodSecurity(prePostEnabled = true)
@RequiredArgsConstructor
public class WebSecurityConfig extends KeycloakWebSecurityConfigurerAdapter {

    private final UserService userService;

    @Override
    protected SessionAuthenticationStrategy sessionAuthenticationStrategy() {
        return new RegisterSessionAuthenticationStrategy(new SessionRegistryImpl());
    }

    @Autowired
    public void configureGlobal(AuthenticationManagerBuilder authenticationManagerBuilder) {
        authenticationManagerBuilder.authenticationProvider(keycloakAuthenticationProvider());
    }

    @Bean
    public KeycloakConfigResolver keycloakConfigResolver() {
        return new KeycloakSpringBootConfigResolver();
    }

    @Override
    protected void configure(HttpSecurity httpSecurity) throws Exception {
        super.configure(httpSecurity);
        httpSecurity.csrf().disable().authorizeRequests().anyRequest().permitAll()
                .and().addFilterAfter(new UserFilter(userService), BasicAuthenticationFilter.class);
    }
}
```

**Custom User filter**

To add new users to database

```Java
@Slf4j
@RequiredArgsConstructor
public class UserFilter extends GenericFilterBean {

    private final UserService userService;

    @SuppressWarnings("unchecked")
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException, ServletException {
        Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
        if (!ObjectUtils.isEmpty(authentication)) {
            KeycloakPrincipal<KeycloakSecurityContext> principal = (KeycloakPrincipal<KeycloakSecurityContext>) authentication.getPrincipal();
            IDToken idToken = principal.getKeycloakSecurityContext().getIdToken();
            UserDTO userDTO = UserDTO.builder().name(idToken.getPreferredUsername()).build();
            userService.create(userDTO);
        }
        chain.doFilter(request, response);
    }
}
```

And you need to specify what controller methods you want to secure : 
`@PreAuthorize("hasAuthority('admin')")` -  for example
