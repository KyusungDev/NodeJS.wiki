### 우분투 16.04 Node.js 설치
```
# sudo apt install nodejs
# sudo apt install npm
# sudo apt install nodejs-legacy
# node -v
```

### 우분투 Git 설치
```
# sudo add-apt-repository ppa:git-core/ppa
# sudo apt-get update && sudo apt-get dist-upgrade
# sudo apt-get install git-core
# sudo apt-get install git
# git --version

// 유저 추가 및 폴더 생성 후 
# git clone https://github.com/KyusungDev/NodeJS.git
```

### MongoDB 설치

```
# sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 0C49F3730359A14518585931BC711F9BA15703C6
// 14.04
# echo "deb [ arch=amd64 ] http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.4.list
// 16.04
# echo "deb [ arch=amd64,arm64 ] http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.4.list

# sudo apt update
# sudo apt install -y mongodb-org
```
참조 : [Install MongoDB Community Edition on Ubuntu](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/)

### MongoDB 데몬 실행
```
# mongod --fork --logpath /var/log/mongodb.log --logappend

# ps -ef | grep mongo
root      2961     1  0 17:24 ?        00:00:00 mongod --fork --logpath /var/log/mongodb.log --logappend
```
참조 : [mongoDB를 Demon으로 실행하고 정상적으로 종료하기](https://blog.outsider.ne.kr/582)

### Node 데몬 실행
```
# npm install -g forever 
# forever start app.js // 프로세스 실행
# forever list // 실행중인 리스트 출력

info:   Forever processes running
data:       uid  command script forever pid   logfile                 uptime       
data:   [0] OgEM node    app.js 27281   27282 /root/.forever/OgEM.log 5:10:2:48.562

# forever stop app.js // 실행중인 프로세스 종료
```

참조 : [foreverjs](https://github.com/foreverjs/forever)