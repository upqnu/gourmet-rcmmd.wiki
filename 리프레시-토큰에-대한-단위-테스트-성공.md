일단 내가 구현한 JWT로 사용자 인증하는 과정은 아래와 같다.
  
- 사용자(Client) 로그인과 동시에 액세스 토큰 발급 (토큰 타입이 “access”로 입력됨)
- 액세스 토큰 유효시간(24시간) 만료 시, 토큰 타입을 “refresh”로 입력하여 유효기간이 1주일로 연장된 새로운 액세스 토큰 발급
  
눈치를 챘겠지만 이 방식은 실제로 리프레시 토큰이 발급되는 것이 아니다. 실제로는 액세스 토큰이 1일 또는 7일의 유효기간을 가지고 생성되는 것이다.
  
  
JWT를 구현한 여러 사례를 구글링으로 확인하면서 이와 같은 방식을 선택한 이유는 아래와 같다.
  
- 리프레시 토큰을 저장할 DB 공간을 절약할 수 있다.
- 리프레시 토큰을 검증하는 로직 없이 액세스 토큰만으로 사용자 인증을 처리하기 때문에 인증 로직을 단순화할 수 있다.
  
---
  
- 우선 모든 테스트 클래스가 상속하는 IntegrationTest 클래스는 아래와 같다.
  <details>
    <summary>IntegrationTest</summary>
    
    ```java
    @Ignore
    @RunWith(SpringRunner.class)
    @SpringBootTest(classes = LocationGourmetApplication.class)
    @AutoConfigureMockMvc
    @Transactional
    public abstract class IntegrationTest {
        @Autowired
        protected MockMvc mvc;
    
        @Autowired
        protected ObjectMapper objectMapper;
    }
    ```
  </details>
  
- 일단 아래와 같이 리프레시 토큰의 테스트 코드를 작성했다.  
  <details>
    <summary>RefreshTokenControllerTest</summary>
    
    ```java
    // ...
    class RefreshTokenControllerTest extends IntegrationTest {
    
        @Autowired
        PasswordEncoder passwordEncoder;
    
        @Autowired
        ClientRepository clientRepository;
    
        @Autowired
        JwtTokenProvider jwtTokenProvider;
    
        @Test
        void renewAccessTokenByRefreshToken_succeed() throws Exception {
            // given
            // 1. 회원가입
            Client client = Client.builder()
                    .clientId("refreshedClient")
                    .password(passwordEncoder.encode("vcxz4567"))
                    .build();
    
            clientRepository.save(client);
    
            // 2. 로그인 시뮬레이션
            String clientId = client.getClientId();
            String password = "vcxz4567";
    
            ClientSignInRequestDto clientSignInRequestDto = ClientSignInRequestDto.of(clientId, password);
    
            MvcResult resultOfSignIn = mvc.perform(
                    post("/api/clients/sign-in")
                            .contentType(MediaType.APPLICATION_JSON)
                            .content(objectMapper.writeValueAsString(clientSignInRequestDto))
            )
                    .andExpect(status().isOk())
                    .andReturn();
    
            // 3. 액세스 토큰 발급 및 확보
            String responseContentOfSignIn = resultOfSignIn.getResponse().getContentAsString();
            JsonNode responseJsonOfSignIn = objectMapper.readTree(responseContentOfSignIn);
            String accessToken = responseJsonOfSignIn.get("accessToken").asText();
    
            // when
            // 사용자의 리프레시 토큰을 활용하여 액세스 토큰 갱신
            String renewedAccessToken = jwtTokenProvider.issueToken(client, "refresh");
    
            // then
            // 최초 발급된 액세스 토큰, 갱신되 액세스 토큰의 헤더, 페이로드, 서명을 비교하여
            // 헤더는 완전히 동일, 페이로드는 일부가 동일, 서명은 서로 다를 경우 ; 테스트 성공
            // (아래 코드는 조금 더 테스트다운 방법으로 성공할 수 있도록 수정이 필요함)
    	    System.out.println(accessToken);
            System.out.println(renewedAccessToken);
    
            String[] original = accessToken.split("\\.");
            String[] renewed = renewedAccessToken.split("\\.");
    
            int orgLen = original[1].length();
            int rnwLen = renewed[1].length();
    
            if (original[0].equals(renewed[0]) && !original[2].equals(renewed[2]) &&
                    original[1].substring(0,20).equals(renewed[1].substring(0,20)) &&
                    original[1].substring(orgLen-20, orgLen).equals(renewed[1].substring(rnwLen-20, rnwLen))
            ) {
                System.out.println("액세스 토큰 갱신 성공!");
            } else {
                System.out.println("액세스 토큰 갱신 실패!");
            }
        }
    ```
  </details>
  
이 테스트 메서드의 구체적인 목적인 “리프레시 토큰이 액세스 토큰의 만료 날짜를 제대로 연장하는지 확인”하는 것이다. 수정하고자 하는 부분은 주석 아래의 <u>_**then**_ </u> 부분이다.
  
given, when 에서, 회원 가입, 로그인 시 액세스 토큰 발급 및 리프레시 토큰을 사용한 액세스 토큰 갱신이 모두 완료된 상태다. 원래 액세스 토큰과 갱신된 액세스 토큰을 다음 기준으로 비교하는 것이 then의 핵심이라고 생각했다. (JWT에 대한 테스트 코드를 짜는 게 이번에 처음인데~~ 내가 이런 생각을 해내다니!! 오옷!)
  <u>
- _**토큰의 헤더 부분은 완전히 동일해야 한다**_
- _**토큰의 페이로드 부분 중 일부가 동일해야 한다**_ (첫 20자와 마지막 20자가 동일 / 즉, 다른 부분이 존재한다는 뜻)
- _**토큰 서명 부분은 서로 달라야 한다**_
  </u>  
  
와 같은 상황만 테스트를 성공으로 간주했다.

---
  
왜 이렇게 기준을 세웠는지를 잠시 설명하겠다.  
  
![image](https://github.com/upqnu/prj_uc/assets/101033614/4bddb374-dac5-4803-87dd-f91ea1a6a4f9)  
  
최초 발급된 액세스 토큰과 갱신된 토큰의 JWT 디코드 결과를 비교하면  
  
- 헤더(header)에서는 알고리즘 방식을 보여주는데
    - 최초의 액세스 토큰이 String refreshToken 값으로 그대로 입력 → 갱신되는 액세스 토큰 또한 동일한 알고리즘을 사용 → 따라서 최초, 갱신된 토큰 둘 다 헤더는 동일하다
  
- 페이로드(payload)에서는
    - 발급시점인 iat, 만료기한인 exp는 최초 토큰과 갱신된 토큰이 다르지만 / 다른 정보는 동일하기 때문에 → <u>_**최초 발급된 토큰, 갱신된 토큰의 페이로드는 상당히 유사하지만 조금씩 다르다**_</u>
    - 위 이미지에서 분홍색으로 표시된 부분은 최초 토큰, 갱신된 토큰이 서로 다르지만 / 나머지 페이로드 부분은 동일하다.  
    - 내 코드에서는 페이로드의 처음 20 ~ 30글자, 뒷쪽의 20 ~ 30글자는 동일한데 / 중간 부분이 조금씩 달랐다.
  
- 보안상의 이유로 서명부(signature)는 서로 달라야 한다
  
그런데 이 메서드를 포함하는 클래스는 MockMvc로 주입된 IntegrationTest 클래스를 상속하고 있지만, then 부분에서는 MockMvc의 메서드를 사용하지 않고 있다. 그래서 then 부분을 아래와 같이 수정했다.
  
```java
// 토큰을 분할합니다.
String[] original = accessToken.split("\\.");
String[] renewed = renewedAccessToken.split("\\.");

// 헤더와 서명 비교
assertEquals(original[0], renewed[0], "헤더가 동일합니다.");
assertNotEquals(original[2], renewed[2], "서명이 다릅니다.");

// 페이로드 일부를 비교
String originalPayload = new String(Base64.getDecoder().decode(original[1]));
String renewedPayload = new String(Base64.getDecoder().decode(renewed[1]));

assertTrue(originalPayload.startsWith(renewedPayload.substring(0, 20)), "페이로드가 처음부터 동일합니다.");
assertTrue(originalPayload.endsWith(renewedPayload.substring(renewedPayload.length() - 20)), "페이로드가 끝에서 동일합니다.");
```
  
JWT 작동원리를 이해하기 위해 구글링 중, 헤더 - 페이로드 - 서명부의 특징을 이해하고 곧바로 테스트 로직으로 활용한 것은 스스로 자랑스럽다.  
  
또한 최초 발급된 토큰 - 갱신된 토큰 간 페이로드가 서로 어떻게 다른지 인지했기 때문에, 다른 프로젝트의 토큰 테스트에서도 이를 활용할 수 있게 된 것도 큰 소득이었다.  
  