# 설치하기(가장빨리 만나는 Go 언어)

Go 컴파일러는 Go 언어 공식 웹 사이트에서 받을 수 있다. 운영 체제별로 설치해야 하므로 각자 환경에 맞는 실행 파일을 받아서 설치한다.

## 1. 리눅스

바이너리를 받아서 설치한다.

`wget ` 명령으로 tar.gz 파일을 다운 받는다. 그리고 압축을 해제한 뒤 `go` 디렉토리를 `/usr/local` 디렉터리 아래로 옮긴다.

```bash
wget https://storage.googleapis.com/golang/go<버전>.linux-<아키텍쳐>.tar.gz
tar vxzf go<버전>.linux-<아키텍쳐>.tar.gz
sudo mv go /usr/local/
```

* 예) https://storage.googleapis.com/golang/go1.4.2.linux-amd64.tar.gz
* 예) https://dl.google.com/go/go1.12.5.linux-amd64.tar.gz

`go` 명령을 사용할 수 있도록 `.bashrc` 파일에 PATH 설정을 추가한다.

```bash
echo "export PATH=$PATH:/usr/local/go/bin" >> .bashrc
source .bashrc
```

다음은 패키지 설치 방법이다.

### 우분투

```bash
sudo apt update
sudo apt install golang
```

### CentOS

```bash
sudo yum install golang
```

> ```bash
> #!/usr/bin/env bash
> wget https://dl.google.com/go/go1.12.5.linux-amd64.tar.gz
> tar vxzf go1.12.5.linux-amd64.tar.gz -C /usr/local
> mkdir $HOME/goproject
> sed -i '/^export PATH/d' /root/.bash_profile
> sed -i '/^PATH=\$PATH:\$HOME\/bin/d' /root/.bash_profile
> cat << end >> $HOME/.bash_profile
> GOBINARY=/usr/local/go/bin
> 
> GOPATH=\$HOME/goproject
> 
> PATH=\$PATH:\$HOME/bin:\$GOBINARY
> 
> export PATH
> export GOPATH
> end
> source /root/.bash_profile
> mkdir -p $GOPATH/src $GOPATH/bin $GOPATH/pkg
> rm -rf $HOME/go1.12.5.linux-amd64.tar.gz
> ```
>
> 현재 내가 사용하고 있는 설치 스크립트이다.
>

## 2. Mac OS X

Mac 은 pkg 설치 파일을 받아서 설치한다.

* Mac OS X: go<버전>.darwin-<아키텍쳐>-osx<OS 버전>.pkg
* 예) go1.4.2.darwin-amd64-osx10.8.pkg

pkg 파일의 설치 방법은 특별한 부분이 없으므로 따로 설명을 안한다. pkg 파일이 아닌 tar.gz 파일을 설치하는 방법은 다음과 같다.

```bash
curl -O https://storage.googleapis.com/golang/go<버전>.darwin-<아키텍쳐>-osx<OS 버전>.tar.gz
tar vxzf go<버전>.darwin-<아키텍쳐>-osx<OS 버전>.tar.gz
sudo mv go /usr/local/
```

`go` 명령을 사용할 수 있도록 `.bash_profile`파일에 PATH 설정을 추가한다.

```bash
echo "export PATH=$PATH:/usr/local/go/bin" >> .bash_profile
source .bash_profile
```

## 3. Windows

Windows 는 msi 설치 파일을 받아서 설치한다.

- Windows: go<버전>.windows-<아키텍쳐>.msi
- 예) go1.4.2.windows-amd64.msi

설치 방법은 특별한 부분이 없으므로 따로 설명하지 않겠습니다.

설치 파일이 아닌 zip 파일은 `C:\Go` 폴더에 압축을 해제합니다. 그리고 제어판 → 시스템 및 보안 → 시스템 → 고급 시스템 설정 → 고급 → 환경 변수의 Path에 `C:\Go\bin` 폴더를 추가합니다.

![설치이미지](https://github.com/it-infra-group-study/golang-study/blob/master/assets/img/1_.png)
