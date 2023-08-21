# Frontend

### ✅ 랜딩페이지
+ "Get started" 버튼 혹은 "Login" 버튼을 클릭 시, '/login' 경로로 이동
+ 개발에 사용된 기술들을 설명, 공식 웹사이트로의 링크를 통해 추가 정보 확인 가능

+ #### 💻 code

<details>
<summary>routes/+page.svelte</summary>
<div>

<https://github.com/korone00/xsearch/blob/main/frontend/src/routes/%2Bpage.svelte>

</div>
</details> 

![image](https://github.com/korone00/xsearch/assets/122510627/5e178425-7a74-4b29-8536-718813d5245f)


### ✅ 로그인

+ api.post()함수로 인증을 위한 POST 요청,auth/login 엔드포인트로 id와 password를 보내고, 응답 대기
+ 로그인 성공시, 세션 변수에 JWT(액세스 토큰)를 설정, 로그인 사용자를 인증된 상태로 유지
+ 로그인 후 /home 페이지로 리다이렉트, 사용자를 메인 페이지로 이동

+ #### 💻 code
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
<summary>routes/(auth)/login/+page.svelte.ts</summary>

<https://github.com/korone00/xsearch/blob/main/frontend/src/routes/(auth)/login/%2Bpage.svelte>

</details>


![login](https://github.com/korone00/xsearch/assets/132381239/2b37742e-1053-464a-8e8a-f3b1eff7ecf2)

### ✅ 통계

- /statistics 페이지로 웹서비스 주간 방문자수, 사용자 유입 경로, 새로 추가된 데이터수, 가입자수, 사용자 검색기록 등을 나타내었다.
- 방문자 수: visitors api()를 호출하여 postgresDB에 저장된 방문자수 데이터를 불러와 Area Chart 형식으로 나타내었다.
- 사용자 유입 경로: 웹사이트로의 사용자 유입경로와 각 경로마다의 유입수를 파이차트와 표형식으로 나타내었다.
- 가입자 수: signup api()를 호출하여 postgresDB에 저장된 가입자수 데이터를 불러와 Area Chart 형식으로 나타내었다.
- 사용자 검색기록: MilvusDB에 저장된 JSON파일을 파싱하여 사용자가 검색한 정보와 timestamp값을 표형식으로 나타내었다.

- 📑 **code**
    <details><summary>+page.svelte</summary>
    <div>
 ```typescript 
<script lang="ts">
	import { onMount } from 'svelte';
	import { Tabs, TabItem } from 'flowbite-svelte';
	import { chart } from 'svelte-apexcharts';
	// import ApexCharts from 'apexcharts';
	export let data;

	let ApexCharts: any;

	let areaChart1: HTMLElement | null = null;
	let areaChart2: HTMLElement | null = null;
	let areaChart3: HTMLElement | null = null;

	let donutChart1: HTMLElement | null = null;
	let columnChart1: HTMLElement | null = null;
	let canRender = false;

	const loadApexCharts = async () => {
		const module = await import('apexcharts');
		ApexCharts = module.default;
	};

	// Chart for visitors
	let lineoptions = {
		chart: {
			type: 'area',
			height: '300%',
			width: '100%',
			background: '#fff',
			animations: {
				enabled: true,
				easing: 'easeinout',
				speed: 800,
				animateGradually: {
					enabled: true,
					delay: 150
				}
			}
		},

		colors: ['#9D4CCC', '#E91E63', '#9C27B0'],
		series: [
			{
				name: 'visit',
				data: [12, 18, 23, 19, 29, 43, 39]
			}
		],
		xaxis: {
			categories: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'],
			style: {
				colors: [],
				fontSize: '20px',
				fontFamily: 'Helvetica, Arial, sans-serif',
				fontWeight: 500,
				cssClass: 'apexcharts-xaxis-label'
			}
		},
		title: {
			text: 'Visitors this week',
			align: 'center',
			margin: 10,
			offsetX: 0,
			offsetY: 0,
			floating: false,
			style: {
				fontSize: '26px',
				fontWeight: 'bold',
				fontFamily: undefined,
				color: '#263238'
			}
		},
		grid: {
			show: true
		}
	};

	const getChartOptions = () => {
		return {
			series: [52.8, 26.8, 20.4],
			colors: ['#1C64F2', '#16BDCA', '#9061F9'],
			chart: {
				height: 420,
				width: '100%',
				type: 'pie'
			},
			stroke: {
				colors: ['white'],
				lineCap: ''
			},
			plotOptions: {
				pie: {
					labels: {
						show: true
					},
					size: '100%',
					dataLabels: {
						offset: -25
					}
				}
			},
			labels: ['Direct', 'Organic search', 'Referrals'],
			dataLabels: {
				enabled: true,
				style: {
					fontFamily: 'Inter, sans-serif'
				}
			},
			legend: {
				position: 'bottom',
				fontFamily: 'Inter, sans-serif'
			},
			yaxis: {
				labels: {
					formatter: function (value) {
						return value + '%';
					}
				}
			},
			xaxis: {
				labels: {
					formatter: function (value) {
						return value + '%';
					}
				},
				axisTicks: {
					show: false
				},
				axisBorder: {
					show: false
				}
			}
		};
	};

	// ApexCharts options and config
	let signupoption = {
		colors: ['#1A56DB', '#FDBA8C'],
		series: [
			{
				name: 'Organic',
				color: '#1A56DB',
				data: [
					{ x: 'Mon', y: 231 },
					{ x: 'Tue', y: 122 },
					{ x: 'Wed', y: 63 },
					{ x: 'Thu', y: 421 },
					{ x: 'Fri', y: 122 },
					{ x: 'Sat', y: 323 },
					{ x: 'Sun', y: 111 }
				]
			},
			{
				name: 'Social media',
				color: '#FDBA8C',
				data: [
					{ x: 'Mon', y: 232 },
					{ x: 'Tue', y: 113 },
					{ x: 'Wed', y: 341 },
					{ x: 'Thu', y: 224 },
					{ x: 'Fri', y: 522 },
					{ x: 'Sat', y: 411 },
					{ x: 'Sun', y: 243 }
				]
			}
		],
		chart: {
			type: 'bar',
			height: '320px',
			fontFamily: 'Inter, sans-serif',
			toolbar: {
				show: false
			}
		},
		plotOptions: {
			bar: {
				horizontal: false,
				columnWidth: '70%',
				borderRadiusApplication: 'end',
				borderRadius: 8
			}
		},
		tooltip: {
			shared: true,
			intersect: false,
			style: {
				fontFamily: 'Inter, sans-serif'
			}
		},
		states: {
			hover: {
				filter: {
					type: 'darken',
					value: 1
				}
			}
		},
		stroke: {
			show: true,
			width: 0,
			colors: ['transparent']
		},
		grid: {
			show: false,
			strokeDashArray: 4,
			padding: {
				left: 2,
				right: 2,
				top: -14
			}
		},
		dataLabels: {
			enabled: false
		},
		legend: {
			show: false
		},
		xaxis: {
			floating: false,
			labels: {
				show: true,
				style: {
					fontFamily: 'Inter, sans-serif',
					cssClass: 'text-xs font-normal fill-gray-500 dark:fill-gray-400'
				}
			},
			axisBorder: {
				show: false
			},
			axisTicks: {
				show: false
			}
		},
		yaxis: {
			show: false
		},
		fill: {
			opacity: 1
		}
	};

	onMount(async () => {
		await loadApexCharts();
		canRender = true;

		let options = {
			chart: {
				height: '250px',
				maxWidth: '100%',
				type: 'area',
				fontFamily: 'Inter, sans-serif',
				dropShadow: {
					enabled: false
				},
				toolbar: {
					show: false
				}
			},
			tooltip: {
				enabled: true,
				x: {
					show: false
				}
			},
			fill: {
				type: 'gradient',
				gradient: {
					opacityFrom: 0.55,
					opacityTo: 0,
					shade: '#1C64F2',
					gradientToColors: ['#1C64F2']
				}
			},
			dataLabels: {
				enabled: false
			},
			stroke: {
				width: 6
			},
			grid: {
				show: false,
				strokeDashArray: 4,
				padding: {
					left: 2,
					right: 2,
					top: 0
				}
			},
			series: [
				{
					name: 'New users',
					data: [4, 8, 6, 12, 9, 16],
					color: '#1A56DB'
				}
			],
			xaxis: {
				categories: [
					'01 February',
					'02 February',
					'03 February',
					'04 February',
					'05 February',
					'06 February',
					'07 February'
				],
				labels: {
					show: false
				},
				axisBorder: {
					show: false
				},
				axisTicks: {
					show: false
				}
			},
			yaxis: {
				show: false
			}
		};

		if (document.getElementById('pie-chart') && typeof ApexCharts !== 'undefined') {
			const chart = new ApexCharts(document.getElementById('pie-chart'), getChartOptions());
			chart.render();
		}

		if (areaChart1 && typeof ApexCharts !== 'undefined') {
			const chart1 = new ApexCharts(areaChart1, getChartOptions);
			chart1.render();
		}

		if (areaChart2 && typeof ApexCharts !== 'undefined') {
			const chart2 = new ApexCharts(areaChart2, signupoption);
			chart2.render();
		}

		if (areaChart3 && typeof ApexCharts !== 'undefined') {
			const chart3 = new ApexCharts(areaChart3, options);
			chart3.render();
		}
	});
</script>

<main>
	<div class="m-20">
		<h1 class="mb-4 text-3xl font-extrabold text-gray-900 dark:text-white md:text-5xl lg:text-6xl">
			<span class="text-transparent bg-clip-text bg-gradient-to-r to-emerald-600 from-sky-500"
				>Xsearch</span
			> Statistics
		</h1>
		<p class="text-lg font-normal text-gray-500 lg:text-xl dark:text-gray-400">
			It showed the number of weekly visitors to the web service, the route of user inflow, the
			number of newly added data, the number of subscribers, and the user search record.
		</p>
	</div>
</main>

<!-- C -->
<div class="bg-gray-50 p-5">
	<div class="text-sm text-gray-500 dark:text-gray-400 m-10">
		<div class=" w-full bg-white rounded-lg shadow dark:bg-gray-800 p-4">
			<section>
				<div use:chart={lineoptions} />
			</section>
		</div>
	</div>
</div>

<!-- Donut Chart -->
<div class="flex justify-between flex-wrap">
	<div
		class="w-full bg-white rounded-lg shadow dark:bg-gray-800 p-4 md:p-6 m-0 md:m-0"
		style="width: calc(33.33% - 12px);"
	>
		<div class="flex justify-between items-start w-full">
			<div class="flex-col items-center">
				<div class="flex items-center mb-1">
					<h5 class="leading-none text-3xl font-bold text-gray-900 dark:text-white pb-2">
						Website traffic
					</h5>
				</div>
			</div>
		</div>

		<!-- Line Chart -->
		<div class="py-6" id="pie-chart" />

		<div
			class="grid grid-cols-1 items-center border-gray-200 border-t dark:border-gray-700 justify-between"
		>
			<div class="flex justify-between items-center pt-5" />
		</div>
	</div>

	<div
		class="w-full bg-white rounded-lg shadow dark:bg-gray-800 p-4 md:p-6 m-0 md:m-0"
		style="width: calc(33.33% - 12px);"
	>
		<div class="flex justify-between">
			<div>
				<h5 class="leading-none text-3xl font-bold text-gray-900 dark:text-white pb-2">
					Data Type
				</h5>
				<p class="text-base font-normal text-gray-500 dark:text-gray-400">Number of SignUp</p>
			</div>
			<div
				class="flex items-center px-2.5 py-0.5 text-base font-semibold text-green-500 dark:text-green-500 text-center"
			>
				%
				<svg
					class="w-3 h-3 ml-1"
					aria-hidden="true"
					xmlns="http://www.w3.org/2000/svg"
					fill="none"
					viewBox="0 0 10 14"
				>
					<path
						stroke="currentColor"
						stroke-linecap="round"
						stroke-linejoin="round"
						stroke-width="2"
						d="M5 13V1m0 0L1 5m4-4 4 4"
					/>
				</svg>
			</div>
		</div>
		<div bind:this={areaChart2} />
	</div>

	<div
		class="w-full bg-white rounded-lg shadow dark:bg-gray-800 p-4 md:p-6 m-0 md:m-0"
		style="width: calc(33.33% - 12px);"
	>
		<div class="flex justify-between">
			<div>
				<h5 class="leading-none text-3xl font-bold text-gray-900 dark:text-white pb-2">Sign Up</h5>
				<p class="text-base font-normal text-gray-500 dark:text-gray-400">Number of New Users</p>
			</div>
			<div
				class="flex items-center px-2.5 py-0.5 text-base font-semibold text-green-500 dark:text-green-500 text-center"
			>
				12%
				<svg
					class="w-3 h-3 ml-1"
					aria-hidden="true"
					xmlns="http://www.w3.org/2000/svg"
					fill="none"
					viewBox="0 0 10 14"
				>
					<path
						stroke="currentColor"
						stroke-linecap="round"
						stroke-linejoin="round"
						stroke-width="2"
						d="M5 13V1m0 0L1 5m4-4 4 4"
					/>
				</svg>
			</div>
		</div>
		<div bind:this={areaChart3} />
	</div>
</div>

<!-- Table -->
<div id="grid">
	<div
		class="grid grid-cols-1 items-center border-gray-200 border-t dark:border-gray-700 justify-between"
	/>

	<h3 class="text-3xl font-bold dark:text-white m-10">검색기록</h3>

	<div class="relative overflow-x-auto shadow-md sm:rounded-lg">
		<table class="w-full text-sm text-left text-gray-500 dark:text-gray-400">
			<thead class="text-xs text-gray-700 uppercase bg-gray-50 dark:bg-gray-700 dark:text-gray-400">
				<tr>
					<th scope="col" class="px-6 py-3"> Id </th>
					<th scope="col" class="px-6 py-3"> Pred </th>
					<th scope="col" class="px-6 py-3"> Score </th>
					<th scope="col" class="px-6 py-3"> Timestamp </th>
				</tr>
			</thead>
			<tbody>
				<tr class="bg-white border-b dark:bg-gray-900 dark:border-gray-700">
					<th
						scope="row"
						class="px-6 py-4 font-medium text-gray-900 whitespace-nowrap dark:text-white"
					>
						Apple MacBook Pro 17"
					</th>
					<td class="px-6 py-4"> Silver </td>
					<td class="px-6 py-4"> Laptop </td>
					<td class="px-6 py-4"> $2999 </td>
				</tr>
				<tr class="border-b bg-gray-50 dark:bg-gray-800 dark:border-gray-700">
					<th
						scope="row"
						class="px-6 py-4 font-medium text-gray-900 whitespace-nowrap dark:text-white"
					>
						Microsoft Surface Pro
					</th>
					<td class="px-6 py-4"> White </td>
					<td class="px-6 py-4"> Laptop PC </td>
					<td class="px-6 py-4"> $1999 </td>
				</tr>
				<tr class="bg-white border-b dark:bg-gray-900 dark:border-gray-700">
					<th
						scope="row"
						class="px-6 py-4 font-medium text-gray-900 whitespace-nowrap dark:text-white"
					>
						Magic Mouse 2
					</th>
					<td class="px-6 py-4"> Black </td>
					<td class="px-6 py-4"> Accessories </td>
					<td class="px-6 py-4"> $99 </td>
				</tr>
				<tr class="border-b bg-gray-50 dark:bg-gray-800 dark:border-gray-700">
					<th
						scope="row"
						class="px-6 py-4 font-medium text-gray-900 whitespace-nowrap dark:text-white"
					>
						Google Pixel Phone
					</th>
					<td class="px-6 py-4"> Gray </td>
					<td class="px-6 py-4"> Phone </td>
					<td class="px-6 py-4"> $799 </td>
				</tr>
			</tbody>
		</table>
	</div>
</div>

<footer class="bg-white rounded-lg shadow m-4 dark:bg-gray-800">
	<div class="w-full mx-auto max-w-screen-xl p-4 md:flex md:items-center md:justify-between">
		<span class="text-sm text-gray-500 sm:text-center dark:text-gray-400"
			>© 2023 <a href="#" class="hover:underline">Xsearch</a>. All Rights Reserved.
		</span>
		<ul
			class="flex flex-wrap items-center mt-3 text-sm font-medium text-gray-500 dark:text-gray-400 sm:mt-0"
		>
			<li>
				<a href="#" class="mr-4 hover:underline md:mr-6">About</a>
			</li>
			<li>
				<a href="#" class="mr-4 hover:underline md:mr-6">Privacy Policy</a>
			</li>
			<li>
				<a href="#" class="mr-4 hover:underline md:mr-6">Licensing</a>
			</li>
			<li>
				<a href="#" class="hover:underline">Contact</a>
			</li>
		</ul>
	</div>
</footer>

<style>
	h1,
	h3,
	p {
		margin: 20px;
	}
	.flex-wrap {
		display: flex;
		flex-wrap: wrap;
	}```
</style>
    </div>
    </details>

(화면 사진)

#### ✅ 설정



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
  
<img width="1280" alt="Relational_DB" src="https://github.com/korone00/xsearch/blob/main/readmeimgs/Relational%20database.png">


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

$$||\mathbf{x}||2 = \sqrt{\sum_{i=1}^{n} x_i^2}$$ 이 수식에서 $\mathbf{x}$는 벡터를 나타내며, $||\mathbf{x}||2$는 벡터 $\mathbf{x}$의 L2 norm을 의미한다. 

$$\sqrt{\sum_{i=1}^{n} x_i^2}$$ 부분은 벡터의 각 요소를 제곱한 값의 합에 루트를 취한 결과이다. 따라서 L2 norm은 벡터의 길이를 나타내는 지표로 사용된다.

쉽게 말해 1024차원에 위치한 어떤 이미지 벡터와 또 다른 이미지 벡터 사이의 거리를 L2 norm을 활용해 구하는 것이다. 그리고 거리가 가까울수록 비슷한 위치에 위치한다는 의미이므로 유사한 이미지라고 할 수 있다.

- 각 이미지당 1024차원으로 되어있는 벡터 간의 거리를 위의 공식을 사용하여 계산한다.
- 계산 결과가 0에 가까울수록 거리가 가깝다고 판단한다.


 ## 📄 code architecture


