> 📍 **Node 개발 환경 설정** <br>
> `node 14.19.0` 로 개발 환경 설정 후 플러그인 활용 가능 합니다.
> 프로젝트별로 Node 환경을 다르게 구성하여 관리하기 위해 Node 가상 환경을 구축합니다.

<br>

# 1. 개발 환경 구성
UNI KIT를 Git 또는 프로젝트 폴더를 생성하여 개발 환경을 구성합니다.

<br>

## 1) Git 형상 관리

### Git Clone
  1. VSCode에서 터미널을 열어 다음 명령어를 입력해 HIS UI KIT을 가져옵니다.

      ```bash
      git clone http://14.41.55.45:8089/microfront/his-ui-kit.git
      ```

  1. HIS UI KIT 폴더로 이동합니다.

      ```bash
      cd his-ui-kit
      ```

  1. `publishing`으로 브랜치를 변경합니다.

      ```bash
      git checkout publishing
      ```

  1. `publishing` 브랜치의 파일을 가져옵니다.

      ```bash
      git pull origin publishing
      ```

## 2) Project 폴더 구성

### 폴더 생성
  1. VSCode에서 터미널을 열어 다음 명령어를 입력해 HIS-UI-KIT 폴더를 생성합니다.
      
      ```bash
      mkdir HIS-UI-KIT
      ```
      
  1. HIS-UI-KIT 폴더로 이동합니다.
      
      ```bash
      cd HIS-UI-KIT
      ```

<br>
<br>

# 2. Python 업그레이드
nodeenv를 다운로드 하기 위해 pip3 명령어를 사용하며 해당 명령어는 Python3.x.x에서 지원함으로 Python3.x.x로 업그레이드 합니다.

<br>

## 1) Python 설치 여부 확인
1. 터미널을 열어 Python 버전 확인을 통해 설치 여부를 확인합니다.
    
    ```bash
    python -V
    ```
    
  - Python 3.x.x가 없거나 2.x.x 버전인 경우 (brew를 통해 설치)

      ```bash
      brew install python3
      ```
      
  - Python 버전 확인이 안되는 경우
      
      ```bash
      python3 -V
      ```
      ![](https://github.com/uni-ui-kit/resource/blob/709c35a44a3d07297570ccaf9bffc29f51f9861f/images/wiki/1.png)
    
2. 별칭(Alias) 등록을 위해 Python 설치 경로를 확인합니다.
    
    ```bash
    which python3
    ```
    ![](https://github.com/uni-ui-kit/resource/blob/709c35a44a3d07297570ccaf9bffc29f51f9861f/images/wiki/2.png)
    
3. 별칭(Alias) 지정
    - 별칭(Alias)를 통해 Python3를 Python 기본값으로 사용할 수 있게 합니다.
        
        ```bash
        echo "alias python=[python3 경로]" >> ~/.zshrc
        ```
        
        예) `/opt/homebrew/bin/python3` → [python3 경로] 터미널에 입 력
        
        ```bash
        echo "alias python=/opt/homebrew/bin/python3" >> ~/.zshrc
        ```
        
4. Python3 업그레이드
    - nodeenv 설치 시 pip3 명령어를 사용함으로 pip3명령어를 지원하는 Python3 설치 후 pip → pip3 업그레이드 필요
    
      ```bash
      pip3 install --upgrade pip
      ```
      ![](https://github.com/uni-ui-kit/resource/blob/709c35a44a3d07297570ccaf9bffc29f51f9861f/images/wiki/3.png)
    
    - `xcode` or `xcrun` 에러 발생 시
        ![](https://github.com/uni-ui-kit/resource/blob/709c35a44a3d07297570ccaf9bffc29f51f9861f/images/wiki/4.png)
        
        - CommandLineTools이 없는 경우 발생하며 xcode를 설치함으로 해결 → Python 설치 전 GCC 설치 필요, GCC 설치 시 CommandLineTools or OSX-GCC-Installer 패키지 다운로드가 필요함.
            
            ```bash
            xcode-select --install
            ```
        ![](https://github.com/uni-ui-kit/resource/blob/709c35a44a3d07297570ccaf9bffc29f51f9861f/images/wiki/5.png)

<br>
<br>

# 3. nodeenv 설치 및 가상 환경 구성
[nodeenv](https://github.com/ekalinin/nodeenv)를 통해 가상의 node 환경을 구축합니다.

<br>

## 1) nodeenv 설치 (전역 설치)
    
    ```bash
    sudo pip3 install nodeenv
    ```
    ![](https://github.com/uni-ui-kit/resource/blob/709c35a44a3d07297570ccaf9bffc29f51f9861f/images/wiki/6.png)


## 2) 가상 환경으로 구성할 Node 설치
node-env를 통해 생성된 env 디렉토리는 `.gitignore`에 등록하여 Git history 대상으로 관리되지 않도록 합니다.
    
    
1. Node.js 특정 버전 설치 **(해당 기준으로 설치)**

    - env 폴더 생성
      - --node=[Node 버전]: 설치하고자 하는 Node 버전 입력
      - --npm=[npm 버전]: 설치하고자 하는 Node 버전에 맞는 npm 버전 입력 ([Node.js Release](https://nodejs.org/en/download/releases/) 참고)
      - env-[Node 버전]: 생성하고자 하는 폴더 이름 입력
      
        ```bash
        nodeenv --node=18.14.2 --npm=9.5.0 env-18.14.2
        ```
  
    - 폴더 구조
        
        ```bash
        -rw-r--r--    1 jojoldu  staff   172B  5  1 21:49 README.md 
        drwxr-xr-x    7 jojoldu  staff   224B  5  1 22:59 env-18.14.2 
        drwxr-xr-x  438 jojoldu  staff    14K  5  1 22:19 node_modules 
        -rw-r--r--    1 jojoldu  staff   477B  5  1 21:50 ormconfig.json 
        -rw-r--r--    1 jojoldu  staff   485K  5  1 22:19 package-lock.json 
        -rw-r--r--    1 jojoldu  staff   491B  5  1 21:52 package.json 
        drwxr-xr-x    5 jojoldu  staff   160B  5  1 21:49 src 
        -rw-r--r--    1 jojoldu  staff   298B  5  1 21:49 tsconfig.json
      ```
    
1. [Node.js](https://nodejs.org/en/) 최신 버전 설치 (Current를 기준으로 설치함. [Node.js](https://nodejs.org/en/) 사이트 참고)
  
    - env 폴더 생성
        
        ```bash
        nodeenv env
        ```
        
    - 폴더 구조
        
        ```bash
        -rw-r--r--    1 jojoldu  staff   172B  5  1 21:49 README.md 
        drwxr-xr-x    7 jojoldu  staff   224B  5  1 22:59 env 
        drwxr-xr-x  438 jojoldu  staff    14K  5  1 22:19 node_modules 
        -rw-r--r--    1 jojoldu  staff   477B  5  1 21:50 ormconfig.json 
        -rw-r--r--    1 jojoldu  staff   485K  5  1 22:19 package-lock.json 
        -rw-r--r--    1 jojoldu  staff   491B  5  1 21:52 package.json 
        drwxr-xr-x    5 jojoldu  staff   160B  5  1 21:49 src 
        -rw-r--r--    1 jojoldu  staff   298B  5  1 21:49 tsconfig.json
        ```
        
        ![](https://github.com/uni-ui-kit/resource/blob/709c35a44a3d07297570ccaf9bffc29f51f9861f/images/wiki/7.png)
    
  1. 가상 환경 확인
      - 가상 환경 활성화
          
          → `. [가상환경폴더명]/bin/activate`
          
          ```bash
          . env-18.14.2/bin/activate
          ```
          
          ![](https://github.com/uni-ui-kit/resource/blob/709c35a44a3d07297570ccaf9bffc29f51f9861f/images/wiki/8.png)
          
      - 가상 환경 비활성화
          
          ```bash
          deactivate_node
          ```
          
          ![](https://github.com/uni-ui-kit/resource/blob/709c35a44a3d07297570ccaf9bffc29f51f9861f/images/wiki/9.png)

💡 **가상환경 내 설치된 패키지를 새로운 Node 환경에 설치해야 할 경우**

1. 설치된 패키지 목록 저장
    - [가상 환경 활성화](https://www.notion.so/588308529fd64bd8adfef2696277f254)된 상태에서 requirements.txt(파일명 변경 가능)를 생성합니다.
    
      ```bash
      (env)$ freeze requirements.txt
      ```
    
2. 생성된 패키지 목록으로 새로운 Node 환경 구성
    
      ```bash
      (env)$ nodeenv --requirements=requirements.txt --jobs=4 [새로운 Node 환경 폴더명]
      ```