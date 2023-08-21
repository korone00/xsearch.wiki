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
  - Passport는 인증 과정을 몇 단계로 추상화하고, 개발자가 **customize** 한 strategy를 호출하여 local 및 JWT 인증을 진행<br/>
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
- `@UseGuards(LocalAuthGuard)`➡️ login 함수 실행 전, local-strategy로 Id와 Password 유효성 검증
- Local Authentication의 구조
    - `LocalAuthGuard`: `AuthGuard`의 `canActivate`는 `LocalStrategy`를 호출
      > As the authenticate middleware for that route is configured to handle the local strategy, passport will invoke our implementation of the local strategy.

    - `LocalStrategy`: `LocalStrategy` 모듈은 Id와 Password 기반 인증 전략으로 생성자는 `request`에 담긴 id와 password를 `super`의 인자로 받고 `validate`를 실행. `validate`내에서 `AuthService`의 `valdiate` 호출
    - `AuthService`: <u>실제 유효성 검사 로직 구현</u>. DB에 Id 정보를 넘기고 사용자 정보를 받아와 Id의 존재여부, Id와 Password의 매칭 여부 검사
- `JwtService` 객체로 **JWT 발행**
    - `JwtModule` 에서 `secret key`의 값과 `expiresIn` 으로 토큰 값 등록
    - 정보 노출 최소화를 위해 user info 중 id와 role 만을 `payload`객체에 포함
    - `JwtService`의 `sign()`은 `payload`의 값을 토대로 accessToken 발행 후 json 형식으로 반환

# Minio Storage(화랑)

# Image search(소현,민혁)

## Embedding
## ResNet 50
## L2

# Statistic(가은)