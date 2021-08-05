**목표** : 사용자가 지정한 조건에 따라 필터링을 한 후 결과를 출력한다.

**HOW**: 각 query의 key와 value값을 상태로 관리하고 조합하여 서버에 queryString을 담아 GET 요청

key와 value를 가지고 있는 querySet을 Recoil의 atom으로 관리하고, Selector 함수 내에서 Pipe 함수를 이용해 조합하여 query문을 만들었습니다.

[코드](https://github.com/somedaycode/issue-tracker/blob/FE-dev/FE/issue-tracker/src/store/atoms/issueList.ts)

```tsx
import pipe from '@utils/pipe';
import { getQueryStringified, getQueryWhichHasValue } from '@utils/query';

// reRendering을 위한 trigger
const formerDataKey = atom({
  key: 'formerDataKey',
  default: 0,
});

// 조건에 따른 필터링을 위한 query의 key, value 상태
const querySet = atom<QuerySet>({
  key: 'querySet',
  default: {
    closed: 'false',
    author: null,
    assignee: null,
    label: null,
    milestone: null,
  },
});

// querySet을 인자로 받아 pipe를 통해 queryString을 생성합니다.
const queryString = selector({
  key: 'queryString',
  get: ({ get }) => {
    const queryStringified = pipe(
      get,
      getQueryWhichHasValue,
      getQueryStringified
    )(querySet);
    return queryStringified;
  },
});

const wholeIssueLists = selector({
  key: 'wholeIssueLists',
  get: async ({ get }) => {
    get(formerDataKey);
    try {
      const query = get(queryString);
      const url = `${issueAPI}?${query}`;
      const res = await fetchWithAuth(url, issueListErrorMsg);
      const issues = await res.json();
      return issues;
    } catch (error) {
      if (typeof error === 'object') throw urlErrorMsg;
      throw error;
    }
  },
});
```

쿼리를 위한 Utils

```tsx
const getQueryWhichHasValue = (queryObj: QuerySet) => {
  return Object.entries(queryObj)
    .filter(([_, value]) => value !== null)
    .reduce((query: QueryReduce, cur: any) => {
      const [queryKey, queryValue] = cur;
      query[queryKey] = queryValue;
      return query;
    }, {});
};

const getQueryStringified = (queryObj: QuerySet) => {
  return Object.entries(queryObj)
    .map((keyValue) => keyValue.join('='))
    .join('&');
};

export { getQueryWhichHasValue, getQueryStringified };
```

```tsx
const pipe =
  (...fns: any) =>
  (args: any) =>
    fns.reduce((acc: any, fn: any) => fn(acc), args);

export default pipe;
```