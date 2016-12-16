1. 1. 1. SSH로 Head Node에 접속
1. 1. 1. vi 등 text editor를 열어 jyputer의 'Lab - #01' 코드를 복사
1. 1. 1. 5번째 라인 baseRdd = sc.textFile() 앞에 아래 코드 추가 (pyspark shell 모드 실행을 위해) conf = SparkConf().setAppName("[App Name 추가]") # only for pyspark-shell sc = SparkContext(conf=conf) # only for pyspark-shell
1. 1. 1. vi 저장 후 종료
1. 1. 1. 실행 : spark-submit --master yarn --deploy-mode cluster ./WordCount.py