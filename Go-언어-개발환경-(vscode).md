## OS 개발환경 안내

해당 [다운로드](https://golang.org/dl/) 페이지에서 바이너리를 이용해서 최신버전의 Golang을 다운로드 받을 수 있음

# Ubuntu
```
   sudo add-apt-repository ppa:longsleep/golang-backports
   sudo apt-get update
   sudo apt-get install golang-go
   # or
   sudo snap install --classic go
```

# macOS
```bash
  brew install go
```

# Windows
윈도우는 `powershell` 기반의 패키지 매니저인 `choco`와 `scoop`으로 고랭을 설치할 수 있다

## choco install 

구동에 필요한 패키지 
```powershell
iex (new-object net.webclient).downloadstring('https://get.scoop.sh')
```


해당 플러그인 설치 (Go)[https://code.visualstudio.com/docs/languages/go]

