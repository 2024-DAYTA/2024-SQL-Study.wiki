다양한 문제 풀이
================
기타 문법 학습(COALESCE, NULLIF, Window 함수 등)
--------------------------------------------------
> BOOLEAN 값 비교
- True, False(or Null)
    - (flag is True) == (flag = True)는 동일 표현
    - (flag is True) == (flag is not False) ?
        - NULL 레코드가 있다면 동일 표현이 아님

> NULL 값 비교
- IS, IS NOT으로만 비교해야 함 (=, != 사용X)

> 공백이 있는 필드 이름/예약된 키워드를 필드 이름으로 사용하는 방법
- group(예약어), mailing address(공백 있는 이름) -> 에러 발생 
    - "group", "mailing address" 큰 따옴표로 묶어 사용 가능

> COALESCE 함수
- NULL 값을 다른 값으로 바꿔주는 함수
- COALESCE(exp1, exp2, exp3, ...)
    - exp1부터 인자를 살펴 NULL이 아닌 값이 나오면 그 값으로 리턴/모두 NULL이면 NULL 리턴

> NULLIF 함수
- NULLIF(param1, param2)
    - param1, param2의 값이 같으면 NULL 리턴/다르면 param1 사용

> ROW_NUMBER
- 특정 조건에서 레코드에 일련번호 부여
- (예) 같은 user_id일 때 일련번호를 매기는 새로운 컬럼 생성
    - 사용자별로 시간순 일련번호를 매기고 싶을 때 등
- 대표적인 SQL Window 함수
```
SELECT userid, ts, channel,
    ROW_NUMBER() OVER(PARTITION BY userid ORDER BY ts) forward_seq, -- userid, ts 기준으로 오름차순 정렬
    ROW_NUMBER() OVER(PARTITION BY userid ORDER BY ts DESC) backward_seq -- userid, ts 기준으로 내림차순 정렬
FROM raw_data.user_session_channel usc
LEFT JOIN raw_data.session_timestamp st ON usc.sessionid = st.sessionid;
```
>> Window + Aggregate 함수
```
SELECT
    value,
    SUM(value)
    OVER(order by value rows between 2 preceding and 2 following) AS rolling_sum -- 레코드를 앞, 뒤 2개씩 더해 새로운 컬럼 생성
FROM adhoc.rows_test;
```
