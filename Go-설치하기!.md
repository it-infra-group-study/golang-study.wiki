# 설치하기(가장빨리 만나는 Go 언어)

설치 부분은 링크를 참조한다.
[링크](http://pyrasis.com/book/GoForTheReallyImpatient/Unit02)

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
> 현재 사용하고 있는 설치 스크립트이다.
>