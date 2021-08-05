**목적** : 이슈가 생성된 날짜를 계산하여 경과시간을 도출한다.

**HOW?**

자칫 복잡해질 수 있는 로직을 함수형 프로그래밍을 활용하여 깔끔하고 보기 쉬운 코드를 작성하였습니다.

[코드](https://github.com/JUNGYUN-Daegu/issue-tracker/blob/FE-dev/FE/issue-tracker/src/components/issues/tableMain/Issue.tsx)

```tsx
import pipe from '@utils/pipe';
import {
  checkIfDayPassedFromCreation,
  getCreatedTime,
  getRenderingText,
  getTimeGapFromCreation,
  getTime,
  getTotalMinutesBetweenGap,
} from '@utils/renderTimeText';

const currentTime = new Date().getTime();
const noticeTimePassed = pipe(
  getCreatedTime,
  getTimeGapFromCreation(currentTime),
  getTotalMinutesBetweenGap,
  checkIfDayPassedFromCreation,
  getTime,
  getRenderingText
)(created_time);

return <span>{noticeTimePassed}</span> // 예시
```

**시간을 구하는 함수들**

```tsx
const getCreatedTime = (time: string): number => new Date(time).getTime();

const getTimeGapFromCreation =
  (currentTime: number) => (createdTime: number) => {
    return currentTime - createdTime;
  };

const getTotalMinutesBetweenGap = (time: number) => time / 1000 / 60;

const checkIfDayPassedFromCreation = (minutes: number) => [
  minutes > 24 * 60,
  minutes,
];

const getTime = (checkDayArr: [boolean, number]) => {
  const [isDayPassed, minutes] = checkDayArr;
  return isDayPassed
    ? { id: 'day', time: minutes / 60 / 24 }
    : { id: 'minute', time: minutes };
};

const getRenderingText = ({ id, time }: Time) => {
  if (id === 'day') return `${Math.floor(time)}일 전`;
  if (time < 60) return `${Math.floor(time)}분 전`;
  return `${Math.floor(time / 60)}시간 전`;
};

type Time = {
  id: string;
  time: number;
};

export {
  getCreatedTime,
  getTimeGapFromCreation,
  getTotalMinutesBetweenGap,
  checkIfDayPassedFromCreation,
  getTime,
  getRenderingText,
};
```

**Pipe**

```tsx
const pipe =
  (...fns: any) =>
  (args: any) =>
    fns.reduce((acc: any, fn: any) => fn(acc), args);

export default pipe;
```