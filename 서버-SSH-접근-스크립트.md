# Linux Expect Script
- CLI 상호작용 자동화용 스크립트 (Tcl 스크립트 언어의 확장판)
- SSH, SFTP 작업 등 자동화 가능

### 참고
- https://www.digitalocean.com/community/tutorials/expect-script-ssh-example-tutorial

# [ZZIMKKONG 서버 접근 스크립트](https://github.com/zzimkkong/infra-appender/blob/main/zzimkkong)
- local에서 remote zzimkkong 서버로 ssh 접근을 용이하게 하기 위한 expect script
- 추후 용이한 기능들을 덧붙여 나갈 예정 (e.g. local에서 서버 로그 파일 확인 및 다이렉트 다운로드)

## 사용법
1. [링크](https://github.com/zzimkkong/infra-appender/blob/main/zzimkkong)에서 zzimkkong exec 파일 다운로드
  - `https://github.com/zzimkkong` organization 에 권한이 있어야 접근 가능합니다. 만약 권한이 필요하다면 찜꽁팀에 문의해주세요.
2. 해당 파일을 커맨드로 사용할 수 있도록 PATH 에 추가

```
$ vim ~/.zshrc

... (생략)
# 추가
export PATH="zzimkkong/파일/다운받은/디렉터리/경로:$PATH" 
~

$ source ~/.zshrc

# 등록 제대로 되었는지 확인
$ zzimkkong 
`command not found` 라고 뜬다면 제대로 등록되지 않은 상태
```

3. `zzimkkong key` command로 `KEY-zzimkkong.pem` 경로 설정
  - `KEY-zzimkkong.pem` 가 없다면 찜꽁팀에 문의해주세요
```
$ zzimkkong key
Enter the zzimkkong pem key path (e.g. ~/KEY-zzimkkong.pem):
내_로컬상_pem_key_path_입력하고_엔터

ok. zzimkkong pem key path set
```

4. zzimkkong command 사용
- ***사용 전, zzimkkong instance 의 AWS Security Group (SG_DEFAULT) 에 본인 네트워크 IP가 등록되어 있는지 반드시 확인!!!!***
```
$ zzimkkong server <- application server ssh 접속
$ zzimkkong db <- database server ssh 접속
```