## API 사용하기

- API 호출에 사용되는 함수 및 use hook은 `app/config/api.ts` 에 정의되어 있습니다.

### GET Example
```ts
import { useGetRequest } from '../../config/api'; // 경로는 현재 파일 위치에 따라 달라질 수 있음.

const TestScreen: React.FC = () => {
  const { data, error } = useGetRequest('/room'); // url 파라미터 추가. 이 때 url은 실제 서버 url에서 /api 뒷부분만 작성.
  if (data === undefined) {
    // 로딩중 또는 실패 시 로직
  }
  return (
    <Box>{data.someData}<Box> // 불러온 data를 사용
  )
};
```

### POST Example
```ts
import { callAPI } from '../../config/api';

...

// post를 실행할 이벤트 리스너
const createRoom = () => {
  // 순차적으로 url, 메서드, body에 들어가는 객체를 파라미터에 추가. 이 때 url은 실제 서버 url에서 /api 뒷부분만 작성.
  callAPI('/room', 'POST', {
    title: 'string',
    maxCapacity: 0,
    startDate: '2021-11-10',
    endDate: '2021-11-10',
    winCondition: 'MAX_PROFIT_RATE',
  })
    .then((res) => res.json())
    .then((res) => {
      console.log(res);
      // 성공 로직
    })
    .catch((err) => {
      console.error('Error:', err);
      // 실패 로직
    });
};
```