## Lambda Architecture 란
데이터를 batch 와 real time 로 나누어서 처리하여 대용량의 데이터를 빠르고 안전하게 처리하는게 목적

![](http://lambda-architecture.net/img/la-overview_small.png)  

1. 모든 데이터는 batch layer 와 the speed layer 둘다 전달됨
2. batch layer 는 Master dataSet(immutable, append-only)
3. serving layer 는 배치뷰를 인덱싱하여 빠른 쿼리가 가능
4. speed lyaer 는 최신 데이터만 처리
5. 어떤 쿼리든 배치와 실시간이 합쳐져서 답변이 가능한 구조 

### 특징
- Scalable
- Fault-tolerance : 하드웨어 오류 및 사람의 실수에도 대해서도 견고
- 분산 데이터 처리 시스템
- 다양한 작업 부하에도 견디며
- 대기시간이 짧은 읽기, 업데이트가 충족되어야 함 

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

### => 서비스에 맞게 spped layer 와 batch layer 를 잘 정의해서 적용 전략을 세우는 것

* 참고 http://lambda-architecture.net/  http://bcho.tistory.com/m/984  http://knot.tistory.com/m/89