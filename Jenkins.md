# jenkins server ssh 접속
```
ssh -i [KEY-zzimkkong.pem 경로] ubuntu@52.79.74.248
```

# jenkins 브라우저로 접속

```
http://52.79.74.248:8080
```

# jenkins zzimkkong 계정 정보 

```
ID: zzimkkong
PW: zzimkkong1!
EMAIL: ssangyu123@gmail.com
```

# jenkins server docker container run command

```
docker run -d -p 8080:8080 -v /jenkins:/var/jenkins_home --name jenkins -u root jenkins/jenkins:jdk11
```
- jenkins server에서 Docker로 Jenkins를 구동 중임
- 호스트의 포트 8080이 docker container의 포트 8080과 연결 되어 있음
- 호스트의 /jenkins 폴더가 docker container의 폴더 /var/jenkins_home 폴더에 마운트 되어 있음 (동기화)
- container name: jenkins
- docker image: jenkins/jenkins with jdk 11


# docker log 확인

```
docker logs jenkins
docker logs [dockerId] # container ID도 가능
```

# docker 내부 콘솔로 접속

```
docker exec -it jenkins /bin/bash
```

# 진행 도중 발생했던 이슈

- zzimkkong project의 backend 폴더 내부에 gradle/wrapper/gradle-wrapper.jar 파일이 있는데도 gradlew clean build가 안됨

## 발생한 에러 메세지
> Error: Could not find or load main class org.gradle.wrapper.GradleWrapperMain

- 위 에러 메세지는 gradle-wrapper.jar 파일을 찾을 수 없기 때문에 발생하는 에러임

## 원인
- root (i.e. 2021-zzimkkong)로 부터 백엔드엔드 프론트엔드 폴더가 따로 있는 상황
- jenkins는 root에서 gradle 관련 파일을 찾으려 하기 때문에, jenkins가 잘 찾을 수 있도록 관련 경로를 모두 명시 해주어야 함

## 해결책
- jenkins 브라우저 접속 - project zzimkkong 선택 - 구성 (톱니바퀴) - Build 설정
- `Wrapper Location`: backend
- 고급 속성- `Root Build script`: backend
- `Wrapper Location`는 gradlew의 위치를 명시
- `Root Build script`는 build.gradle의 위치를 명시
- zzimkkong 의 경우 root (repository 최상위 폴더 2021-zzimkkong) 에서 backend 폴더로 들어와야 모든 gradle 관련 파일들이 있음

# init_server.sh 내용

- 현재 zzimkkong application server 상 에서 /home/ubuntu/zzimkkong/script 에 있음
- jenkins가 빌드가 끝난 후 자동으로 실행해 주는 script 

```
#!/bin/bash

echo "> 현재 구동중인 zzimkkong application pid 확인" 

CURRENT_PID=$(ps -ef | grep java | grep backend* | awk '{print $2}')

echo "$CURRENT_PID"

if [ -z $CURRENT_PID ]; then
        echo "> 현재 구동중인 애플리케이션이 없으므로 종료하지 않습니다." 
else
        echo "> kill -9 $CURRENT_PID" 
        kill -9 $CURRENT_PID
        sleep 10
fi
echo "> 새 zzimkkong application 배포 합니다" 

nohup java -Dspring.profiles.active=prod -jar /home/ubuntu/zzimkkong/deploy/backend-0.0.1-SNAPSHOT.jar 1> /dev/null 2>&1 &
```

# jenkins restart

- Jenkins 브라우저 접속 시 재시작이 필요한 상황에 이를 수동으로 해주는 URL
```
http://52.79.74.248:8080/safeRestart
```

## 나머지 Jenkins 관련 세부 설정은 [여기](https://pjh3749.tistory.com/261)에서 확인 가능!

# References
- Main Reference
https://pjh3749.tistory.com/261

- 사용 환경 구축
https://junghwanta.tistory.com/23

- Jenkins를 활용한 빌드/배포
https://junghwanta.tistory.com/44

- Docker/Jenkins
https://junghwanta.tistory.com/45?category=857298

- Jenkins에서 Spring Boot 배포 해보기
https://www.grepiu.com/post/43

- Jenkins + Slack Notification
https://joyfulhome.tistory.com/146

- Jenkins + Github Webhook
https://nearsoft.com/blog/how-to-get-jenkins-to-execute-builds-automatically-with-github/
