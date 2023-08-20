# Frontend (정웅, 가은)

# Backend
  ## Auth Logic
  ### ✔️ TypeORM
  - 객체와 관계형 데이터베이스를 자동으로 연결하는 **TypeORM** 사용
  - DB를 생성하는 **`Config`** , Table을 자동 생성하는 **`User Entity`** 생성
  - 구조
    - DB와 직접 연결되어 Entity에 대한 CRUD를 관리하는 **`UserRepository`**
    - **`Repository`** 로 실제 비즈니스 로직을 실현하는 **`UserService`와 `AuthService`**  
    - API 호출 시 **`Service`** 의 메소드로 요청을 처리하는 **`AuthController`**
  - 사용하려는 위치의 **`Module`** 에 각각의 객체들과 TypeOrmMoudle 등록을 통해 **의존성 주입**
### ✔️ Authentication using Passport
  - Node JS의 authentication library인 **Passport** 를 이용하여 인증 로직 구현
  - **`@nestjs/passport`** 모듈로 Nest JS application에서 Passport 라이브러리 사용 가능
  - Passport는 여러 strategy를 제공, 그 중 **Local-strategy** 와 **Jwt-Strategy** 이용 <br/>
    - `$ npm install --save @nestjs/passport passport passport-local` <br/><br/>
      > Passport provides a strategy called [passport-local](https://github.com/jaredhanson/passport-local) that implements a **username/password** authentication mechanism
    - `$ npm install --save @nestjs/jwt passport-jwt` <br/><br/>
      > The passport-jwt package is the Passport package that implements the JWT strategy and @types/passport-jwt provides the TypeScript type definitions.
  - Passport는 인증 과정을 추상화하고, strategy를 내가 원하는대로 **customize** 하여 인증을 진행<br/>
     >  It abstracts the authentication process into a few basic steps that you customize based on the strategy you're implementing.
  - **guard** 를 사용하려는 위치에서 `@UseGuards()` 데코레이터로 어떤 strategy를 채택할 것인지 명시
  - TypeORM과 마찬가지로 module에 각각의 객체와 PassportModule, JwtModule을 등록하여 **의존성 주입** <br>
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
  
  - **Flow of Authentication** <br>
    ➡️ **`LocalAuthGuard`**(또는 **`JwtAuthGuard`**)의 **`canActivate`** 메소드 호출<br> ➡️ **`canActivate`** 는 **`LocalStrategy`** (또는 **`JwtStrategy`**)에서 인증 전략을 정의한 **`validate`** 함수를 실행  
      > `canActivate`를 정의하지 않아도 상위 클래스인 `AuthGuard`의 `canActivate` 자동 실행 <br> 

    ➡️ **`validate`** 는 **`PassportStrategy`** 를 확장하여 클라이언트로부터 전달받은 데이터의 유효성 검사 후 `request` 객체 반환<br> 
    ➡️ 인증이 거부되지 않은 경우, 라우트 활성화 
  #### ✅ 회원가입
  - `findOne()` 에 입력받은 ID를 받아 DB내의 사용자 정보를 검색하여 중복 회원 가입 방지
  - `@types/bcrypt` 패키지로 입력받은 비밀번호 단방향 hashing
  - `save()`로 User entity를 받아 DB에 저장
  - 📑 **code**
    <details>
    <summary>auth.controller.ts</summary>
    <div>

    ```typescript
    @Post('register')
    async registerAccount(@Body() user: User): Promise<any> {
     return await this.authService.registerUser(user);
    }
    ``` 
    </div>
    </details>
    <details>
    <summary>auth.service.ts</summary>
    <div>
    
    ```typescript
    async registerUser(newUser: User) {
    const userExist = await this.userService.find(newUser.id);
    if (userExist) {
      // 중복 회원 검사
      throw new HttpException(
        '이미 존재하는 회원아이디입니다.',
        HttpStatus.BAD_REQUEST,
      );
    }
    const userRegister = await this.userService.save(newUser);
    if (!userRegister) {
      // 혹시 모를 회원가입 실패
      throw new HttpException(
        '회원가입 오류',
        HttpStatus.INTERNAL_SERVER_ERROR,
      );
    }
    return userRegister;
    }

    ```
    </div>
    </details>
    <details>
    <summary>users.service.ts</summary>
    <div>

    ```typescript
    async transformPassword(user: User): Promise<void> {
    user.password = await bcrypt.hash(user.password, 10);
    return Promise.resolve();
    }

    async save(user: Partial<User>): Promise<User> {
    await this.transformPassword(user as User);
    console.log(user);
    return await this.userRepository.save(user);
    }
    ```
    </div>
    </details>
    <details>
    <summary>user.repository.ts</summary>
    <div>

    ```typescript
    async findUserById(id: string): Promise<User> {
    const user = await this.findOne({
      where: { id },
    });
    if (!user) {
      return null;
    }
    return user; 
    }
    ```
    </div>
    </details>
  - 📸 **What it looks like**
    <details>
    <summary>Image</summary>
    <div>
     <img width="1280" alt="화면 캡처 2023-08-20 143150" src="https://github.com/korone00/xsearch/assets/101866554/3209b444-c274-47c3-999b-c65b193db2ac">
    </div>
    </details>

  #### ✅ 로그인
  - `@UseGuards(LocalAuthGuard)`➡️ login 함수 실행 전, local-strategy로 Id와 Password 유효성 검증
  - Local Authentication의 구조
    - `LocalAuthGuard`: `LocalStrategy` 실행
    - `LocalStrategy`: 생성자에서 `request`에 담긴 id와 password를 `super`의 인자로 받고 `validate`를 실행
    - `AuthService`: 실제 유효성 검사 로직 구현. Id의 존재여부, Id와 Password의 매칭 여부 검사
  - `JwtService` 객체로 **JWT 발행**
    - `JwtModule` 에서 `secret key`의 값과 `expiresIn` 으로 토큰 값 등록
    - 정보 노출 최소화를 위해 user info 중 id와 role 만을 `payload`에 담음
    - `JwtService`의 `sign()`는 `payload`의 값을 토대로 accessToken 발행 후 json 형식으로 반환
  - client side에서는 전달받은 JWT를 `local-session`에 저장하여 한번 더 암호화 진행 
     ``` await locals.session.set({ jwt: body.accessToken});```
  - 📑 **code**
    <details><summary>local.strategy.ts</summary>
    <div>

    ```typescript
    export class LocalStrategy extends PassportStrategy(Strategy, 'local') {
    constructor(private readonly authService: AuthService) {
    super({
      usernameField: 'id',
      userpasswordField: 'password',
     });
    }
    async validate(id: string, password: string): Promise<any> {
        const user = await this.authService.validateUser(id, password); 
        return user;
      }
    }
    ```
    </div>
    </details>

    <details><summary>auth.service.ts</summary>
    <div>

    ```typescript
    async validateUser(id: string, password: string): Promise<any> {
    const userFind = await this.userRepository.findUserById(id);
    if (!userFind) {
      return new ForbiddenException({
        statusCode: HttpStatus.FORBIDDEN,
        message: [`아이디가 존재하지 않습니다. 회원가입을 시작하세요!`],
        error: 'Forbidden',
      });
    }
    const matching = await bcrypt.compare(password, userFind.password);
    if (matching) {
      const { id } = userFind;
      return id;
    } else {
      return new ForbiddenException({
        statusCode: HttpStatus.FORBIDDEN,
        message: [`아이디 또는 비밀번호가 일치하지 않습니다.`],
        error: 'Forbidden',
       });
      }
    }
    async login(userId: string) {
    const user = await this.userRepository.findUserById(userId);
    console.log(user);
    const payload = { id: user.id, role: user.role };
    return {
      accessToken: this.jwtService.sign(payload),
      };
    }
    ```
    </div>
    </details>
    <details><summary>auth.controller.ts</summary>
    <div>

    ```typescript
    @UseGuards(LocalAuthGuard)
    @Post('login')
    async login(@Req() req, @Res() response: Response) {
     if (req.user instanceof Error) response.send(req.user);
     else {
       const token = await this.authService.login(req.user);
       response.send(token);
     }
    }
    ```
    </div>
    </details>
  - 📸 **What it looks like**
    <details><summary>Image</summary>
    <div>
     <img width="1280" alt="login" src="https://github.com/korone00/xsearch/assets/101866554/6fe6ace1-50a8-454a-b136-30a3ac8de1da">
    </div>
    </details>
  #### ✅ 사용자 profile
  - Client side에서는 `local-session`에 JWT가 존재할 경우, header 추가 후 request 전송 <br>
      ```if (token) {requestHeaders.set('Authorization', 'Bearer ' + token);}```
  - `@UseGuards(JwtAuthGuard)` ➡️ profile 함수 실행 전, Jwt-strategy로 JWT 검증
  - Jwt Authentication의 구조
     - `JwtAuthGuard`: `JwtStrategy` 실행
     - `JwtStrategy`: <br> 1. `request`에 담긴 JWT를 추출할 방법으로 `fromAuthHeaderAsBearerToken()`을 선택. <br> 2. 배포시 `expiration`은 고려대상이므로 false로 설정 <br> 3. JWT에 담긴 secret key를 검증할 `secret key`
     - `validate` 실행 <br>
        > Passport와 passport-jwt 라이브러리는 JwtStrategy의 세 단계로 토큰을 추출 및 검증하고, 이미 검증된 payload를 validate에 전달하기 때문에 별도의 validate 로직을 구현할 필요가 없다
     - request에 사용자 정보를 담아 반환
  - 📑 **code**
     <details><summary>jwt.strategy.ts</summary>
     <div>

     ```typescript
     export class JwtStrategy extends PassportStrategy(Strategy) {
     constructor(
     private readonly config: ConfigService,
     private readonly userRepository:UserRepository
     ) {
     super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: true, // 배포 시, false로 설정
      secretOrKey: config.get<String>('JWT_SECRET_KEY'), 
      });
     }
     async validate(payload: any) {
     const user= await this.userRepository.findUserById(payload.id);
     return user;
        }
     }
     ```
     </div>
     </details>
     <details><summary>auth.controller.ts</summary>
     <div>
 
     ```typescript
       @UseGuards(JwtAuthGuard)
       @Get('profile')
       userProfile(@Req() req) {
          return req.user;
       }
     ```
     </div>
     </details>
  - 📸 **What it looks like**
      <details><summary>Image</summary>
      <div>
       <img width="1280" alt="profile" src="https://github.com/korone00/xsearch/assets/101866554/62bb0327-9cf9-4a11-8a17-10800748d768">
      </div>
      </details>
  #### ✅ 사용자 목록
  - userlist API는 관리자 권한을 가진 사람만 접근 가능하므로 `@UseGuards(RoleGuard)`를 통해 role에 따른 접근 권한 구현
  - Role Authentication의 구조
     - `JwtAuthGuard` 실행 후 request에 user 정보 보유
     - `Roles`: `SetMetadata`를 이용한 custom decorator로, metadata내에 `roles` 키가 존재하고 그 값이 `admin`인 경우에만 컨트롤러 실행
     - `RoleGuard`: `canActivate`내의 `reflector` 메소드는 데코레이터로 저장한 메타데이터 내의 `role` 정보를 가져오고  user의 role 정보와 비교하여 `admin`이 맞는지 확인 후 `true` 또는 `false`의 결과를 반환
  - Pagination
    - `nestjs-paginate` 모듈의 라이브러리를 이용하여 pagination 구현
    - 데이터 정렬 순서, 최대 데이터 표시량 등을 설정
  - 📑 **code**
      <details><summary>roles.ts</summary>
      <div>

       ```typescript
       import {SetMetadata} from '@nestjs/common'
       export const Roles=(...args:string[])=>SetMetadata('roles',args);
       ```
      </div>
      </details>
    <details><summary>role.guard.ts</summary>
    <div>

    ```typescript
     export class RoleGuard implements CanActivate {
     constructor(private readonly reflector: Reflector) {}
     matchRoles(roles: string[], userRole: string) {
     return roles.some((role) => role === userRole);
     }
     canActivate(context: ExecutionContext): boolean {
     const roles = this.reflector.get<string[]>('roles', context.getHandler());
      if (!roles) {
      return true;
     }
     const request = context.switchToHttp().getRequest();
     const user = request.user;

     return this.matchRoles(roles, user.role);
        }
     }
    ```
    </div>
    </details>
    <details><summary>auth.service.ts</summary>
    <div>

    ```typescript
     public findAll(query: PaginateQuery): Promise<Paginated<User>> {
      return paginate(query, this.userRepository, {
      sortableColumns: ['id', 'name'],
         nullSort: 'last', 
      defaultSortBy: [['id', 'ASC']],
      searchableColumns: ['id', 'name', 'email'],
      select: ['id', 'name', 'email', 'phone', 'role'],
      filterableColumns: {}, 
      maxLimit: 5,
       });
     }
    ```
    </div>
    </details>
    <details><summary>auth.controller.ts</summary>
    <div>

    ```typescript
     @Roles('admin')
     @UseGuards(JwtAuthGuard, RoleGuard)
     @Get('users')
     public findAll(@Paginate() query: PaginateQuery): Promise<Paginated<User>>{
     return this.authService.findAll(query);
     }
    ```
    </div>
    </details>
  - 📸 **What it looks like** 
    <details><summary>Image</summary>
    <div>
    <img width="1280" alt="userlist" src="https://github.com/korone00/xsearch/assets/101866554/d5efa71a-fcbb-4e1a-b6b8-f8983843c09f">
    </div>
    </details>

  ## DB (화랑)
  ## 이미지 업로드 (문주)

# Engine 
  ## 📚 Load the dataset
- 인공지능 모델 학습을 위한 dataset 설정을 한다.
- 100개의 랜덤 카테고리 별 10장의 사진 총 1000장의 사진을 데이터셋으로 사용하였다.

## 🔧 Embedding pipeline
- 지정된 이미지를 인공지능 모델로 학습하기 위해서 Vectorize 작업을 시행한다.
- Vector화 된 정보를 ResNet 50 모델을 활용하여 Feature Extraction을 진행한다.
- Preprocessing이 완료된 데이터를 벡터 데이터베이스에 저장한다.

## 🔎 Search pipeline
- 사용자가 입력한 사진에 대해 임베딩 작업을 거친다.
- 벡터 DB에 저장된 데이터를 기반으로 임베딩된 벡터와 유사한 벡터를 [L2](https://github.com/korone00/xsearch/wiki/Technology#l2) 방식으로 검색한다.
