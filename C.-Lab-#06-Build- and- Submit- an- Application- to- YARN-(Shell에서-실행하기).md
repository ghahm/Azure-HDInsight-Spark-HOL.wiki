## (1) Lab 목표
* '1500 마일을 초과하는 항공편의 항공기 모델명과 운항 횟수' 분석 요건의 Spark Application을 Jupyter 환경에서 구현
* 'B. Lab #02 Advanced RDD Programming (#3)'과 동일 요건을 DafaFrame과 SparkQL로 구현하고 구현 방법의 차이를 비교
* Spark DataFrame 및 관련 대표 함수 이해하기
* Spark 임시 테이블 이해하기
* Spark Query 환경 비교 - %%sql Magic과 sqlContext

## (2) 준비 사항
* B. Lab - #1과  동일

## (3) Azure Portal에서 생성된 Cluster의 Jupyter 실행
* Jupyter 실행 후, github내 Code 탭의 'Lab - #03 - SparkQL - #3'을 참고하여 Lab 시작
1. 1. 1. SSH로 Head Node에 접속
1. 1. 1. vi 등 text editor를 열어 jyputer의 'Lab - #01' 코드를 복사
1. 1. 1. 5번째 라인 baseRdd = sc.textFile() 앞에 아래 코드 추가 (pyspark shell 모드 실행을 위해) conf = SparkConf().setAppName("[App Name 추가]") # only for pyspark-shell sc = SparkContext(conf=conf) # only for pyspark-shell
1. 1. 1. vi 저장 후 종료
1. 1. 1. 실행 : spark-submit --master yarn --deploy-mode cluster ./WordCount.py