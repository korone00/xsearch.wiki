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
  - 사용하려는 위치의 **`Module`** 에 각각의 객체들과 `TypeOrmMoudle` 등록을 통해 **의존성 주입**
  ### ✔️ Passport authentication
  - Node JS의 **Passport** 라이브러리를 사용하여 API 호출 시, Passport는 PassportStrategy를 통해 유효성 검증을 진행
  - **`LocalAuthGuard`** 는 로그인 API, **`JwtAuthGuard`** 는 사용자 profile, 사용자 목록, 사용자 정보 수정 API 등, **`RoleAuthGuard`** 는 사용자 탈퇴, 사용자 목록 API에서 사용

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
    <img width="593" alt="register_result" src="https://github.com/korone00/xsearch/assets/101866554/a1af71b0-b76b-4b2b-9aba-c31cf30366dc">
    </div>
    </details>

  #### ✅ 로그인
  - login 함수 실행 전, `LocalAuthGuard`로 Id와 Password의 **유효성 검증**
  - 유효성 검사 성공 시, `JwtService` 객체로 Id와 role 정보를 포함한 **JWT 발행**
  - client side에서는 전달받은 JWT를 `local-session`에 저장하여 한번 더 암호화 진행 <br>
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
  #### ✅ 사용자 profile
  - Client side에서는 API 호출 전, request header에 JWT 토큰 추가
  - profile 함수 실행 전, `JwtAuthGuard`로 request로 전달 받은 **JWT 유효성 검증**
  - JWT 검증 성공 시, request에 사용자 정보를 담아 반환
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
      <img width="584" alt="profile_result" src="https://github.com/korone00/xsearch/assets/101866554/4905c6d4-52e0-4076-8e1c-6df2c221d3a6">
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
    <img width="581" alt="userlist_result" src="https://github.com/korone00/xsearch/assets/101866554/1645fce7-7adc-407f-ac2f-c665e28fadb3">
    </div>
    </details>

  ## DB (화랑)
## Postgresql 테이블:

위 이미지 파일을 참고하시면 이해하기 좋습니다.

- 📸 **Relational database for xsearch project**
  
    <details><summary>이미지 보기</summary>
    <div>
        <img width="1280" alt="user_entity" src="https://github.com/korone00/xsearch/tree/main/Relational database.png">
    </div>
    </details>

### 📄 `user.entity.ts`

이 파일은 사용자 정보를 저장하고 관리하기 위한 엔터티입니다.

<details><summary>user.entity.ts 코드 보기</summary>
<div>

```typescript
@Entity()
export class User extends BaseEntity {
  @ApiProperty({
    example: 'kangin',
    description: 'id',
    required: true,
  })
  @PrimaryColumn()
  id: string;

  @ApiProperty({
    example: '0219',
    description: 'pw',
    required: true,
  })
  @Column()
  password: string;

  @ApiProperty({
    example: '이강인',
    description: 'name',
    required: true,
  })
  @Column()
  name: string;

  @ApiProperty({
    example: 'kangin@gmail.com',
    description: 'email',
    required: true,
  })
  @Column()
  email: string;

  @ApiProperty({
    example: '010-5917-7550',
    description: 'phone',
    required: true,
  })
  @Column()
  phone: string;

  @ApiProperty({
    example: 'user',
    description: 'role',
    required: false,
  })
  @Column()
  role: string;
}
```

</div>
</details>

---

**필드:**

- **id (문자열, 주요키):** 사용자의 고유 식별자. 예: 'kangin'
- **password (문자열):** 사용자의 비밀번호. 예: '0219'
- **name (문자열):** 사용자 이름. 예: '이강인'
- **email (문자열):** 사용자의 이메일 주소. 예: 'kangin@gmail.com'
- **phone (문자열):** 사용자의 전화번호. 예: '010-5917-7550'
- **role (문자열):** 시스템 내 사용자의 역할. 예: 'admin'

---

### 📄 `historyData.entity.ts`

이 파일은 업로드된 이미지의 히스토리 데이터를 저장하고 관리하기 위한 엔터티입니다.

<details><summary>historyData.entity.ts 코드 보기</summary>
<div>

```typescript
@Entity()
export class historyData {
  @ApiProperty()
  @PrimaryGeneratedColumn()
  id: number;

  @ApiProperty()
  @ManyToOne(() => rawResponseData)
  @JoinColumn({ name: 'number' })
  number: number;

  @ApiProperty()
  @ManyToOne(() => User)
  @JoinColumn({ name: 'user_id' })
  user_id: string;

  @ApiProperty()
  @Column()
  modifiedFileName: string;

  @ApiProperty()
  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP' })
  uploadDate: Date;

  @ApiProperty({ type: [String] })
  @Column('simple-array')
  pred: string[];
}
```

</div>
</details>

---

**필드:**

- **id (정수, 주요키):** 고유 식별자.
- **number (정수, 외래키 > rawResponseData.id):** 관련 원시 응답 데이터.
- **user_id (문자열, 외래키 > User.id):** 관련 사용자.
- **modifiedFileName (문자열):** 수정된 파일 이름.
- **uploadDate (타임스탬프):** 업로드된 시각.
- **pred (문자열 배열):** 예측 값.

---

### 📄 `rawResponseData.entity.ts`

이 파일은 engine에서의 이미지 처리 결과의 데이터를 저장하고 관리하기 위한 엔터티입니다.

<details><summary>rawResponseData.entity.ts 코드 보기</summary>
<div>

```typescript
@Entity()
export class rawResponseData {
  @ApiProperty()
  @PrimaryGeneratedColumn()
  id: number;

  @ApiProperty()
  @Column()
  img_path: string;

  @ApiProperty({ type: [String] })
  @Column('simple-array')
  pred: string[];

  @ApiProperty({ type: [String] })
  @Column('simple-array')
  score: string[];
}
```

</div>
</details>

---

**필드:**

- **id (정수, 주요키):** 고유 식별자.
- **img_path (문자열):** 이미지 경로.
- **pred (문자열 배열):** 예측된 결과.
- **score (문자열 배열):** 예측 점수.

---

### 📄 `visitCount.entity.ts`

이 파일은 사용자의 방문 횟수를 저장하고 관리하기 위한 엔티티입니다.

<details><summary>visitCount.entity.ts 코드 보기</summary>
<div>

```typescript
@Entity('visitCount')
export class VisitCount {
  @ApiProperty()
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @ApiProperty()
  @ManyToOne(() => User)
  @JoinColumn({ name: 'user_id' })
  user: User;

  @ApiProperty()
  @Column('int')
  count: number;

  @ApiProperty()
  @Column({ type: 'timestamp' })
  uploadDate: Date;
}
```
---
</div>
</details>

---

**필드:**

- **id (문자열, 주요키):** 고유 식별자.
- **user_id (문자열, 외래키 > User.id):** User table에서 받은 id 외래키
- **count (정수):** 누적 방문 횟수.
- **uploadDate (타임스탬프):** 방문을 한 시각.

---

### 📄 `performanceMetrics.entity.ts`

이 파일은 시스템 성능 측정 데이터를 저장하고 관리하기 위한 엔티티입니다.

<details><summary>performanceMetrics.entity.ts 코드 보기</summary>
<div>

```typescript
@Entity('performanceMetrics')
export class PerformanceMetrics {
  @ApiProperty()
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @ApiProperty()
  @ManyToOne(() => User)
  @JoinColumn({ name: 'user_id' })
  user: User;

  @ApiProperty()
  @Column('int')
  elapsed_time: number;

  @ApiProperty()
  @Column('int')
  memory_usage: number;

  @ApiProperty()
  @Column('text')
  memo: string;
}
```

</div>
</details>

---

**필드:**

- **id (문자열, 주요키, 외래키 > User.id):** 고유 식별자 (사용자 ID와 동일).
- **elapsed_time (정수):** 소요된 시간, 밀리초로 표시될 수 있음.
- **memory_usage (정수):** 메모리 사용량, 바이트로 표시될 수 있음.
- **number (정수):** 설명 필드 또는 기타 정보.

---


  ## 이미지 업로드 (문주)

# Engine 
## Dataset
  ### 📚 Load the dataset
- 인공지능 모델 학습을 위한 dataset 설정을 한다.
- 100개의 랜덤 카테고리 별 10장의 사진 총 1000장의 사진을 데이터셋으로 사용하였다.
 
### 🔧 Embedding pipeline
- 지정된 이미지를 인공지능 모델로 학습하기 위해서 Vectorize 작업을 시행한다.
- Vector화 된 정보를 ResNet 50 모델을 활용하여 Feature Extraction을 진행한다.
- Preprocessing이 완료된 데이터를 벡터 데이터베이스에 저장한다.

## 🔎 search workflow
![제목 없는 다이어그램 drawio](https://github.com/korone00/xsearch/assets/108120508/57394140-56c2-4fb9-9a5e-ff6ed0743e61))
### ✅Preprocess image
### ✅Extract image feature vector through ResNet50
### ✅Caculate similarity between images


###  Search pipeline
- 사용자가 입력한 사진에 대해 임베딩 작업을 거친다.
- 벡터 DB에 저장된 데이터를 기반으로 임베딩된 벡터와 유사한 벡터를 [L2](https://github.com/korone00/xsearch/wiki/Technology#l2) 방식으로 검색한다.
