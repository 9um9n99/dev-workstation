# dev-workstation

Codyssey 올인원 입학 연수 미션: 내 컴퓨터에 개발자용 '작업실' 꾸미기

## 1. 프로젝트 개요

이 미션은 개발에 필요한 도구가 갖춰진 작업 환경을 직접 구성하는 과제이다. 터미널로 폴더와 권한을 다루고, Docker로 컨테이너를 실행·관리하며, Dockerfile로 웹 서버 이미지를 만들어 포트 매핑·바인드 마운트·볼륨으로 동작을 검증한다. 결과는 Git과 GitHub로 기록한다.

목표는 같은 서비스를 몇 번을 실행해도 같은 결과가 나오는 환경을 만드는 것이다.

## 2. 실행 환경

| 항목 | 값 |
| --- | --- |
| OS | macOS 26.6.2 (build 25G83), Apple Silicon (arm64) |
| 쉘 / 터미널 | zsh (`/bin/zsh`) / macOS 터미널 |
| Docker | Docker Desktop, `Docker version 29.9.3, build 5457199` |
| Git | `git version 2.39.5 (Apple Git-154)` |

## 3. 수행 항목 체크리스트

- [x] 터미널 (이동/생성/복사/이름변경/삭제/내용 확인)
- [x] 권한 (파일 644→600, 디렉토리 755→700 변경 전/후)
- [x] Docker 설치 및 점검 (`docker --version`, `docker info`)
- [x] Docker 기본 운영 (images / ps / logs / stats, hello-world, ubuntu, exec vs attach)
- [x] Dockerfile 커스텀 이미지 (nginx:alpine 기반)
- [x] 포트 매핑 (8080:80) 및 접속 증거
- [x] 바인드 마운트 (변경 반영)
- [x] 볼륨 (컨테이너 삭제 전/후 데이터 유지)
- [x] Git 설정 (`git config --list`)
- [x] GitHub 연동 (VS Code 로그인/저장소 연동 증거)

## 4. 검증 방법과 증거

| 항목 | 확인한 방법 | 증거 위치 |
| --- | --- | --- |
| 터미널 조작 | `pwd`, `ls -la`, `mkdir`, `cp`, `mv`, `rm`, `cat`, `touch` | [docs/01-terminal-log.md](docs/01-terminal-log.md) |
| 권한 | `ls -l`, `ls -ld`, `chmod` 전/후 비교 | [docs/02-permission-log.md](docs/02-permission-log.md) |
| Docker 점검 | `docker --version`, `docker info` | [docs/03-docker-check-log.md](docs/03-docker-check-log.md) |
| Docker 운영 | `docker images/ps/ps -a/logs/stats`, `exec`, `attach` | [docs/04-docker-ops-log.md](docs/04-docker-ops-log.md) |
| Dockerfile / 포트 | `docker build`, `docker run -p 8080:80`, `curl`, 브라우저 | [docs/05-dockerfile-port-log.md](docs/05-dockerfile-port-log.md), [브라우저 화면](docs/images/port-mapping-browser.png) |
| 바인드 마운트 / 볼륨 | `-v` 바인드, `docker volume create/ls/inspect` | [docs/06-mount-volume-log.md](docs/06-mount-volume-log.md) |
| Git / GitHub | `git config --list`, `git remote -v` | [docs/08-git-github-log.md](docs/08-git-github-log.md), [VS Code 로그인](docs/images/vscode-github-account.png), [VS Code 저장소 연동](docs/images/vscode-git-main.png) |

## 5. 트러블슈팅

자세한 기록: [docs/07-troubleshooting-log.md](docs/07-troubleshooting-log.md)

### 5-1. `docker` 명령을 찾을 수 없음
- **문제**: 터미널에서 `docker`를 실행하면 명령을 찾을 수 없다고 나옴
- **원인 가설**: Docker는 설치됐지만, 쉘이 명령을 찾는 경로(PATH)에 `~/.docker/bin`이 없다
- **확인**: `ls -l /usr/local/bin/docker`는 없음, `ls ~/.docker/bin`에는 docker가 있음
- **해결**: `~/.zshrc`에 `export PATH="$HOME/.docker/bin:$PATH"` 추가 후 `source ~/.zshrc` → `docker --version` 정상

### 5-2. PATH 줄의 공백 오타
- **문제**: `$HOME/ .docker/bin`처럼 공백이 들어가 경로가 틀림
- **원인 가설**: 명령을 입력하면서 `/` 뒤에 공백이 섞였다
- **확인**: `~/.zshrc` 내용을 확인
- **해결**: `sed -i '' '/HOME\/ \.docker/d' ~/.zshrc`로 잘못된 줄만 삭제

### 5-3. `mv` 뒤 공백 누락
- **문제**: `zsh: no such file or directory: mv/Users/...`
- **원인 가설**: `mv`와 경로 사이에 공백이 없어 하나의 이름으로 읽힘
- **확인**: 입력한 명령 확인
- **해결**: `mv ~/Desktop/port-mapping-browser.png docs/images/port-mapping-browser.png`

## 6. 개념 정리

### 6-1. exec와 attach

컨테이너는 처음 실행된 메인 프로그램이 켜져 있는 동안만 실행(Up) 상태를 유지한다.

`docker exec`는 실행 중인 컨테이너 안에 새 프로그램(예: 새 bash)을 추가로 실행해서 들어가는 명령이다. 메인 프로그램은 그대로이므로 `exit`해도 컨테이너는 Up 상태로 유지된다.

`docker attach`는 컨테이너의 메인 프로그램에 직접 연결하는 명령이다. 메인 프로그램에 붙은 상태에서 `exit`하면 메인 프로그램이 종료되므로 컨테이너도 Exited (0) 상태가 된다.

### 6-2. Dockerfile 커스텀 포인트

- `FROM nginx:alpine`: 시작점이 되는 베이스 이미지를 지정하는 줄이다. nginx 웹 서버가 이미 설치된 가벼운 이미지를 사용한다.
- `COPY app/ /usr/share/nginx/html/`: 내 `app` 폴더의 파일을 nginx가 웹페이지를 읽는 위치에 복사하는 줄이다. 이 줄이 없으면 nginx 기본 페이지가 나온다. 이미지의 내용을 내 것으로 바꾸는 핵심 커스텀 포인트다.
- `LABEL`: 이미지에 설명 정보(메타데이터)를 붙이는 줄이다. 동작에는 영향이 없다.
- `EXPOSE 80`: 컨테이너가 80번 포트를 사용한다고 표시하는 줄이다. 문서 역할이고, 실제 접속은 `docker run -p 8080:80`으로 포트를 연결해야 가능하다.

### 6-3. 바인드 마운트와 볼륨

바인드 마운트는 내 컴퓨터의 폴더를 컨테이너 안의 경로에 직접 연결하는 방식이다. 내 컴퓨터에서 파일을 고치면 이미지 재빌드나 컨테이너 재시작 없이 컨테이너에 바로 반영된다. 파일 수정 내용을 바로 확인할 때 쓴다.

볼륨은 Docker가 관리하는 저장 공간을 컨테이너에 연결하는 방식이다. 컨테이너를 삭제해도 볼륨의 데이터는 남아 있어서, 새 컨테이너에 같은 볼륨을 연결하면 데이터를 그대로 쓸 수 있다. 데이터를 보존할 때 쓴다.

정리하면 바인드 마운트는 변경 반영, 볼륨은 데이터 영속성을 위한 방식이다.

운영 환경에서는 보통 파일을 고치며 바로 확인하는 개발 단계에 바인드 마운트를 쓰고, 데이터베이스 파일이나 로그처럼 보존해야 하는 데이터에는 볼륨을 쓴다.

### 6-4. 컨테이너 네트워크 격리와 포트 매핑

네트워크 네임스페이스는 리눅스 커널이 프로세스마다 독립된 네트워크 환경(자기만의 IP 주소, 포트 번호, 네트워크 인터페이스)을 만들어 주는 기능이다. Docker 컨테이너는 각자 자기 네트워크 네임스페이스 안에서 실행된다.

그래서 컨테이너 안의 80번 포트는 호스트(내 컴퓨터)의 80번 포트와 별개이고, 호스트에서는 컨테이너 안의 포트에 바로 접속할 수 없다. 포트 매핑(`-p 8080:80`)은 호스트의 8080번 포트로 들어온 요청을 컨테이너의 80번 포트로 전달하는 설정이다.

컨테이너 둘이 모두 내부에서 80번 포트를 써도 서로 충돌하지 않는다. 호스트 포트만 다르게(`8080:80`, `8081:80`) 매핑하면 각각 접속할 수 있다.

### 6-5. 절대 경로와 상대 경로 사용 기준

- 절대 경로(`/`로 시작): 어느 위치에서 실행해도 같은 대상을 가리켜야 할 때 쓴다. 시스템 파일, 컨테이너 안의 고정 위치(`/usr/share/nginx/html/`), 바인드 마운트의 호스트 경로(`-v "$(pwd)/app":...`)가 해당한다. `$(pwd)`는 현재 폴더의 절대 경로로 바뀐다.
- 상대 경로: 프로젝트 폴더 안에서 작업하고, 폴더를 옮기거나 다른 사람이 clone해도 그대로 동작해야 할 때 쓴다. Dockerfile의 `COPY app/ ...`(빌드하는 폴더 기준), README의 `docs/...` 링크가 해당한다.
- 기준 한 줄: 시스템·고정 위치는 절대 경로, 프로젝트 안의 파일은 상대 경로.

## 7. 재현 방법

평가자가 같은 절차로 결과를 확인할 수 있도록 정리한 실행 순서이다.

**사전 준비**: Git과 Docker(Docker Desktop 또는 OrbStack)가 설치되어 있고, Docker가 실행 중이어야 한다.

### 7-1. 웹 서버 이미지 빌드와 포트 매핑 접속

```bash
git clone https://github.com/9um9n99/dev-workstation.git
cd dev-workstation
docker build -t dev-workstation-web:1.0 .
docker run -d -p 8080:80 --name dev-web dev-workstation-web:1.0
curl http://localhost:8080
```

`curl` 결과에 `Hello from my Docker container!`가 포함된 HTML이 출력되면 성공이다. 브라우저에서 `http://localhost:8080`으로 접속해도 같은 화면이 나온다.

### 7-2. 바인드 마운트 (변경 반영)

```bash
docker run -d -p 8081:80 --name dev-web-bind -v "$(pwd)/app":/usr/share/nginx/html nginx:alpine
curl http://localhost:8081
```

`app/index.html`의 제목 글자를 수정하고 저장한 뒤 `curl http://localhost:8081`을 다시 실행하면, 이미지 재빌드나 컨테이너 재시작 없이 수정한 내용이 출력된다.

### 7-3. 볼륨 (데이터 영속성)

```bash
docker volume create dev-data
docker run -d --name vol-test -v dev-data:/data ubuntu sleep infinity
docker exec vol-test bash -c "echo persistent data > /data/hello.txt"
docker rm -f vol-test
docker run -d --name vol-test2 -v dev-data:/data ubuntu sleep infinity
docker exec vol-test2 cat /data/hello.txt
```

컨테이너 `vol-test`를 삭제한 뒤에도 새 컨테이너 `vol-test2`에서 `persistent data`가 출력되면 데이터가 유지된 것이다.

### 7-4. 포트 충돌 진단

`docker run`에서 `port is already allocated` 또는 `address already in use` 오류가 나면, 그 호스트 포트를 이미 다른 것이 쓰고 있는 것이다.

```bash
docker ps
lsof -i :8080
```

- `docker ps`: PORTS 열에 해당 포트(`0.0.0.0:8080->80/tcp`)를 쓰는 컨테이너가 있는지 확인한다.
- `lsof -i :8080`: macOS와 리눅스에서 8080번 포트를 쓰는 프로세스(이름, PID)를 보여 준다. 리눅스에서는 `ss -ltnp | grep 8080`도 쓴다.

해제 순서는 다음과 같다.

1. 컨테이너가 쓰고 있으면 `docker rm -f 컨테이너이름`으로 정리한다.
2. 일반 프로그램이 쓰고 있으면 PID를 확인하고, 필요할 때만 `kill PID`로 종료한다.
3. 종료하기 어렵거나 다른 용도의 프로그램이면 `-p 18080:80`처럼 다른 호스트 포트로 바꿔 실행한다.

### 7-5. 정리

```bash
docker rm -f dev-web dev-web-bind vol-test2
docker volume rm dev-data
```

### 7-6. 주의사항 (환경에 따라 다른 부분)

- 8080 또는 8081 포트를 이미 다른 프로그램이 쓰고 있으면 `-p`의 앞 번호(호스트 포트)를 다른 번호로 바꾼다. 예: `-p 18080:80`
- 터미널에서 `docker` 명령을 찾지 못하면 Docker Desktop의 실행 파일 경로가 PATH에 없는 경우이다. [5-1 트러블슈팅](#5-1-docker-명령을-찾을-수-없음)을 참고한다.
- 이 저장소의 로그는 macOS(Apple Silicon, zsh) 기준이다. 다른 OS에서는 경로와 쉘 설정이 다를 수 있다.

## 8. 디렉토리 구조와 설계 기준

설계 기준은 **역할별 분리**이다. 실행 대상, 빌드 정의, 증거 기록, 연습 파일을 서로 다른 위치에 두어서, README만 보고 어디에 무엇이 있는지 찾을 수 있게 했다.

| 위치 | 역할(책임) | 이렇게 나눈 이유 |
| --- | --- | --- |
| `README.md` | 저장소의 진입점. 개요, 환경, 체크리스트, 증거 링크 | 평가자가 가장 먼저 읽는 문서 |
| `Dockerfile` | 이미지 빌드 설계도 | `docker build .`가 현재 폴더에서 찾으므로 루트에 둠 |
| `app/` | 웹 서버가 보여 주는 파일(`index.html`) | 실행 대상만 모아서 `COPY`와 바인드 마운트의 원본으로 씀 |
| `docs/` | 수행 로그 `01`~`08` (번호는 수행 순서) | 증거를 실행 파일과 분리하고 README에서 링크로 접근 |
| `docs/images/` | 캡처 이미지 | 로그 문서와 이미지를 구분 |
| `practice/` | 터미널·권한 연습 파일 | 과제 산출물과 연습 파일이 섞이지 않게 분리 |
| `.gitignore` | `.DS_Store` 등 올리지 않을 파일 | 불필요한 파일 제외 |
