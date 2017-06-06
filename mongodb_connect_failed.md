**C:\WINDOWS\system32>mongo**  
MongoDB shell version v3.4.4
connecting to: mongodb://127.0.0.1:27017
2017-06-07T02:37:53.054+0900 W NETWORK  [thread1] Failed to connect to 127.0.0.1:27017 after 5000ms milliseconds, giving up.
2017-06-07T02:37:53.055+0900 E QUERY    [thread1] Error: couldn't connect to server 127.0.0.1:27017, connection attempt failed :
connect@src/mongo/shell/mongo.js:237:13
@(connect):1:6
exception: connect failed

**C:\WINDOWS\system32>mongod**   
2017-06-07T02:41:25.485+0900 I CONTROL  [initandlisten] MongoDB starting : pid=10492 port=27017 dbpath=C:\data\db\ 64-bit host=DESKTOP-DVC4EHO
2017-06-07T02:41:25.489+0900 I CONTROL  [initandlisten] targetMinOS: Windows 7/Windows Server 2008 R2
2017-06-07T02:41:25.492+0900 I CONTROL  [initandlisten] db version v3.4.4
2017-06-07T02:41:25.493+0900 I CONTROL  [initandlisten] git version: 888390515874a9debd1b6c5d36559ca86b44babd
2017-06-07T02:41:25.494+0900 I CONTROL  [initandlisten] OpenSSL version: OpenSSL 1.0.1u-fips  22 Sep 2016
2017-06-07T02:41:25.495+0900 I CONTROL  [initandlisten] allocator: tcmalloc
2017-06-07T02:41:25.496+0900 I CONTROL  [initandlisten] modules: none
2017-06-07T02:41:25.497+0900 I CONTROL  [initandlisten] build environment:
2017-06-07T02:41:25.498+0900 I CONTROL  [initandlisten]     distmod: 2008plus-ssl
2017-06-07T02:41:25.499+0900 I CONTROL  [initandlisten]     distarch: x86_64
2017-06-07T02:41:25.500+0900 I CONTROL  [initandlisten]     target_arch: x86_64
2017-06-07T02:41:25.501+0900 I CONTROL  [initandlisten] options: {}
2017-06-07T02:41:25.506+0900 I STORAGE  [initandlisten] exception in initAndListen: 29 Data directory C:\data\db\ not found., terminating
2017-06-07T02:41:25.508+0900 I NETWORK  [initandlisten] shutdown: going to close listening sockets...
2017-06-07T02:41:25.508+0900 I NETWORK  [initandlisten] shutdown: going to flush diaglog...
2017-06-07T02:41:25.509+0900 I CONTROL  [initandlisten] now exiting
2017-06-07T02:41:25.510+0900 I CONTROL  [initandlisten] shutting down with code:100

**C:\WINDOWS\system32>mongod --dbpath C:\Users\user\database\local**  
2017-06-07T02:43:20.335+0900 I CONTROL  [initandlisten] MongoDB starting : pid=10824 port=27017 dbpath=C:\Users\user\database\local 64-bit host=DESKTOP-DVC4EHO
2017-06-07T02:43:20.336+0900 I CONTROL  [initandlisten] targetMinOS: Windows 7/Windows Server 2008 R2
2017-06-07T02:43:20.340+0900 I CONTROL  [initandlisten] db version v3.4.4
2017-06-07T02:43:20.341+0900 I CONTROL  [initandlisten] git version: 888390515874a9debd1b6c5d36559ca86b44babd
2017-06-07T02:43:20.342+0900 I CONTROL  [initandlisten] OpenSSL version: OpenSSL 1.0.1u-fips  22 Sep 2016
2017-06-07T02:43:20.343+0900 I CONTROL  [initandlisten] allocator: tcmalloc
2017-06-07T02:43:20.344+0900 I CONTROL  [initandlisten] modules: none
2017-06-07T02:43:20.345+0900 I CONTROL  [initandlisten] build environment:
2017-06-07T02:43:20.346+0900 I CONTROL  [initandlisten]     distmod: 2008plus-ssl
2017-06-07T02:43:20.346+0900 I CONTROL  [initandlisten]     distarch: x86_64
2017-06-07T02:43:20.347+0900 I CONTROL  [initandlisten]     target_arch: x86_64
2017-06-07T02:43:20.350+0900 I CONTROL  [initandlisten] options: { storage: { dbPath: "C:\Users\user\database\local" } }
2017-06-07T02:43:20.503+0900 I -        [initandlisten] Detected data files in C:\Users\user\database\local created by the 'wiredTiger' storage engine, so setting the active storage engine to 'wiredTiger'.
2017-06-07T02:43:20.507+0900 I STORAGE  [initandlisten] wiredtiger_open config: create,cache_size=1272M,session_max=20000,eviction=(threads_min=4,threads_max=4),config_base=false,statistics=(fast),log=(enabled=true,archive=true,path=journal,compressor=snappy),file_manager=(close_idle_time=100000),checkpoint=(wait=60,log_size=2GB),statistics_log=(wait=0),
2017-06-07T02:43:21.146+0900 I CONTROL  [initandlisten]
2017-06-07T02:43:21.147+0900 I CONTROL  [initandlisten] ** WARNING: Access control is not enabled for the database.
2017-06-07T02:43:21.152+0900 I CONTROL  [initandlisten] **          Read and write access to data and configuration is unrestricted.
2017-06-07T02:43:21.153+0900 I CONTROL  [initandlisten]
2017-06-07T02:43:22.675+0900 I FTDC     [initandlisten] Initializing full-time diagnostic data capture with directory 'C:/Users/user/database/local/diagnostic.data'
2017-06-07T02:43:22.681+0900 I NETWORK  [thread1] waiting for connections on port 27017
2017-06-07T02:44:09.651+0900 I NETWORK  [thread1] connection accepted from 127.0.0.1:12453 #1 (1 connection now open)
2017-06-07T02:44:22.412+0900 I NETWORK  [conn1] received client metadata from 127.0.0.1:12453 conn1: { application: { name: "MongoDB Shell" }, driver: { name: "MongoDB Internal Client", version: "3.4.4" }, os: { type: "Windows", name: "Microsoft Windows 8", architecture: "x86_64", version: "6.2 (build 9200)" } }

---
**C:\Users\Kyusung>mongo**  
MongoDB shell version v3.4.4  
connecting to: mongodb://127.0.0.1:27017  
MongoDB server version: 3.4.4  
Server has startup warnings:  
2017-06-07T02:43:21.146+0900 I CONTROL  [initandlisten]  
2017-06-07T02:43:21.147+0900 I CONTROL  [initandlisten] ** WARNING: Access control is not enabled for the database.  
2017-06-07T02:43:21.152+0900 I CONTROL  [initandlisten] ** Read and write access to data and configuration is unrestricted.
2017-06-07T02:43:21.153+0900 I CONTROL  [initandlisten]  
%  
% **use local**  
switched to db local  
%  
% **db.users.find().pretty()**  