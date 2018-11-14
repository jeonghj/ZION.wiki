오라클에서는 mysql처럼 limit가 없다.
다만 Rownum을 사용하면 mysql의 limit처럼 사용이 가능하다.

// mysql에서 20개 가져오기
SELECT * FROM 테이블 LIMIT 20;

// 오라클에서 20개 가져오기
SELECT * FROM 테이블 WHERE ROWNUM >= 1 AND ROWNUM <= 20;

// 오라클 Rownum 응용 : 시작과 끝사이의 검색된 결과 20개 가져오기
SELECT * FROM 테이블 WHERE ROWNUM >= 1 AND ROWNUM <= 20 AND 컬럼 BETWEEN 시작 AND 끝;