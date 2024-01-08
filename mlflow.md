## mlflow 도커 설치

mlflow용 도커 이미지를 생성

이미지 용량줄이기 위해 debian:stable-slim 이미지사용

* ENV AWS_ACCESS_KEY_ID or AWS_SECRET_ACCESS_KEY :  AWS 서비스를 사용하기 위한 인증 정보
* ENV BACKEND_URI : MLflow에서 사용하는 데이터베이스의 위치를 지정
* ENV ARTIFACT_ROOT : MLflow의 아티펙트 저장위치
* ENV MLFLOW_TRACKING_URI : MLflow의 트래킹 서버의 URI
* ENV MODEL_RUN_ID : MLflow에서 모델 실행을 구분하기 위한 ID를 지정
* ENV SERVICE_TYPE : 서버 실행과 서빙 기능을 나누는데 사용되는 환경 변수

``` # Dockerfile 예제
FROM debian:stable-slim

WORKDIR /usr/src/app

COPY . .

RUN apt-get update && apt-get install -y \
    make build-essential libssl-dev zlib1g-dev libbz2-dev \
    libreadline-dev libsqlite3-dev wget curl llvm \
    libncurses5-dev xz-utils tk-dev \
    libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev git\
    && curl https://pyenv.run | bash \
    && apt clean \
    && rm -rf /var/lib/apt/lists/* \
    && chmod +x ./script/run_server.sh \
    && chmod +x ./script/run_serving.sh \
    && chmod +x ./script/run.sh

ENV HOME /root
ENV PYENV_ROOT $HOME/.pyenv
ENV PATH $PYENV_ROOT/shims:$PYENV_ROOT/bin:$PATH

RUN pyenv install 3.10.13 \
    && pyenv global 3.10.13 \
    && python -m pip install --upgrade pip && pip install --no-cache-dir -r requirements.txt

ENV AWS_ACCESS_KEY_ID=access_key
ENV AWS_SECRET_ACCESS_KEY=secret_key
ENV BACKEND_URI sqlite:///mlflow.db
ENV ARTIFACT_ROOT s3://bucket_name/mlflow/
ENV MLFLOW_TRACKING_URI=http://mlflow:5000
ENV MODEL_RUN_ID=runid
ENV SERVICE_TYPE=None

WORKDIR ./myapp

EXPOSE 5000

ENTRYPOINT ["../script/run.sh"]

```

docker compose를 사용해 이미지 빌드

* "_build:"  =  Docker 이미지를 한 번만 빌드하는 역할
* "SERVICE_TYPE" 환경 변수를 사용하여 서버 실행과 서빙 기능을 분리

``` # docker-compose.yaml 예제
version:  '3'
services:

  _build:
    command: ['echo', 'build completed']  
    build:
      context: .
      dockerfile: Dockerfile
    <<: &build_img
      image: mlflow

  mlflow:
      <<: *build_img
      restart: unless-stopped
      environment:
        - SERVICE_TYPE=server
        - BACKEND_URI=sqlite:///mlflow.db
        - ARTIFACT_ROOT=s3://11team-hm/mlflow/
      depends_on:
        - _build
      env_file:
        - .env
      volumes:
        - data:/usr/src/app/myapp
      ports:
        - 9005:5000
        
volumes:
  data:
```

## mlflow 로깅

각 클라이언트에서 모델을 학습시켜 mlflow 서버로 로깅을 하는 작업

아티팩트 저장위치는 s3여서 aws key가 필요
로깅위치는 mlflow서버로 설정

``` 
# 예제코드
# 필요한 라이브러리를 불러옵니다.
import mlflow
import mlflow.sklearn
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error
from sklearn import datasets
import os

# AWS의 인증 정보를 환경 변수로 설정합니다.
os.environ['AWS_ACCESS_KEY_ID'] = 'your_access_key'
os.environ['AWS_SECRET_ACCESS_KEY'] = 'your_secret_key'

# MLflow의 로깅 위치를 설정합니다.
mlflow.set_tracking_uri('your_mlflow_url')

# 실험 이름을 설정하고, 실험을 시작합니다.
experiment_name = 'your_experiment_name'
mlflow.set_experiment(experiment_name)

with mlflow.start_run():
    # 데이터를 불러오고, 학습 세트와 테스트 세트로 나눕니다.
    wine = datasets.load_wine()
    X_train, X_test, y_train, y_test = train_test_split(wine.data, wine.target, 
                                                        test_size=0.2, random_state=42)

    # 선형 회귀 모델을 학습합니다.
    lr = LinearRegression()
    lr.fit(X_train, y_train)

    # 예측을 수행하고, MSE를 계산합니다.
    mse = mean_squared_error(y_test, lr.predict(X_test))

    # 파라미터, 메트릭, 모델을 MLflow에 로깅합니다.
    mlflow.log_param("num_dimensions", len(lr.coef_))
    mlflow.log_metric("mse", mse)
    mlflow.sklearn.log_model(lr, "model")

# MLflow의 run UUID를 출력합니다.
print("Model saved in run %s" % mlflow.active_run().info.run_uuid)
```

![image](https://github.com/yeardream-de-project-team11/project-team11/assets/89466243/05a8d6f3-e85b-4d69-9e30-ae3b12e8eda6)

## mlflow 서빙

기존 mlflow 서빙방법
model에 할당된 run_id를 사용해서 서빙
```mlflow models serve -m runs:/<run_id>/model -p 1234```

docker compose 파일 서빙으로 실행
* SERVICE_TYPE 환경변수를 serving으로하고
* MODEL_RUN_ID를 입력
* MLFLOW_TRACKING_URI 입력
```
  serving1:
      <<: *build_img
      restart: unless-stopped
      depends_on:
        - _build
        - mlflow
      environment:
        - SERVICE_TYPE=serving
        - MLFLOW_TRACKING_URI=http://mlflow:5000
        - MODEL_RUN_ID=b380e59f20044ccfb914e0e90b9516c8
      env_file:
        - .env
      ports:
        - 9006:5000
```


