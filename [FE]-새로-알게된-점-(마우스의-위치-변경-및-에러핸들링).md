```js
function handleCursorFocus(e) {
  const input = document.querySelector("#input");
  console.log(e.target.selectionStart);
  if (input.createTextRange) {
    const part = input.createTextRange();
    part.move("character", 1);
  } else input.setSelectionRange(3, 3);
}

document.querySelector("#input").addEventListener("click", handleCursorFocus);
```

마우스의 위치를 변경해준다.

----

## 에러핸들링

```js
const handleError = (status: number, errorText: string) => {
  if (status >= 400) throw errorText;
};

const wholeIssueLists = selectorFamily({
  key: 'wholeIssueLists',
  get: (isClosed) => async () => {
    try {
      const res = await fetch(`${issueAPI}?closed=${String(isClosed)}`);
      handleError(res.status, issueListErrorMsg);
      const issues = await res.json();
      return issues;
    } catch (error) {
      if (typeof error === 'object') throw urlErrorMsg;
      throw error;
    }
  },
});
```

잘못된 URL 요청은 catch에서 잡지 못했다.
fetch에서 `TypeError: failed to fetch` 오류로 렌더링에 문제가 생겼음

서버에 요청이 가면 400이상인 에러는 handleError에서 잘 처리함 error 메시지를 받아 에러 컴포넌트에 전달하였다.

에러로 인해 페이지를 렌더링 못한다면 그건 치명적일듯

error 메시지는 string, 잘못된 주소 요청으로 인한 error는 객체로 
에러컴포넌트에서 object를 받아 렌더링 오류 발생

에러처러의 반환을 모두 string으로 맞추었다.



