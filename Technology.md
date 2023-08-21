# CI/CD (화랑, 민혁)


# Authentication (지윤)
## ✔️ Authentication using Passport
  - Node JS의 authentication library인 **Passport** 를 이용하여 인증 로직 구현
  - **`@nestjs/passport`** 모듈로 Nest JS application에서 Passport 라이브러리 사용 가능
  - Passport는 여러 strategy를 제공, 그 중 **Local-strategy** 와 **Jwt-Strategy** 이용 <br/>
    - `$ npm install --save @nestjs/passport passport passport-local` <br/><br/>
      > Passport provides a strategy called [passport-local](https://github.com/jaredhanson/passport-local) that implements a **username/password** authentication mechanism
    - `$ npm install --save @nestjs/jwt passport-jwt` <br/><br/>
      > The passport-jwt package is the Passport package that implements the JWT strategy and @types/passport-jwt provides the TypeScript type definitions.
  - Passport는 인증 과정을 몇 단계로 추상화하고, 개발자가 **customize** 한 `Strategy`를 호출하여 local, JWT, Role 인증을 진행<br/>
     >  Passport abstracts the authentication process into a few basic steps that you customize based on the strategy you're implementing. As the authenticate middleware for that route is configured to handle an "A" strategy, passport will invoke our implementation of an "A" strategy.
  - **guard** 를 사용하려는 위치에서 `@UseGuards()` 데코레이터로 어떤 strategy를 채택할 것인지 명시
  - 사용하려는 `Module`에 각각의 객체와 PassportModule, JwtModule을 등록하여 **의존성 주입** <br>
      <details><summary>auth.module.ts</summary>
      <div>

      ```typescript
      @Module({
      imports:[
        PassportModule,
        JwtModule.register({
            secret:'secretKey',
            signOptions:{expiresIn:'60s'},
        })
        ,
        TypeOrmModule.forFeature([User]),
       ],
       controllers:[AuthController],
       providers:[AuthService, LocalStrategy,JwtStrategy,UserRepository,UserService]
       })
      export class AuthModule{}
      ```
      </div>
      </details>
  
  ### ✅ Flow of Authentication
➡️ **`LocalAuthGuard`**(또는 **`JwtAuthGuard`**)의 **`canActivate`** 메소드 호출<br> ➡️ **`canActivate`** 는 **`LocalStrategy`** (또는 **`JwtStrategy`**)에서 인증 전략을 정의한 **`validate`** 함수를 실행  
> `canActivate`를 정의하지 않아도 상위 클래스인 `AuthGuard`의 `canActivate` 자동 실행 <br> 

➡️ **`validate`** 는 **`PassportStrategy`** 를 확장하여 클라이언트로부터 전달받은 데이터의 유효성 검사 후 `request` 객체 반환<br> 
➡️ 인증이 거부되지 않은 경우, 라우트 활성화 <br> 

<img src="https://github.com/korone00/xsearch/assets/101866554/31cb31cd-b849-4430-891d-b9f04e969ac2" width="890">
 
 ### ✅ Type of Authentication

💟 **Local Auth**
- `@UseGuards(LocalAuthGuard)`➡️ `LocalStrategy`로 Id와 Password 유효성 검증
- Local Authentication의 구조
    - `LocalAuthGuard`: `AuthGuard`의 `canActivate`는 `LocalStrategy`를 호출
      > As the authenticate middleware for that route is configured to handle the local strategy, passport will invoke our implementation of the local strategy.

    - `LocalStrategy`: `LocalStrategy` 모듈은 Id와 Password 기반 인증 전략으로 생성자는 `request`에 담긴 id와 password를 `super`의 인자로 받고 `validate`를 실행. `validate`내에서 `AuthService`의 `valdiate` 호출
    - `AuthService`: <u>실제 유효성 검사 로직 구현</u>. DB에 Id 정보를 넘기고 사용자 정보를 받아와 Id의 존재여부, Id와 Password의 매칭 여부 검사
- `JwtService` 객체로 **JWT 발행**
    - `JwtModule` 에서 `secret key`의 값과 `expiresIn` 으로 토큰 값 등록
    - 정보 노출 최소화를 위해 user info 중 id와 role 만을 `payload`객체에 포함
    - `JwtService`의 `sign()`은 `payload`의 값을 토대로 accessToken 발행 후 json 형식으로 반환

💟 **Jwt Auth**
  - Client side에서는 `local-session`에 JWT가 존재할 경우, header 추가 후 request 전송 <br>
      ```if (token) {requestHeaders.set('Authorization', 'Bearer ' + token);}```
  - `@UseGuards(JwtAuthGuard)` ➡️ `JwtsStrategy`로 JWT 검증
  - Jwt Authentication의 구조
     - `JwtAuthGuard`: `JwtStrategy` 실행
     - `JwtStrategy`: 상속받은 `PassportStrategy`의 인증 로직 실행 <br> 1. `request`에 담긴 JWT를 추출할 방법으로 `fromAuthHeaderAsBearerToken`을 선택. <br> 2. 배포시 `expiration`은 고려대상이므로 false로 설정 <br> 3. JWT에 담긴 secret key를 검증할 키 값 설정
     - `validate` 실행 <br>
        > Passport와 passport-jwt 라이브러리는 JwtStrategy super의 세 단계로 토큰을 추출 및 검증하고, **이미 검증된 payload**를 validate에 전달하기 때문에 별도의 validate 로직을 구현할 필요가 없다
     - request에 사용자 정보를 담아 반환

💟 **Role Auth**
  - `@UseGuards(RoleGuard)` ➡️ `RoleGuard`를 통한 권한 인증
  - Role Authentication의 구조
     - `JwtAuthGuard` 실행 후 request에 user 정보 보유
     - `Roles`: `SetMetadata`를 이용한 custom decorator로, metadata내에 `roles` 키가 존재하고 그 값이 데코레이터 내의 값인 경우에만 컨트롤러 실행
     - `RoleGuard`: `canActivate`실행. `reflector` 메소드는 데코레이터로 저장한 메타데이터 내의 `role` 정보를 가져오고 request로 전달 받은 user의 role 정보와 비교 후 `true` 또는 `false`의 결과를 반환

# Minio Storage(화랑)

# Image search(소현,민혁)

## Embedding
## ResNet 50
## L2

# Statistic(가은)