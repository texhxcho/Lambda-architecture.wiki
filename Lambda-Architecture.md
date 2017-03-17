## Lambda Architecture 란
데이터를 batch 와 real time 로 나누어서 처리하여 대용량의 데이터를 빠르고 안전하게 처리하는게 목적

![](http://lambda-architecture.net/img/la-overview_small.png)  
(이미지 출처 : http://lambda-architecture.net )

### 실시간 통계를 뽑기위한 테이블
일별 테이블(배치) + 실시간 테이블 = 전체 실시간성 데이터
![](http://cfile23.uf.tistory.com/image/2320163754AA96321C8BC1)

### Lambda Architecture 솔루션 적용
![](http://cfile26.uf.tistory.com/image/242E9F3754AA96320436D8)

|단계|솔루션|
|---|---|
|저장소|HDFS, Amazon S3|
|배치처리|Map & Reduce|
|배치뷰|HBase, Amazone RedShift|
|실치간 처리|Storm, Spark|
|실치간 뷰|Redis, RDBMS|