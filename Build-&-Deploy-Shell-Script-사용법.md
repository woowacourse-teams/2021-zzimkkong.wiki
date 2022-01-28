# 개요
- 로컬에서 실행하면 애플리케이션 빌드와 배포까지 이어지는 스크립트
- 서버 IP가 노출 위험때문에 스크립트는 서브모듈 안에 존재 (`build.sh`)

# 실행 방법
- **반드시** `2021-zzimkkong/backend` 경로 상에서 실행
- 실행 시 다음 포맷을 지켜서 실행한다

```
$ sh src/main/resources/config/build.sh [local 상에서 KEY-zzimkkong.pem 위치] [Application Profile (i.e. prod / dev)]
```

## 예시
```
# prod application 배포 (Port 8080)
$ sh src/main/resources/config/build.sh ~/KEY-zzimkkong.pem/ prod

# dev application 배포 (Port 8081)
$ sh src/main/resources/config/build.sh ~/KEY-zzimkkong.pem/ dev
```