## react-query

- 전역 레이어를 어떻게 분리할건지 이야기 나눠주면, 스쿼드 단에서 적용 시키는 방법

### 고민거리

- useFetch 훅으로 된 데이터 패칭을 useQuery로 옮긴다.
- CUD를 useMutation으로 옮긴다.
- useMutation, useQuery 훅 분리에 대한 고민
- key 관리
- 옵션
    - 페이지네이션
    - staleTime, cacheTime
    - onError, onSuccess
    - enable false 처음에는 fetch하고, 이후에는 한다.
    - retry
    - 에러 처리
        - onError
        - useErrorBoundary
        - error / isError
- useInfinityQuery

### 공부 해오기

어떤 것을 중심으로?

- fetcher 분리
- 훅 분리를 어떻게 할지? (한다면 어떻게, 안한다면 어떻게?)
- 옵션 공부하기
- queryClient
    - refetch vs inValidate
- TS 적용 방법
- 파일을 분리하면 TS로 정의하자!

### 같이 공부하기

- 일요일 2시 만나서 하기

공부자료 공유하기