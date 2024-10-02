# GROUP BY와 AGGREGATE 함수 학습

-----------------

> GROUP BY & Aggregate 함수
- 테이블의 레코드를 그룹핑하여 그룹별로 다양한 정보를 계산
- 이는 두 단계로 이뤄짐
  - 먼저 그룹핑을 할 필드를 결정 (하나 이상의 필드가 될 수 있음)
    - GROUP BY로 지정 (필드 이름을 사용하거나 필드 일련번호를 사용)
  - 다음 그룹별로 계산할 내용을 결정
    - 여기서 Aggregate 함수를 사용
    - COUNT, SUM, AVG, MIN, MAX...
      - 보통 필드 이름을 지정하는 것이 일반적 (AS)
      - COUNT(1) AS cnt

> GROUP BY & Aggregate 함수 사용
1. 월별 세션 수를 계산 하는 SQL
   - raw_data.session.timestamp를 사용 (sessionId와 ts 필드. sessionID가 기본키)
   - 그룹 키(GROUP BY)는 ts에서 뽑아낸 연도-월
   - 집계할 정보는 COUNT 
<br/>
<br/>
   ```
   SELECT
      LEFT(ts::varchar, 7) AS mon,
      COUNT(1) AS session_count
   FROM rqw_data.session_timestamp
   GROUP BY 1
   ORDER BY 1;
   ```
2. 가장 많이 사용된 채널은 무엇인가?
   - 가장 많이 사용되었단느 정의는?
     - 사용자 기반 아니면 세션 기반?
   - 필요한 정보 - 채널 정보, 사용자 정보 혹은 세션 정보
   - 먼저 어느 테이블을 사용해야하는지 생각!
     - user_session_channel? userId, sessionId, channel
     - session_timestamp? sessionId, ts
     - 혹은 이 2개의 테이블을 조인해야하나? -> NO
   ```
   SELECT
     channel,
     COUNT(1) AS session_count,
     COUNT(DISTINCT userId) AS user_count
    FROM raw_data.user_session_channel
   GROUP BY 1
   ORDER BY 2 DESC;
   ```
# JOIN
- JOIN 이란?
  - 두 개 혹은 그 이상의 테이블들을 공통 필드 ("조인키")를 가지고 병합
    - 다수의 테이블들로 분산되어 있던 정보를 통합하는데 사용
  - JOIN의 결과는 방식에 상관없이 양쪽의 필드를 모두 가진 새로운 테이블 생성
    - 조인의 방식에 따라 다음 두 가지가 달라짐
      - 어떤 레코드들이 선택되는지?
      - 어떻게 필드들이 채워지는지?

> JOIN의 예
- INNER JOIN
  - 먼저 양쪽에 조인이 가능한 필드가 있어야함
  - 테이블의 공통 조인키를 통해 머지
  - "일치하는 키가 있는 레코드들만" 선택됨

- FULL JOIN : 왼쪽 테이블과 오른쪽 테이블의 모든 레코드들을 리턴함 (매칭되는 경우에만 양쪽 테이블들의 모든 필드들이 채워진 상태로 리턴됨) 
- CROSS JOIN : 왼쪽 테이브로가 오른쪽 테이블의 모든 레코드들의 조합을 리턴함 (조인키가 필요없음)
- LEFT JOIN 
  - 왼쪽 테이블의 모든 레코드들을 리턴하며, 오른쪽 테이블의 필드는 왼쪽 레코드와 매칭되는 경우(ON 뒤의 조건을 만족하는 경우)에만 채워진 상태로 리턴됨, 나머지 레코드들의 필드는 넓값으로 채워짐
- RIGHT JOIN :
- SELF JOIN : 동일한 테이블을 alias를 달리해서 자기 자신과 조인함
   
> JOIN 문법
```
SELECT A.*, B.*
FROM raw_data.table1 A
___ JOIN raw_data.table2 B ON A.key1 = B.key1 and A.key2 = B.key2
WHERE A.ts >= '2019-01-01';
```

> JOIN시 주의점
- 조인 대상 테이블들로 무엇이 필요하고 그들간의 조인키가 무엇인지 결정
  - 조인 키에 중복이 있는지 확인
- 어느 테이블을 베이스로 잡을지 (From) 결정해야함
  - 그게 왼쪽 (LEFT) 테이블이 됨
- 조인 관계가 앞서 6가지 중 어느 것인지 결정
  - 완전한 one to one: user_session_chaanel & session_timestamp
  - 한쪽이 부분집합이 되는 one to one : user_session_channel & session_transaction
    - 무엇이 왼쪽 테이블인지에 따라 LEFT JOIN 이나 RIGHT JOIN이 필요
  - 조인 후 GROUP BY가 필요한지 확인
    - 일대일, 일대다, 다대일, 다대다

# CTAS, CTE
> CTAS : SELECT를 가지고 테이블 생성
- 간단하게 새로운 테이블을 만드는 방법
- 자주 조인하는 테이블들 -> CTAS를 사용해서 주기적으로 미리 조인해두면 편리해짐
  - 이 스케줄링에 Airflow와 같은 툴을 많이 사용함

```
DROP TABLE IF EXISTS analytics.session_summary;
CREATE TABLE analytics.session_summary AS
SELECT B.*, A.ts
FROM raw_data.session_timestamp A
JOIN raw_data.user_session_channel B ON A.sessionid = B.sessionid;
```

> CTE
- SELECT를 하기 전에 임시 테이블을 만들어서 사용하는 것이 가능 
  - 임시 테이블을 별도의 CREATE TABLE로 생성하는 것이 아니라
  - SELECT 문의 앞단에서 하나의 SQL 문으로 생성
- 문법은 아래와 같은 (channel과 temp라는 임시 테이블을 생성)
```agsl
WITH channel AS (
  select DISTINCT channel from raw_data.user_session_channel
),
temp AS (
  select....
),
...
SELECT *
FROM channel c
JOIN temp t ON c.userId = t.userId
```

# 데이터 품질 확인 방법들
1. 중복 레코드 체크하기
2. 최근 데이터의 존재 여부 체크하기
3. Primary key uniquenes 가 지켜지는지 체크하기
4. 값이 비어있는 컬럼들이 있는지 체크하기
- CTAS 사용시 중요하며 위 테스트들을 아래에 적용해야함
  - 입력 테이블들
  - 결과 테이블들

> 중복 레코드 체크하기
- 다음 두 개의 카운트를 비교
- ```
  SELECT COUNT(1)
  FROM analytics.session_summary;
  
  SELECT COUNT(1)
  FROM (
    SELECT DISTINCT userId, sessionId, ts, channel
    FROM analytics.session_summary


> 최근 데이터의 존재 여부 체크하기 
- 타임 스탬프 필드를 찾아서 범위를 확인해 볼 것 !
- ```
  SELECT MIN(ts), MAS(ts)
  FROM analytics.session_summary;
  
> Primary key uniqueness가 지켜지는지 체크하기
- 테이블에서 레코드를 유일하게 지칭 가능한 필드를 찾아 유일한지 확인
- ```
  SELECT sessionId, COUNT(1)
  FROM analytics.session_summary
  GROUP BY 1
  ORDER BY 2 DESC
  LIMIT 1;

> dbt란 (data build tool)
- ELT용 오픈소스
- 다양한 데이터 웨어하우스를 지원
  - Redshift, Snowflake, Bigquery, Spark, DuckDB
- 클라우드 버전도 존재
<br/> <br/>
- dbt로 달성할 수 있는 일
  - 데이터 품질 테스트 및 에러 보고
  - 데이터간 리니지 확인 가능
 