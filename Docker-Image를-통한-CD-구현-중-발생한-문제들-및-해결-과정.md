## 1. `deploy.yml` 를 생성 후 GIthub Actions의 CD 과정에서 오류발생
    
  Github Actions 오류 내용
    
  ```markdown
  Run aws-actions/configure-aws-credentials@v1
    with:
      access-key-id: ***
      access-secret-key: ***
      
      aws-region: ap-northeast-2
      audience: sts.amazonaws.com
    env:
      AWS_DEFAULT_REGION: ap-northeast-2
      AWS_SG_NAME: launch-wizard-3
  Error: Credentials could not be loaded, please check your action inputs: Could not load credentials from any providers
  ```
    
  해결 : 
    
  `with:` 다음 정해진 문법을 사용해야 하는데 지키지 않아서 발생한 문제로 파악
    
  ```yaml
  aws-access-key-id: ${{ secrets.ACCESS_KEY_ID }}
  aws-secret-access-key: ${{ secrets.ACCESS_KEY_SECRET }}
  ```
    
  로 변경
    
## 2. GIthub Actions의 CD 과정에서 또 다른 오류 발생
    
  ```jsx
  aws ec2 authorize-security-group-ingress --group-name launch-wizard-1 
  --protocol tcp --port *** --cidr 172.183.82.211/32
    
  shell: /usr/bin/bash -e {0}
    
  env:
    
    AWS_DEFAULT_REGION: ap-northeast-2
    
    AWS_SG_NAME: launch-wizard-1
    
    AWS_REGION: ap-northeast-2
    
    AWS_ACCESS_KEY_ID: ***
    
    AWS_SECRET_ACCESS_KEY: ***
    
  An error occurred (AuthFailure) when calling the AuthorizeSecurityGroupIngress 
  operation: AWS was not able to validate the provided access credentials
    
  Error: Process completed with exit code 254.
  ```
    
  바로 전 상황과 똑같이 정해진 문법을 써주지 않아서 문제발생
    
  ```yaml
  #전
  ${{ env.AWS_SG_NAME }}
  echo "AWS_SG_NAME=launch-wizard-1" >> $GITHUB_ENV
   
  #후
  ${{ secrets.AWS_SG_NAME }}
  echo "AWS_SG_NAME=${{ secrets.AWS_SG_NAME }}" >> $GITHUB_ENV`
    ```
    
## 3. 추가적 오류
    
  어떤 부분은 ${{ secrets. }}, 어떤 부분은 ${{ env. }} 로 설정 되어있는데, 이 때문에 안되는 줄 알고 모두 secrets로 변경했었음.
    
  ⇒ 실패.
    
  해결 : 
    
  ${{ secrets. }} ⇒ application-prod.yml 작성 후 YML-PROD로 Github secrets에 환경변수로 입력
    
  ${{ env. }} ⇒ Github secrets에서 환경변수로 관리
    
## 4. test는 통과, docker build 안됨
    
  상황 : 현재 배포가 성공적으로 이루어지는지 빠른 테스트를 위해 dev 브랜치로 pull-request를 올릴 시에 배포가 되도록 설정하려고 함.
    
  하지만 CD 과정 중 docker build 부분에서 에러 발생
    
  해결 : 
    
  ```yaml
  - name: Deploy to prod
      if: contains(github.ref, 'dev') || contains(github.ref, 'main') || contains(github.ref, 'chore/docker-process') # push 할 원격 브랜치 직접지정
      uses: appleboy/ssh-action@master
      with:
  ```
    
  if 문의 조건에 부합하는 브랜치로 진행될 시에 배포가 되도록 설정.
    
  ⇒ 초기에 dev, main 만 확인 하도록 되어있었기에, 현재 내가 작업한 브랜치를 조건에 추가해줌
    
## 5. test내에서 docker build 순서까지 접근 성공 했지만 다음 오류 발생
    
  상황 : CD 과정 중 Docker build 과정까진 도달했지만 실패함.
    
  ```yaml
  on:
  	pull-request:
    		branches: 
    			- dev
  ```
    
  `pull-request`를 `dev`에 올릴 시에 배포하는게 초기 목표여서, 초기에 `push`에서 위와 같이 `pull-request`로 변경했지만 원하는 데로 작동하지 않음.
    
  해결 : PR을 올릴시 push하게 될 내 원격 브랜치에 직접적으로 push 할 시에 배포가 되도록 아래와 같이 설정
    
  ```bash
  on:
    #  pull_request:
    #    branches:
    #      - dev
    #      - main
    push:
      branches:
        - chore/docker-process # (push 할 원격 브랜치 직접지정)브랜치로 push 될 때
  ```
    
## 6. 추가 오류 발생. 엑세스 토큰 생성시 권한 범위 이슈
    
  다음 과정에서 또 에러 발생
   
  ```yaml
  The push refers to repository [docker.io/***/moayoeats]
  133822b6032c: Preparing
  dc9fa3d8b576: Preparing
  27ee19dc88f2: Preparing
  c8dd97366670: Preparing
  unauthorized: access token has insufficient scopes # <= 원인으로 보임
  Error: Process completed with exit code 1.
  ```
    
  상황 : “액세스 토큰의 권한 범위가 이 충분치 않다.”
    
  과정 : 초기 세팅 과정 중, Docker Hub에서 access token 생성 했었는데, 보안에 대한 우려에 권한을 read-only로 해줬었음.
    
  해결 : 새로 access token을 발행 하는데, 권한을 read, write, delete로 모두 열어두고 새로 생성
    
  ⇒ Github Actions / secrets and variables / Repository secrets ****에서 원래 지정해둔 키 값 업데이트
    
## 7.  위 오류 해결, 추가 에러 발생
    
  에러 내용:
    
  ```yaml
  2024/01/25 19:13:23 ssh.ParsePrivateKey: ssh: no key found
  ======CMD======
  docker pull ***/moayoeats:latest
  docker stop moayoeats
  docker rm moayoeats
  docker run -d --network moayoeats --name moayoeats -p 8080:8080 ***/moayoeats:latest
    
  if docker images -f "dangling=true" -q | grep . > /dev/null; then
    docker rmi $(docker images -f "dangling=true" -q)
  fi
    
  ======END======
  2024/01/25 19:13:25 ssh: handshake failed: ssh: unable to authenticate, attempted methods [none], no supported methods remain
  ```
    
  마지막 줄이 문제를 찝어주는 걸로 파악.
    
  이런 저런 시도를 해 보던 중, key.pem 파일 명과 확장자를 그대로 긁어서 Github / secrets 에 넣었던 게 떠오름.
    
  해결 : key.pem 을 VSCode 로 열어 내부 내용을 모두 복사 후 Github / secrets 에서 업데이트 해 줌.
    
## 8.  위 오류 해결, 추가 에러 발생. “docker network를 찾지 못함”
  - 에러 내용:
        
      ```yaml
      err: Error response from daemon: No such container: moayoeats
      err: Error response from daemon: No such container: moayoeats
      out: dee753ee04aec164977534c1bf7d5d1ed9a13c12a7d861792f6d797cc6a4d03f
      err: docker: Error response from daemon: network moayoeats not found.
      ```
        
    
  상황 : “docker network를 찾지 못함”
    
  따로 생성을 해준 적이 없었음.
    
  해결 : 도커 네트워크를 생성하는 명령어 입력.

  ```bash
  docker network create moayoeats
  ```