# Frontend (정웅, 가은)

# Backend
  ## 회원가입, 로그인, 로그아웃 (지윤, 문주)
  ### ✔️ TypeORM
  - 객체와 관계형 데이터베이스를 자동으로 연결하는 **TypeORM** 사용
  - DB를 생성하는 **`config`** , Table을 자동 생성하는 **`User Entity`** 생성
  - 구조
    - DB와 직접 연결되어 Entity에 대한 CRUD를 관리하는 **`UserRepository`**
    - **`Repository`** 로 실제 비즈니스 로직을 실현하는 **`UserService`와 `AuthService`**  
    - API 호출 시 **`Service`** 의 메소드로 요청을 처리하는 **`AuthController`**
  - 사용하려는 위치의 **`Module`** 에 class객체 등록
  #### ✅ 회원가입
  - `findOne()` 에 입력받은 ID를 받아 DB내의 사용자 정보를 검색하여 중복 회원 가입 방지
  - `bcrypt` 패키지로 입력받은 비밀번호 단방향 hashing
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

  
  ## DB (화랑)
  ## 이미지 업로드 (문주)

# Engine 
  ## search (민혁)