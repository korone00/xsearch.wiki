# CI/CD

## Docker   
Docker는 컨테이너 기반의 가상화 플랫폼으로, 애플리케이션과 그에 필요한 환경(종속성, 라이브러리 등)을 모두 포함한 독립된 컨테이너로 소프트웨어를 패키징하는 데 사용된다. 이를 통해 개발, 배포, 실행 과정에서 일관성이 유지되어 원활한 작업이 가능하다.

## GitHub Actions   
GitHub Actions는 GitHub에서 제공하는 CI/CD (Continuous Integration/Continuous Deployment) 및 공동 개발 워크플로우 자동화 도구이다. GitHub Actions를 사용하면 깃허브 저장소에서 소프트웨어 개발 관련 작업의 빌드, 테스트, 배포, 릴리스 등 다양한 과정을 자동화하고 관리할 수 있다.

# Authentication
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

# Minio Storage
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
# Image search

## Embedding

이미지 벡터 임베딩(Embedding)은 이미지를 고차원의 원시 데이터(픽셀 값)에서 저차원의 연속 벡터 표현으로 변환하는 과정을 말한다. 이 연속 벡터 표현은 이미지의 특징, 패턴, 및 컨텍스트 정보를 포착하며, 이러한 정보를 기반으로 비슷한 이미지를 찾거나 이미지 분류 작업을 수행하는데 도움을 준다. 

1. 특징 추출: 이미지에서 고수준의 특징을 추출하기 위해, ResNet-50모델을 사용했다. 이를 통해 사용해 이미지의 특징을 인코딩하고 추상화한다.

2. 축소 및 인코딩: 추출된 특징들은 필요한 경우 차원 축소(예: PCA, t-SNE)를 통해 적은 차원의 벡터 표현으로 압축된다. 이런 압축이 적용되면, 모델의 계산 효율성이 향상되고 저장 공간이 절약된다.

3. 벡터 생성: 마지막으로, 이미지의 특징을 나타내는 저차원 벡터가 생성된다. 이 벡터는 Milvus DB에 저장이 되고, 새로운 이미지 임베딩 벡터가 들어왔을 때 벡터 간의 거리를 계산해 가장 가까운 이미지를 찾을 수 있도록 한다.

## ResNet50
![resnet architecture](https://github.com/korone00/xsearch/assets/108120508/c7fd4381-0b5d-43da-8fe7-c6c606ab074f)
ResNet-50은 Residual Network를 의미하며, 이는 딥러닝 알고리즘에서 깊고 매우 정확한 이미지 인식을 위한 컨볼루션 신경망(CNN) 구조 중 하나이다. ResNet-50은 50개의 레이어를 가진 ResNet 구조이다. 특징은 다음과 같다.
![bottleneck](https://github.com/korone00/xsearch/assets/108120508/976390ee-8b78-420b-ab73-02d714e763e0)
* 잔여 학습(Residual Learning): ResNet은 잔여 학습이라는 개념을 사용하여 역전파(Backpropagation) 시 기울기의 소실 문제를 완화한다. 신경망의 Residual Block에서는 layer를 통과한 값에 기존 Input값을 더해주며 최종 output 값을 정하게 된다. 이는 계속해서 output값이 layer 통과 문제로 인해 오히려 부정확한 값이 나올 수 있다는 점을 방지하며, layer를 많이 쌓아도 성능이 좋게 나오게끔 도와준다. resnet architecture에서 볼 수 있듯이, 일반 convolution layer와 Residual block이 번갈아 나오며, convolution layer에서는 layer를 통과한 output값을 그대로 사용하지만, id block에서는 output값에 이전 input값을 더하는 과정이 추가된다.

* 높은 성능: ResNet-50은 ImageNet 등의 대규모 이미지 인식 벤치마크에서 높은 성능을 보여주어 딥러닝 커뮤니티에서 널리 사용되고 있다. 여러 인공 지능 및 종단간 학습(Task-specific) 애플리케이션에서 높은 정확도를 제공한다.

* 전이 학습(Transfer Learning) 적용: ResNet-50는 ImageNet과 같은 대규모 데이터셋에서 훈련된 가중치(weights)를 전이 학습(Transfer Learning)을 통해 다른 이미지 분류 작업에 활용할 수 있다. 이를 통해 작은 데이터셋이 있는 작업에서도 높은 성능을 보이며, 기존 일반 학습보다 학습 시간이 단축시킬 수 있다. ImageNet을 통해 학습시킨 가중치는 일반적인 사진들의 특징을 매우 잘 나타내는 값들로 설정이 되었으며, 이는 일반적인 이미지 및 제조 산업 제품 이미지의 일반적인 특징을 잘 나타낼 수 있는 벡터를 추출할 수 있도록 한다.

## L2

`L2`는 보통 유클리디안 거리(Euclidean Distance) 또는 `L2 Distance`라고 불리우며, 두 점 사이의 거리를 계산할 때 사용하는 가장 일반적인 방법이다.
`L2` 거리의 계산 방법은 두 점 사이의 각각의 차원에서 좌표의 차이를 구한 다음, 그 차이의 제곱을 합한 후 마지막으로 제곱근을 취하는 것이다. 이를 수식으로 나타내면 다음과 같다.

![image](https://github.com/korone00/xsearch/assets/132381239/0ef05efc-8871-4d6d-ab31-e253cfd9b65b)
![image](https://github.com/korone00/xsearch/assets/132381239/1e72d9ae-ebb3-4c37-84df-9f591704c6d6)

이 식에서 p, q는 각각 n차원 벡터이다.
이미지 벡터 임베딩에서, L2 거리를 사용하여 이미지간의 유사성을 평가하고 검색할 수 있다. 이를 활용해 사용자가 입력한 사진과 유사한 사진을 검색하고 결과값을 반환할 수 있다.

# MilvusDB
## 소개
`MilvusDB`는 오픈소스 벡터 데이터 관리 플랫폼으로, 벡터 검색 엔진으로 설계되어 대량의 벡터 데이터를 효율적으로 저장, 검색, 및 관리할 수 있다. 데이터 유형 중 벡터 데이터만을 중점으로 다루는 데이터베이스로 벡터의 특징을 활용한 다양한 기능들을 제공한다. 벡터 데이터는 특정 id와 함께 저장되며 id는 저장할 시 특정 값으로 지정할 수 있다. `MilvusDB`는 엔진의 핵심 기능인 유사 이미지 찾기를 구현하는 데에 가장 중심이 되는 오픈소스이다.
 
## 특징
milvusDB의 특징은 다음과 같다.
* 확장성: `Milvus`는 수십 억 개의 벡터를 쉽게 저장하고 검색할 수 있도록 설계되었으며, 속도 또한 매우 빠른 축에 속한다.
* 유연한 검색: 다양한 거리 척도(예: 유클리디안 거리, 코사인 유사도 등)를 지원하여 사용자의 요구에 맞게 벡터 검색을 쉽게 조정 가능하다.
* 실시간 검색 지원: 새로운 벡터 데이터를 동적으로 추가하면서 동시에 빠르게 검색할 수 있다.
* 플러그인 아키텍처: 다양한 벡터 인덱싱 알고리즘을 통해 최적의 성능 및 저장 효율을 달성 가능하다.
* 다양한 응용 분야: 이미지 및 비디오 인식, 음성 검색, 텍스트 검색, 추천 시스템 등과 같은 다양한 응용 분야에서 벡터 검색 및 분석 요구사항을 지원한다.

## 사용 기능
* towhee 라이브러리 
> * 딥러닝 및 데이터 처리 파이프라인을 쉽게 구축하고 실행할 수 있는 오픈 소스 프레임워크이다.
> * `Towhee`는 사용자가 복잡한 연산 및 데이터 처리 작업을 추상화된 컴포넌트와 함께 손쉽게 구성할 수 있도록 설계되었다.
> * `towhee` 라이브러리를 이용하여 이미지 디코딩 및 벡터 임베딩 작업을 좀 더 편하고 빠르게 구축할 수 있다.

* create Collection
> * milvusdb에 Collection을 생성하는 코드는 다음과 같으며, field를 정의해서 collection을 생성하는 구조로 되어있다.
> * field는 총 2개를 사용했으며, 각각은 FieldSchema() 메서드를 사용하여 정의하였다. 하나는 벡터의 id에 해당하는 minio_id이며, 다른 하나는 임베딩한 벡터를 저장한 field를 의미한다. 여기서 `dim`은 벡터의 차원을 말하며, 여기서는 1024차원으로 정의하여 벡터를 저장하였다.
> * 생성한 fields를 이용하여 collection schema를 만든 후, 다시 이 schema를 이용하여 새로운 collection을 생성한다.
```Python
 fields = [
            FieldSchema(name='minio_id', dtype=DataType.VARCHAR, description='minio id to image', max_length = 800,
                        is_primary=True, auto_id=False),
            FieldSchema(name='embedding', dtype=DataType.FLOAT_VECTOR, description='image embedding vectors', dim=self.VECTOR_DIMENSION)
        ]
        
            schema = CollectionSchema(fields=fields, description='image search')
            self.collection = Collection(name=collection_name, schema=schema)    
```

* `ops.ann_insert.milvus_client`(host=self.MILVUS_HOST, port=self.MILVUS_PORT, collection_name=self.collection_name)
> * `towhee` 라이브러리 기능인 디코딩, `Resnet50`을 이용한 벡터 임베딩 작업을 거친 후에 파이프라인에 milvusdb에 벡터데이터를 삽입하는 함수이다.
> * `milvus`에 지정된 `host`와 `port`를 함수 매개변수로 전달해야 하며, `collection_nam`e은 벡터 데이터를 저장할 collection 이름에 해당한다.

* `ops.ann_search.milvus_client`(host=self.MILVUS_HOST, port=self.MILVUS_PORT, collection_name=self.collection_name)
> * `search` 함수는 insert 함수와 마찬가지로 milvus의 `host`와 `port` 및 `collection_name`을 설정 후, 특정 query image vector를 input으로 넣어주며 작동된다.
> * `search` 함수를 거친 후, 그에 대한 `return` 값으로는 `pred`와 `score`가 포함된 딕셔너리가 반환된다.
> * 그 중에서 `pred`는 이전에 설정한 `TOP_K`의 수에 따라 찾은 유사도 점수가 높은 벡터의 id가 해당하며, `score`은 유사도를 계산한 거리에 해당한다. 

# Statistics