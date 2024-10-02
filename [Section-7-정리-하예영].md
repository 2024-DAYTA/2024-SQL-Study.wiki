# 트랜잭션
> 트랜잭션의 필요성 : 데이터의 정합성과 완결성 보장
1. A의 계좌로부터 인출하는 SQL;
2. B의 계좌로부터 입금하는 SQL; (!! 이 작업 중 에러 발생)
- 어떻게 해야할까?
  - 인출 이전의 상태로 되돌아 가는 것이 해법
  - 이 작업들의 결과를 임시로 저장했다가 모두 성공하면 실제 테이블들로 반영: 이게 ***트랜잭션***

> 트랜잭션이란?
- 데이터 정합성이 깨질 수 있는 다수의 SQL들을 마치 하나의 작업처럼 처리
  - 이는 DDL이나 DML 중 테이블 수정/삭제와 레코드 수정/추가/삭제한 것에만 의미가 있음.
  - 즉 연속적으로 발생하는 데이터 변경을 대상으로 함


- 은행 계좌 이체가 아주 좋은 예
  - 계좌 이체 : 인출과 입금의 두 과정으로 이뤄짐
    - 만일 인출은 성공했는데 입금이 실패한다면?
    - 이 두 과정은 동시에 성공하던지 실패해야함 -> Atomic 해야한다는 의미
  - 이런 과정들을 SQL에서는 트랜잭션으로 묶어주어야함
  - 조회(SELECT)만 한다면 이는 트랜잭션을 사용할 이유가 없음

> 트랜잭션의 사용
```
BEGIN;
    A의 계좌로부터 인출;
    B의 계좌로 입금;
END;
```
- BEGIN과 END 사이에 있는 명령어들으 마치 하나의 명령어처럼 처리됨. 다 성공하던지 다 실패하던지 둘 중 하나가 됨
- 둘 다 성공해야지만 DB에 쓰여짐
- END 대신 COMMIT을 사용해도 됨
    - BEGIN 이후 END가 호출되기 전까지 변경 사항은 반영되지 않음
- 만일 BEGIN 전의 상태로 명시적으로 돌아가고 싶다면 ROLLBACK을 실행
  - ROLLBACK과 ABORT는 동일

> 트랜잭션 문법
```agsl
BEGIN; // (BEGIN TRANSACTION)
DELETE FROM adhoc.name_gender;
ROLLBACK; // (ABORT 쓸 수도 있음)

BEGIN;
DELETE FROM adhoc.name_gender;
COMMIT; // (END로 쓸 수도 있음)
```
> 트랜잭션 사용예 : CTAS로 ELT를 구현하는 경우
```agsl
DROP TABLE IF EXISTS analytics.channel;
CREATE TABLE analytics.channel AS
SELECT DISTINCT channel FROM raw_data.user_session_channel;
```
- 위와 같은 코드는 트랜잭션으로 묶어주는게 좋음
- 하지만 그렇다 하더라도 CREATE TABLE을 할 때 레코드들을 확인할 수 없음
- 그래서 보통 실무에서는 
    1. 임시테이블에 CTAS 적용 (temp_channel)
    2. 임시테이블 대상 데이터 품질 테스트
    3. 원본테이블 삭제
    4. 임시 테이블 이름을 원본 테이블 이름으로 변경
- 위의 절차에서 3번과 4번을 트랜잭션으로 묶음
