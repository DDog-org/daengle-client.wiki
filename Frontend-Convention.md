<h1>Frontend Convention 👩🏻‍🎤</h1>
<h3>Coding Convention</h3>
<ul>
<li><a href="https://github.com/ParkSB/javascript-style-guide">Airbnb JavaScript 스타일 가이드</a>를 따릅니다</li>
<li><a href="https://github.com/ParkSB/javascript-style-guide?tab=readme-ov-file#%EB%B9%84%EA%B5%AC%EC%A1%B0%ED%99%94-destructuring">명명규칙 (Naming Conventions)</a>  |  <a href="https://github.com/ParkSB/javascript-style-guide?tab=readme-ov-file#%EB%B9%84%EA%B5%AC%EC%A1%B0%ED%99%94-destructuring">변수</a>  |  <a href="https://github.com/ParkSB/javascript-style-guide?tab=readme-ov-file#%EB%B9%84%EA%B5%AC%EC%A1%B0%ED%99%94-destructuring">비구조화</a></li>
</ul>
<h3>Folder Structure</h3>
<ul>
<li>
<p>프로젝트 폴더 상세 설명</p>

api | axios 설정 파일 또는 axios를 이용한 api 호출 파일을 모아 놓습니다.
-- | --
assets | 아이콘, mock 데이터와 같은 정적인 요소를 저장합니다.
components | 컴포넌트 코드를 작성합니다.
constants | 상수를 저장합니다.
~~hoc~~ | 고차 컴포넌트를 작성합니다.
provider | provider를 저장합니다.
hooks | Custom hook을 작성합니다.
pages | 페이지 컴포넌트를 저장합니다.
stores | 전역상태 관리를 위한 Zustand store를 저장합니다.
styles | 스타일 관련 기본 설정 파일을 저장합니다.
types | 프로젝트 전역에서 사용되는 타입을 관리합니다.
utils | 유틸 함수를 저장합니다.
queries | React query를 사용한 hook을 관리합니다.


</li>
<li>
<p>폴더 이름과 파일 이름은 <code>kebab-case</code> 로 작성합니다.</p>
<p>간혹 대소문자를 구분하지 않는 파일 시스템 때문에 kebab-case를 사용합니다!</p>
</li>
<li>
<p>하위에 생성하는 파일이 유일할 경우 <code>index</code> 로 명명합니다.</p>
</li>
<li>
<p>import 경로는 절대경로로 작성합니다.</p>
<ul>
<li>단, 같은 폴더에 존재하는 다른 파일을 import 하는 경우 상대경로를 허용합니다.</li>
<li>e.g. 일반적인 경우 <code>@/types/auth</code>  | 허용하는 경우 <code>./types.ts</code></li>
</ul>
</li>
<li>
<p><code>api/</code> <code>constants/</code> <code>queries/</code> <code>types/</code> 폴더 아래에는 도메인별로 폴더를 생성합니다.</p>
</li>
<li>
<p>참고</p>
<pre><code>meonggle-web
├── index.html
├── node_modules
├── package.json
├── public
│   └── favicon.svg
├── src
│   ├── api 
│   │   ├── auth
│   │   ├── axios.ts
│   │   ├── cart
│   │   └── users
│   ├── app.tsx
│   ├── assets
│   │   ├── fonts
│   │   ├── images
│   │   ├── lottie
│   ├── components
│   │   ├── bottom-sheet
│   │   ├── buttons
│   │   ├── dropdown
│   │   ├── footer
│   │   ├── gnb
│   │   ├── icons
│   │   ├── toast
│   ├── constants
│   │   └── index.ts
│   ├── provider
│   │   ├── query-provider.tsx
│   ├── hooks
│   │   ├── use-auth.ts
│   ├── main.tsx
│   ├── pages
│   │   ├── kakao-auth
│   │   └── cart
│   ├── stores
│   │   ├── components
│   │   └── data
│   ├── styles
│   │   ├── colors
│   │   └── Global.tsx
│   ├── types
│   │   ├── auth
│   │   └── user
│   ├── utils
│   │   └── time.ts
│   ├── queries
│   │   ├── auth
│   │   └── user
│   └── vite-env.d.ts
├── .env.development
├── .env.production
├── .eslintrc.json
├── .gitignore
├── .prettierignore
├── .prettierrc
├── .yarnrc.yml
├── tsconfig.json
├── tsconfig.node.json
├── vite.config.ts
└── yarn.lock
</code></pre>
</li>
</ul>
<h3>Image/Icon 관리</h3>
<ul>
<li><s>아이콘 파일은 svgr 라이브러리를 사용하여 관리합니다.</s>
<ul>
<li><s>프로젝트 폴더의 <code>public/icons</code> 폴더에 svg 파일을 위치시킵니다.</s></li>
<li><code>~~pnpm svgr</code> 명령어를 실행하면 해당 아이콘 파일이 <code>src/assets/icons</code> 폴더에 React Component로 변환되어 저장됩니다.~~</li>
<li><code>~~src/assets/icons</code> 폴더의 파일을 사용하시면 됩니다!~~</li>
</ul>
</li>
<li><s>이미지 파일은 <code>public/images</code> 폴더에 저장하여 사용합니다.</s></li>
<li><code>/public/icons</code> 에 (들어가는위치)_(이름).svg
<ul>
<li>snake_case로 <code>header_logo.svg</code></li>
</ul>
</li>
</ul>
<h3>component</h3>
<ul>
<li>
<p>컴포넌트의 props에 대한 타입을 지정할 때에는, <code>Props</code> 라는 이름으로 interface를 선언하여 작성합니다.</p>
<pre><code class="language-tsx">interface Props {
  children: ReactNode;
}

export default function Layout({ children }: Props) {
  return &lt;main css={wrapper}&gt;{children}&lt;/main&gt;;
}
</code></pre>
</li>
<li>
<p>Props 부분에서 요소들을 비구조화 할당 하여 바로 사용합니다.</p>
<pre><code class="language-tsx">// Don't
export default function Layout(props: Props) {}

// Ok
export default function Layout({ children, className, onClick }: Props) {}
</code></pre>
</li>
<li>
<p>컴포넌트는 <code>function</code> 키워드를 이용하여 선언합니다.</p>
<p>화살표 함수와 달리 export default 문까지 한 줄에 쓸 수 있어 간결하기 때문입니다.</p>
<pre><code class="language-tsx">// Don't
const Layout = ({ children }: Props) =&gt; {}
export default Layout;

// Ok
export default function Layout ({ children }: Props) {}
</code></pre>
</li>
<li>
<p>컴포넌트 내부의 함수는 화살표 함수로 작성합니다.</p>
</li>
<li>
<p>컴포넌트 이름의 폴더를 생성한 후, 하위에는 <code>index.tsx</code> 파일을 만들어 여기에 컴포넌트 코드를 작성합니다.</p>
<p>import 문을 간결하게 하기 위함입니다.</p>
<p>예를 들어 <code>Button</code> 컴포넌트를 만드는 경우, <code>@/components/button/index.tsx</code> 와 같이 파일을 만들고 <code>index.tsx</code> 에 버튼 코드를 작성합니다.</p>
</li>
</ul>
<h3>style (수정 중)</h3>
<ul>
<li>
<p><code>emotion/styled</code> 가 아닌 <code>emotion/react</code> 의 <code>css</code>를 사용합니다.</p>
<pre><code class="language-tsx">import { css } from '@emotion/react';

export default function Component() {
  return &lt;div css={wrapper}&gt;Hello World!&lt;/div&gt;;
}

export const wrapper = css`
  position: relative;
  width: 100%;
  display: flex;
  flex-direction: column;
  margin: 0 auto;
  overflow: hidden;
`;
</code></pre>
</li>
<li>
<p><s>스타일 파일은 <code>index.styles.ts</code> 파일에 분리합니다.</s></p>
<pre><code class="language-tsx">// /layout/index.tsx

import { ReactNode } from 'react';
import { wrapper } from './index.styles';

interface Props {
  children: ReactNode;
}

export default function Layout({ children }: Props) {
  return &lt;main css={wrapper}&gt;{children}&lt;/main&gt;;
}
</code></pre>
<pre><code class="language-tsx">// layout/index.styles.ts

import { css } from '@emotion/react';

export const wrapper = css`
  position: relative;
  width: 100%;
  display: flex;
  flex-direction: column;
  margin: 0 auto;
  overflow: hidden;
`;
</code></pre>
</li>
<li>
<p>다른 컴포넌트를 감싸는 상위 컴포넌트의 이름은 <code>wrapper</code> 로 명명합니다.</p>
</li>
<li>
<p>인라인 스타일을 지양합니다</p>
</li>
</ul>
<h3>axios</h3>
<ul>
<li>
<p>응답/요청에에 필요한 데이터의 타입은 <code>models</code> 폴더 하위의 도메인 폴더에 작성합니다.</p>
<ul>
<li>
<p>백엔드 DTO와 프론트에서 사용하는 interface를 분리하여 관리하기 위함입니다.</p>
<pre><code class="language-jsx">// models/users/index.ts

export interface PatchUsersOnboardingBody {
  email: string;
  nickname: string;
  phone: string;
}
</code></pre>
<pre><code class="language-jsx">// models/products/index.ts

export interface GetProductsResponse {
  createdAt: string;
  id: number;
  title: string;
  price: number;
  status: PRODUCT_STATUS;
  images: string[];
}
</code></pre>
</li>
</ul>
</li>
<li>
<p><code>/api</code> 경로에 도메인 폴더를 만들고 <code>index.ts</code> 파일 내부에 api 호출 코드를 작성합니다.</p>
<p>예를 들어, 사용자 정보 조회 api인 경우 <code>/api/user/index.ts</code> 파일에 api 호출 코드를 작성합니다.</p>
</li>
<li>
<p>api 호출 메서드의 이름은 <code>메서드 + api endpoint</code> 로 작성합니다.</p>
<pre><code class="language-tsx">export const getUsersProfile = async () =&gt; {
  const response = await axios.get('/users/profile');
  return response;
};

export const postUsersRegister = async (body: PostUsersResisterBody) =&gt; {
  const response = await axios.post('/users/register', body);
  return response;
};
</code></pre>
</li>
<li>
<p>api 호출 시 사용되는 body의 인터페이스는 <code>메서드 + api endpoint + body</code></p>
<pre><code class="language-tsx">export const postUsersRegister = async (body: PostUsersResisterBody) =&gt; {
  const response = await axios.post('/users/register', body);
  return response;
};
</code></pre>
</li>
<li>
<p>api 호출 시 사용되는 params의 인터페이스는 <code>메서드 + api endpoint + Params</code> 로 명명합니다.</p>
<pre><code class="language-jsx">export const getProducts = async (params: GetProductsParams) =&gt; {
  const response = await api.get&lt;GetProductsResponse&gt;('/products', { params });
  return response.data;
};
</code></pre>
</li>
<li>
<p>axios 인스턴스를 만들어 api 호출 시에는 이를 axios 대신 사용합니다.</p>
<pre><code class="language-tsx">import { http } from './'

export const getRegions = async () =&gt; {
  const response = await api.get('/regions');
  return response;
};

export const postRegister = async (body: UserRequest) =&gt; {
  const response = await api.post('/register', body);
  return response;
};
</code></pre>
</li>
<li>
<p>프론트엔드단에서 api 응답값을 사용할 때, 이에 대한 인터페이스는 <code>types/</code> 폴더에 작성합니다.</p>
</li>
</ul>
<h3>react query</h3>
<ul>
<li>
<p>react query 관련 코드는 <code>/queries</code> 폴더에 도메인 폴더를 만들어 작성합니다.</p>
</li>
<li>
<p>query key는 <code>/queries/query-keys.ts</code> 파일 내에서 상수로 관리합니다.</p>
<pre><code class="language-tsx">export const QUERY_KEYS = {
  GET_REGIONS: () =&gt; ['GET_REGIONS'],
} as const;
</code></pre>
</li>
<li>
<p><code>queryFn</code> 에는 <code>/api</code> 폴더의 api 호출 함수를 추가합니다.</p>
</li>
<li>
<p><code>useQuery</code> <code>useMutation</code> 을 반환하는 새로운 hook을 작성합니다.</p>
<pre><code class="language-tsx">import { getRegions } from '@/apis';
import { useQuery } from '@tanstack/react-query';
import { QUERY_KEYS } from '@/constants/queryKeys';

export const useGetRegionsQuery = () =&gt; {
  return useQuery({
    queryKey: QUERY_KEYS.GET_REGIONS(),
    queryFn: async () =&gt; {
      try {
        return await getRegions();
      } catch {
        throw new Error('지역 정보를 가져오는 데 실패했습니다.');
      }
    }
  });
};
</code></pre>
</li>
<li>
<p>Query key 작성 형식을 준수합니다.</p>
<ul>
<li>Key와 Value 값은 모두 <code>메서드명 + api 엔드포인트</code> 를 Upper snake case로 작성합니다.</li>
</ul>
<ol>
<li>
<p>api 호출 함수로 전달하는 인자가 있는 경우 - 값을 parameter로 받아 함수형으로 작성</p>
<pre><code class="language-jsx">export const QUERY_KEYS = {
  GET_PRODUCTS: (params: GetProductsParamsType) =&gt; ['GET_PRODUCTS', params],
} as const;
</code></pre>
</li>
<li>
<p>api 호출함수로 전달하는 인자가 없는 경우 - 배열로 작성</p>
<pre><code class="language-jsx">export const QUERY_KEYS = {
  GET_CATEGORIES: ['GET_CATEGORIES'],
} as const;
</code></pre>
</li>
</ol>
</li>
<li>
<p>CRUD 중 Read 작업의 경우 - <code>useQuery 사용</code></p>
<pre><code class="language-tsx">// /api/regions/index.ts
export const getRegions = async () =&gt; {
  const response = await axios.get('/regions');
  return response;
};
</code></pre>
<pre><code class="language-tsx">// /queries/regions/index.ts

import { getRegions } from '@/apis';
import { useQuery } from '@tanstack/react-query';
import { QUERY_KEYS } from '@/constants/queryKeys';

// 훅 이름은 `use + 메서드 + api endpoint + query` 형태로 작성합니다.
export const useGetRegionsQuery = () =&gt; {
  return useQuery({
    queryKey: QUERY_KEYS.GET_REGIONS,
    queryFn: async () =&gt; {
      try {
        return await getRegions();
      } catch {
        throw new Error('지역 정보를 가져오는 데 실패했습니다.');
      }
    }
  });
};
</code></pre>
<pre><code class="language-tsx">const { data, refetch } = useGetRegionsQuery();
const { data: regions } = useGetRegionsQuery();

refetch();

return &lt;div&gt;{data}&lt;/div&gt;
</code></pre>
</li>
<li>
<p>CRUD 중 Create, Update, Delete의 경우 - <code>useMutation</code> 사용</p>
<pre><code class="language-jsx">export const usePostPaymentsTossMutation = () =&gt; {
  return useMutation({
    mutationKey: QUERY_KEYS.POST_PAYMENTS_TOSS,
    // mutationFn을 아래처럼 작성하면 mutate 또는 mutateAsync를 사용할 때 body 값을 전달할 수 있습니다.
    mutationFn: async (body: PostPaymentsTossBody) =&gt; {
      return await postPaymentsToss({ body });
    },
  });
};
</code></pre>
<pre><code class="language-jsx">const { mutateAsync } = usePostPaymentsTossMutation();

const response: PostPaymentsTossResponse = await mutateAsync({
          paymentKey,
          orderId,
          amount: parseInt(amount),
        });
</code></pre>
<pre><code class="language-jsx">const { mutateAsync: postPaymentsToss } = usePostPaymentsTossMutation();

const response: PostPaymentsTossResponse = await postPaymentsToss({
          paymentKey,
          orderId,
          amount: parseInt(amount),
        });
</code></pre>
</li>
</ul>
<h3>zustand</h3>
<ul>
<li>zustand store는 <code>/stores</code> 폴더에 도메인 폴더를 만들어 작성합니다.</li>
</ul>
<h3>custom hook vs. util</h3>
<ul>
<li>custom hook과 util 함수는 코드의 중복을 줄이고 재사용 가능한 로직을 분리한다는 점에서는 공통적입니다.</li>
<li>custom hook은 내부에 react hook이 포함되는 경우 사용합니다. (<code>/hooks</code> 에 작성)</li>
<li>react hook이 꼭 필요하지 않은 로직은 util 함수로 분류합니다. (<code>/utils</code> 에 작성)</li>
</ul>
<!-- notionvc: 3af3ac12-262c-4b26-a605-1867654e97c7 --># Frontend Convention 👩🏻‍🎤

### Coding Convention

- [[Airbnb JavaScript 스타일 가이드](https://github.com/ParkSB/javascript-style-guide)](https://github.com/ParkSB/javascript-style-guide)를 따릅니다
- [[명명규칙 (Naming Conventions)](https://github.com/ParkSB/javascript-style-guide?tab=readme-ov-file#%EB%B9%84%EA%B5%AC%EC%A1%B0%ED%99%94-destructuring)](https://github.com/ParkSB/javascript-style-guide?tab=readme-ov-file#%EB%B9%84%EA%B5%AC%EC%A1%B0%ED%99%94-destructuring)  |  [[변수](https://github.com/ParkSB/javascript-style-guide?tab=readme-ov-file#%EB%B9%84%EA%B5%AC%EC%A1%B0%ED%99%94-destructuring)](https://github.com/ParkSB/javascript-style-guide?tab=readme-ov-file#%EB%B9%84%EA%B5%AC%EC%A1%B0%ED%99%94-destructuring)  |  [[비구조화](https://github.com/ParkSB/javascript-style-guide?tab=readme-ov-file#%EB%B9%84%EA%B5%AC%EC%A1%B0%ED%99%94-destructuring)](https://github.com/ParkSB/javascript-style-guide?tab=readme-ov-file#%EB%B9%84%EA%B5%AC%EC%A1%B0%ED%99%94-destructuring)

### Folder Structure

- 프로젝트 폴더 상세 설명
    
    
    | `api` | axios 설정 파일 또는 axios를 이용한 api 호출 파일을 모아 놓습니다. |
    | --- | --- |
    | `assets` | 아이콘, mock 데이터와 같은 정적인 요소를 저장합니다. |
    | `components` | 컴포넌트 코드를 작성합니다. |
    | `constants` | 상수를 저장합니다. |
    | `~~hoc~~` | ~~고차 컴포넌트를 작성합니다.~~ |
    | `provider` | provider를 저장합니다. |
    | `hooks` | Custom hook을 작성합니다. |
    | `pages` | 페이지 컴포넌트를 저장합니다. |
    | `stores` | 전역상태 관리를 위한 Zustand store를 저장합니다. |
    | `styles` | 스타일 관련 기본 설정 파일을 저장합니다. |
    | `types` | 프로젝트 전역에서 사용되는 타입을 관리합니다. |
    | `utils` | 유틸 함수를 저장합니다. |
    | `queries` | React query를 사용한 hook을 관리합니다. |
- 폴더 이름과 파일 이름은 `kebab-case` 로 작성합니다.
    
    간혹 대소문자를 구분하지 않는 파일 시스템 때문에 kebab-case를 사용합니다!
    
- 하위에 생성하는 파일이 유일할 경우 `index` 로 명명합니다.
- import 경로는 절대경로로 작성합니다.
    - 단, 같은 폴더에 존재하는 다른 파일을 import 하는 경우 상대경로를 허용합니다.
    - e.g. 일반적인 경우 `@/types/auth`  | 허용하는 경우 `./types.ts`
- `api/` `constants/` `queries/` `types/` 폴더 아래에는 도메인별로 폴더를 생성합니다.
- 참고
    
    ```
    meonggle-web
    ├── index.html
    ├── node_modules
    ├── package.json
    ├── public
    │   └── favicon.svg
    ├── src
    │   ├── api 
    │   │   ├── auth
    │   │   ├── axios.ts
    │   │   ├── cart
    │   │   └── users
    │   ├── app.tsx
    │   ├── assets
    │   │   ├── fonts
    │   │   ├── images
    │   │   ├── lottie
    │   ├── components
    │   │   ├── bottom-sheet
    │   │   ├── buttons
    │   │   ├── dropdown
    │   │   ├── footer
    │   │   ├── gnb
    │   │   ├── icons
    │   │   ├── toast
    │   ├── constants
    │   │   └── index.ts
    │   ├── provider
    │   │   ├── query-provider.tsx
    │   ├── hooks
    │   │   ├── use-auth.ts
    │   ├── main.tsx
    │   ├── pages
    │   │   ├── kakao-auth
    │   │   └── cart
    │   ├── stores
    │   │   ├── components
    │   │   └── data
    │   ├── styles
    │   │   ├── colors
    │   │   └── Global.tsx
    │   ├── types
    │   │   ├── auth
    │   │   └── user
    │   ├── utils
    │   │   └── time.ts
    │   ├── queries
    │   │   ├── auth
    │   │   └── user
    │   └── vite-env.d.ts
    ├── .env.development
    ├── .env.production
    ├── .eslintrc.json
    ├── .gitignore
    ├── .prettierignore
    ├── .prettierrc
    ├── .yarnrc.yml
    ├── tsconfig.json
    ├── tsconfig.node.json
    ├── vite.config.ts
    └── yarn.lock
    ```
    

### Image/Icon 관리

- ~~아이콘 파일은 svgr 라이브러리를 사용하여 관리합니다.~~
    - ~~프로젝트 폴더의 `public/icons` 폴더에 svg 파일을 위치시킵니다.~~
    - `~~pnpm svgr` 명령어를 실행하면 해당 아이콘 파일이 `src/assets/icons` 폴더에 React Component로 변환되어 저장됩니다.~~
    - `~~src/assets/icons` 폴더의 파일을 사용하시면 됩니다!~~
- ~~이미지 파일은 `public/images` 폴더에 저장하여 사용합니다.~~
- `/public/icons` 에 (들어가는위치)_(이름).svg
    - snake_case로 `header_logo.svg`

### component

- 컴포넌트의 props에 대한 타입을 지정할 때에는, `Props` 라는 이름으로 interface를 선언하여 작성합니다.
    
    ```tsx
    interface Props {
      children: ReactNode;
    }
    
    export default function Layout({ children }: Props) {
      return <main css={wrapper}>{children}</main>;
    }
    ```
    
- Props 부분에서 요소들을 비구조화 할당 하여 바로 사용합니다.
    
    ```tsx
    // Don't
    export default function Layout(props: Props) {}
    
    // Ok
    export default function Layout({ children, className, onClick }: Props) {}
    ```
    
- 컴포넌트는 `function` 키워드를 이용하여 선언합니다.
    
    화살표 함수와 달리 export default 문까지 한 줄에 쓸 수 있어 간결하기 때문입니다.
    
    ```tsx
    // Don't
    const Layout = ({ children }: Props) => {}
    export default Layout;
    
    // Ok
    export default function Layout ({ children }: Props) {}
    ```
    
- 컴포넌트 내부의 함수는 화살표 함수로 작성합니다.
- 컴포넌트 이름의 폴더를 생성한 후, 하위에는 `index.tsx` 파일을 만들어 여기에 컴포넌트 코드를 작성합니다.
    
    import 문을 간결하게 하기 위함입니다.
    
    예를 들어 `Button` 컴포넌트를 만드는 경우, `@/components/button/index.tsx` 와 같이 파일을 만들고 `index.tsx` 에 버튼 코드를 작성합니다.
    

### style (수정 중)

- `emotion/styled` 가 아닌 `emotion/react` 의 `css`를 사용합니다.
    
    ```tsx
    import { css } from '@emotion/react';
    
    export default function Component() {
      return <div css={wrapper}>Hello World!</div>;
    }
    
    export const wrapper = css`
      position: relative;
      width: 100%;
      display: flex;
      flex-direction: column;
      margin: 0 auto;
      overflow: hidden;
    `;
    ```
    
- ~~스타일 파일은 `index.styles.ts` 파일에 분리합니다.~~
    
    ```tsx
    // /layout/index.tsx
    
    import { ReactNode } from 'react';
    import { wrapper } from './index.styles';
    
    interface Props {
      children: ReactNode;
    }
    
    export default function Layout({ children }: Props) {
      return <main css={wrapper}>{children}</main>;
    }
    ```
    
    ```tsx
    // layout/index.styles.ts
    
    import { css } from '@emotion/react';
    
    export const wrapper = css`
      position: relative;
      width: 100%;
      display: flex;
      flex-direction: column;
      margin: 0 auto;
      overflow: hidden;
    `;
    ```
    
- 다른 컴포넌트를 감싸는 상위 컴포넌트의 이름은 `wrapper` 로 명명합니다.
    
    
- 인라인 스타일을 지양합니다

### axios

- 응답/요청에에 필요한 데이터의 타입은 `models` 폴더 하위의 도메인 폴더에 작성합니다.
    - 백엔드 DTO와 프론트에서 사용하는 interface를 분리하여 관리하기 위함입니다.
        
        ```jsx
        // models/users/index.ts
        
        export interface PatchUsersOnboardingBody {
          email: string;
          nickname: string;
          phone: string;
        }
        ```
        
        ```jsx
        // models/products/index.ts
        
        export interface GetProductsResponse {
          createdAt: string;
          id: number;
          title: string;
          price: number;
          status: PRODUCT_STATUS;
          images: string[];
        }
        ```
        
- `/api` 경로에 도메인 폴더를 만들고 `index.ts` 파일 내부에 api 호출 코드를 작성합니다.
    
    예를 들어, 사용자 정보 조회 api인 경우 `/api/user/index.ts` 파일에 api 호출 코드를 작성합니다.
    
- api 호출 메서드의 이름은 `메서드 + api endpoint` 로 작성합니다.
    
    ```tsx
    export const getUsersProfile = async () => {
      const response = await axios.get('/users/profile');
      return response;
    };
    
    export const postUsersRegister = async (body: PostUsersResisterBody) => {
      const response = await axios.post('/users/register', body);
      return response;
    };
    ```
    
- api 호출 시 사용되는 body의 인터페이스는 `메서드 + api endpoint + body`
    
    ```tsx
    export const postUsersRegister = async (body: PostUsersResisterBody) => {
      const response = await axios.post('/users/register', body);
      return response;
    };
    ```
    
- api 호출 시 사용되는 params의 인터페이스는 `메서드 + api endpoint + Params` 로 명명합니다.
    
    ```jsx
    export const getProducts = async (params: GetProductsParams) => {
      const response = await api.get<GetProductsResponse>('/products', { params });
      return response.data;
    };
    ```
    
- axios 인스턴스를 만들어 api 호출 시에는 이를 axios 대신 사용합니다.
    
    ```tsx
    import { http } from './'
    
    export const getRegions = async () => {
      const response = await api.get('/regions');
      return response;
    };
    
    export const postRegister = async (body: UserRequest) => {
      const response = await api.post('/register', body);
      return response;
    };
    ```
    
- 프론트엔드단에서 api 응답값을 사용할 때, 이에 대한 인터페이스는 `types/` 폴더에 작성합니다.

### react query

- react query 관련 코드는 `/queries` 폴더에 도메인 폴더를 만들어 작성합니다.
- query key는 `/queries/query-keys.ts` 파일 내에서 상수로 관리합니다.
    
    ```tsx
    export const QUERY_KEYS = {
      GET_REGIONS: () => ['GET_REGIONS'],
    } as const;
    ```
    
- `queryFn` 에는 `/api` 폴더의 api 호출 함수를 추가합니다.
- `useQuery` `useMutation` 을 반환하는 새로운 hook을 작성합니다.
    
    ```tsx
    import { getRegions } from '@/apis';
    import { useQuery } from '@tanstack/react-query';
    import { QUERY_KEYS } from '@/constants/queryKeys';
    
    export const useGetRegionsQuery = () => {
      return useQuery({
        queryKey: QUERY_KEYS.GET_REGIONS(),
        queryFn: async () => {
          try {
            return await getRegions();
          } catch {
            throw new Error('지역 정보를 가져오는 데 실패했습니다.');
          }
        }
      });
    };
    ```
    
- Query key 작성 형식을 준수합니다.
    - Key와 Value 값은 모두 `메서드명 + api 엔드포인트` 를 Upper snake case로 작성합니다.
    1. api 호출 함수로 전달하는 인자가 있는 경우 - 값을 parameter로 받아 함수형으로 작성
        
        ```jsx
        export const QUERY_KEYS = {
          GET_PRODUCTS: (params: GetProductsParamsType) => ['GET_PRODUCTS', params],
        } as const;
        ```
        
    2. api 호출함수로 전달하는 인자가 없는 경우 - 배열로 작성
        
        ```jsx
        export const QUERY_KEYS = {
          GET_CATEGORIES: ['GET_CATEGORIES'],
        } as const;
        ```
        
- CRUD 중 Read 작업의 경우 - `useQuery 사용`
    
    ```tsx
    // /api/regions/index.ts
    export const getRegions = async () => {
      const response = await axios.get('/regions');
      return response;
    };
    ```
    
    ```tsx
    // /queries/regions/index.ts
    
    import { getRegions } from '@/apis';
    import { useQuery } from '@tanstack/react-query';
    import { QUERY_KEYS } from '@/constants/queryKeys';
    
    // 훅 이름은 `use + 메서드 + api endpoint + query` 형태로 작성합니다.
    export const useGetRegionsQuery = () => {
      return useQuery({
        queryKey: QUERY_KEYS.GET_REGIONS,
        queryFn: async () => {
          try {
            return await getRegions();
          } catch {
            throw new Error('지역 정보를 가져오는 데 실패했습니다.');
          }
        }
      });
    };
    ```
    
    ```tsx
    const { data, refetch } = useGetRegionsQuery();
    const { data: regions } = useGetRegionsQuery();
    
    refetch();
    
    return <div>{data}</div>
    ```
    
- CRUD 중 Create, Update, Delete의 경우 - `useMutation` 사용
    
    ```jsx
    export const usePostPaymentsTossMutation = () => {
      return useMutation({
        mutationKey: QUERY_KEYS.POST_PAYMENTS_TOSS,
        // mutationFn을 아래처럼 작성하면 mutate 또는 mutateAsync를 사용할 때 body 값을 전달할 수 있습니다.
        mutationFn: async (body: PostPaymentsTossBody) => {
          return await postPaymentsToss({ body });
        },
      });
    };
    ```
    
    ```jsx
    const { mutateAsync } = usePostPaymentsTossMutation();
    
    const response: PostPaymentsTossResponse = await mutateAsync({
              paymentKey,
              orderId,
              amount: parseInt(amount),
            });
    ```
    
    ```jsx
    const { mutateAsync: postPaymentsToss } = usePostPaymentsTossMutation();
    
    const response: PostPaymentsTossResponse = await postPaymentsToss({
              paymentKey,
              orderId,
              amount: parseInt(amount),
            });
    ```
    

### zustand

- zustand store는 `/stores` 폴더에 도메인 폴더를 만들어 작성합니다.

### custom hook vs. util

- custom hook과 util 함수는 코드의 중복을 줄이고 재사용 가능한 로직을 분리한다는 점에서는 공통적입니다.
- custom hook은 내부에 react hook이 포함되는 경우 사용합니다. (`/hooks` 에 작성)
- react hook이 꼭 필요하지 않은 로직은 util 함수로 분류합니다. (`/utils` 에 작성)