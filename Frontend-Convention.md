<br />

# Daengle Frontend Convention 👩🏻‍🎤

### Coding Convention

- [Airbnb JavaScript 스타일 가이드](https://github.com/ParkSB/javascript-style-guide)를 따릅니다
- [명명규칙 (Naming Conventions)](https://github.com/ParkSB/javascript-style-guide?tab=readme-ov-file#%EB%B9%84%EA%B5%AC%EC%A1%B0%ED%99%94-destructuring) |  [변수](https://github.com/ParkSB/javascript-style-guide?tab=readme-ov-file#%EB%B9%84%EA%B5%AC%EC%A1%B0%ED%99%94-destructuring) | [비구조화](https://github.com/ParkSB/javascript-style-guide?tab=readme-ov-file#%EB%B9%84%EA%B5%AC%EC%A1%B0%ED%99%94-destructuring)

<br />

### Folder Structure

- 프로젝트 폴더 상세 설명
  | `api` | axios 설정 파일 또는 axios를 이용한 api 호출 파일을 모아 놓습니다. |
  | ------------ | ------------------------------------------------------------------ |
  | `assets` | 아이콘, mock 데이터와 같은 정적인 요소를 저장합니다. |
  | `components` | 컴포넌트 코드를 작성합니다. |
  | `constants` | 상수를 저장합니다. |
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
  - e.g. 일반적인 경우 `@/types/auth` | 허용하는 경우 `./types.ts`
- `api/` `constants/` `queries/` `types/` 폴더 아래에는 도메인별로 폴더를 생성합니다.

<br />

### Image/Icon 관리

- `/public/icons` 에 (들어가는위치)\_(이름).svg
  - snake_case로 `header_logo.svg`

<br />

### component

- 컴포넌트의 props에 대한 타입을 지정할 때에는, `Props` 라는 이름으로 interface를 선언하여 작성합니다.

  ```typescript
  interface Props {
    children: ReactNode;
  }

  export default function Layout({ children }: Props) {
    return <main css={wrapper}>{children}</main>;
  }
  ```

- Props 부분에서 요소들을 비구조화 할당 하여 바로 사용합니다.

  ```typescript
  export default function Layout({ children, className, onClick }: Props) {}
  ```

- 컴포넌트 이름의 폴더를 생성한 후, 하위에는 `index.typescript` 파일을 만들어 여기에 컴포넌트 코드를 작성합니다.
  import 문을 간결하게 하기 위함입니다.
  예를 들어 `Button` 컴포넌트를 만드는 경우, `@/components/button/index.typescript` 와 같이 파일을 만들고 `index.typescript` 에 버튼 코드를 작성합니다.

<br />

### style

- `emotion/styled` 가 아닌 `emotion/react` 의 `css`를 사용합니다.

  ```typescript
  import { css } from "@emotion/react";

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

- 다른 컴포넌트를 감싸는 상위 컴포넌트의 이름은 `wrapper` 로 명명합니다.
- 인라인 스타일을 지양합니다

<br />

### axios

- 응답/요청에에 필요한 데이터의 타입은 `models` 폴더 하위의 도메인 폴더에 작성합니다.

  - 백엔드 DTO와 프론트에서 사용하는 interface를 분리하여 관리하기 위함입니다.

    ```typescript
    // models/users/index.ts

    export interface PatchUsersOnboardingBody {
      email: string;
      nickname: string;
      phone: string;
    }
    ```

    ```typescript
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

  ```typescript
  export const getUsersProfile = async () => {
    return await axios.get("/users/profile");
  };

  export const postUsersRegister = async (body: PostUsersResisterBody) => {
    return await axios.post("/users/register", body);
  };
  ```

- api 호출 시 사용되는 body의 인터페이스는 `메서드 + api endpoint + body`
  ```typescript
  export const postUsersRegister = async (body: PostUsersResisterBody) => {
    return await axios.post("/users/register", body);
  };
  ```
- api 호출 시 사용되는 params의 인터페이스는 `메서드 + api endpoint + Params` 로 명명합니다.
  ```typescript
  export const getProducts = async (params: GetProductsParams) => {
    return await axios.get<GetProductsResponse>("/products", {
      params,
    });
  };
  ```
- axios 인스턴스를 만들어 api 호출 시에는 이를 axios 대신 사용합니다.

  ```typescript
  import { api } from "./";

  export const getRegions = async () => {
    return await api.get("/regions");
  };

  export const postRegister = async (body: UserRequest) => {
    return await api.post("/register", body);
  };
  ```

- 프론트엔드단에서 api 응답값을 사용할 때, 이에 대한 인터페이스는 `types/` 폴더에 작성합니다.

<br />

### react query

- react query 관련 코드는 `/queries` 폴더에 도메인 폴더를 만들어 작성합니다.
- query key는 `/queries/query-keys.ts` 파일 내에서 상수로 관리합니다.
  ```typescript
  export const QUERY_KEYS = {
    GET_REGIONS: () => ["GET_REGIONS"],
  } as const;
  ```
- `queryFn` 에는 `/api` 폴더의 api 호출 함수를 추가합니다.
- `useQuery` `useMutation` 을 반환하는 새로운 hook을 작성합니다.

  ```typescript
  import { getRegions } from "@/apis";
  import { useQuery } from "@tanstack/react-query";
  import { QUERY_KEYS } from "@/constants/queryKeys";

  export const useGetRegionsQuery = () => {
    return useQuery({
      queryKey: QUERY_KEYS.GET_REGIONS(),
      queryFn: getRegions,
    });
  };
  ```

- Query key 작성 형식을 준수합니다.

  - Key와 Value 값은 모두 `메서드명 + api 엔드포인트` 를 UPPER_SNAKE_CASE로 작성합니다.

  1. api 호출 함수로 전달하는 인자가 있는 경우 - 값을 parameter로 받아 함수형으로 작성

     ```typescript
     export const QUERY_KEYS = {
       GET_PRODUCTS: (params: GetProductsParamsType) => [
         "GET_PRODUCTS",
         params,
       ],
     } as const;
     ```

  2. api 호출함수로 전달하는 인자가 없는 경우 - 배열로 작성

     ```typescript
     export const QUERY_KEYS = {
       GET_CATEGORIES: ["GET_CATEGORIES"],
     } as const;
     ```

- CRUD 중 Read 작업의 경우 - `useQuery 사용`

  ```typescript
  // /api/regions/index.ts
  export const getRegions = async () => {
    return await axios.get("/regions");
  };
  ```

  ```typescript
  // /queries/regions/index.ts

  import { getRegions } from "@/apis";
  import { useQuery } from "@tanstack/react-query";
  import { QUERY_KEYS } from "@/constants/queryKeys";

  // 훅 이름은 `use + 메서드 + api endpoint + query` 형태로 작성합니다.
  export const useGetRegionsQuery = () => {
    return useQuery({
      queryKey: QUERY_KEYS.GET_REGIONS,
      queryFn: getRegions,
    });
  };
  ```

  ```typescript
  const { data: regions, refetch } = useGetRegionsQuery();

  ...

  return <div>{regions}</div>;
  ```

- CRUD 중 Create, Update, Delete의 경우 - `useMutation` 사용

  ```typescript
  export const usePostPaymentsTossMutation = () => {
    return useMutation({
      mutationKey: QUERY_KEYS.POST_PAYMENTS_TOSS,
      // mutationFn을 아래처럼 작성하면 mutate 또는 mutateAsync를 사용할 때 body 값을 전달할 수 있습니다.
      mutationFn: (body: PostPaymentsTossBody) => postPaymentsToss({ body }),
    });
  };
  ```

  ```typescript
  const { mutateAsync } = usePostPaymentsTossMutation();

  const response: PostPaymentsTossResponse = await mutateAsync({
    paymentKey,
    orderId,
    amount: parseInt(amount),
  });
  ```

  ```typescript
  const { mutateAsync: postPaymentsToss } = usePostPaymentsTossMutation();

  const response: PostPaymentsTossResponse = await postPaymentsToss({
    paymentKey,
    orderId,
    amount: parseInt(amount),
  });
  ```

<br />

### zustand

- zustand store는 `/stores` 폴더에 도메인 폴더를 만들어 작성합니다.

<br/>

### custom hook vs. util

- custom hook과 util 함수는 코드의 중복을 줄이고 재사용 가능한 로직을 분리한다는 점에서는 공통적입니다.
- custom hook은 내부에 react hook이 포함되는 경우 사용합니다. (`/hooks` 에 작성)
- react hook이 꼭 필요하지 않은 로직은 util 함수로 분류합니다. (`/utils` 에 작성)

<br/>
<br/>