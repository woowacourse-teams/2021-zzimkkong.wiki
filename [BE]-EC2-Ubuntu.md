***로컬 상에서 편한 server 작업을 원한다면 https://github.com/woowacourse-teams/2021-zzimkkong/wiki/zzimkkong-CLI-(expect-script) 참고!***

---

# ssh EC2 접속

## PROD(8080), DEV(8081)
```
ssh -i [KEY-zzimkkong.pem 경로] ubuntu@52.78.49.55
```

## DB
```
ssh -i [KEY-zzimkkong.pem 경로] ubuntu@13.124.237.149
```

# server log 확인

- server에서 작업한 내역이 담겨있다
```
tail -f /var/log/command.log
```

# 프로세스 pid를 찾는 명령어 
```
$ ps -ef | grep java 
$ pgrep -f java
```

## 또 다른 방법

```
lsof -i tcp:8080
```

## 찾은 프로세스 kill

```
$ kill -2 [PID]
$ kill -9 [PID] # 강제 kill
```

## 다른 방법

```
$ fuser 8080/tcp
$ fuser -k 8080/tcp # kill
```