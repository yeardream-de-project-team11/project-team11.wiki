# airflow 설치

```
mkdir airflow
cd airflow

# airflow 디렉토리에서 curl 명령을 통해 docker-compose.yaml 파일을 내려받기
curl -LfO 'https://airflow.apache.org/docs/apache-airflow/2.3.3/docker-compose.yaml'

# vi나 code 명령어를 이용해 docker-compose.yaml 파일의 AIRFLOW__CORE__LOAD_EXAMPLES 값을 false로 바꿔준다.
AIRFLOW__CORE__LOAD_EXAMPLES: 'false'

```
airflow web 확인 : ec2 ip:8080/

### amazon 환경 설정 추가 후 재실행
```
docker compose down

# .env 파일 확인 - amazon 서비스를 사용하기 위한 환경 설정
ls -all
vim .env
# _PIP_ADDITIONAL_REQUIREMENTS=apache-airflow[amazon] 추가

docker compose up
```
airflow web 확인 : ec2 ip:8080/

### emr dag 작성
```
# pwd 현재 폴더 확인
pwd

# cd airflow/dags 이동
cd airflow/dags

# dag 파일 작성
vim emr.py
```

### athena dag 작성
```
# pwd 현재 폴더 확인
pwd

# cd airflow/dags 이동
cd airflow/dags

# dag 파일 작성
vim athena.py
```


