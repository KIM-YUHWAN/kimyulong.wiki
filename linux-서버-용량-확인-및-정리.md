    [kakao-WAS-02:root]/root>#df -h
    Filesystem Size Used Avail Use% Mounted on
    /dev/sda4  424G 135G 268G 34% /
    tmpfs       16G    0  16G  0% /dev/shm
    /dev/sda2  380M  70M 290M 20% /boot
    /dev/sda1  400M 280K 400M 1% /boot/efi
    [kakao-WAS-02:root]/root>#  
df -h 명령어를 입력하면 현재 사용가능한 용량과 전체 용량을 알 수 있다.  
50%가 넘어가면 안되므로 삭제 해줘야 한다.  
웬만하면(95% 이상) log 파일을 삭제해주면 된다.


`[kakao-WAS-02:root]/home/dreamsearch/logs>#du -h  `  
`4.0K	./audience/20190307  `  
`8.0K	./audience`  
`33M	./log4j/backup`  
`65M	./log4j`  
`4.1G	./dev`  
`40K	./gather`  
`4.0K	./ecpm`  
`4.0K	./frame`  
`4.0K	./near`  
`4.0K	./adtruth`  
`4.0K	./mongodb/backup`  
`199M	./mongodb/mongo_mongos.diagnostic.data`  
`4.4G	./mongodb`  
`4.0K	./cron/backup`  
`288K	./cron`  
`4.0K	./crawlingReq`  
`16K	./kafka/retryok`  
`4.0K	./kafka/retry`  
`4.0K	./kafka/debug`  
`4.0K	./kafka/collect`  
`32K	./kafka`  
`14G	./tomcat/backup`  
`25G	./tomcat`  
`12K	./kafka_openrtb/retryok`  
`4.0K	./kafka_openrtb/retry`  
`4.0K	./kafka_openrtb/debug`  
`4.0K	./kafka_openrtb/collect`  
`28K	./kafka_openrtb`  
`4.0K	./mmSvcInfo`   
`96K	./collect/frequency/plog`  
`4.0K	./collect/frequency/backup`  
`104K	./collect/frequency`  
`16K	./collect/mongo`  
`20K	./collect/auid`  
`4.0K	./collect/remain_traffic`  
`148K	./collect`  
`200M	./adid_mongodb/mongo_mongos.diagnostic.data`  
`236M	./adid_mongodb`  
`34G	. `  
./mongodb나 ./tomcat 경로에 log 파일이 쌓여있을 확률이 높다.  
  
  
`[kakao-WAS-02:root]/home/dreamsearch/logs/mongodb>#ll`  
`total 4311112`  
`drwxr-xr-x 2 root root 4096 Sep 28 14:48 backup`  
`drwxr-xr-x 2 root root 4096 Sep 28 16:26 mongo_mongos.diagnostic.data`  
`-rw-r--r-- 1 root root 2650870 Sep 28 16:26 mongo_mongos.log`  
`-rw-r--r-- 1 root root 4411905623 Sep 28 15:40 mongo_mongos.log.2020-09-28T06-40-26`  
rm -rf ./* 을 입력하거나 rm -rf mongo_mongos.log.2020* 을 입력해서 원하는 파일을 삭제한다.  

`[OpenRTB-Consumer-02:root]/home/dreamsearch/openrtb/logs/log4j>#du -h --max-depth=1`  
`7.3G	./collect`  
`1.5G	./logZip`  
`29G	.`  
du -h --max-depth=1를 입력하면 depth=1(하위 디렉토리 1) 까지의 용량과 경로가 나온다.  