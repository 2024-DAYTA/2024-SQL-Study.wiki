### 트랜잭션 소개<br/>
필요성: 데이터 정합성과 완결성 보장<br/>
만약 에러가 나면 이전의 상태로 되돌아가는 것이 해법 혹은 결과를 임시를 저장했다가 모두 성공할 시  실제 테이블로 반영<br/>

데이터 정합성이 깨질 수 있는 다수의 SQL들을 마치 하나의 작업처럼 처리<br/>

```
BEGIN;
DELETE FROM adhoc.name_genderl
ROLLBACK;
```
```
BEGIN;
DELETE FROM adhoc.name_gender;
COMMIT;
```

### 기타 고급 문법 소개<br/>