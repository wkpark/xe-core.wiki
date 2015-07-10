## VarnishCache 서버 + 아파치 + XE 설치 및 설정

### 우분투에서 Varnish 캐시서버 설치하기
`$ sudo apt-get install varnish`

## 아파치 설정하기
* 아파치 포트를 `8080` 으로 `맞추준다.
* `remoteip` 모듈을 설정한다. remoteip 모듈을 쓰지 않으면 IP주소가 127.0.0.1로 나오게 된다.
## Vanish 캐시서버 설정하기
Vanish 캐시서버의 기본 설정을 쓰면 되는데, 아파치의 포트를 지정해주어야 한다.
~~~
# /etc/varnish/default.vcl 파일의 내용
backend default {
    .host = "127.0.0.1";
    .port = "8080"; # 아파치 포트번호를 넣어준다.
}
~~~
또한 `/etc/default/varnish` 파일을 열어서 다음을 확인한다.

~~~
VARNISH_LISTEN_ADDRESS=
VARNISH_LISTEN_PORT=80
VARNISH_STORAGE_FILE=/var/cache/varnish/$INSTANCE/varnish_storage.bin
# 다음 크기를 적절히 조절.
VARNISH_STORAGE_SIZE=1G
~~~
## XE 설정하기
XE가 설치 혹은 실행조차 안되는 경우가 간혹 있는데, 이 문제는 웹서버의 `gzip` 설정과 varnish 캐시서버의 `gzip` 설정이 충돌하는 문제때문인것으로 보인다. XE의 gzip 설정을 꺼주면 된다.

`config/config.user.inc.php` 파일을 새로 만들어서 다음 내용을 넣어준다.
~~~
<?php
define('__OB_GZHANDLER_ENABLE__', 0);
~~~