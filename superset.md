# superset 설치

https://superset.apache.org/docs/installation/installing-superset-using-docker-compose 참조

### ec2 ubuntu 환경에 docker를 사용해 설치 진행
```
git clone https://github.com/apache/superset.git

cd superset

docker compose -f docker-compose-non-dev.yml pull

docker compose -f docker-compose-non-dev.yml up
```
ip:8088 실행 확인
기본 설정일 경우 : ID:admin/ PASSWORD:admin으로 로그인

### athena 연동을 위한 추가 설정

https://github.com/apache/superset/tree/master/docker#readme 참조
```
# 실행 중인 superset 종료
docker compose down -v

# pwd 현재 폴더 확인 후 superset/docker 진입
cd superset/docker

vim requirements-local.txt
# pyathena[pandas] 입력
# PyAthenaJDBC 입력

cd superset

docker compose -f docker-compose-non-dev.yml up
```

ip:8088 실행 확인
기본 설정일 경우 : ID:admin/ PASSWORD:admin으로 로그인 후 athena 연동 확인


