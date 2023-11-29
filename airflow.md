에어플로우 작업디렉토리 설치
mkdir -ㅔ airflow/]]}}}}}}
cd airflow

airflow 디렉토리에서 curl 명령을 통해 docker-compose.yaml 파일을 내려받기
curl -LfO 'https://airflow.apache.org/docs/apache-airflow/2.3.3/docker-compose.yaml'


vi나 code 명령어를 이용해 docker-compose.yaml 파일의 AIRFLOW__CORE__LOAD_EXAMPLES 값을 false로 바꿔준다.

AIRFLOW__CORE__LOAD_EXAMPLES: 'false'


http://localhost:8080/