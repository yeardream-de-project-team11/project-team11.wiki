### github actions CICD 도커 이미지 빌드 배포하기


![image](https://github.com/yeardream-de-project-team11/project-team11/assets/89466243/c3ca6db1-1f48-4c33-9671-cec8a748e071)
### docker 형식의 git repo 생성 


![image](https://github.com/yeardream-de-project-team11/project-team11/assets/89466243/2fe4e4c4-7c1e-4cd5-b4ed-ab4e9e68c26b)
![image](https://github.com/yeardream-de-project-team11/project-team11/assets/89466243/e6a16321-cefd-4999-9465-91b9edee132f)
해당 repo의 setting 으로가서 secrets and variables -> actions -> new repository secret 을 생성해 aws accesskey, secretkey 같은걸 저장


![image](https://github.com/yeardream-de-project-team11/project-team11/assets/89466243/1f93f79e-3858-4dcd-a466-f07227b5ff01)
### actions로 이동행 github actions 생성 작성 후 커밋

![image](https://github.com/yeardream-de-project-team11/project-team11/assets/89466243/43261653-8260-4f6e-965a-1b7607ea8421)
# 작동하는걸 확인할 수 있음



```
name: Docker Image CICDC

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:

  build:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v3

    - name: Build Docker image
      run: docker build -t myapp -f Dockerfile .

    - name: Run Docker container
      run: docker run -d -p 5000:5000 -e SERVICE_TYPE=server myapp

    - name: Test
      run: |
        sleep 60
        curl http://localhost:5000

    - name: action-slack
      uses: 8398a7/action-slack@v3
      with:
        status: ${{ job.status }}
        author_name: Gibhub Actions - build
        fields: repo,commit,message,author # action,eventName,ref,workflow,job,took 추가할 수 있음
        mention: here
        if_mention: failure,cancelled
      env:
        SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }} # required
      if: always() # Pick up events even if the job fails or is canceled.

  deploy:
    needs: build
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3

    - name: Copy file to server
      uses: appleboy/scp-action@master
      with:
        host: ${{ secrets.SERVER_HOST }}
        username: ${{ secrets.SERVER_USERNAME }}
        key: ${{ secrets.SSH_PRIVATE_KEY }}
        source: "."
        target: "~/docker/11team_mlflow/"

    - name: Deploy to Ubuntu server
      uses: appleboy/ssh-action@master
      with:
        host: ${{ secrets.SERVER_HOST }}
        username: ${{ secrets.SERVER_USERNAME }}
        key: ${{ secrets.SSH_PRIVATE_KEY }}
        script: |
          cd ~/docker/11team_mlflow
          echo "AWS_ACCESS_KEY_ID=${{ secrets.AWS_ACCESS_KEY }}" > .env
          echo "AWS_SECRET_ACCESS_KEY=${{ secrets.AWS_SECRET_KEY }}" >> .env
          docker compose down
          docker compose build
          docker compose up -d

    - name: action-slack
      uses: 8398a7/action-slack@v3
      with:
        status: ${{ job.status }}
        author_name: Gibhub Actions - deploy
        fields: repo,commit,message,author # action,eventName,ref,workflow,job,took 추가할 수 있음
        mention: here
        if_mention: failure,cancelled
      env:
        SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }} # required
      if: always() # Pick up events even if the job fails or is canceled.

```

