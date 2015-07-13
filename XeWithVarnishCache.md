## VarnishCache 서버 + 아파치 + XE 설치 및 설정

### 우분투에서 Varnish 캐시서버 설치하기
`$ sudo apt-get install varnish`

## 아파치 설정하기
* 아파치 포트를 `8080`으로 맞춰준다.
* `remoteip` 모듈을 설정한다. remoteip 모듈을 쓰지 않으면 IP주소가 127.0.0.1로 나오게 된다.

## Vanish 캐시서버 설정하기
Vanish 캐시서버의 기본 설정을 쓰되 아파치(혹은 nginx) 백엔드 포트를 지정해주어야 한다.
~~~
# /etc/varnish/default.vcl 파일의 내용
backend default {
    .host = "127.0.0.1";
    .port = "8080"; # 아파치/nginx 포트번호를 넣어준다.
}
~~~
또한 `/etc/default/varnish` 파일을 열어서 다음을 확인한다.

~~~
VARNISH_LISTEN_ADDRESS=
VARNISH_LISTEN_PORT=80
...
VARNISH_STORAGE_FILE=/var/cache/varnish/$INSTANCE/varnish_storage.bin
# 다음 크기를 적절히 조절.
VARNISH_STORAGE_SIZE=1G
~~~
## XE 설정하기
XE가 설치 혹은 실행조차 안되는 경우가 간혹 있는데, 이 문제는 웹서버의 `gzip` 설정과 varnish 캐시서버의 `gzip` 설정이 충돌하는 문제때문인것으로 보인다. XE를 설치하기 전에 XE의 `gzip` 설정을 꺼주면 된다.

`config/config.user.inc.php` 파일을 새로 만들어서 다음 내용을 넣어준다.
~~~
<?php
define('__OB_GZHANDLER_ENABLE__', 0);
~~~
## Varnish Cache가 잘 작동하는지 테스트하기
일반적으로 Varnish Cache가 제대로 동작하기 않게 만드는 가장 큰 원인 `Set-Cookie:`에 의한 헤더의 침범이다. 이 부분만 잘 고려해도 Varnish 캐시 서버의 효과를 톡톡히 볼 수 있다. 웹사이트에 접속하는 대부분의 사용자는 로그인 사용자가 아니며 이 경우 `Set-Cookie:`를 아예 붙이지 않게 만들 수 있다. 단순히 이 부분만 고려하더라도 Varnish Cache 및 nginx 리버스 프록시 캐시서버의 효과를 보게된다.

### 웹페이지 헤더 검사
~~~
$ curl -I http://localhost/
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8
X-Powered-By: PHP/5.5.9-1ubuntu4.9
Cache-Control: public, must-revalidate, post-check=0, pre-check=0
X-Backend-Status: normal
Date: Fri, 10 Jul 2015 10:12:45 GMT
X-Varnish: 311645768
Age: 0
Via: 1.1 varnish
Connection: keep-alive
X-Backend-Server: nginx/1.4.x (Ubuntu)
Server: nginx/1.4.x (Ubuntu)
X-Cache-Hit: MISS
~~~

Vanish 캐시서버의 경우에 `must-revalidate, post-check=0, pre-cache=0` 캐시 컨트롤 헤더가 붙어있어도 크게 문제되지 않는다. 문제의 핵심 요소는 `Set-Cookie` 헤더이다. 쿠키값은 보안과 상관이 있을 수 있으며, 따라서 `Set-Cookie`가 헤더에 붙어있는 경우에 Varnish Cache는 캐싱을 하지 않는다. (물론 `Set-Cookie`값이 의미 없는 경우에 해당 쿠키를 선택적으로 날려버리는 설정도 가능하긴 하다. 하지만 여기서는 논외로 한다.) 참고로 nginx 리버스 프록시 캐시를 쓰는 경우에는 쿠키에 관련된 추가적인 설정을 하지 않으면 쿠키값에 상관 없이 캐싱을 한다.

위에서 보는 것처럼 `Set-Cookie:` 부분이 없어야 Varnish cache서버가 캐싱을 잘 하게 된다.

## Varnish 설정 팁
다음과 같이 설정하면 response 헤더에 `X-Cache-Hit:` 상태를 보여주게 만들 수 있다.

~~~
sub vcl_deliver {
    if (obj.hits > 0) {
        set resp.http.X-Cache-Hit = "HIT";
    } else {
        set resp.http.X-Cache-Hit = "MISS";
    }
    return (deliver);
}
~~~
