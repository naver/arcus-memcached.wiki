1.13.5 버전 이후로 추가된 arcus-memcached 설치 방법을 소개합니다.

# Quickstart
> - 아래 명령을 순차 실행하면 사용자 홈 디렉토리에 arcus-memcached가 설치됩니다.
> - 보다 구체적인 설치 방법 및 옵션은 다음 항목을 참고 바랍니다.
```
wget https://github.com/naver/arcus-memcached/releases/download/1.13.5/arcus-memcached-1.13.5.tar.gz
tar -zxvf arcus-memcached-1.13.5.tar.gz
cd arcus-memcached-1.13.5
./deps/install.sh $HOME/arcus-memcached
./configure --enable-zk-integration --prefix=$HOME/arcus-memcached
make
make install
cd ..

# ~/arcus-memcached/bin/memcached -E ~/arcus-memcached/lib/default_engine.so -p 11211 -v
```

# Build & Install

## 0. Get Source
> 아래 방법 중 하나를 선택하면 됩니다.

> `git clone` 명령을 통해 소스를 가져오는 경우 `./config/autorun.sh` 명령을 통해 `./configure` 파일을 생성해야 합니다.
> - 이 때, automake 관련 패키지가 필요합니다.

- From Github release
```
wget https://github.com/naver/arcus-memcached/releases/download/1.13.5/arcus-memcached-1.13.5.tar.gz
tar -zxvf arcus-memcached-1.13.5.tar.gz
cd arcus-memcached-1.13.5
```

- From Github source
```
git clone https://github.com/naver/arcus-memcached.git
cd arcus-memcached
./config/autorun.sh
```

## 1. Install dependencies
- 빌드에 필요한 패키지를 설치합니다.
```
sudo yum install gcc make which libtool      # CentOS
sudo apt-get install build-essential libtool # Ubuntu
```
- 추가로 [libevent](http://libevent.org)와 [arcus-zookeeper](https://github.com/naver/arcus-zookeeper) 라이브러리를 설치해야 합니다.
- 두 라이브러리의 소스는 `deps` 하위에 `.tar.gz` 파일로 포함되어 있고, 특정 경로에 일괄 설치하기 위한 스크립트를 제공하고 있습니다.
```
./deps/install.sh <target path>
```

## 2. Build
```
./configure\
 --enable-zk-integration\
 --prefix=<target path>\
 --with-libevent=<libevent installed path>\
 --with-zookeeper=<arcus-zookeeper installed path>
```
- configure의 각 속성 별 의미는 다음과 같습니다.
  - `--enable-zk-integration`: zookeeper clustering 기능을 사용하기 위해 반드시 필요합니다.
  - `--prefix`: memcached가 설치될 경로를 지정합니다.
  - `--with-libevent`, `--with-zookeeper`: 각 라이브러리가 설치된 위치를 지정합니다.  
    생략하면, `--prefix` 위치와 `(system default path)`에서 필요한 라이브러리를 탐색합니다.
- configure 후 `make && make install` 명령을 수행할 수 있습니다.
```
make
```

## 3. Install
```
make install
```