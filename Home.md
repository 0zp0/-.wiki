# 1일차. 리눅스 환경 구축 및 핵심 로그 탐색

### - 실습 개요<br>
보안관제 및 침해사고 대응의 기초가 되는 리눅스 서버 환경을 구축하고, 시스템의 인증 관련 로그를 실시간으로 모니터링 하는 방법을 익힌다.

### - 실습 환경<br>
virtualization: Oracle VM VirtualBox<br>
OS: Ubuntu 24.04. LTS

### - 실습 과정<br>
1. VirtualBox 설치 및 가상머신 생성<br>
Oracle VirtualBox 다운로드, https://www.virtualbox.org/wiki/Downloads
<img width="300" height="250" alt="image" src="https://github.com/user-attachments/assets/d87bc291-3688-4fb8-8901-5acc263e1001" />
<img width="300" height="250" alt="image" src="https://github.com/user-attachments/assets/1c9da2c5-af08-4aea-aea5-f4577d557410" />

2. Ubuntu LTS ISO 파일을 가상 드라이브에 삽입하여 설치진행<br>
가상머신은 빈 컴퓨터와 같다, 여기에 설치할 윈도우나 리눅스 같은 설치 디스크가 필요한데, 리눅스 공부를 위해 Ubuntu를 설치한다.<br>
Ubuntu LTS 다운로드, https://ubuntu.com/download/desktop

3. 터미널을 통해 시스템 인증 로그 감시 수행
<img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/2a309222-ca7a-4869-aa35-75a5eea382ac" />

`sudo tail -f /var/log/auth.log`: auth.log 파일의 끝부분을 실시간으로 추적

### - 실습결과 및 시행착오<br>
최종적으로 virtualBox 환경에 Ubuntu 서버를 구축하고 tail -f 명령어를 통해 사용자 인증 및 권한 실행 이력이 기록되는 /var/log/auth.log를 실시간 모니터링해보았다.<br>
Ubuntu의 실행 최적화를 위해 재실행을 거듭한결과 메모리를 4GB로 늘리고 CPU는 2코어 할당, VRAM 조정 등을 하여 정상적으로 실습을 할 수 있었다.


