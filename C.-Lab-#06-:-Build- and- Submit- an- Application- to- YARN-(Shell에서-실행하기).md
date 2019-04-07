## (1) Lab 목표
* Linux Shell 환경에서 Application을 빌드하고 YARN을 통해 실행하기
* Jupyter 개발 환경과의 차이점 이해하기

## (2) 준비 사항
* B. Lab - #1과  동일
* Linux SSH 접속 (Putty 등의 텔넷 클라이언트를 이용하여 SSH 접속 / Spark Cluster 접속 정보는 아래의 Azure Portal 그림 참조)

![](https://github.com/ghahm/Azure-HDInsight-Spark-HOL-1/blob/master/Contents/Azure-HDI-SSH.jpg)

## (3) Shell 환경에서 Spark Application 실행
* SSH로 Head Node에 접속
* vi 등 text editor를 열어 Jupyter의 'Lab - #01' 코드를 복사
* 5번째 라인 baseRdd = sc.textFile() 앞에 아래 코드 추가 (pyspark shell 모드 실행을 위해) conf = SparkConf().setAppName("[App Name 추가]") # only for pyspark-shell sc = SparkContext(conf=conf) # only for pyspark-shell
* vi 저장 후 종료
* 실행 : spark-submit --master yarn --deploy-mode cluster ./WordCount.py
* [Lab #06 : Build  and  Submit  an  Application  to  YARN (Shell에서 실행하기)](https://github.com/ghahm/Azure-HDInsight-Spark-HOL/blob/master/Code/Lab%20-%20%2306%20-%20Build%20%C2%A0and%20%C2%A0Submit%20%C2%A0an%20%C2%A0Application%20%C2%A0to%20%C2%A0YARN%20(Shell에서%20실행하기))
