# Frontend
### ✅ 랜딩페이지
![image](https://github.com/korone00/xsearch/assets/122510627/5e178425-7a74-4b29-8536-718813d5245f)
+ "Get started" 버튼 혹은 "Login" 버튼 클릭 시, '/login' 경로로 이동
+ 개발에 사용된 기술들을 설명, 공식 웹사이트로의 링크를 통해 추가 정보 확인 가능
+ **📑 code**

	<details>
	<summary>routes/+page.svelte</summary>
	<div>

	<https://github.com/korone00/xsearch/blob/main/frontend/src/routes/%2Bpage.svelte>

	</div>
	</details> 

### ✅ 로그인
![login](https://github.com/korone00/xsearch/assets/132381239/2b37742e-1053-464a-8e8a-f3b1eff7ecf2)

+ `api.post()`함수로 인증을 위한 `POST` 요청,`auth/login` 엔드포인트로 id와 password를 보내고, 응답 대기
+ 로그인 성공 시, 세션 변수에 JWT(액세스 토큰)를 설정, 로그인 사용자를 인증된 상태로 유지
+ 로그인 후 `/home` 페이지로 리다이렉트, 사용자를 메인 페이지로 이동

+ **📑 code**

	<details>
	<summary> routes/(auth)/login/+page.server.ts </summary>    

	```javascript
	const logger = new Logger({ name: 'login' });

	export const load = async ({}) => {
		logger.debug(`load START`);
		logger.debug(`load END`);
	};

	export const actions: Actions = {
		login: async ({ request, locals, cookies }) => {
			const data = await request.formData();
			logger.debug(`actions login START`);
			const body = await api.post(
				'auth/login',
				{
					id: data.get('id'),
					password: data.get('password')
				},
				''
			);
			logger.debug(body);
			if (body.status == 403) {
				const message = body.response.message;
				logger.debug(message);
				return fail(body.status, { message, incorrect: true });
			}

			await locals.session.set({
				jwt: body.accessToken
			});

			throw redirect(302, '/home'); // main으로 redirect
		}
	}satisfies Actions;

	```
	</details>

	<details>
	<summary>routes/(auth)/login/+page.svelte</summary>

	<https://github.com/korone00/xsearch/blob/main/frontend/src/routes/(auth)/login/%2Bpage.svelte>

	</details>


### ✅ 홈

![image](https://github.com/korone00/xsearch/assets/115343409/a79014c8-2654-4308-9c1e-638cfaddf239)

* 로그인 성공 시 나오는 첫 홈화면이다. `/home` 경로로 라우팅이 되어있으며 Xsearch 웹서비스의 전반적인 개요, 서비스 내의 데이터 개요, 서비스 이용 과정, 인공지능 학습 모델 및 파라미터 등의 내용을 담고 있다. 

* 사이드바 또는 내비게이션 바를 통해 다른 페이지 화면으로 이동할 수 있으며 
* 서비스 소개 버튼을 통해 각기 다른 개요 내용을 볼 수 있다. 

* 인공지능 모델 설명은 논문 링크와 연동되게 하였고 svelte 프레임워크가 가지고 있는 장점을 활용하여 추가된 데이터에 따라 동기적으로 반영되게 한다. 


+ **📑 code**
   <details>
	<summary> routes/(app)/home/+page.svelte </summary>  

   <https://github.com/korone00/xsearch/blob/main/frontend/src/routes/(app)/home/%2Bpage.svelte>

   </details>


### ✅ 검색

![image](https://github.com/korone00/xsearch/assets/122510627/aaf03a46-d473-438d-b36b-065daf86403a)

+ 클라이언트로부터 전송된 데이터를 `formData` 객체로 변환하여 저장, `formData`를 통해 `file upload` 데이터 활용
+ `post` 함수를 사용하여 `'image/covers'` 엔드포인트에 `formData`와 `locals.session` 데이터를 전달
+ 정상적인 응답 데이터가 있을 경우, 해당 데이터를 `{ urls: imageUrls }` 형태로 클라이언트에게 반환<br>


+ **📑 code**

	<details>
	<summary> routes/(app)/search/+page.server.ts </summary>    

	```javascript
	const logger = new Logger({ name: 'search' });

	export const actions: Actions = {
		search: async ({ request, locals }) => {
			console.log('actions post called');

			const formData = await request.formData();
			const file = formData.get('file') as Blob;
			console.log('get formdata');

			const imageUrls = await post('image/covers', formData, locals.session).catch((error: any) => {
				logger.error('search catch error:', error);
				return fail(error.statusCode, { error: error.toString() });
			});
			console.log('imageUrls:', imageUrls);
			if (imageUrls.error) {
				logger.error(`search error:`, imageUrls.message);
				return fail(400, { error: imageUrls.message });
			}
			return { urls: imageUrls };
		}
	};

	```

	</details>

	<details>
	<summary>routes/(app)/search/+page.svelte</summary>

	<https://github.com/korone00/xsearch/blob/main/frontend/src/routes/(app)/search/%2Bpage.svelte>

	</details>

### ✅ 통계

![image](https://github.com/korone00/xsearch/assets/115343409/a4698c05-507b-4deb-a02b-4ba9240eab97)

- **`/statistics`** 페이지로 라우팅 및 웹 서비스 주간 방문자 수, 사용자 유입 경로, 새로 추가된 데이터 수, 가입자 수, 사용자 검색 기록 등 구현.
- 방문자 수: postgresDB에 저장된 방문자 수 데이터를 불러와 Area Chart와 표 형식으로 구현.
- 사용자 유입 경로: 웹사이트로의 사용자 유입 경로와 각 경로마다의 유입 수를 파이 차트와 표 형식으로 구현.
- 가입자 수: postgresDB에 저장된 가입자 수 데이터를 불러와 Area Chart 형식으로 구현.
- 사용자 검색 기록: 백엔드 **`auth module`** 을 통해 로그인한 유저의 정보를 확인 후 DB에 저장된 JSON파일을 파싱하여 사용자가 검색한 정보와 timestamp값을 표 형식으로 구현.

- **📑 code**

        > <details>
	<summary> routes/(app)/stastics/+page.svelte </summary>

	<https://github.com/korone00/xsearch/blob/main/frontend/src/routes/(app)/statistics/%2Bpage.svelte>

	</details>



# Backend

이해를 위한 backend의 diagram 구성도 입니다.
<img width="1280" alt="Relational_DB" src="https://github.com/korone00/xsearch/blob/main/readmeimgs/backend.png">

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
  ### ✔️ flow of Auth API
  <img src="https://github.com/korone00/xsearch/assets/101866554/d134d6a5-8c37-4450-90a8-2100e4bd1b7e" width=650 height=550>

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

    <img width="593" alt="register_result" src="https://github.com/korone00/xsearch/assets/101866554/a1af71b0-b76b-4b2b-9aba-c31cf30366dc">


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

     <img width="584" alt="profile_result" src="https://github.com/korone00/xsearch/assets/101866554/4905c6d4-52e0-4076-8e1c-6df2c221d3a6">

  #### ✅ 사용자 목록
  - userlist API는 관리자 권한을 가진 사람만 접근 가능하므로 `RoleGuard`를 통해 role에 따른 접근 권한 구현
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

    <img width="581" alt="userlist_result" src="https://github.com/korone00/xsearch/assets/101866554/1645fce7-7adc-407f-ac2f-c665e28fadb3">


## <img src="https://www.postgresql.org/media/img/about/press/elephant.png" width="20"> Postgresql 테이블:


위 이미지 파일을 참고하시면 이해하기 좋습니다.

- 📸 **Relational database for xsearch project**
  
<img width="1280" alt="Relational_DB" src="https://github.com/korone00/xsearch/blob/main/readmeimgs/relationalDB.png">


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


## ✔️ image upload API
 ### ✅minio.service.ts

- `MinioService`에서 upload할 파일이 올라갈 minio bucket을 가져온다.
- **multer module**을 통해 프론트엔드로 부터 백엔드로 받아온 파일을 minio querybucket에 저장한다.
- **axios**를 통해 imageurl를 플라스크로 보낸다.

 ### ✅minio.module.ts

- `minioModule`에서는 `configService`로 부터 minio access key, secret key, port, end_point 등을 받아온다.

 ### ✅minio.controller.ts

- `minioController`에서는 file data를 얻기 위해 파일을 엔진으로 보낸다.
- `rawDataService`에 filedata를 저장한다. 그리고 `getFileUrl`을 통해 file url를 얻는다. 
 ### swagger에서 사진 업로드 확인한 결과
- 사진 파일의 url을 리턴해준다. 

![image](https://github.com/korone00/xsearch/blob/main/readmeimgs/image%20upload%20in%20swagger.png)

# Engine 
 ## 📚 Dataset

### ✅ Load the dataset

- 유사 이미지 검색 기반이 되는 데이터셋 선정을 위해 비슷한 주제별 여러 장의 이미지가 포함되어 있는 데이터셋을 선정하였다.
- 100개의 랜덤 카테고리 별 10장의 사진 총 1000장의 사진을 데이터셋으로 사용하였다.
- 각 이미지는 고유한 UUID 식별자를 갖게 되며, 이 이미지 ID를 이용하여 이미지 식별을 진행한다.
- 이미지 스토리지인 MinIO에 저장하여 원본 이미지를 보존하도록 한다.

### ✅ Decoding

- 각각의 이미지를 유사 이미지 검색 거리를 구할 수 있도록 숫자로 수치화를 진행한다.
- Decoding 작업을 진행하여 원본 이미지를 R,G,B에 대한 수치를 0~255의 범위로 표현한다. 각 이미지 당 3개의 layer가 존재하며, 이미지의 한 픽셀은 최소 0에서 최대 255까지의 값을 가지게 된다.
- 예를 들어, 한 이미지의 동일한 위치에 있는 한 픽셀의 R, G, B 값이 모두 0이라면 검정색, 모두 255라면 흰색이다. 이러한 과정을 통해 이미지의 색깔을 결정한다.

### ✅ Resizing

- 이미지 데이터셋의 이미지들은 모두 이미지의 크기가 다르기 때문에, 이미지를 모두 같은 크기로 맞춰주는 resizing 작업이 필요하다. 
- 이는 Deep learning 모델인 ResNet 모델에 이미지를 input값으로 사용하기 위해서는 input size 및 형태가 동일해야 되기 때문에 모델을 사용하기 전 전처리 과정을 거친다.
- 본 과정에서 모든 이미지를 224 x 224의 크기로 맞춰주는 작업을 진행하였고, 이에 따라 input size는 (224,224,4)의 shape으로 통일되었다.

### ✅ ResNet50

- 전처리 과정을 거친 이미지의 feature vector을 추출하기 위해 딥러닝 모델로 ResNet50 모델을 사용하였다. 
- ResNet50은 50개의 layer로 구성되어 있어 더욱 복잡한 패턴과 특징을 파악할 수 있고, Residual block을 통해 입력의 일부를 layer을 건너뛰고 더 깊은 layer로 이동시켜 layer가 깊어질수록 학습이 오히려 안되는 문제를 해결할 수 있다.
- 사용한 ResNet50은 이미 ImageNet으로 사전훈련된 가중치를 불러온 모델을 사용하였으며, 추가적인 전이학습 없이도 이미지의 가장 일반적이고 잘 드러낼 수 있는 특징 벡터를 뽑을 수 있었다.
- 최종 output node는 1024개로, 우리는 이를 이미지의 특징을 담고 있는 1024개의 피처 벡터로 사용하였다.

### ✅ Store in MilvusDB

- milvusdb에 앞서 ResNet을 통해 추출한 이미지의 벡터와 이미지의 id를 함께 저장하였다.
- milvusdb는 벡터 데이터베이스 만큼, 벡터와 벡터 사이의 거리를 계산할 수 있는 search() 함수 또한 함께 제공하여 추후 벡터 간 거리 계산 시 milvusdb에서 제공하는 이 함수를 사용하여 벡터 간 거리를 계산하였다.



## 🔎 search workflow
![제목 없는 다이어그램 drawio](https://github.com/korone00/xsearch/assets/108120508/57394140-56c2-4fb9-9a5e-ff6ed0743e61)
  
### ✅ Preprocess image

- user에게서 query image를 받게 된다면, 우선 이 이미지에 대해 전처리 과정을 진행해야 된다.
- 앞서 전체 데이터셋에서 진행한 과정과 동일하게 decoding, resizing 과정을 거쳐 ResNet 모델에 input shape과 동일한 image shape을 만든다.

### ✅ Extract image feature vector through ResNet50

- ResNet50을 이용하여 이미지의 특징을 담고 있는 이미지 벡터를 추출한다.
- 각 이미지는 224 x 224 x 3, 150,528 개의 픽셀 값을 가지고 있었지만, 50개의 layer로 구성되어 있는 ResNet50을 거치게 되면 최종 output node 개수인 1024개의 image feature vector를 얻게 된다.

### ✅ Caculate similarity between images

- query image에 대한 feature vector는 milvusdb에 저장되어 있는 데이터셋의 feature vector 간의 거리를 구하는 과정을 통해 유사도 검색을 진행한다.
- 1 : n 구조로 하나의 query image는 모든 데이터셋의 feature vector와의 거리 계산을 거치게 되며, 특정 숫자로 설정한 수 ( 5 ) 만큼 거리가 가장 가까운 이미지 벡터에 대한 이미지 id를 반환한다.
- 거리를 구하는 공식은 Euclidean 거리 공식을 사용한다.
#### 1 dimensions

직선 상의 두 점 사이의 거리를 구할 수 있다.

<img src="https://github.com/korone00/xsearch/assets/132381239/0443df22-94ff-4806-949e-f89d5e8e9880"  width="450" height="135"/>   

#### 2 dimensions

2차원 좌표 평면 위의 두 점 사이 거리를 구할 수 있다.

<img src="https://github.com/korone00/xsearch/assets/132381239/c3928fc9-8938-4f5f-b338-d45e4a8d3385"  width="760" height="135"/>   

#### n dimensions

n차원 좌표 공간 속의 두 점 사이의 거리를 구할 수 있다.    

우리는 1024차원의 벡터를 사용하기 때문에 1024차원 공간 속의 두 점 사이의 거리를 통해 유사도를 계산할 수 있다.

<img src="https://github.com/korone00/xsearch/assets/132381239/70e032e7-7bcf-45d7-aaa3-14417d2a3b46"  width="760" height="135"/>   

---

<img src="https://github.com/korone00/xsearch/assets/132381239/33e15123-665a-4110-938a-5608a51e25df"  width="400" height="400"/>

쉽게 말해 1024차원에 위치한 어떤 이미지 벡터와 또 다른 이미지 벡터 사이의 거리를 L2 norm을 활용해 구하는 것이다. 그리고 거리가 가까울수록 비슷한 위치에 위치한다는 의미이므로 유사한 이미지라고 할 수 있다.

- 각 이미지당 1024차원으로 되어있는 벡터 간의 거리를 위의 공식을 사용하여 계산한다.
- 계산 결과가 0에 가까울수록 거리가 가깝다고 판단한다.


 ## 📄 code architecture
### ✅ `main.py`
* main.py 에서는 엔진을 초기 세팅하고, flask 서버 설정을 통해 백엔드와 통신을 할 수 있도록 한다. 엔진에서 가장 중점으로 실행되는 코드 파일이며, 백엔드에서 요청이 들어올 경우, 그에 맞는 작업을 수행하여 처리한다.
* 다음 코드는 app이라는 Flask 변수를 생성하고, swagger api를 처리 및 엔드포인트 설정에 관한 코드이다.
```Python
app = Flask(__name__)
api = Api(app, version='1.0', title='XSearch Engine API', description='An API for performing image similarity search with XSearch Engine')
#endpoint setting
search = Namespace(name='search', description='Search similar image from milvus DB')
api.add_namespace(search)
``` 
* 엔진으로 요청이 들어오면, request json에 포함된 minIO 아이디의 이미지를 내부 폴더에 저장하여 이미지 유사도 검색을 수행한다. 
* 모든 search 과정이 완료되면, 내부 폴더에 저장된 모든 이미지를 삭제한다.
```Python
#search route
@search.route('', methods=['POST'])
class Search(Resource):
    @search.expect(photo_model)
    def post(self):
        # Get the JSON data sent by the client
        data = request.get_json()
        
        #get query image path, get collection_name
        file_name = data.get('filename')
        img_path = data.get('img_path') 
        
        #search
        result = milvus_client.search(img_path) #json_data    
        
        #remove files in results
        folder_path = './results/*'
        files = glob(folder_path)
        for f in files:
            os.remove(f)
            
        # Return the search results as JSON
        return jsonify(result)
    
```
* .env 파일에 환경 변수로 저장된 flask host 및 port 정보를 불러와 그에 맞게 flask 서버를 작동시킨다.
``` Python
if __name__ == '__main__':
    FLASK_HOST = str(os.getenv('FLASK_HOST'))
    FLASK_PORT = int(os.getenv('FLASK_PORT'))
    app.run(host = FLASK_HOST, port = FLASK_PORT , debug=True)
```

### ✅ `dataset.py`
* 엔진을 처음 작동시킬 때, 이후 사용할 데이터를 사전 준비하여 엔진이 정상적으로 작동될 수 있도록 한다.
* 데이터는 csv에 저장된 이미지 데이터 경로, 카테고리, minio id를 이용하여 저장하였다.
* minio id는 다음과 같은 방식으로 생성하여 저장하였다. 랜덤으로 생성된 uuid에 숫자로 id가 시작할 경우를 방지하기 위해 'a'를 추가하였으며, '-'를 '_'로 변환하여 관련 에러를 해결하였다.
```Python
def create_csv():
    input_path = os.path.join(folder_name, input_csv)
    output_path = os.path.join(folder_name, temp_csv)
    
    if os.path.exists(output_path):
        return output_path
    
    with open(input_path, 'r') as input_file, open(output_path, 'w', newline='') as output_file:
        reader = csv.reader(input_file)
        writer = csv.writer(output_file)

        # 첫 줄(헤더)에 새로운 열 이름 추가
        headers = next(reader)
        headers.append('minio_id')
        
        writer.writerow(headers)

        # 각 줄에 랜덤 값을 추가
        for row in reader:
            minio_id = 'a' + str(uuid.uuid4()).replace('-','_')
            row.append(minio_id)
            writer.writerow(row)
    
    return output_path
```
* 다음은 데이터 파일을 내부 폴더에 저장 후, s3 bucket인 MinIO에 새로 생성한 id와 함께 이미지를 저장하는 코드이다. 지정한 버킷이 존재하지 않을 경우에만 이미지를 minIO에 저장하는 과정이 진행되며, 이미지 경로, 카테고리, id가 함께 저장된다.
```Python
#insert imgs to minio
try:
    minio_client = MinioHelper()
    csv_path = os.path.join(abspath , collection_name, "output.csv").replace('\\','/')
    #if bucket exists, then pass upload
    if not minio_client.client.bucket_exists(bucket_name):
        minio_client.set_bucket(bucket_name)
        for img_path, category, minio_id in get_minio_id(csv_path):
            minio_client.process_image(img_path=img_path, category=category, minio_id=minio_id)
            print("image load to min.io successfully!")
    else:
        minio_client.set_bucket(bucket_name)
        print(f"{minio_client.bucket_name} already exists")

    if not minio_client.client.bucket_exists(query_bucket_name):
        minio_client.set_query_bucket(query_bucket_name)
        print(f"{minio_client.query_bucket_name} already exists")

except Exception as e:
        print(f"Error: {e}")
```
* 이후, 만약 milvus collection 또한 존재하지 않는다면, collection을 새로 생성하여 내부 폴더에 저장된 이미지를 이용해 벡터로 변환한 후, 저장하는 작업이 진행된다. 이에 대해서는 이후 'milvusHelper.py'에서 자세히 설명할 예정이다.

### ✅ `minioHelper.py`
* minio 접속과 관련한 모든 프로세스를 정리한 Minio 클래스 코드이다.
* 처음 Minio 접속 설정부터 버킷을 세팅하고 이미지 삽입 및 이미지 id를 통한 이미지 반환과 관련된 함수가 포함되어 있다. 
* 다음은 처음 엔진을 초기화할 내부 폴더에 저장된 이미지들을 minIO 버킷에 저장되는 과정에 관한 코드이다. 성공적으로 이미지를 로드할 때마다, 결과에 관한 object name과 etag를 출력하며, 코드 실행 중 에러가 발생하면 에러 메세지를 출력한다.
```Python
    def process_image(self, img_path, minio_id, category):
        try:
            meta_data = {"category": category}
            result = self.client.fput_object(
                self.bucket_name, minio_id, img_path, metadata=meta_data
            )

            print(
                "created {0} object; etag: {1}".format(
                    result.object_name, result.etag
                ),
            )

        except S3Error as err:
            print(err)


```
* milvus에서 가장 높은 유사도를 갖는 이미지의 id를 받은 후, 그 이미지 id에 대한 url을 반환하는 코드이다. 이 url은 프론트엔드에서 이미지를 띄우는 과정에서 필요하기 때문에 url로 변환하는 과정 또한 minio 클래스 함수로 속해있다.
```Python3
    def get_url(self, minio_id): #minio id 이용해서 이미지 찾기 -> url 찾기 -> url로 milvus에서 이미지로 만들어서 디코딩 -> search -> minio id 반환
        #milvus에 저장되는 id를 minio id로 저장
        try:
            data_url = self.client.presigned_get_object(self.bucket_name, minio_id, expires=timedelta(hours=1))
            
            return data_url
                
        except S3Error as err:
            print(f"error: {err}")
```


### ✅ `milvusHelper.py`
* milvus db 접속과 관련한 모든 프로세스를 정리한 milvus 클래스 코드이다.
* 처음 milvus 연결부터 milvus에 지정한 collection이 있는지를 확인 및 세팅하며, 이미지 벡터 정보를 삽입하여 유사도 검색까지 milvus 클래스에 포함되어 있다. 
* 핵심 함수 중 하나인 insert 함수이다. 이미지를 이미지 벡터로 변환하여 milvus vector database에 저장하는 프로세스에 관한 코드로 이루어져있다. 파이프라인으로 여러 함수가 연속적으로 데이터를 처리한다.
* 이미지를 self.load_path 함수를 통해 yield 메서드를 사용하여 반복 가능한 데이터셋으로 만든다. 그 후 map 을 통해 이미지를 r,g,b 3개의 layer로 구성되어 있는 데이터로 디코딩을 거친 후, model ResNet50을 이용하여 이미지를 벡터로 임베딩한다.
* 임베딩한 데이터를 minio id와 함께 milvus db에 저장한다.
```Python
 def insert(self, insert_src):
    #insert image vector to milvusDB
        p_embed = (
            pipe.input('src')
                .flat_map('src', ('img_path','minio_id'), self.load_image_path) #반복 가능한 객체 출력 가능
                .map('img_path', 'img', ops.image_decode.cv2_rgb()) # cv2('rgb') : local
                .map('img', 'vec', ops.image_embedding.timm(model_name=self.MODEL_NAME))
        )
        
        p_insert = (
            p_embed.map(('minio_id','vec'), 'mr', ops.ann_insert.milvus_client(
                        host=self.MILVUS_HOST,
                        port=self.MILVUS_PORT,
                        collection_name=self.collection_name
                        ))
            .output('mr')
        )
        
        p_insert(insert_src)
```
* search 함수 또한 데이터 임베딩 과정은 insert 함수에서의 임베딩 과정과 동일하다.
* ann_search.milvus_client 함수를 통해 임베딩한 이미지 벡터를 함수 매개변수로 넣어 최종 유사도 검색 결과를 반환한다.
* 결과 중 이미지 id에 해당하는 'pred'와 유사도 점수가 나타나있는 'score'를 최종 json 파일로 만들어 response data로 request에 대한 응답을 처리한다.
```Python
def search(self, img_path):
        p_embed = (
            pipe.input('src')
                .flat_map('src', 'img_path', self.load_image_path)
                .map('img_path', 'img', ops.image_decode.cv2_rgb()) # cv2('rgb') : local
                .map('img', 'vec', ops.image_embedding.timm(model_name=self.MODEL_NAME))
        )
        
        p_search_pre = (
            p_embed.map('vec', ('search_res'), ops.ann_search.milvus_client(
                        host=self.MILVUS_HOST, port=self.MILVUS_PORT, limit=self.TOP_K,
                        collection_name=self.collection_name))
                    .map('search_res', ('pred'), lambda x: [str(y[0]) for y in x])
                    .map('search_res', ('score'), lambda x: [str(y[1]) for y in x])
        )
        
        p_search = p_search_pre.output('img_path', 'pred', 'score')
        
        dc = p_search(img_path)
        json_data = dc.get_dict()
        
       
        return json_data
```



