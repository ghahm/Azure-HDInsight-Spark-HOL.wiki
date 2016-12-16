## 1. Azure Powershell로 실행
* (I) 로컬 시스템 내 저장된 template 파일 활용 : Lab - #07 - 1 (I) 코드 참조 
* (II) Azure blob 내 저장된 template 파일 활용 : Lab - #07 - 1 (II) 코드 참조

## 2. Azure CLI로 실행
* Lab - #07 - 2 코드 참조 : Azure template 파일을 활용한 cluster 생성 (로컬 시스템 내 저장된 template 파일 활용)

## 3. 공통 - Template 파일 저장 방법
* Azure Portal 화면에서 해당 HDInsight cluster 이름을 클릭 -> 하위 메뉴 중 Automation script 클릭 -> 해당 cluster의 생성 template 확인 -> 다운로드 또는 복사하여 json 파일로 저장
* 필요한 경우 New-AzureRmResourceGroupDeployment의 -TemplateParameterObject 옵션을 이용하여 template 파일의 파라미터로 전달