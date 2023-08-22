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
## Minio Storage

NestJS 및 MinIO를 사용하여 이미지를 업로드하고 처리하는 서비스입니다.

## 패키지 설명

- **@nestjs/common, @nestjs/config**: NestJS의 핵심 패키지입니다. Config 패키지는 환경 설정을 관리합니다.
- **minio**: MinIO 클라이언트 라이브러리로, MinIO 서버와의 통신을 지원합니다.
- **axios**: HTTP 요청을 보내기 위한 Promise 기반의 클라이언트입니다.

## 기능 설명

### 📄 MinioService

- **uploadFile**: 이미지 파일을 MinIO에 업로드하고, 해당 이미지의 사전 서명된 URL을 반환합니다.
- **getFileUrl**: 지정된 파일 이름의 사전 서명된 URL을 반환합니다.
- **deleteFile**: 지정된 파일 이름의 MinIO에서의 파일을 삭제합니다.

<details><summary>minio.service.ts 코드 보기</summary>
<div>

```typescript
import { Injectable, Inject } from '@nestjs/common';
import * as Minio from 'minio';
import { ConfigService } from '@nestjs/config';
import axios from 'axios';
import { rawResponseData } from '../users/entities/fileresponsedto.entity';

@Injectable()
export class MinioService {
  private imageBucket: string;
  private queryBucket: string;

  constructor(
    private readonly configService: ConfigService,
    @Inject('MINIO') private minioClient: Minio.Client,
  ) {
    this.imageBucket = configService.get<string>('MINIO_IMAGE_BUCKET');
    this.queryBucket = configService.get<string>('MINIO_QUERY_BUCKET');
  }

  async uploadFile(file: Express.Multer.File): Promise<rawResponseData> {
    const fileName = `${Date.now()}-${file.originalname}`;
    const SERVER_ADDRESS = this.configService.get<string>('SERVER_ADDRESS');

    // save this image to minio queryBucket
    await this.minioClient.putObject(this.queryBucket, fileName, file.buffer);

    // Get URL for uploaded image
    const imageUrl = await this.minioClient.presignedUrl(
      'GET',
      this.queryBucket,
      fileName,
      24 * 60 * 60,
    );

    const response = await axios.post(`http://${SERVER_ADDRESS}:5000/search`, {
      filename: '',
      collection_name: 'reverse_image_search',
      img_path: imageUrl,
      category: '',
    });

    const responseData = response.data;

    return responseData;
  }

  async getFileUrl(fileName: string) {
    return await this.minioClient.presignedUrl(
      'GET',
      this.imageBucket,
      fileName,
      24 * 60 * 60,
    );
  }

  async deleteFile(fileName: string) {
    await this.minioClient.removeObject(this.queryBucket, fileName);
  }
}
```

</div>
</details>

### 📄 MinioController

- **uploadBookCover**: 이미지를 MinIO에 업로드하고, 유사한 이미지의 URL을 반환합니다.
- **getBookCover**: 파일 데이터를 기반으로 유사한 이미지의 URL을 반환합니다.
- **deleteBookCover**: 지정된 파일 이름의 이미지를 삭제합니다.
- **geturl**: 지정된 파일 이름의 이미지 URL을 반환합니다.

<details><summary>minio.module.ts 코드 보기</summary>
<div>

```typescript
import {
  Controller,
  Get,
  Post,
  Param,
  Delete,
  UploadedFile,
  UseInterceptors,
  Body,
  UseGuards,
} from '@nestjs/common';
import { FileInterceptor } from '@nestjs/platform-express';
import { MinioService } from './minio.service';
import { ApiBearerAuth, ApiBody, ApiConsumes, ApiParam } from '@nestjs/swagger';
import { rawResponseData } from '../users/entities/fileresponsedto.entity';
import { RawResponseDataService } from './rawresponsedata.service';
import { JwtAuthGuard } from '../auth/jwt-auth.guard';

@Controller('image')
export class MinioController {
  constructor(
    private readonly minioService: MinioService,
    private readonly rawDataService: RawResponseDataService,
  ) {}

  @UseGuards(JwtAuthGuard)
  @Post('covers')
  @ApiBearerAuth('access-token')
  @UseInterceptors(FileInterceptor('file'))
  @ApiConsumes('multipart/form-data')
  @ApiBody({
    schema: {
      type: 'object',
      properties: {
        file: {
          type: 'string',
          format: 'binary',
        },
      },
    },
  })
  async uploadBookCover(@UploadedFile() file: Express.Multer.File) {
    console.log('image/covers endpoint hit!');
    console.log(file);

    // Save the image to minio and put it into engine to get raw data
    const filedata: rawResponseData = await this.minioService.uploadFile(file);

    // save the raw data to postgresql
    await this.rawDataService.saveData(filedata);

    // Get a presigned URL for a similar image and return it
    const fileurl = this.getBookCover(filedata);
    console.log(fileurl);
    return fileurl;
  }

  @Post('data')
  @ApiBody({ type: rawResponseData, description: 'File data' })
  async getBookCover(@Body() fileData: rawResponseData): Promise<string[]> {
    await this.rawDataService.saveData(fileData);
    const predictions = fileData.pred.map(async (predName: string) => {
      // const convertedName = predName.replace(/_/g, '-') + '.jpeg';
      return await this.minioService.getFileUrl(predName);
    });
    return await Promise.all(predictions);
  }

  @Delete('covers/:fileName')
  @ApiParam({
    name: 'fileName',
    required: true,
    description: 'The name of the file',
  })
  async deleteBookCover(@Param('fileName') fileName: string) {
    await this.minioService.deleteFile(fileName);
    return fileName;
  }

  @Post('cevers/geturl')
  @ApiParam({
    name: 'fillname',
  })
  async geturl(@Param('fileName') fileName: string) {
    const link = await this.minioService.getFileUrl(fileName);
    return link;
  }
}

```

</div>
</details>

## ⚙️ 설정

MinIO와의 연동 및 다른 설정 값들은 `.env` 파일 또는 환경 변수를 통해 관리됩니다. 설정 값에는 `MINIO_ENDPOINT`, `MINIO_PORT`, `MINIO_USE_SSL`, `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY` 등이 포함됩니다.

<details><summary>minio.module.ts 코드 보기</summary>
<div>

```typescript
import { Module, Global } from '@nestjs/common';
import { MinioService } from './minio.service';
import { MinioController } from './minio.controller';
import { Client, ClientOptions } from 'minio';
import { Provider } from '@nestjs/common/interfaces';
import { ConfigService } from '@nestjs/config';
import { RawResponseDataService } from './rawresponsedata.service';
import { TypeOrmModule } from '@nestjs/typeorm';
import { rawResponseData } from 'src/users/entities/fileresponsedto.entity';
import { HistoryDataService } from './searchistory.serveice';
import { historyData } from 'src/users/entities/history.entity';

@Global()
@Module({
  imports: [
    TypeOrmModule.forFeature([rawResponseData]),
    TypeOrmModule.forFeature([historyData]),
  ],
  providers: [
    {
      provide: 'MINIO',
      useFactory: (configService: ConfigService) => {
        const minioClientOptions: ClientOptions = {
          endPoint: configService.get<string>('MINIO_ENDPOINT'),
          port: Number(configService.get<string>('MINIO_PORT')),
          useSSL: configService.get<string>('MINIO_USE_SSL') === 'true',
          accessKey: configService.get<string>('MINIO_ACCESS_KEY'),
          secretKey: configService.get<string>('MINIO_SECRET_KEY'),
        };
        
        return new Client(minioClientOptions);
      },
      inject: [ConfigService],
    },
    MinioService,
    RawResponseDataService,
    HistoryDataService
  ],
  controllers: [MinioController],
  exports: [MinioService],
})
export class MinioModule {}

```

</div>
</details>

## 사용 방법

1. 이미지 업로드: POST 요청을 `/image/covers` 엔드포인트로 보냅니다. 요청 본문에는 업로드할 파일이 포함되어야 합니다.
2. 이미지 삭제: DELETE 요청을 `/image/covers/{fileName}` 엔드포인트로 보냅니다.
3. 이미지 URL 가져오기: POST 요청을 `/image/covers/geturl` 엔드포인트로 보냅니다.

---

### Minio 버킷의 효율적인 사용(버킷이 2개인 이유)

데이터 관리는 어떤 시스템에서나 중요한 부분입니다. 특히 클라우드 스토리지와 같은 환경에서는 데이터를 효율적으로 구성하고 관리하는 것이 중요합니다. 우리의 `minio.service.ts`에서는 Minio 스토리지에서 두 개의 별도의 버킷을 사용하여 데이터를 관리하는 전략을 채택했습니다.

1. **이미지 저장 버킷 (`imageBucket`)**:
    - 이 버킷은 직접적인 이미지 파일을 저장하는 데 사용됩니다.
    - 고해상도 이미지나 원본 파일 등, 사용자가 업로드한 원본 이미지 데이터를 안전하게 보관하기 위한 목적으로 사용됩니다.
    - 위 데이터는 추후 다양한 용도(이미지 분류, 저작권 검사, 생산 물품 오류 감지 등등)에 사용될 가능성이 있습니다.

2. **이미지 URL 조회 버킷 (`queryBucket`)**:
    - 이 버킷은 이미지에 대한 접근 URL을 제공하는 데 사용됩니다.
    - URL은 외부 시스템과의 통신이나 사용자에게 이미지를 제공할 때 사용되며, 짧은 시간 동안만 유효한 사전 서명된 URL을 생성하여 제공합니다.
    - 이러한 접근 방식은 보안을 강화하고, 불필요한 데이터 노출을 최소화하는 데 도움이 된다.

이 두 버킷을 분리함으로써, 우리는 이미지 데이터의 저장과 조회를 명확하게 분리할 수 있게 되었습니다. 또한 이미지 데이터를 직접 주고 받는 형식이 아닌 유효시간이 있는 URL을 받음으로서 민감한 데이터의 보안을 강화하고 주고받는 데이터의 크기를 효율적으로 줄일 수 있습니다. 또한 데이터의 조작이나 변경 없이 원본 이미지를 안전하게 보관할 수 있다는 장점을 제공합니다. 또한, 이러한 구조는 시스템의 확장성과 유지 보수성을 높이는 데도 큰 도움을 줍니다.

--- 
# Image search(소현,민혁)

## Embedding
## ResNet 50
## L2

# Statistic(가은)