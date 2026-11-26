# 08. Git 설정 및 GitHub 연동 로그

## 1. Git 설정 확인 (이메일·사용자명 경로는 마스킹)

```bash
$ git --version
git version 2.39.5 (Apple Git-154)

$ git config --list
credential.helper=osxkeychain
init.defaultbranch=main
filter.lfs.clean=git-lfs clean -- %f
filter.lfs.smudge=git-lfs smudge -- %f
filter.lfs.process=git-lfs filter-process
filter.lfs.required=true
user.name=sumin
user.email=<이메일 마스킹>
core.excludesfile=/Users/<사용자>/.gitignore_global
init.defaultbranch=main
```

## 2. 저장소 초기화와 원격 연결

```bash
$ git init
Initialized empty Git repository in /Users/<사용자>/codyssey/dev-workstation/.git/
$ git branch --show-current
main
$ git remote add origin https://github.com/9um9n99/dev-workstation.git
$ git remote -v
origin	https://github.com/9um9n99/dev-workstation.git (fetch)
origin	https://github.com/9um9n99/dev-workstation.git (push)
```

## 3. GitHub로 올리기 (push)

```bash
$ git push -u origin main
Enumerating objects: 20, done.
Counting objects: 100% (20/20), done.
Delta compression using up to 12 threads
Compressing objects: 100% (16/16), done.
Writing objects: 100% (20/20), 322.47 KiB | 35.83 MiB/s, done.
Total 20 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/9um9n99/dev-workstation.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

## 4. VS Code GitHub 로그인 및 저장소 연동

GitHub 로그인 상태 (VS Code 계정 메뉴):

![VS Code 계정 메뉴](images/vscode-github-account.png)

열린 폴더 `dev-workstation`과 브랜치 `main`:

![VS Code 저장소 연동](images/vscode-git-main.png)

## 5. 인증 방식

원격 주소는 HTTPS(`https://github.com/9um9n99/dev-workstation.git`)이고, 인증 정보는 macOS 키체인(`credential.helper=osxkeychain`)이 관리한다. 토큰이나 비밀번호는 문서에 기록하지 않았다.
