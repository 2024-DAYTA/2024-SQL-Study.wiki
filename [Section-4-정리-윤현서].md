SQL 기본 학습: DDL + SELECT
==============================
SQL소개(DDL)
------------
> 다양한 SQL 언어
- 표준어, 사투리처럼 표준 SQL이 있고, 각 DB마다 조금씩 사용법에 차이가 있음
- 이번 강의는 DuckDB 기준

> SQL 기본
- 다수의 SQL문을 실행한다면 세미콜론으로 분리
    - SQL1;SQL2;SQL3
- SQL 주석
    - --: 인라인 한줄짜리 주석
    - /* -- */
- SQL 규칙
    - 팀 내 공통 포맷 필요 (SQL 키워드는 대문자로 사용 등)
    - 테이블/필드 이름의 명명규칙(단수형 vs. 복수형, 단어 사이 표현 등)
- SQL DDL: 테이블 구조 정의 언어
    - CREATE TABLE: 테이블명, 테이블을 구성하는 컬럼의 이름, 타입 생성, 속성 지정(레코드 적재X)
    - CREATE TABLE ... AS SELECT: CTAS: 테이블 생성 + 테이블 내용 채우기(적재)
    - DROP TABLE: 필요없는 테이블 삭제 

> CREATE TABLE
- 테이블 이름 지정
- 테이블 구성 컬럼 지정(이름, 타입, 그 외 속성 지정)
- 기본 키(PK): 하나의 레코드를 유일하게 지칭할 수 있는 키
- 필드 NULL 값 설정 가능 여부(기본 키는 NULL을 가질 수 없음)
    - channel varchar(32) NULL// null값을 가질 수 있다는 의미
    - channel varchar(32) NOT NULL// null값 금지(null인 데이터는 적재되지 않음)
- 필드의 기본값 설정
    - channel varchar(32) default 'Naver'
```
CREATE TABLE IF NOT EXISTS raw_data.user_session_channel (
    userid int,
    sessionid varchar(32) primary key, //기본 키 지정
    channel varchar(32) NULL 
);
```

> CREATE TABLE AS SELECT
- CTAS: SELECT의 결과로 새로운 테이블 생성
     - CREATE TABLE table_name AS SELECT

> ALTER TABLE
- 테이블 이름 변경
    - ALTER TABLE [현재 테이블명] RENAME TO [새 테이블명];
- 새로운 컬럼 추가
    - ALTER TABLE [테이블명] ADD COLUMN [필드명] [필드타입];
- 기존 타입 이름 변경
    - ALTER TABLE [테이블명] RENAME COLUMN [현재 필드명] to [새 필드명];
- 기존 컬럼 제거
    - ALTER TABLE [테이블명] DROP COLUMN [필드명];

> DROP TABLE
- DROP TABLE table_name;
    - 없는 테이블에서 시도하면 에러
    - DROP TABLE IF EXISTS 로 에러 방지 가능
- 테이블에서 레코드 선별적 삭제
    - DELETE FROM 문법에서 WHERE 사용
- 테이블에서 모든 레코드 삭제
    - DELETE FROM
    - TRUNCATE [TABLE] table_name;

DML 소개와 실습
-----------------
> SQL DML 종류
- 레코드 적재: INSERT INTO / COPY
- 레코드 삭제: DELETE
- 레코드 수정: UPDATE SET
- 레코드 질의: SELETE(나중에)

> INSERT INTO, COPY
```
-- 두 개의 레코드를 동시에 적재
INSERT INTO adhoc.test VALUES (1, 2, 'busan'),(2,3,'san jose');
-- 기본값 사용
INSERT INTO adhoc.test (id, value) VALUES (1, 100);
-- 파일로부터 로딩 
INSERT INTO raw_data.nps SELECT * FROM 'nps.csv';
```

> UPDATE
- 레코드 내용 수정에 사용
```
UPDATE raw_data.nps
SET score = 8
WHERE id = 1;
```

> DELETE
```
DELETE FROM analytics.channel_list;
-- 삭제 조건
DELETE FROM raw_data.nps
WHERE score = 10;
```

SELECT 소개
------------
> SELECT란?
- 테이블에 저장된 정보를 활용하기 위한 질의 언어
- 필드의 값들로부터 새로운 정보 추출 (함수, 사칙연산, CASE WHEN 등으로 변환)
- 같은 필드 값을 같은 레코드들을 그룹핑해서 다양한 연산(카운트, 합산, 평균, 표준편차) 수행
- 다수의 테이블을 조합해 새로운 정보 생성

> SELECT 문법
- 테이블/레코드로부터 값 읽어올 때 사용
    - SELECT [DISTINCT(유일한 값)] [필드1], [필드2], ... FROM [테이블]
``` 
SELECT *
FROM raw_data.user_session_channel
LIMIT 10;
```

> SELECT DISTINCT와 레코드 수 카운트
- 유일한 채널 이름을 알고 싶은 경우(중복 제거)
    - SELECT DISTNCT channel FROM raw_data.user_session_channel; 
- COUNT 함수: SELECT 조건에 만족하는 레코드 수 계산 / 인자에 따라 동작 다름 

> CASE WHEN
- 필드 값의 변환을 위해 사용 가능
- 여러 조건을 사용하여 변환하는 것도 가능
```
CASE
    WHEN 조건1 THEN 값1 //WHEN 조건에 참 => 값1
    ...
    ELSE 값 N// WHEN 조건에 거짓 => 값N
END 필드 이름
-- 예
SELECT
    channel,
    CASE
        WHEN channel in ('Facebook', 'Instagram') THEN 'Social-Media'
        WHEN channel in ('Google', 'Naver') THEN 'Search-Engine'
        ELSE 'Something-Else'
    END channel_type
FROM raw_data.user_session_channel;
```

> WHERE
- IN
    - WHERE channel in ('Google', 'Youtube')
        - WHERE channel = 'Google' OR channel = 'Youtube'
        - channel 이 구글이거나 유튜브인 데이터
    - NOT IN : '구글'이거나 '유튜브'인 데이터 제외 전부
    - LIKE and ILIKE
        - LIKE: 대소문자 구분 문자열 매칭
        - ILIKE: 대소문자 구분X
        - WHERE channel LIKE 'G%' -> 대문자/소문자 G로 시작하는 모든 채널 매칭 

> STRING
- LEFT(str, N)
- REPLACE(str, exp1, exp2)
- UPPER(str)
- LOWER(str)
- LEN(str)
- LPAD, RPAD //왼쪽, 오른쪽부터 패딩
- SUBSTRPING

> ORDER BY
- 필드 이름 / SELECT 문에서의 일련번호로 순서 지정
- 디폴트 순서는 오른차순
    - 내림차순은 DESC (ORDER BY 1 DESC)
- DuckDB에선 NULL값은 마지막에 놓임

> 날짜/시간 관련 함수
- DATE Conversion
    - 타임존 관련 변환
    - DATE_PART
    - DATE_TRUNC
- STRFIME: 타임스탬프 -> 문자열 변환
- STRPTIME: 문자열 -> 타임스탬프 변환

> 타입 변환(CASTING)
- :: 오퍼레이터 사용
    - category::float
- cast 함수 사용
    - cast(category as float)

> 복합 타입
- LIST
- ARRAY
- STRUCT
- MAP
- UNION
