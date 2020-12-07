## Compile
configure 시에 --enable-persistence 를 추가해야 합니다.

## Run

현재 persistence 를 사용하기 위해서는 엔진 설정 파일을 반드시 필요로 합니다. 이 파일에 persistence 관련 설정을 지정할 수 있습니다.  
파일 위치는 engines/default/default_engine.conf 입니다.
```
//default_engine.conf
...
 #
 # Persistence configuration
 #
 # use persistence (true or false, default: false)
 use_persistence=false
 #
 # The path of the snapshot file (default: ARCUS-DB)
 data_path=ARCUS-DB
 #
 # The path of the command log file (default: ARCUS-DB)
 logs_path=ARCUS-DB
 #
 # asynchronous logging
 #async_logging=true
 #
 # checkpoint interval (unit: percentage, default: 100)
 # The ratio of the command log file size to the snapshot file size.
 # 100 means checkpoint if snapshot file size is 10GB, command log file size is 20GB or more
 chkpt_interval_pct_snapshot=100
 #
 # checkpoint interval minimum file size (unit: MB, default: 256)
 chkpt_interval_min_logsize=256
```

### persistence mode 사용
use_persistence=true 로 설정합니다.

### 백업 파일(스냅샷, 커맨드로그) 보관 디렉토리 생성
data_path 와 logs_path 에 설정한 경로에 디렉토리가 반드시 존재해야 합니다. 경로는 절대경로, 상대경로 형식으로 지정가능합니다.

### 구동
구동 시 설정 파일을 로드하는 -e 옵션을 추가로 설정해줍니다.  
예시 : ./memcached -d -v -r -p 11500 -e config_file=engines/default/default_engine.conf -E .libs/default_engine.so

구동 로그에 아래 로그가 반드시 나와야합니다.
```
ITEM change log module initialized.
ITEM module initialized.
SNAPSHOT module initialized.
CMDLOG FILE module initialized.
CMDLOG BUFFER module initialized.
COMMNAD LOG RECORD module initialized.
CHECKPOINT module initialized.
...
Group commit thread started.
Command log flush thread started.
Checkpoint thread started.
COMMAND LOG MANAGER module initialized.
```

## Recovery

persistence on 인 상태에서 구동하면 항상 자동으로 복구 과정을 수행합니다.  
복구에 이용하는 백업 파일은 data_path, logs_path 에서 가장 최근 생성 날짜의 파일명을 갖는 파일을 선택합니다.

## Test

간단하게 텔넷으로 persistence test 하는 과정을 설명하곘습니다. 명령 요청을 보내고, 재구동 했을 때 종료 전 데이터가 보존되는 지를 확인하겠습니다.

```
//KV, List 아이템을 생성, List 아이템에 엘리먼트 두 개 삽입 요청
telnet localhost 11500
Trying ::1...
Connected to localhost.
Escape character is '^]'.
set kvkey 0 0 3
qwe
STORED
lop create list 0 0 3
CREATED
lop insert list 0 2
e1
STORED
lop insert list 0 2
e2
STORED
```

명령 로깅은 default로 동기 모드로 동작하기 때문에 명령이 수행되는 즉시 파일에 기록됩니다.
logs_path 에 있는 cmdlog_ 로 시작하는 파일의 크기와 데이터를 보면 위 명령들이 기록된 것을 확인할 수 있습니다.

엔진을 종료시키고, 재구동하면 백업 파일을 복구하는 로그를 확인할 수 있습니다.
```
...
Check that ARCUS-DB/snapshot_20200911103446 is valid snapshot file for recovery.
[RECOVERY - SNAPSHOT] applying snapshot file. path=ARCUS-DB/snapshot_20200911103446
[RECOVERY - SNAPSHOT] success.
[RECOVERY - CMDLOG] applying command log file. path=ARCUS-DB/cmdlog_20200911103446
[RECOVERY - CMDLOG] success.
Group commit thread started.
...
```

종료 전 명령의 get 요청으로 복구된 데이터를 확인합니다.
```
telnet localhost 11500
Trying ::1...
Connected to localhost.
Escape character is '^]'.
get kvkey
VALUE kvkey 0 3
qwe
END
lop get list 0
VALUE 0 1
2 e2
END
lop get list 1
VALUE 0 1
2 e1
END
```

많은 요청에서의 테스트를 하고 싶다면 shell script 또는 arcus-client (https://github.com/naver/arcus-java-client, https://github.com/naver/arcus-c-client) 를 사용하는 것을 추천드립니다.