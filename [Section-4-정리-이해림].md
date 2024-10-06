### SQL 소개 (DDL)<br/>
* 먼저 다수의 SQL 문을 실행한다면 세미콜론으로 분리 필요
* SQL 주석
* SQL 규칙정하기
  * 팀 프로젝트라면 팀에서 사용하는 공통 포맷이 필요
  * SQL 키워드는 대문자를 사용한다던지 하는 포맷팅 규칙 (테이블/필드 이름의 명명 규칙 {단수vs복수}, 단어 사이 {_띄어쓰기 혹은 대문자시작})

SQL DDL: CREATE TABLE<br/>
일반적으로 기본키 속성을 지정할 수 있으나 유일성 보장은 안 됨. 그러나 DuckDB 보장<br/>
필드 null 값 설정 가능 여부 (기본키는 null 값을 못 가짐)<br/>
필드의 기본값 설정<br/>

SQL DDL: CREATE TABLE AS SELECT <br/>
CTAS: SELECT의 결과로 새로운 테이블을 만드는 것, 그러나 새로운 테이블이 정말 정상적인 결과인지 확인이 불가능 이것을 해결하려면 DBT버젼을 사용해야 함.<br/>

SQL DDL: ALTER TABLE<br/>

테이블 이름 변경<br/>
   * ALTER TABLE 현재테이블이름 RENAME TO 새테이블이름;<br/>

새로운 컬럼 추가* ALTER TABLE 현재테이블이름 RENAME TO 새테이블이름;<br/>

   * ALTER TABLE 테이블이름 ADD COLUMN 필드이름 필드타입;<br/>

기본 컬럼 이름 변경<br/>
   * ALTER TABLE 테이블이름 RENAME COLUMN 현재필드이름 to 새필드이름;<br/>

기존 컬럼 제거<br/>
   * ALTER TABLE 테이블이름 DROP COLUMN 필드이름;<br/>

SQL DDL: DROP TABLE<br/>

### DML 소개와 실습 (SELECT 제외)<br/>
DML 
* 레코드 적재 (INSERT INTO, COPY)
* 레코드 삭제
* 레코드 수정
* 레코드 질의 

INSERT INTO<br/>
두 개의 레코드를 동시에 적재<br/>
기본 값 사용<br/>
파일로부터 로딩<br/>
파일로부터 벌크로 적재<br/>

UPDATE<br/>
레코드의 내용을 수정하는 데 사용<br/>

DELETE<br/>
WHERE를 붙여 삭제 조건을 걸 수 있음<br/>

### SELECT 소개<br/>
SELECT 란?<br/>
테이블에 저장된 정보를 활용하지 위한 질의 언어<br/>
필드 값들로부터 새로운 정보를 추출<br/>
같은 필드 값을 같은 레코드들을 그룹핑해서 다양한 연산 수행<br/>
다수의 테이블을 조합해서 새로운 정보 생성<br/>

SELECT 문법<br/>
테이블에서 레코드들을 읽어오는데 사용<br/>
WHERE 사용해 조건을 만족하는 레코드 선택<br/>

_특히나,,, 이 섹션에서 느꼈습니다,,, 이건 절대 보기만 해서는 얻는 게 없다,,, 정말 실습 혹은 연습이 필요합니다,,,_
