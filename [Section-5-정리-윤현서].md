GROUP BY와 JOIN과 CTAS/CTE/Subquery 학습
==========================================
GROUP BY와 AGGREGATE 함수 소개 및 실습
--------------------------------
> 흔히 생기는 데이터 분석 케이스
- 특정 필드를 기준으로 레코드들의 그룹 생성, 비교
    - GROUP BY: 특정 필드 기준으로 그룹 생성 -> 각 그룹 내에서 Aggregate 함수(집계 함수)로 특정 통계 계산
   
> GROUP BY & Aggregate 함수
- 테이블의 레코드를 그룹핑 > 그룹별로 다양한 정보 계산
    1) 그룹핑할 필드 결정 - GROUP BY로 지정(필드 이름/일련변호 사용)
    2) 그룹별로 계산할 내용 결정 - Aggregate 함수(COUNT, SUM, AVG, MIN 등)
- 월별 세션 수 계산 예
```
SELECT
    LEFT(ts::varchar, 7) AS mon, --timestamp -> varchar 형변형, 7자리로 자름(YYYY-MM)
    COUNT(1) AS session_count -- 
FROM raw_data.session_timestamp
GROUP BY 1 -- GROUP BY mon
ORDER BY 1;
```
- 월별 유니크한 사용자 수
```
SELECT 
    STRFTIME(A.ts, '%Y-%m') AS month, -- LEFT(ts::varchar, 7) = DATE_TRUNC('month', A.ts) = SUBSTRING(A.ts::varchar, 1, 7)
    COUNT(DISTINCT B.userid) AS mau
FROM raw_data.session_timestamp A
JOIN raw_data.user_session_channel B ON A.sessionid = B.sessionid
GROUP BY 1 -- 첫 번째 열로 그룹 GROUP BY month = GROUP BY STRFTIME(A.ts, '%Y-%m') 
ORDER BY 1 DESC;
```

JOIN
-----
> JOIN이란
- 두 개 혹은 그 이상의 테이블들을 공통 필드(조인 키)를 가지고 병합
    - 다수의 테이블들로 분산되어 있던 정보를 통합할 때 사용

> INNER JOIN
- 양쪽에 조인이 가능한 필드(조인 키를 가진 필드)가 있어야 함.
- 일치하는 키가 있는 레코드만 선택됨(교집합 레코드만 선택)

> JOIN의 종류
- INNER JOIN(DEFAULT): 매칭이 되는 경우에만 리턴
- FULL JOIN: 왼쪽, 오른쪽 모든 레코드 리턴 / 매칭되는 경우만 필드가 채워짐, 매칭되지 않으면 NULL
- CROSS JOIN: 두 테이블에 존재하는 모든 레코드들의 조합 FLXJS 
- LEFT JOIN: 왼쪽 테이블의 모든 레코드 리턴, 오른쪽 테이블의 필드는 왼쪽 레코드와 매칭되는 경우에만 채워져 리턴
- RIGHT JOIN: LEFT JOIN과 반대로 작동됨
- SELF JOIN: 왼쪽, 오른쪽 테이브이 동일한 경우(별칭은 다른 이름으로 부여해야 함)

> JOIN 문법
```
SELECT A.*, B.*
FROM raw_data.table1 A -- 왼쪽 테이블
(종류) JOIN raw_data.table2 ON A.key1 and A.key2 = B.key2 -- on 키워드 뒤의 조건 = join 키 필드
WHERE A.ts >= '2019-01-01';
```

> JOIN 주의점
- 조인 대상 테이블들로 무엇이 필요하고, 그들 간의 조인키가 무엇인지 결정
- 조인 키에 중복 검사
- 어느 테이블을 베이스로 잡을지 결정 -> 왼쪽 테이블
- 종류(INNER, FULL, LEFT, RIGHT 등) 결정
- 조인 후 GROUP BY 필요한지 확인(일대일, 일대다, 다대일, 다대다 확인)

CTAS, CTE, Subquery 소개
---------------------------
> CTAS
: CREATE TABLE ~ AS SELECT
- 새로운 테이블 생성 방법

> CTE
: SELECT 하기 전 임시 테이블 만들어 사용 가능
    - SELECT 문 앞단에서 하나의 SQL문으로 생성 -> 실행이 끝나면 삭제됨
```
WITH channel AS (
    select DISTINCT channel from raw_data.user_session_channel
),
temp AS ( ... )
```

> CTE vs. Subquery
- CTE 는 임시 테이블을 앞단에서 생성, 뒤에서 재사용이 가능해 가독성이 좋음
- Subquery는 FROM 문에서 임시 테이블 생성
- 두 방식의 성능 차이는 거의 없음

테이블 품질의 중요성
--------------------
> 항상 시도해봐야하는 데이터 품질 확인 방법
- 중복 레코드 체크
    - 중복을 제거한 Subquery, CTE의 카운트와 원본 데이터의 카운트 비교로 테스트 가능 
- 최근 데이터 존재 여부 체크
    - 타임스탬프 필드를 찾아 범위 확인(MIN(ts), MAX(ts) 확인)
- 기본 키 유일성 보장 체크
- 결측값 체크
    - NULL값 카운트
- CTAS 사용 시 중요 -> 위의 체크 사항을 입력 테이블, 결과 테이블에 적용해야 함

> dbt
: Data Build Tool
- 데이터 품질 테스트 및 에러 보고
- 데이터간 리니지 확인 가능
    - 데이터 웨어하우스를 구축한지 시간이 지나면 관리하기 힘듦 -> 데이터간 리니지(=테이들 간 의존관계) 확인 용이
- Fact 테이블의 증분 로드
    - Fact 테이블:정량적 데이터(사용자가 '어떤 물건'을 구매했는지)
    - 지속적으로 증가함
- Dimension 테이블 변경 추적
    - Dimension 테이블: 정석적인 데이터('사용자', '물건'에 관한 정보)
- 용이한 문서 작성


