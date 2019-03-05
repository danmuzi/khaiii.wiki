## 빌드 환경
### 컴파일러

khaiii는 C++14로 개발했으므로 이를 지원하는 컴파일러가 필요합니다.

리눅스의 gcc, 맥 OS의 clang 그리고 윈도우즈의 MSVC의 경우 아래 환경에서 테스트했습니다.

OS 및 버전 | 컴파일러 버전
--------|--------
CentOS 7.2 | gcc-5.3.1 (devtoolset-4)
Ubuntu 16.04 | gcc-5.4.0
MacOS Mojave | LLVM-10.0.0
Windows 10 | MSVC-14.16.27023

### 빌드 툴
[CMake](https://cmake.org) 3.10 이상이 필요합니다. pip를 통해 편리하게 설치하실 수 있습니다.

    pip install cmake
 
또한 [GnuWin32](http://gnuwin32.sourceforge.net/) 패키지 설치가 필요합니다. (
[coreutils](http://gnuwin32.sourceforge.net/packages/coreutils.htm),
[make](http://gnuwin32.sourceforge.net/packages/make.htm)
)

### Python

khaiii는 실행하기 위한 프로그램과 함께 리소스(사전)를 필요로 합니다.

이 리소스는 Python 스크립트를 통해 빌드되는데, 이때 Python 3 버전이 필요합니다.

기존 khaiii 0.1 버전에서의 numpy, torch, tqdm에 대한 의존성이 0.2 버전에서 제거되었습니다.

## 빌드
### 프로그램
build 디렉터리를 생성하고 아래와 같이 cmake를 실행합니다.

    mkdir build
    cd build
    cmake ..

만약, Command Line 도구를 설치까지 하신다면,

설치 경로를 바꾸기 위해서는 아래 명령대로 PREFIX를 지정하여 실행합니다.
(기본값: /usr/local)

    cmake -DCMAKE_INSTALL_PREFIX=/path/to/install ..

cmake를 실행하면 Hunter를 통해 필요한 패키지들의 소스코드를 GitHub으로부터 $HOME/.hunter 위치에 자동으로 내려받고 빌드합니다.

성공적으로 Makefile이 생성되면 다음과 같이 빌드합니다.

Windows :

    cmake --build . --target ALL_BUILD

Others (Linux, Mac) :

    make all

성공적으로 빌드가 되면 build 디렉터리 아래에 다음과 같은 파일이 생성됩니다.

    bin: 디렉터리
        khaiii: 실행 프로그램
    lib: 디렉터리
        libkhaiii.so: shared 라이브러리 (맥 OS의 경우 libkhaiii.dylib)
        libkhaiii.so.X
        libkhaiii.so.X.Y
    test: 디렉터리
        khaiii: 테스트 프로그램

### 리소스

bin 디렉터리 아래에 생성된 khaiii 프로그램을 실행하기 위해서는 리소스를 빌드해야 합니다.

Makefile이 생성된 후 다음과 같이 빌드합니다.

Windows :

    PYTHONPATH 시스템(사용자 X) 환경 변수에 "khaiii경로\src\main\python" 추가
    (시스템 속성 -> 고급 -> 환경 변수 -> 시스템 변수 -> PYTHONPATH -> 편집 -> 경로 추가)

이후
    
    cmake --build . --target resource

Others (Linux, Mac) :

    make resource

성공적으로 빌드가 되면 share/khaiii 디렉터리 아래에 필요한 리소스 파일들이 빌드됩니다.

make resource 명령은 base 모델을 빌드합니다. large 모델을 빌드하고자 할 경우 다음과 같이 빌드하면 됩니다.

Windows :

    cmake --build . --target large_resource

Others (Linux, Mac) :

    make large_resource

### 테스트

실행 프로그램과 리소스가 준비되면 build 디렉터리 아래에서 다음과 같이 실행해 봅니다.

Windows :

    $ .\bin\Debug\khaiii.exe --rsc-dir=.\\share\\khaiii

Others (Linux, Mac) :

    $ ./bin/khaiii --rsc-dir=./share/khaiii

실행 결과 (Others (Linux, Mac))

    [2018-12-24 23:59:59.999] [Resource] [info] NN model loaded                   <== (로그)
    [2018-12-24 23:59:59.999] [Preanal] [info] preanal dictionary opened          <== (로그)
    [2018-12-24 23:59:59.999] [ErrPatch] [info] errpatch dictionary opened        <== (로그)
    [2018-12-24 23:59:59.999] [Restore] [info] restore dictionary opened          <== (로그)
    [2018-12-24 23:59:59.999] [Resource] [info] PoS tagger opened                 <== (로그)
    안녕, 세상.        <== (입력)
    안녕,	안녕/IC + ,/SP         <== (출력)
    세상.	세상/NNG + ./SF        <== (출력)

실행 결과 (Windows는 인코딩 문제 있음)

    [2018-12-24 23:59:59.999] [Resource] [info] NN model loaded                   <== (로그)
    [2018-12-24 23:59:59.999] [Preanal] [info] preanal dictionary opened          <== (로그)
    [2018-12-24 23:59:59.999] [ErrPatch] [info] errpatch dictionary opened        <== (로그)
    [2018-12-24 23:59:59.999] [Restore] [info] restore dictionary opened          <== (로그)
    [2018-12-24 23:59:59.999] [Resource] [info] PoS tagger opened                 <== (로그)
    안녕, 세상.        <== (입력)
    안녕,	쩐횊쨀챌,/NNG         <== (출력)
    세상.	쩌쩌쨩처./NNG        <== (출력)