# Linux Expect Script
- CLI 상호작용 자동화용 스크립트 (Tcl 스크립트 언어의 확장판)
- SSH, SFTP 작업 등 자동화 가능

### 참고
- https://www.digitalocean.com/community/tutorials/expect-script-ssh-example-tutorial

# [ZZIMKKONG 서버 접근 스크립트](https://github.com/zzimkkong/infra-appender/blob/main/zzimkkong)
- local에서 remote zzimkkong 서버를 쉽게 다루기 위한 expect script (Zzimkkong CLI aka ZCLI)
- zzimkkong server IP 정보가 담겨있기 때문에 **외부로 유출 금지**
- 2023.03.08 기준, 서버 ssh 접근 (`zzimkkong server`, `zzimkkong db`, 로그 파일 다운로드 기능 (`zzimkkong logs`) 존재

## 사용법
1. [링크](https://github.com/zzimkkong/infra-appender/blob/main/zzimkkong)에서 zzimkkong exec 파일 다운로드
  - `https://github.com/zzimkkong` organization 에 권한이 있어야 접근 가능합니다. 만약 권한이 필요하다면 찜꽁팀에 문의해주세요.

```
1. 링크 접속 (GitHub UI)
2. 우측 상단, `Raw` 버튼 클릭
3. raw source page 에서 우클릭
4. Save as...
5. 다운로드된 파일 우클릭 > 정보 가져오기 > 이름에서 확장자 `.txt` 부분 제거
6. `chmod 700 zzimkkong` 커맨드로 파일 권한 수정
```

2. 해당 파일을 커맨드로 사용할 수 있도록 PATH 에 추가

```
$ vim ~/.zshrc

... (생략)
# 추가
export PATH="zzimkkong/파일이/존재하는/디렉터리/경로:$PATH" 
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
$ zzimkkong logs <- server log 다운로드 (본인 local `~/Downloads` 로 로그파일 다운로드)
```