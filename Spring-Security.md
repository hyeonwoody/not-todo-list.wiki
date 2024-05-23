## Flow Chart
![Drawing 2024-05-23 22 05 41 excalidraw](https://github.com/hyeonwoody/not-todo-list/assets/75844701/d07c1780-ccbf-4337-b38c-0ae6933741ca)

## Components
### Spring Security Filter
Http 요청이 애플리케이션에 도달하기 전에 처리하는 체인 형태의 필터.
#### UsernamePasswordAuthenticationFilter
로그인 폼 처리.
#### BasicAuthenticationFilter
Http Basic authentication 처리.
#### BearerTokenAuthenticationFilter
OAuth2 Bearer 토큰 처리.
#### ExceptionTranslationFilter
Http 요청에 대한 예외처리.
#### SecurityContextPersistenceFilter
`SecurityContext` 관리.
### AuthenticationManager
단 하나의 메서드, `authenticate`를 갖는 인터페이스. List 형태의 `AuthenticationProvider`를 관리한다.
### AuthenticationProvider
특정 타입의 인증처리. authenticated token을 리턴한다.