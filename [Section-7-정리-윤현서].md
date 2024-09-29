기타 고급 SQL 문법과 트랜잭션
============================
트랜잭션 소개
-------------
> 트랜잭션이란?
: SQL 데이터베이스에 존재하는 데이터들의 정합성과 완결성을 보장해주는 문법
- 데이터 정합성을 해칠 수 있는 다수의 SQL들을 마치 하나의 작업처럼 처리하는 것
    - 테이블 수정/삭제, 레코드 수정/삭제/추가에서 의미가 있음
    - 연속적으로 발생하는 데이터 변경을 대상으로 함(은행 인출, 입금 등)
- 데이터의 변화가 생기는 두 작업에서 작업들의 결과를 임시로 저장했다가 모두 성공하면 실제 테이블로 반영 / 에러가 발생하면 이전의 상태로 되돌아감
- 인출 입금이 하나의 명령어처럼 처리됨(같이 성공하거나 실패하거나)
- BEGIN 이후의 변경은 END가 호출되기 전까지 데이터베이스에 반영되지 않음
- BEGIN 전의 상태로 명시적으로 되돌아가기 위해서는 ROLLBACK(=ABORT) 실행
```
BEGIN
    (인출)
    (입금)
END; -- COMMIT과 동일(BEGIN 이후의 변경이 실제로 반영됨)
```

> 파이썬으로 구현 예
```
try:
    duckdb_con.execute("BEGIN;") #트랜잭션 시작
    duckdb_con.execute("DROP TABLE IF EXISTS raw_data.user_balnace; ")
    duckdb_con.execute("COMMIT;") #트랜잭션 완료
except Exception as e:
    duckdb_con.rollback()
```

기타 고급 문법 소개
------------------
- UNION, EXCEPT, INTERSECT
- STRING_AGG
- WINDOW
- JSON 파싱 함수

> UNION, EXCEPT, INTERSECT
- 각 SELECT간 필드들의 수와 타입이 맞아야 함.
- UNION(합집합)
    - 여러 개의 테이블이나 SELECT 결과를 하나의 결과로 합침
    - UNION ALL: 각 SELECT의 결과 그대로 리턴
    - UNION: 중복되는 SELECT로부터 리턴되는 경우 중복을 제거하고 리턴함
- EXCEPT(차집합)
    - 하나의 SELECT 결과에서 다른 SELECT 결과를 빼줌
- INTERSECT(교집합)
    - 여러 개의 SELECT문에서 같은 레코드만 찾아줌

> STRING_AGG
- GROUP BY에서 사용되는 Aggregate 함수 중 하나
- 문자열을 기준으로 어떤 지정된 기준으로 묶어주는 역할 

> LAG 함수
- LAG(channel, 1) OVER(PARTITION BY userId ORDER BY ts) prev_channel
     - userId, timestamp를 기준으로 1단계 이전의 channel 값을 prev_channel로 정의된 새로운 컬럼에 적재

> JSON Parsing 함수
- JSON의 포맷을 이미 아는 상황에서 사용 가능
