# day 7 linux
### 1) 가상환경에 우분투 설치 , 설정
1. virturebox에 우분투 설치
<img src="https://github.com/deokisys/day7-challenge/blob/ss31/image/ubuntu_install.png" width="400">

2. ssh 설치
`sudo apt-get install openssh-server`
`sudo apt-get install ssh`

3. ssh 실행
`sudo service ssh start`

4. 포트포워딩 수행
<img src="https://github.com/deokisys/day7-challenge/blob/ss31/image/%ED%8F%AC%ED%8A%B8%ED%8F%AC%EC%9B%8C%EB%94%A9.PNG" width="400">

5. ssh 연결
<img src="https://github.com/deokisys/day7-challenge/blob/ss31/image/ssh 접속.png" width="400">

- putty를 이용해 virtualbox의 ip를 입력해 ssh 접속을 한다.


<img src="https://github.com/deokisys/day7-challenge/blob/ss31/image/ssh%EB%A1%9C%EA%B7%B8%EC%9D%B8.PNG" width="400">

- 연결 후 로그인

6. 아이디 생성, 홈 설정, 비밀번호 설정
`sudo useradd test -d /home/sjb/test`
`sudo passwd test`

7. 권한 설정
`sudo chown -R test /home/sjb/test`

8. backup 폴더 생서 및 권한 설정
`mkdir backup`
`chmod 764 backup`